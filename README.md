# Crypto Agent Incidents

A maintained, structured database of security incidents involving AI agents in cryptocurrency / Web3.

**Current state:** 21 documented incidents · $53.4M total documented losses · 4 years of coverage (2022-2026).

```
incidents/                  → individual incident JSON files (1 per file)
incidents.json              → consolidated all-in-one (machine-readable)
README.md                   → this file
schema.json                 → JSON schema for entries
```

## Quick stats

| Year | Incidents | Documented Loss |
|------|----------:|----------------:|
| 2022 | 1 | $360K |
| 2023 | 3 | $17.6M |
| 2024 | 3 | $4.4M |
| 2025 | 9 | $30.5M |
| 2026 (YTD) | 5 | $425K + ongoing |

| Attack vector | Count | % |
|---------------|------:|--:|
| Credential / social account compromise | 10 | 47.6% |
| Prompt injection / social engineering | 5 | 23.8% |
| Tool / permission scoping bug | 3 | 14.3% |
| Memory poisoning | 2 | 9.5% |
| Numerical / unit bug | 1 | 4.8% |

## Why this exists

Crypto AI agent security is a domain without a public tracker. AI Incident Database has scattered entries (e.g., AIXBT #1003) but no maintained focus. arxiv has individual papers without consolidation. X threads mention attacks without structure.

This repo consolidates documented incidents with primary sources, structured per-vector classification, and "what would have stopped it" notes — so investors, security researchers, and framework maintainers have a reference instead of a stack of tweets.

## Schema

Each entry follows this schema (see `schema.json`):

```json
{
  "id": "kebab-case-id",
  "date": "YYYY-MM-DD",
  "name": "Display name",
  "agent": "Agent name",
  "framework": "Eliza | Virtuals | Bankr | null",
  "loss_usd": 250000,
  "loss_note": "at-transfer valuation" or null,
  "attack_vector": "encoding-injection | social-engineering | credential-compromise | function-semantic | memory-poisoning | tool-permission | numerical-bug",
  "defense_layer_failed": "static-prompt | runtime-tool | credential | memory-provenance | numerical | cross-agent-auth",
  "description": "1-3 sentences",
  "sources": ["url1", "url2"],
  "prevention_notes": "what would have stopped it",
  "primary_evidence_quality": "strong | medium | weak"
}
```

## Contributing

PRs welcome. Please:

1. **Use primary sources.** News re-reports of news re-reports drift over time. Cite the original disclosure where possible.
2. **Don't duplicate.** Search `incidents.json` for the agent name and attack vector before adding.
3. **Be honest about evidence quality.** Mark `primary_evidence_quality: weak` if there's only one secondary source — don't drop the entry, just flag it.
4. **No speculation.** If the cause is unverified, say so and skip `attack_vector` rather than guess.

## License

MIT — use it however you want, but a credit link helps the field.

## Companion blog posts

- [From 6 to 21: Crypto AI Agent Incident Tracker Goes Live](https://ultralab.tw/en/blog/crypto-agent-incident-tracker-21-cases) — overview of expansion + patterns
- [Six Crypto AI Agent Heists: What Static Prompt Analysis Catches](https://ultralab.tw/en/blog/crypto-ai-agent-prompt-injection-static-analysis) — original 6-incident analysis with prompt-defense-audit honest scoping

## Maintained by

[Ultra Lab](https://ultralab.tw) · contact: dev@ultralab.tw
