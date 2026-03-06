# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Terraform infrastructure-as-code for deploying the **Generative AI Application Builder on AWS** (Solution ID: SO0276, version v2.1.9). Deploys a platform for hosting generative AI applications with optional VPC networking, Cognito authentication, Lambda functions, and CloudWatch dashboards.

A parallel CloudFormation template (`generative-ai-application-builder-on-aws.template`) exists at the repo root as a reference/legacy deployment option.

## Common Commands

```bash
# Initialize Terraform (run from terraform/ directory)
cd terraform && terraform init

# Validate configuration
terraform validate

# Format check
terraform fmt -check -recursive

# Format fix
terraform fmt -recursive

# Plan deployment (admin_user_email is required)
terraform plan -var="admin_user_email=user@example.com"

# Apply deployment
terraform apply -var="admin_user_email=user@example.com"

# Destroy infrastructure
terraform destroy -var="admin_user_email=user@example.com"
```

There is no test framework, CI/CD pipeline, or linting configuration set up yet.

## Architecture

All Terraform code lives in `terraform/` and is organized by concern:

- **versions.tf** — Provider requirements (AWS >= 5.0.0, Terraform >= 1.0.0) and default resource tags
- **variables.tf** — 14 input variables with regex validation rules (email, VPC IDs, subnet IDs, IPAM pool IDs, Cognito pool/client IDs, domain prefix)
- **locals.tf** — Conditional flags that drive resource creation via `count`. Key conditions: `deploy_vpc_condition`, `generate_cognito_resources`, `anonymous_data_condition`, `deploy_custom_dashboard`
- **main.tf** — Core resources: S3 access-logging bucket (AES256 encrypted, HTTPS-enforced), IAM roles/policies, two Lambda functions (Python 3.12, custom resource handler + scheduled metrics), Lambda layers (Boto3, user-agent), Service Catalog App Registry
- **vpc.tf** — Optional VPC (10.0.0.0/16), 2 public + 2 private subnets, IGW, NAT gateways, route tables, Lambda security group — all gated by `local.deploy_vpc_condition`
- **cognito.tf** — Cognito user pool and client with OAuth flows, admin user provisioning — gated by `local.generate_cognito_resources`
- **dashboard.tf** — CloudWatch operational dashboard with Lambda metrics widgets — gated by `local.deploy_custom_dashboard`
- **outputs.tf** — 15 outputs that conditionally return either newly created or existing resource IDs

### Deployment Modes

The conditional logic in `locals.tf` enables several deployment configurations:

| Mode | Key Variables |
|------|--------------|
| Minimal (no VPC, new Cognito) | `vpc_enabled=false` (default) |
| New VPC + new Cognito | `vpc_enabled=true, create_new_vpc=true` |
| Existing VPC + existing Cognito | `vpc_enabled=true, create_new_vpc=false, existing_vpc_id=..., existing_cognito_user_pool_id=...` |
| No UI (API-only) | `deploy_ui=false` |

### Key Patterns

- **Conditional resource creation**: Resources use `count = local.<condition> ? 1 : 0` throughout. When referencing conditional resources in outputs, use index `[0]` with the same condition guard.
- **Version/solution tracking**: `local.solution_version` ("v2.1.9") and `local.solution_id` ("SO0276") are used in resource tags, Lambda environment variables, and App Registry metadata. Update these in `locals.tf` when bumping versions.
- **Internal user detection**: `local.is_internal_user` checks if the admin email domain contains "amazon" — this controls anonymous metrics behavior.
