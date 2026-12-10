# Terraform Engineering Patterns

~~~mermaid
flowchart LR
  Dev[Feature branch] --> PR[Pull request]
  PR --> Checks[fmt, validate, lint, tests]
  Checks --> Scan[Secrets, IaC security, cost]
  Scan --> Plan[Plan artifact]
  Plan --> Review[Review and approval]
  Review --> OIDC[Federated cloud identity]
  OIDC --> Apply[Apply approved plan]
  Apply --> Drift[Scheduled drift and monitoring]
~~~

## Module design
- Keep modules cohesive, interfaces explicit, inputs validated and outputs documented.
- Pin Terraform/provider/module versions and commit dependency lock files.
- Use environment root modules with shared modules and non-secret environment values.
- Remote state must be encrypted, versioned, locked and access-controlled; state can contain sensitive data.
- Separate state by lifecycle/blast radius; workspaces alone are not strong environment isolation.

## Safe delivery
1. PR: formatting, validation, lint, secret/IaC scan and tests.
2. Plan with read permissions; inspect replacement/deletion and publish artifact securely.
3. Protected approval and separation of duties for production.
4. Apply the exact reviewed plan using federated identity.
5. Scheduled drift assessment, alert and reconcile via reviewed change.

## Repository learning areas
Root AWS examples; EKS/VPC module area; reusable module composition; modern Terraform examples for lifecycle, import, refactor and tests. Validate provider compatibility, quotas, security and cost before applying.
