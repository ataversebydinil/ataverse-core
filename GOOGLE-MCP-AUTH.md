# Google Account Remote Login & ATAX MCP Approval (`atax.google.remote.mcp.auth.v1`)

## Architecture

ATAX Remote users authenticate with their **Google account** (verified OIDC `sub` + verified `email`, never storing raw OAuth access/refresh/ID tokens in core state) and submit an approval request to either **ATAX Main** or the **Cloudflare App**. Until explicitly approved by an authorized operator, every call to the **ATAX MCP server** fails closed.

### Flow
1. **Remote Login & Request Submission**:
   - Remote app authenticates the user via Google OAuth/OIDC and builds a secret-free `GoogleIdentity` (`google_sub`, normalized lowercase `email`, `email_verified = true`, `display_name`, `hosted_domain`).
   - Remote submits a `RemoteMcpApprovalRequest` (`request_id`, `identity`, `remote_id`, `remote_platform`, `target: AtaxMain | CloudflareApp`, `requested_scope`, `now_ms`) via `GoogleMcpAccessStore.submit_approval_request`.
   - Duplicate pending requests for the same `(google_sub, remote_id)` pair are rejected.
2. **Approval or Denial in ATAX Main / Cloudflare App**:
   - Operator reviews pending requests (`pending_count()` / approval queue).
   - **Approve**: `GoogleMcpAccessStore.approve_request` transitions the request to `Approved` and atomically mints a time-bounded `McpAccessGrant` (`grant_id`, `google_sub`, `email`, `remote_id`, `approved_by`, `approved_via`, `scope`, `granted_at_ms`, `expires_at_ms`, `revoked: false`).
   - **Deny**: `GoogleMcpAccessStore.deny_request` transitions the request to `Denied` with an audit reason; denied requests can never be re-approved.
3. **ATAX MCP Server Authorization Gate**:
   - `AtaverseCoreRuntime.dispatch_mcp_request` enforces:
     1. 13-service bootstrap readiness (`CORE_NOT_READY` if incomplete).
     2. `GoogleMcpAccessStore.authorize_mcp_call(principal_id, required_scope, now_ms)`:
        - Pending or unknown Google account → `MCP_GOOGLE_NOT_APPROVED`
        - Revoked account → `MCP_ACCESS_REVOKED`
        - Expired TTL → `MCP_GRANT_EXPIRED`
        - Scope escalation beyond granted scope (`McpRead` < `McpWorkflowExecute` < `McpRemoteDispatch` < `McpAdmin`) → `MCP_INSUFFICIENT_SCOPE`
        - Active, valid grant → routes request and returns `HostResponse.ok` with `grant_id`.
4. **Immediate Revocation**:
   - `GoogleMcpAccessStore.revoke_google_account` revokes all active grants for a `google_sub` immediately, blocking subsequent MCP calls even inside the original TTL.

## Security Invariants
- **Fail-closed by default**: Unverified Google emails, pending requests, denied requests, expired grants, and revoked accounts are always rejected.
- **Zero raw secrets in core state**: `GoogleIdentity`, `RemoteMcpApprovalRequest`, and `McpAccessGrant` carry only verified identity claims and grant IDs — never OAuth tokens or Vault secrets.
- **Pure Blood, zero ambient host effects**: All core auth and runtime logic in `google_mcp_auth.blood`, `service_shards.blood`, and `core_runtime.blood` is pure Blood with explicit `now_ms: u64` timestamps, portable across Native, Wasm32, Cloudflare Workers, Vercel Edge, and ATAX Remote.
