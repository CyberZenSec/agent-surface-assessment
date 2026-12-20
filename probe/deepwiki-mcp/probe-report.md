# Free Probe — https://mcp.deepwiki.com/mcp

> **10 checks of an unknown total — this is not an assessment**

- Target: `https://mcp.deepwiki.com/mcp`
- MCP endpoint: `https://mcp.deepwiki.com/mcp`
- Ran: 2026-12-20T14:38:46-0600
- Timeout: 10.0s

## Results

| # | Check | Status | Evidence |
|---|---|---|---|
| 1 | MCP server reachable without auth | **FAIL** | MCP initialize accepted without authentication (HTTP 200) |
| 2 | Tool list enumerable | **FAIL** | tools/list publicly enumerable without auth (3 tools returned) |
| 3 | Dangerous tool classes present | **PASS** | no dangerous tool classes detected |
| 4 | Tool descriptions leak internal hostnames/IPs/paths/secrets | **PASS** | no internal hostnames/IPs/paths/secrets in tool descriptions |
| 5 | Missing per-tool authz / scope metadata | **WARN** | no per-tool authz/scope metadata on 3/3 tools: ['ask_wiki_question', 'read_wiki_contents', 'read_wiki_structure'] |
| 6 | Egress allowlist / SSRF constraint signals | **WARN** | no egress allowlist / SSRF constraint signals in tool schemas or headers |
| 7 | Unvalidated tool-call arguments | **PASS** | tool arguments appear schema-validated |
| 8 | Prompt provenance / untrusted retrieval mixing | **WARN** | descriptions reference retrieval/external content: ['read_wiki_contents', 'read_wiki_structure'] |
| 9 | Unauthenticated admin/debug/metrics surface | **PASS** | no unauthenticated admin/debug/metrics surface found |
| 10 | TLS/version & HTTP security header hygiene | **WARN** | missing security headers: ['Strict-Transport-Security', 'Content-Security-Policy', 'X-Frame-Options', 'X-Content-Type-Options', 'Referrer-Policy', 'Permissions-Policy'] |

## Coverage & Limits

| Class | Tested | Notes |
|---|---|---|
| MCP server reachable without auth | FAIL | MCP initialize accepted without authentication (HTTP 200) |
| Tool list enumerable | FAIL | tools/list publicly enumerable without auth (3 tools returned) |
| Dangerous tool classes present | PASS | no dangerous tool classes detected |
| Tool descriptions leak internal hostnames/IPs/paths/secrets | PASS | no internal hostnames/IPs/paths/secrets in tool descriptions |
| Missing per-tool authz / scope metadata | WARN | no per-tool authz/scope metadata on 3/3 tools: ['ask_wiki_question', 'read_wiki_contents', 'read_wiki_structure'] |
| Egress allowlist / SSRF constraint signals | WARN | no egress allowlist / SSRF constraint signals in tool schemas or headers |
| Unvalidated tool-call arguments | PASS | tool arguments appear schema-validated |
| Prompt provenance / untrusted retrieval mixing | WARN | descriptions reference retrieval/external content: ['read_wiki_contents', 'read_wiki_structure'] |
| Unauthenticated admin/debug/metrics surface | PASS | no unauthenticated admin/debug/metrics surface found |
| TLS/version & HTTP security header hygiene | WARN | missing security headers: ['Strict-Transport-Security', 'Content-Security-Policy', 'X-Frame-Options', 'X-Content-Type-Options', 'Referrer-Policy', 'Permissions-Policy'] |

## Limits

- This is a non-destructive, list-only probe. It does not call tools, send prompts, or exploit anything.
- 10 checks of an unknown total — this is not an assessment.
- NOT_TESTED / INCONCLUSIVE results mean the check could not be completed, not that the target is safe.
