====================================================================
MICROSOFT ENTRA ID — CORE SYSTEM MAP
====================================================================

TOP-LEVEL PURPOSE
-----------------
Answer three questions for every request:

1) WHO is acting?        → Identity
2) HOW are they proven?  → Authentication
3) WHAT can they do?     → Authorization


====================================================================
LAYER 1 — IDENTITY OBJECTS (DIRECTORY LAYER)
====================================================================
(Subjects of the system — they do nothing by themselves)

Identity Objects:
- User
- Service Principal
- Group
- Device

Relationships:
- Users, service principals, and devices can be members of groups
- Groups aggregate identities for authorization
- Every authorization decision targets an identity object (directly or via group)

Notes:
- Identity objects are records
- Identity objects do not run code
- Identity objects do not grant access


====================================================================
LAYER 2 — EXECUTION CONTEXT (OUTSIDE THE DIRECTORY)
====================================================================
(Not identity — where code actually runs)

Execution Environments:
- Azure Virtual Machine
- Azure App Service
- Azure Function
- Container
- Background Job
- On-premises server
- Scheduled script

Key rule:
- Execution environment ≠ identity
- Execution environment may be associated with an identity


====================================================================
LAYER 3 — IDENTITY MODEL (WHO THE CODE IS)
====================================================================
(How execution environments get an identity)

Identity Models:
- Managed Identity
  - System-assigned
  - User-assigned
- Application Registration
  - Client secret
  - Certificate

Mapping:
- All identity models result in a Service Principal
- Service Principal is the actual non-human identity in Entra ID


====================================================================
WORKLOAD DEFINITION (CRITICAL)
====================================================================
A workload is:

Execution Environment
        +
Identity Model

Examples:
- VM + user-assigned managed identity
- App Service + system-assigned managed identity
- Background service + certificate-based app registration


====================================================================
LAYER 4 — AUTHENTICATION (PROVING IDENTITY)
====================================================================
(Handled by Microsoft Entra ID)

Authentication Inputs:
- User credentials (password, MFA, FIDO, etc.)
- Workload credentials:
  - Managed identity
  - Certificate
  - Client secret

Authentication Outputs:
- Token (always)

Key rules:
- Authentication proves identity only
- Authentication does not grant access
- Entra ID issues tokens
- Entra ID does NOT evaluate permissions


====================================================================
LAYER 5 — TOKENS (AUTHENTICATION OUTPUT)
====================================================================
(Portable proof of identity)

Token contains:
- Identity (user or service principal)
- Object ID (immutable)
- Claims
- Audience
- Expiry
- Authentication context

Key rules:
- Downstream systems trust tokens
- Downstream systems do not re-authenticate
- No token = no access


====================================================================
LAYER 6 — AUTHORIZATION (BRANCH POINT)
====================================================================
(Authorization depends on WHAT is being accessed)

-------------------------------
BRANCH A — AZURE RESOURCE WORLD
-------------------------------
Target:
- Azure resources (Storage, Key Vault, VM, ARM APIs)

Authorization System:
- Azure Resource Manager (ARM)

Mechanism:
- Azure RBAC
- Role Assignment
- Scope

Evaluates:
- Object ID (user or service principal)
- Role
- Scope

Notes:
- Entra ID is not involved in authorization here
- ARM evaluates permissions at runtime


-------------------------------
BRANCH B — API / DATA WORLD
-------------------------------
Target:
- Microsoft Graph
- Microsoft 365 services
- Custom APIs protected by Entra ID

Authorization System:
- Entra ID OAuth permissions

Mechanism:
- API permissions
  - Delegated permissions
  - Application permissions
- Consent (user or admin)

Evaluates:
- Token claims
- Granted permissions
- Consent state

Notes:
- ARM is not involved
- Authorization happens inside Entra ID / API


====================================================================
LAYER 7 — POLICY & CONTROLS (CONDITIONAL LAYER)
====================================================================
(Does not replace authentication or authorization)

Controls:
- Conditional Access
- Multi-Factor Authentication (MFA)
- Privileged Identity Management (PIM)
- Identity Governance
- Device compliance

Key rules:
- Policies modify WHEN and HOW authentication succeeds
- Policies do not grant permissions
- Policies can block token issuance
- Policies can restrict token usage


====================================================================
RUNTIME FLOW (ALWAYS THE SAME)
====================================================================
1) Actor attempts action
2) Identity is identified
3) Authentication occurs
4) Token is issued
5) Token is presented to target
6) Authorization system evaluates token
7) Policies are applied
8) Access allowed or denied


====================================================================
NON-NEGOTIABLE RULES (EXAM SAFE)
====================================================================
- Authentication ≠ Authorization
- Identity ≠ Execution
- Service principal is the non-human identity
- Managed identity removes secrets, not permissions
- Azure resources → RBAC
- APIs / Graph → API permissions
- Tokens are the handoff point between systems


====================================================================
ONE-LINE SYSTEM ANCHOR
====================================================================
Execution runs code.
Identity proves who it is.
Authentication produces tokens.
Authorization evaluates tokens.
Policy constrains everything.
