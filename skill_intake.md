# Orchestrator Onboarding & Skill Intake Template (L0 / L1 / L2)
 
> **Purpose:** The central ADK Orchestrator uses this specification to generate its reasoning Skills (`SKILL.md`), business process maps, acronym dictionaries, and error-recovery playbooks. Precision here prevents misrouting and unnecessary clarification prompts.
 
---
 
## 1. Hierarchy & Ownership Classification (All Leads)
* **L0 Value Stream Name:** *(e.g., Order-to-Cash, Employee Onboarding, Incident Management)*
* **L0 Lead / Owner:** *(Name & Slack/Email)*
* **L1 Core Process Name:** *(e.g., Credit & Billing Verification, Access & Quota Provisioning)*
* **L1 Lead / Owner:** *(Name & Slack/Email)*
* **L2 Sub-Process / Remote Agent Name:** *(e.g., `billing_eligibility_agent` — leave blank if filling at L0/L1 level only)*
* **L2 Tech Lead / Owner:** *(Name & Slack/Email)*
 
---
 
## 2. L0 / L1 End-to-End Process Map (L0 & L1 Leads)
*Describe the sequence of L1 processes within this L0 value stream and how data flows between them.*
 
| Step # | L1 Process Stage | Owning L2 Agent(s) | Execution Mode | Required Inputs (From Prior Step or User) | Output Produced for Next Step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | *(e.g., Identity & Tenant Lookup)* | `identity_agent` | Sequential | `user_email` or `account_name` | `tenant_id`, `tier`, `region` |
| 2a | *(e.g., Billing Standing Check)* | `billing_agent` | Parallel with 2b | `tenant_id` | `invoice_status`, `credit_limit` |
| 2b | *(e.g., Current Quota Audit)* | `quota_agent` | Parallel with 2a | `tenant_id`, `region` | `active_quotas`, `utilization_pct` |
| 3 | *(e.g., Tier Upgrade Execution)* | `provisioning_agent` | Sequential (Gate: User Approval) | `tenant_id`, `target_tier`, `order_id` | `provisioning_receipt_id` |
 
* **Mandatory Business Rules / Prerequisites:**
  * *(e.g., Never allow Step 3 if Step 2a returns `invoice_status = OVERDUE`.)*
  * *(e.g., If `region = EU`, route compliance check to `gdpr_audit_agent` before provisioning.)*
 
---
 
