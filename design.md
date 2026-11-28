# Design Document: Network and Permission Model for a Two-Tier Application

## 1. Overview

A two-tier web application:

- **Tier 1 (application tier):** stateless app servers behind an Application Load Balancer.
- **Tier 2 (data tier):** a PostgreSQL database (Amazon RDS).

Goals: only the load balancer is reachable from the internet, the database is reachable only from the app, every identity has only the permissions it needs, and no secret lives in the application code or config.

## 2. Network layout

- Region: `ap-south-1` (Mumbai), two Availability Zones (a, b) for resilience.
- VPC: `10.0.0.0/16`

| Subnet | CIDR | AZ | Tier | Internet route | Holds |
|---|---|---|---|---|---|
| public-a | 10.0.1.0/24 | a | Public | Internet Gateway | ALB, NAT Gateway |
| public-b | 10.0.2.0/24 | b | Public | Internet Gateway | ALB |
| app-a | 10.0.11.0/24 | a | Private | NAT Gateway (outbound only) | App servers |
| app-b | 10.0.12.0/24 | b | Private | NAT Gateway (outbound only) | App servers |
| data-a | 10.0.21.0/24 | a | Private, isolated | None | RDS primary |
| data-b | 10.0.22.0/24 | b | Private, isolated | None | RDS standby |

```
                    Internet
                        |
                 [Internet Gateway]
                        |
 ┌──────────────── PUBLIC SUBNETS ────────────────┐
 │   [ Application Load Balancer ]  [ NAT GW ]    │
 └───────────────┬──────────────────────▲─────────┘
        HTTPS 443→ 8080                 │ outbound only
 ┌───────────────▼── PRIVATE APP SUBNETS ┴────────┐
 │         [ App servers (EC2/ECS) ]              │
 │      IAM role: app-role (no keys on disk)      │
 └───────────────┬────────────────────────────────┘
                 │ TCP 5432 only
 ┌───────────────▼── PRIVATE DATA SUBNETS ────────┐
 │         [ RDS PostgreSQL ]  (no internet)      │
 └────────────────────────────────────────────────┘

 Side service:  AWS Secrets Manager (DB credentials) + KMS key
```

### Routing

- **Public route table:** `0.0.0.0/0` to the Internet Gateway.
- **App route table:** `0.0.0.0/0` to the NAT Gateway, so servers can fetch patches and call AWS APIs but nothing on the internet can start a connection to them.
- **Data route table:** local VPC traffic only. No default route, so the database cannot reach or be reached from the internet.

## 3. Public and private separation: why it holds

1. Only the ALB and NAT sit in public subnets. No app server or database has a public IP.
2. App servers can reach the internet outbound only, through NAT.
3. The data tier has no route out at all.
4. Security groups (section 4) enforce the same boundaries at the instance level, so a routing mistake alone does not open anything.

## 4. Firewall rules (security groups)

Rules reference other security groups, not IP ranges. Full data in `policies/security-groups.json`.

| Group | Inbound | Outbound |
|---|---|---|
| `sg-alb` | 443 from 0.0.0.0/0 | 8080 to `sg-app` |
| `sg-app` | 8080 from `sg-alb` only | 5432 to `sg-db`; 443 to 0.0.0.0/0 (AWS APIs via NAT) |
| `sg-db` | 5432 from `sg-app` only | none |

Result: internet to ALB to app to DB is the only possible path. Nobody can reach the DB or app directly. SSH is not open anywhere; admin access uses AWS Systems Manager Session Manager.

## 5. Least-privilege access policy

Principle: each identity gets the minimum actions on the minimum resources, written explicitly.

### 5.1 Identities

| Identity | Purpose | Allowed |
|---|---|---|
| `app-role` (EC2/ECS instance role) | Runs the application | Read **one** secret, decrypt with **one** key, write its own logs |
| Human admins | Operate the system | Via SSO and Session Manager, not shared keys; not covered by the app role |
| Database user `app_user` | App's DB login | `SELECT, INSERT, UPDATE, DELETE` on the app schema only; not a superuser |

### 5.2 Policy documents (attached in `policies/`)

- `app-role-trust-policy.json`: only the EC2 service can assume the role.
- `app-role-permissions.json`:
  - `secretsmanager:GetSecretValue` and `DescribeSecret` on the single DB secret ARN.
  - `kms:Decrypt` on the single KMS key, and only when called through Secrets Manager (`kms:ViaService` condition).
  - `logs:CreateLogStream` and `logs:PutLogEvents` on the app's log group only.
- `secret-resource-policy.json`: attached to the secret itself. It explicitly **denies everyone except `app-role`** (and the account's admin break-glass role), so even another over-privileged role in the account cannot read it.

### 5.3 What is deliberately not allowed

- No `*` actions and no `*` resources in the app role.
- No `iam:*`, no `s3:*`, no `ec2:*` for the app.
- No long-lived access keys for the app; credentials come from the role and rotate automatically.

## 6. Keeping secrets out of the application

| Risk | Control |
|---|---|
| Password in source code or Git | `.gitignore` blocks `.env`, keys, tfvars, state. Repo contains no secret values. |
| Password in an environment file or container image | Not used. Only the **secret name** is configured, never its value. |
| Password in Terraform state | RDS uses `manage_master_user_password = true`, so AWS creates and stores the password in Secrets Manager. Terraform never sees it. |
| App reading the secret | At startup the app calls Secrets Manager using its role, keeps the value in memory only, never logs it. |
| Stolen or old password | Secret encrypted with KMS; automatic rotation can be enabled (30 to 90 days). |
| Someone else reading it | Secret resource policy restricts to `app-role`; every read is logged in CloudTrail. |

Flow:

1. App starts with `app-role` credentials from the instance metadata service (IMDSv2).
2. App calls `GetSecretValue` for `prod/app/db`.
3. IAM checks the role policy, the secret's resource policy and the KMS key policy.
4. App opens a DB connection and holds the password only in memory.

## 7. Threat check

| Scenario | Outcome |
|---|---|
| Attacker scans the internet for the DB | No public IP, no route, SG denies: unreachable |
| Attacker compromises an app server | Can read only the one secret and talk to DB on 5432; cannot reach other AWS services or change IAM |
| Developer commits `.env` by mistake | Blocked by `.gitignore`; and no secrets are in `.env` by design |
| Another role in the account tries to read the secret | Denied by the secret's resource policy |

## 8. Possible improvements (out of scope)

VPC endpoints for Secrets Manager and KMS (remove NAT dependency), AWS WAF on the ALB, VPC Flow Logs, GuardDuty, automatic secret rotation, multi-account setup.
