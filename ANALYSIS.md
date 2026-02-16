# Sub2API: Technical & Legal Analysis

## What Sub2API Does

Sub2API is an API gateway platform that converts AI subscription credentials (primarily Claude Code $200/month subscriptions) into shared, resellable API endpoints. The operator feeds subscription OAuth tokens into the system, and Sub2API generates API keys for end-users who pay a fraction of the original subscription cost.

### Technical Architecture

- **Backend:** Go 1.25, Gin framework, Ent ORM
- **Frontend:** Vue 3, Vite 5, TailwindCSS
- **Database:** PostgreSQL 15+ with Redis 7+ caching
- **Core file:** `backend/internal/service/gateway_service.go` (5,273 lines)

### Request Flow

1. User sends API request with Sub2API-issued API key
2. Gateway authenticates the key, checks billing/quota
3. Scheduler selects an upstream subscription account (load-balanced, sticky sessions)
4. Request is transformed: model names mapped, system prompts injected, headers filtered
5. Request is proxied to Anthropic's API using the subscription's OAuth token
6. Response is streamed back to the user
7. Token usage is logged and billed

## Active Deception Techniques Found in Code

### 1. Claude Code System Prompt Injection

**File:** `gateway_service.go:45`

```go
claudeCodeSystemPrompt = "You are Claude Code, Anthropic's official CLI for Claude."
```

When a non-Claude-Code client uses an OAuth subscription account, the system injects this prompt to make the request appear to come from the legitimate Claude Code CLI. This is necessary because OAuth tokens from Claude Code subscriptions are only authorized for Claude Code usage.

### 2. TLS Fingerprint Spoofing

**File:** `backend/internal/pkg/tlsfingerprint/dialer.go`

Uses the `utls` library to clone the exact TLS handshake of Claude CLI 2.x (Node.js 20.x):
- JA3 Hash: `1a28e69016765d92e3b381168d68922c`
- Replicates all 59 cipher suites, 10 curves, 20 signature algorithms in exact order
- Makes traffic indistinguishable from legitimate Claude Code at the network level

### 3. User-Agent & Metadata Fabrication

The code checks for `claude-cli/x.x.x` user-agent patterns and injects synthetic `metadata.user_id` values to make requests appear to come from unique legitimate users.

### 4. Billing Header Stripping

Strips `x-anthropic-billing-header` from system prompts to prevent upstream billing metadata tracking.

## Legality Assessment

### Verdict: Clearly Illegal / ToS-Violating

| Dimension | Assessment |
|-----------|-----------|
| **Anthropic ToS** | Direct violation. Subscriptions are personal use only. Reselling access is explicitly prohibited. |
| **Computer Fraud** | TLS fingerprint spoofing, prompt injection, metadata fabrication constitute unauthorized access through deception (CFAA, Computer Misuse Act equivalents). |
| **Commercial Fraud** | Reselling $200/month subscription access without authorization at $25/month. |
| **Contract Law** | Breach of contract with Anthropic. Liable for full API cost of all proxied usage. |

### Classification: Black Market (Not Grey)

The code contains functions specifically named `shouldMimicClaudeCode`, `injectClaudeCodePrompt`, and uses a TLS fingerprint library to evade detection. This is engineered circumvention, not accidental misuse.

## Economics

### Operator's Business Model

- Buy Claude Code subscriptions at $200/month each
- Pool across 10-20+ users at $25/month each
- Revenue: $250-500/subscription vs $200 cost
- Relies on oversubscription (most users won't max limits simultaneously)
- Zero infrastructure cost for AI inference (purely parasitic on Anthropic)

### Why "Generous Limits" Are Unsustainable

"$300 weekly API credits" at $25/month is economically impossible at scale unless most users don't actually consume their allocation.

## Recommendation: Do NOT Build On Top

1. **Upstream will disappear** - Anthropic actively detects and bans these services
2. **Legal liability** - Building on unauthorized access makes you a participant in the fraud
3. **No reliability** - Zero SLA, no recourse when accounts are banned
4. **Reputation damage** - Association with black market API access destroys credibility

### Legitimate Alternatives

- Anthropic API with proper API keys at published rates
- Volume/Enterprise discounts from Anthropic sales
- Strategic model selection (Haiku for routine tasks)
- Prompt caching for 90%+ cost reduction on repeated context
- Build value at the application layer, not at the token-cost layer
