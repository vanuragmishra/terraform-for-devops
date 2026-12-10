# Terraform Production Checklist

- [ ] Pin Terraform/provider versions and commit lock file.
- [ ] Encrypted remote state, locking, restricted IAM and recovery/versioning.
- [ ] CI uses OIDC/workload federation, not static credentials.
- [ ] fmt, validate, tflint, Checkov/tfsec, secret scan and cost estimate.
- [ ] Review replacement/deletion; publish and approve plan artifact.
- [ ] Apply only reviewed plan in protected environment.
- [ ] Split state by lifecycle/blast radius; avoid cross-environment sharing.
- [ ] Protect critical resources and test backup/restore.
- [ ] Scheduled drift detection with owner notifications.
- [ ] Module tests, docs, examples and versioning.
- [ ] Ownership, SLOs, cost budgets and escalation documented.
