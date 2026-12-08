# rfc1180

Zero-dependency, single-purpose CLI tools & MCP servers built for developers, DevOps, and AI coding agents.  
Every tool is lightweight, stdlib-only (Python / Go / Node.js), tested in CI, and designed to work cleanly in pipes, scripts, and agent workflows (`--json` / `--mcp`).

## AI Agents & MCP

| Tool | What it solves | Stack |
| --- | --- | --- |
| [**mcplint**](https://github.com/rfc1180/mcplint) | Lint `.mcp.json` / Cursor / Claude configs & audit `tools/list` token budgets (+ built-in MCP server) | Python |
| [**mcpgate**](https://github.com/rfc1180/mcpgate) | Security firewall, `--readonly` policy proxy, tool allow/deny filter & JSONL auditor for any MCP server | Python |
| [**tokencut**](https://github.com/rfc1180/tokencut) | Count codebase tokens, find context-window bloat, estimate LLM costs & generate `.llmignore` (+ MCP server) | Python |
| [**agentprofile**](https://github.com/rfc1180/agentprofile) | Switch profiles/accounts for Claude Desktop, Cursor, Codex & `.mcp.json` in one command | Python |
| [**logslim**](https://github.com/rfc1180/logslim) | Compress noisy build logs, JSON logs & stack traces into compact LLM-ready error summaries | Python |
| [**json2slim**](https://github.com/rfc1180/json2slim) | Compress huge nested JSON API payloads into compact token-efficient summaries | Python |
| [**diffguard**](https://github.com/rfc1180/diffguard) | Offline risk detector for AI-generated git diffs (deleted tests, new deps, auth/migrations, secrets) | Python |
| [**patchlens**](https://github.com/rfc1180/patchlens) | Fast local git diff reviewer (offline heuristics + optional Grok/OpenAI) | Python |
| [**promptbench**](https://github.com/rfc1180/promptbench) | Prompt evaluation, regression assertions & latency benchmarks for OpenAI-compatible / Grok APIs | Python |
| [**llmdiff**](https://github.com/rfc1180/llmdiff) | Compare LLM outputs & prompt variations side-by-side with latency and token metrics | Python |

## Local Dev, Networking & APIs

| Tool | What it solves | Stack |
| --- | --- | --- |
| [**hookbox**](https://github.com/rfc1180/hookbox) | Catch, inspect, store, verify HMAC & replay webhooks locally | Go |
| [**httpprobe**](https://github.com/rfc1180/httpprobe) | Concurrent HTTP/API latency profiler (DNS, TLS, TTFB, p50/p95/p99) & CI SLA gates | Go |
| [**openapifake**](https://github.com/rfc1180/openapifake) | Instant local HTTP mock server generated from any OpenAPI 3.x JSON spec | Python |
| [**portkill**](https://github.com/rfc1180/portkill) | Inspect, watch & safely kill processes occupying local TCP ports (macOS & Linux) | Node.js |
| [**linkrot**](https://github.com/rfc1180/linkrot) | Fast concurrent dead-link checker for Markdown files, READMEs & docs | Python |
| [**gitpulse**](https://github.com/rfc1180/gitpulse) | Instant local git repository analytics, activity sparkline, churn hotspots & bus factor | Go |
| [**mdtoc**](https://github.com/rfc1180/mdtoc) | Generate & CI-check GitHub-compatible Markdown tables of contents | Go |
| [**robotslint**](https://github.com/rfc1180/robotslint) | Audit `robots.txt`, AI crawler rules (`GPTBot`, `ClaudeBot`) & sitemaps | Python |
| [**semtag**](https://github.com/rfc1180/semtag) | Conventional Commits SemVer bumper, changelog generator & commit CI checker | Python |
| [**cidrkit**](https://github.com/rfc1180/cidrkit) | IPv4/IPv6 CIDR subnet math, splitting, merging & VPC overlap checker | Go |
| [**urlkit**](https://github.com/rfc1180/urlkit) | Parse, edit, strip tracking params (`utm_*`, `fbclid`) & encode/decode URLs | Go |

## Databases, Data & Pipelines

| Tool | What it solves | Stack |
| --- | --- | --- |
| [**sqlitediff**](https://github.com/rfc1180/sqlitediff) | Compare two SQLite databases (schema & row data) & generate executable SQL migrations (+ MCP server) | Python |
| [**csvsql**](https://github.com/rfc1180/csvsql) | Query CSV, TSV & JSONL files directly with SQLite SQL in one command | Python |
| [**csvlint**](https://github.com/rfc1180/csvlint) | Streaming CSV/TSV auditor, schema/type-drift detector & normalizer | Python |
| [**jsonlkit**](https://github.com/rfc1180/jsonlkit) | Inspect, filter, validate, sample, deduplicate & convert JSONL / NDJSON files | Python |
| [**icalpeek**](https://github.com/rfc1180/icalpeek) | Inspect, filter & convert `.ics` calendar invites with meeting links & timezones | Python |

## Security, Email & DevOps

| Tool | What it solves | Stack |
| --- | --- | --- |
| [**mailcheck**](https://github.com/rfc1180/mailcheck) | Audit email deliverability DNS records (MX, SPF, DKIM, DMARC, PTR/FCrDNS) (+ MCP server) | Python |
| [**certwatch**](https://github.com/rfc1180/certwatch) | Bulk SSL/TLS certificate expiry checker, chain validator & SAN auditor | Go |
| [**dnsdiff**](https://github.com/rfc1180/dnsdiff) | Compare DNS records across nameservers & verify global propagation | Python |
| [**jwtpeek**](https://github.com/rfc1180/jwtpeek) | Offline JWT decoder, expiry checker & HS/RS/ES signature verifier | Go |
| [**headerscan**](https://github.com/rfc1180/headerscan) | Audit HTTP security headers, cookies & redirect chains (A+ to F grade) | Go |
| [**sshlint**](https://github.com/rfc1180/sshlint) | Security & permissions linter for `~/.ssh/config` and `sshd_config` | Python |
| [**certgen**](https://github.com/rfc1180/certgen) | Instant local dev TLS certificates & private CAs with SANs | Go |
| [**ghacheck**](https://github.com/rfc1180/ghacheck) | Security & hygiene linter for GitHub Actions workflows | Python |
| [**depscan**](https://github.com/rfc1180/depscan) | Offline dependency hygiene & supply-chain linter (`package.json`, `pyproject.toml`, `go.mod`) | Python |
| [**hashdir**](https://github.com/rfc1180/hashdir) | Deterministic directory SHA-256 hashing, manifest sealing & integrity checks | Go |
| [**envguard**](https://github.com/rfc1180/envguard) | Validate `.env` files, catch leaked secrets & generate safe `.env.example` templates | Node.js |
| [**envdiff**](https://github.com/rfc1180/envdiff) | Compare `.env` files across dev/staging/prod safely via SHA-256 hashes without printing secrets | Python |
| [**dockaudit**](https://github.com/rfc1180/dockaudit) | Offline static security & bloat linter for `Dockerfile` and `docker-compose.yml` | Python |
| [**cronpeek**](https://github.com/rfc1180/cronpeek) | Explain 5-field cron expressions, preview next run times & audit crontabs for collisions | Python |
| [**brewkeep**](https://github.com/rfc1180/brewkeep) | Safe macOS Homebrew scheduled auto-updater & `launchd` manager | Python |

## Homebrew Tap (macOS / Linux)

```bash
brew tap rfc1180/tap
brew install rfc1180/tap/hookbox rfc1180/tap/httpprobe rfc1180/tap/certwatch rfc1180/tap/jwtpeek rfc1180/tap/gitpulse rfc1180/tap/headerscan rfc1180/tap/mdtoc rfc1180/tap/certgen rfc1180/tap/cidrkit rfc1180/tap/urlkit rfc1180/tap/hashdir
```