## 3. Remote Agent Technical & A2A Profile (L2 Leads)
* **A2A Agent Card URL (Staging):** `https://<host>/.well-known/agent-card.json`
* **A2A Agent Card URL (Prod):** `https://<host>/.well-known/agent-card.json`
* **A2A Protocol Version:** *(e.g., A2A v1.0)*
* **Authentication & Identity Propagation:** *(e.g., OIDC Bearer + `X-User-Id` & `X-Tenant-Id` headers)*
* **Expected Latency (p50 / p95) & Recommended Timeout:** *(e.g., p50: 1.5s, p95: 6s, Timeout: 15s)*
* **Authoritative System of Record For:** *(List entities where this agent's data overrides all others — e.g., `subscription_status`, `invoice_balance`)*
 
---
 
## 4. Internal Acronyms, Aliases & Domain Vocabulary (All Leads)
*List every shorthand, codename, or internal acronym users might type when interacting with your domain.*
 
| Acronym / Alias | Canonical Full Term | Domain Meaning | Collision / Disambiguation Note |
| :--- | :--- | :--- | :--- |
| *(e.g., ARR)* | Annual Recurring Revenue | Contracted yearly subscription value | In Finance, ARR means Revenue; in Infra, ARR means Application Request Routing — use user role/intent to distinguish. |
| *(e.g., P0 / Sev-1)* | Priority Zero Outage | Complete production service unavailability | Maps to `severity="CRITICAL"` in downstream payloads. |
| *(e.g., Apollo)* | Legacy Billing Engine v2 | Internal codename for pre-2025 enterprise accounts | Route `Apollo` accounts to `enterprise_finance_agent`, NOT self-serve `billing_agent`. |
 
---
 
## 5. Scope Boundaries & Disambiguation Rules (L1 & L2 Leads)
*Help the orchestrator avoid confusing your agent with neighboring teams.*
 
* **Primary Responsibilities (When TO invoke this agent):**
  * *(Bullet 1 — e.g., Checking invoice history, calculating proration, applying promotional credits.)*
  * *(Bullet 2)*
* **Out-of-Scope / Negative Boundaries (When NOT to invoke this agent — and where to route instead):**
  * *(e.g., Do NOT call for custom enterprise MSA/PO negotiations → route to `enterprise_finance_agent`.)*
  * *(e.g., Do NOT call for workspace feature flags → route to `provisioning_agent`.)*
 
---
 
## 6. Input Parameters, Inference Defaults & Ambiguity Handling (L2 Leads)
*Tell the orchestrator what it can infer vs. when it must ask the user or query a peer agent.*
 
| Parameter Name | Required? | Format / Constraints | How Orchestrator Should Resolve If Missing |
| :--- | :--- | :--- | :--- |
| `tenant_id` | Yes | `ten_[a-z0-9]{8}` | **Do NOT ask user.** Call `identity_agent` with user's email first to resolve. |
| `date_range` | No | `YYYY-MM-DD..YYYY-MM-DD` | **Infer default:** Last 30 days if unspecified. |
| `environment` | Yes | `prod` \| `staging` \| `dev` | **Infer default:** `prod` unless user mentions testing/staging. |
| `target_tier` | Yes | `PRO` \| `ENTERPRISE` | **Ask user:** Present options with pricing summary if ambiguous. |
 
---
 
## 7. Known Failure Modes & Self-Healing Recovery Playbook (L2 Leads)
*When your agent returns an error or `input-required`, how should the orchestrator fix it automatically before bothering the user?*
 
| Error Code / Signal | Root Cause | Autonomous Self-Healing Action for Orchestrator |
| :--- | :--- | :--- |
| `ERR_TENANT_UNMAPPED` | User passed an org name instead of canonical `tenant_id` | Call `identity_agent` to resolve org name → `tenant_id`, then retry this agent once. |
| `ERR_MISSING_COST_CENTER` | Department cost center not linked to workspace | Query `hr_directory_agent` for user's `department_code`, attach it, and retry. |
| `ERR_RATE_LIMIT` / `503` | Downstream ERP throttle | Wait 2s and retry once; if still failing, return partial response and note billing data is delayed. |
| `ERR_POLICY_DENIED` | User lacks RBAC permission | Do NOT retry. Explain required role (`Billing Admin`) to the user. |
 
---
 
## 8. Risk Tier & Human-in-the-Loop (HITL) Guardrails (L2 Leads)
*Classify every action your agent can perform.*
 
* **Read-Only Actions (No confirmation required):** *(e.g., `get_invoice`, `check_eligibility`)*
* **Reversible Write Actions (Confirm if parameters were inferred):** *(e.g., `create_draft_quote`)*
* **High-Impact / Irreversible Actions (MANDATORY explicit user confirmation required):** *(e.g., `charge_card`, `cancel_subscription`, `delete_tenant_data`)*
* **Required Confirmation Details to Show User:** *(e.g., Must display exact dollar amount, effective date, and affected `tenant_id` before executing.)*
 
---
 
## 9. Golden Examples for Orchestrator Evaluation (L2 Leads)
*Provide 2–3 realistic user prompts (including messy/acronym-heavy ones) and the ideal multi-agent resolution.*
 
1. **User Prompt:** *"Check if Apollo client Acme Corp has any P0 blockers before we bump their seats."*
   * **Expected Orchestrator Reasoning:** Resolve `Apollo` → Legacy Billing Engine; resolve `P0` → Critical incident/overdue block; look up `Acme Corp` via `identity_agent`; check billing via `enterprise_finance_agent` and incidents via `ops_agent` in parallel; synthesize readiness summary before asking confirmation to add seats.