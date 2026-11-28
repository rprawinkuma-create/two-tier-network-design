# Two-Tier Application: Network and Permission Model

Cloud Computing internship, Level 3 of 4. This repo holds the **design document** and the **policy documents** for a two-tier web application on AWS (app tier + database tier).

## What is in here

| Requirement | Where it is covered |
|---|---|
| Public and private subnets separated | `docs/design.md` sections 2 and 3, `terraform/main.tf` |
| Least-privilege access policy written out | `docs/design.md` section 5, `policies/` |
| Secrets kept out of the application | `docs/design.md` section 6, `policies/secret-resource-policy.json`, `.gitignore` |

```
docs/design.md                         Main design document (start here)
policies/app-role-trust-policy.json    Who may assume the app role (EC2 only)
policies/app-role-permissions.json     What the app role may do (least privilege)
policies/secret-resource-policy.json   Who may read the DB secret (app role only)
policies/security-groups.json          Firewall rules as data
terraform/main.tf                      Optional: the same design as code
```

## How to run / review

This is a design deliverable, so the quickest review is just reading `docs/design.md`.

To check the policy JSON is valid:

```bash
for f in policies/*.json; do python -m json.tool "$f" > /dev/null && echo "OK $f"; done
```

To (optionally) build it in an AWS account:

```bash
cd terraform
terraform init
terraform plan      # review what would be created
terraform apply     # only if you want to create it (NAT gateway costs money)
terraform destroy   # clean up afterwards
```

No secret values exist anywhere in this repo. Account ID `111122223333` and ARNs are placeholders.

## Decisions I had to make

1. **AWS and region ap-south-1 (Mumbai).** Closest region for India, and I know the service names well.
2. **Three subnet layers, not two.** Public (load balancer), private-app, private-data. The database gets its own layer with no internet route at all.
3. **Security groups reference each other**, not IP ranges, so rules follow the tiers.
4. **Secrets Manager + IAM role**, so the app fetches the DB password at runtime and nothing is stored in code, images, or environment files.
5. **Kept the scope small**: no CI/CD, WAF or multi-account setup. They are listed as future improvements.
