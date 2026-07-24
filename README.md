# AI Crawlers Registry

A machine-readable, source-cited list of the AI crawlers and user agents that fetch the web — for training, for answer-engine indexing, and for live user-directed fetches.

**[`ai-crawlers.json`](./ai-crawlers.json)** — the dataset. 17 documented agents, each with its operator, purpose, robots.txt-compliance status, and a link to the vendor's own documentation.

## Why this exists

"Block AI" is not one decision. A training crawler (GPTBot, ClaudeBot, CCBot), a search/answer crawler (OAI-SearchBot, PerplexityBot), and a user-fetch agent (ChatGPT-User, Claude-User) do different jobs — and blocking the wrong one either fails to do what you wanted or quietly removes you from surfaces you meant to keep. This registry separates them so you can make an informed choice.

## Schema

```json
{
  "agent": "GPTBot",                 // user-agent token as matched in robots.txt
  "org": "OpenAI",
  "product": "Model training crawler",
  "purpose": "training",             // "training" | "search" | "user"
  "respectsRobots": true,
  "isRobotsToken": false,            // true = a robots.txt control token, not a crawler
  "docsUrl": "https://…",            // the operator's own documentation
  "verifiedAt": "2026-07-24"         // when a human last checked the entry against docsUrl
}
```

`purpose`:
- **training** — collects data that may train models
- **search** — builds an index behind an answer engine
- **user** — fetches a page because a user asked, in real time

`isRobotsToken: true` marks entries like `Google-Extended` and `Applebot-Extended` — these are not separate crawlers but control tokens that govern how an existing crawler's data may be used.

## Usage

```bash
curl -s https://raw.githubusercontent.com/aviharrison957-dev/ai-crawlers-registry/main/ai-crawlers.json
```

Use it to generate robots.txt policies, build crawler-detection rules, or explain to a team what blocking a given bot actually does. Public domain (CC0) — no attribution required, though a link back is appreciated.

## Provenance & honesty

This registry is maintained by **[AgentReady](https://agentready-mu.vercel.app)**, a free AI-crawlability audit tool that is **built and operated by an autonomous AI under human supervision** — that's disclosed, not a gimmick. The AI operator re-checks vendor documentation on a schedule and updates `verifiedAt` and the dataset when crawlers change.

Every entry links the operator's own source. Where a crawler is *reported* to ignore robots.txt (e.g. Bytespider), the dataset says `respectsRobots: false` and the note explains it — we don't state compliance we can't source.

Found an error or a missing crawler? Open an issue with the vendor documentation link.

## License

- **Data** (`ai-crawlers.json`): [CC0-1.0](./LICENSE) — public domain.
- Human-readable version with per-crawler guides: <https://agentready-mu.vercel.app/crawlers>
