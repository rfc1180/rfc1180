# rfc1180

![Tools](https://img.shields.io/badge/CLI_tools-45-blue)
![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![License: MIT](https://img.shields.io/badge/License-MIT-blue)

**Zero-dependency, single-purpose CLI tools & MCP servers** for developers, DevOps, and AI coding agents.  
Every tool is stdlib-only (Python / Go / Node.js), CI-tested, and built for pipes, scripts, and agents (`--json`, `NO_COLOR`, `--mcp`).

## Start Here — Top 5

| Tool | Why people use it | Try in one line |
| --- | --- | --- |
| [**mcplint**](https://github.com/rfc1180/mcplint) | Lint MCP configs (Claude, Cursor, VS Code, Windsurf) + SARIF & token budgets | `uvx --from git+https://github.com/rfc1180/mcplint.git mcplint` |
| [**hookbox**](https://github.com/rfc1180/hookbox) | Catch, inspect, verify HMAC, export `curl` & replay webhooks locally | `brew install rfc1180/tap/hookbox && hookbox` |
| [**mailcheck**](https://github.com/rfc1180/mailcheck) | Full email DNS audit (MX, SPF, DKIM, DMARC, MTA-STS, TLS-RPT, PTR) | `uvx --from git+https://github.com/rfc1180/mailcheck.git mailcheck example.com` |
| [**sqlitediff**](https://github.com/rfc1180/sqlitediff) | Diff two SQLite DBs (schema + rows) & generate SQL migrations | `uvx --from git+https://github.com/rfc1180/sqlitediff.git sqlitediff a.db b.db` |
| [**jwtpeek**](https://github.com/rfc1180/jwtpeek) | Offline JWT decoder, expiry checker, JWKS/PEM verifier & dev signer | `brew install rfc1180/tap/jwtpeek && pbpaste \| jwtpeek` |

## Quick Install

- **Go tools (macOS / Linux via [homebrew-tap](https://github.com/rfc1180/homebrew-tap)):**
  ```bash
  brew tap rfc1180/tap
  brew install rfc1180/tap/hookbox rfc1180/tap/httpprobe rfc1180/tap/certwatch rfc1180/tap/jwtpeek rfc1180/tap/gitpulse rfc1180/tap/headerscan rfc1180/tap/mdtoc rfc1180/tap/certgen rfc1180/tap/cidrkit rfc1180/tap/urlkit rfc1180/tap/hashdir rfc1180/tap/timekit rfc1180/tap/diskhog
  ```
- **Python tools (zero-install trial with `uv`):**
  ```bash
  uvx --from git+https://github.com/rfc1180/<tool>.git <tool> --help
  ```
- **Node.js tools:** `npm install -g github:rfc1180/<tool>`

---

## Full Catalog

### AI Agents & MCP (10)

| Tool | What it solves | Stack |
| --- | --- | --- |
| [**mcplint**](https://github.com/rfc1180/mcplint) | Lint `.mcp.json` / Cursor / Claude / VS Code configs, SARIF & `tools/list` token budgets (+ MCP server) | Python |
| [**mcpgate**](https://github.com/rfc1180/mcpgate) | Security firewall, `--readonly` policy proxy, tool allow/deny filter & JSONL auditor for any MCP server | Python |
| [**tokencut**](https://github.com/rfc1180/tokencut) | Count codebase tokens, find context-window bloat, estimate LLM costs & generate `.llmignore` (+ MCP server) | Python |
| [**agentprofile**](https://github.com/rfc1180/agentprofile) | Switch profiles/accounts for Claude Desktop, Cursor, Codex & `.mcp.json` in one command | Python |
| [**logslim**](https://github.com/rfc1180/logslim) | Compress noisy build logs, JSON logs & stack traces into compact LLM-ready error summaries | Python |
| [**json2slim**](https://github.com/rfc1180/json2slim) | Compress huge nested JSON API payloads into compact token-efficient summaries | Python |
| [**diffguard**](https://github.com/rfc1180/diffguard) | Offline risk detector for AI-generated git diffs (deleted tests, new deps, auth/migrations, secrets) | Python |
| [**patchlens**](https://github.com/rfc1180/patchlens) | Fast local git diff reviewer (offline heuristics + optional Grok/OpenAI) | Python |
| [**promptbench**](https://github.com/rfc1180/promptbench) | Prompt evaluation, regression assertions & latency benchmarks for OpenAI-compatible / Grok APIs | Python |
| [**llmdiff**](https://github.com/rfc1180/llmdiff) | Compare LLM outputs & prompt variations side-by-side with latency and token metrics | Python |

### Local Dev, Networking & APIs (14)

| Tool | What it solves | Stack |
| --- | --- | --- |
| [**hookbox**](https://github.com/rfc1180/hookbox) | Catch, inspect, store, verify HMAC, export `curl` & replay webhooks locally | Go |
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
| [**timekit**](https://github.com/rfc1180/timekit) | Unix/ISO-8601 timestamp converter, multi-timezone world clock & duration math | Go |
| [**diskhog**](https://github.com/rfc1180/diskhog) | Concurrent disk-usage analyzer & reclaimable dev bloat finder (`node_modules`, `target`, `.venv`) | Go |
| [**regexlab**](https://github.com/rfc1180/regexlab) | Offline regex tester, capture-group inspector & static ReDoS backtracking auditor | Python |

### Databases, Data & Pipelines (5)

| Tool | What it solves | Stack |
| --- | --- | --- |
| [**sqlitediff**](https://github.com/rfc1180/sqlitediff) | Compare two SQLite databases (schema & row data) & generate executable SQL migrations (+ MCP server) | Python |
| [**csvsql**](https://github.com/rfc1180/csvsql) | Query CSV, TSV & JSONL files directly with SQLite SQL in one command | Python |
| [**csvlint**](https://github.com/rfc1180/csvlint) | Streaming CSV/TSV auditor, schema/type-drift detector & normalizer | Python |
| [**jsonlkit**](https://github.com/rfc1180/jsonlkit) | Inspect, filter, validate, sample, deduplicate & convert JSONL / NDJSON files | Python |
| [**icalpeek**](https://github.com/rfc1180/icalpeek) | Inspect, filter & convert `.ics` calendar invites with meeting links & timezones | Python |

### Security, Email & DevOps (16)

| Tool | What it solves | Stack |
| --- | --- | --- |
| [**mailcheck**](https://github.com/rfc1180/mailcheck) | Audit email deliverability DNS records (MX, SPF, DKIM, DMARC, MTA-STS, TLS-RPT, PTR) (+ MCP server) | Python |
| [**certwatch**](https://github.com/rfc1180/certwatch) | Bulk SSL/TLS certificate expiry checker, chain validator & SAN auditor | Go |
| [**dnsdiff**](https://github.com/rfc1180/dnsdiff) | Compare DNS records across nameservers & verify global propagation | Python |
| [**jwtpeek**](https://github.com/rfc1180/jwtpeek) | Offline JWT decoder, expiry checker, JWKS/PEM verifier & HS256 dev signer | Go |
| [**headerscan**](https://github.com/rfc1180/headerscan) | Audit HTTP security headers, cookies & redirect chains (A+ to F grade) | Go |
| [**sshlint**](https://github.com/rfc1180/sshlint) | Security & permissions linter for `~/.ssh/config` and `sshd_config` | Python |
| [**nginxlint**](https://github.com/rfc1180/nginxlint) | Offline security, performance & syntax linter for `nginx.conf` | Python |
| [**certgen**](https://github.com/rfc1180/certgen) | Instant local dev TLS certificates & private CAs with SANs | Go |
| [**ghacheck**](https://github.com/rfc1180/ghacheck) | Security & hygiene linter for GitHub Actions workflows | Python |
| [**depscan**](https://github.com/rfc1180/depscan) | Offline dependency hygiene & supply-chain linter (`package.json`, `pyproject.toml`, `go.mod`) | Python |
| [**hashdir**](https://github.com/rfc1180/hashdir) | Deterministic directory SHA-256 hashing, manifest sealing & integrity checks | Go |
| [**envguard**](https://github.com/rfc1180/envguard) | Validate `.env` files, catch leaked secrets & generate safe `.env.example` templates | Node.js |
| [**envdiff**](https://github.com/rfc1180/envdiff) | Compare `.env` files across dev/staging/prod safely via SHA-256 hashes without printing secrets | Python |
| [**dockaudit**](https://github.com/rfc1180/dockaudit) | Offline static security & bloat linter for `Dockerfile` and `docker-compose.yml` | Python |
| [**cronpeek**](https://github.com/rfc1180/cronpeek) | Explain 5-field cron expressions, preview next run times & audit crontabs for collisions | Python |
| [**brewkeep**](https://github.com/rfc1180/brewkeep) | Safe macOS Homebrew scheduled auto-updater & `launchd` manager | Python |
