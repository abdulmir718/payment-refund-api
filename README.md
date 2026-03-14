# Payment Refund API — Postman Onboarding

This repo contains the OpenAPI spec and Postman onboarding workflow for the **Payment Refund Service** (`payment-refund-api`). It is part of a Postman CSE implementation exercise demonstrating automated API catalog onboarding for a financial services customer.

---

## What This Workflow Does

The workflow at `.github/workflows/postman-onboard.yml` uses [`postman-cs/postman-api-onboarding-action@v0`](https://github.com/postman-cs/postman-api-onboarding-action) — a composite GitHub Action that chains two sub-actions:

1. **Bootstrap** (`postman-cs/postman-bootstrap-action@v0`):
   - Creates a Postman workspace named with the `domain-code` prefix (`PAY`) and `project-name`
   - Uploads the OpenAPI spec to Postman Spec Hub
   - Lints the spec using the Postman CLI
   - Generates three collections: **Baseline** (full API coverage), **Smoke** (critical path health checks), **Contract** (schema validation against the spec)
   - Injects test scripts into the generated collections
   - Assigns the workspace to the `Payments Engineering` governance group (requires valid `POSTMAN_ACCESS_TOKEN`)
   - Persists `POSTMAN_WORKSPACE_ID`, `POSTMAN_SPEC_UID`, and three collection UIDs as GitHub repo variables for idempotent reruns

2. **Repo Sync** (`postman-cs/postman-repo-sync-action@v0`):
   - Creates two Postman environments (`prod` and `staging`) with the base URLs configured
   - Exports all three collections as multi-file YAML under `postman/collections/`
   - Creates a mock server (from the baseline collection)
   - Creates a smoke monitor (from the smoke collection)
   - Links the Postman workspace to this GitHub repo via Bifrost (requires valid `POSTMAN_ACCESS_TOKEN`)
   - Commits all generated artifacts back to this repo

---

## Service Characteristics

| Property | Value |
|---|---|
| Service | Payment Processing API — Refund Service |
| Version | 2.1.0 |
| Infrastructure | AWS Lambda behind API Gateway |
| External Auth | OAuth 2.0 (Bearer token) |
| Internal Auth | JWT (Bearer token) |
| Domain | payments |
| Prod URL | `https://api.payments.example.com/v2` |
| Staging URL | `https://api-uat.payments.example.com/v2` |

---

## How to Run the Workflow

1. Go to **Actions** tab in this repo
2. Select **"Postman API Onboarding — Payment Refund Service"**
3. Click **"Run workflow"** → **"Run workflow"**

The run takes approximately 2–4 minutes.

### Prerequisites

All three secrets must be set on this repo (Settings → Secrets → Actions):

| Secret | Description |
|---|---|
| `POSTMAN_API_KEY` | Postman API key (PMAK) — long-lived, generated from Postman account settings |
| `POSTMAN_ACCESS_TOKEN` | Session token — extract via `postman login` then `cat ~/.postman/postmanrc \| jq -r '.login._profiles[].accessToken'`. **Expires — refresh before triggering.** |
| `GH_FALLBACK_TOKEN` | GitHub PAT with `repo` and `workflow` scopes — needed because `GITHUB_TOKEN` cannot write to `.github/workflows/` |

---

## What to Validate After a Successful Run

- [ ] GitHub Actions run is green
- [ ] New workspace visible at [app.getpostman.com](https://app.getpostman.com) (named `PAY-payment-refund-api` or similar)
- [ ] Spec visible in **Spec Hub** inside the workspace
- [ ] Three collections present: Baseline, Smoke, Contract
- [ ] Two environments: `prod` and `staging` with correct base URLs
- [ ] `postman/collections/` directory committed to this repo with multi-file YAML
- [ ] GitHub repo variables set: check Settings → Actions → Variables for `POSTMAN_WORKSPACE_ID` etc.
- [ ] Mock server URL in the workflow run output
- [ ] Smoke monitor created

---

## Idempotent Reruns

The bootstrap action writes the created Postman asset IDs as GitHub repo variables (`POSTMAN_WORKSPACE_ID`, `POSTMAN_SPEC_UID`, `POSTMAN_BASELINE_COLLECTION_UID`, `POSTMAN_SMOKE_COLLECTION_UID`, `POSTMAN_CONTRACT_COLLECTION_UID`). On rerun, the action reads these variables and skips creation steps, targeting the existing assets instead. This prevents duplicate workspaces, specs, or collections.

If a run fails partway through, simply re-trigger the workflow — it will resume from where it left off without creating duplicates.

---

## Workflow Input Decisions

| Input | Value | Why |
|---|---|---|
| `project-name` | `payment-refund-api` | Used in workspace and asset naming — kebab-case matches repo name |
| `domain` | `payments` | Business domain for governance group routing |
| `domain-code` | `PAY` | Short prefix used in Postman workspace naming |
| `environments-json` | `["prod","staging"]` | Two tiers covering the service's real deployment environments; pattern generalizes to more tiers |
| `env-runtime-urls-json` | prod + UAT URLs | Placeholder base URLs from the spec — in a real engagement these come from the customer's AWS account |
| `governance-mapping-json` | `{"payments":"Payments Engineering"}` | Routes this service's domain to the correct Postman governance group |
| `generate-ci-workflow` | `false` | Suppresses the action from auto-generating a `ci.yml` into this repo — we already have our onboarding workflow |
| `variables: write` permission | — | Required for GitHub repo variable writes (POSTMAN_WORKSPACE_ID etc.) |

### Why `workflow_dispatch` only (no push trigger)?
For the exercise, manual trigger gives explicit control to demonstrate and debug. In a production engagement you'd add `push: branches: [main]` so the workflow reruns automatically when the spec is updated — keeping the Postman catalog in sync with every spec change.

### Why not pass `workspace-admin-user-ids`?
We don't have the customer's Postman user IDs. The `requester-email` achieves workspace membership via email invitation. In a real engagement, the DevOps engineer's Postman user ID would go here for admin-level access.

### Why not pass `system-env-map-json`?
This maps Postman environment slugs to customer-managed system environment IDs in Postman. We don't have those IDs — they're a customer-provided value documented in the handoff runbook. The association step is silently skipped without it.

---

## What Changes Per Service vs What's Universal

**Universal (same for every service):**
- The action reference (`postman-cs/postman-api-onboarding-action@v0`)
- The `workflow_dispatch` trigger + permissions block
- The three secret references (`POSTMAN_API_KEY`, `POSTMAN_ACCESS_TOKEN`, `GH_FALLBACK_TOKEN`)
- `generate-ci-workflow: false`
- The idempotency behavior (GitHub repo variable fallback)

**Changes per service:**
- `project-name`, `domain`, `domain-code` — service identity
- `spec-url` — raw URL to this repo's spec file
- `environments-json` + `env-runtime-urls-json` — service-specific deployment tiers and gateway URLs
- `governance-mapping-json` — domain-to-group routing
- `requester-email` — the service owner or team DL

---

## What the Customer's Ops Team Must Provide

Before running this workflow against a real customer service:
- Real environment base URLs (API Gateway endpoint URLs from AWS)
- Postman user IDs for workspace admin assignment (`workspace-admin-user-ids`)
- System environment IDs for Spec Hub linking (`system-env-map-json`) — obtained from Postman admin
- CI/CD pipeline access to add secrets and the workflow file to the service repo

---

## AI Assistance Disclosure

This workflow file and README were generated with Claude Code (claude-sonnet-4-6) as part of the CSE exercise. The inputs and their rationale were validated against the three action READMEs and the OpenAPI spec. The `variables: write` permission, `generate-ci-workflow: false` input, and access token refresh step were added based on the author's understanding of the action mechanics, not generated naively.
