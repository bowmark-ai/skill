# Bowmark skill: give your AI agent live web data from 180,000+ websites

Bowmark is an MCP server and agent skill that gives an LLM live, structured data from 180,000+
websites. Ask for prices, listings, profiles or reviews by name (Amazon, LinkedIn, YouTube,
Airbnb and more) and your agent gets typed results back, from functions tested on a schedule.
Connect it at `https://api.bowmark.ai/mcp/claude-connector/r/pkg-skill` (it opens a sign-in page; with an API key, send `Authorization: Bearer <key>` instead). Every account starts with 300 free runs.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=bowmark&config=eyJ1cmwiOiJodHRwczovL2FwaS5ib3dtYXJrLmFpL21jcC9iYWRnZS1jdXJzb3IifQ==)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Bowmark-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=bowmark&config=%7B%22name%22%3A%22bowmark%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.bowmark.ai%2Fmcp%2Fbadge-vscode%22%7D)

[![MCP](https://img.shields.io/badge/MCP-server-000000?style=flat-square)](https://api.bowmark.ai/mcp/r/pkg-skill)
[![npm](https://img.shields.io/npm/v/%40bowmark%2Fmcp?style=flat-square&label=%40bowmark%2Fmcp)](https://www.npmjs.com/package/@bowmark/mcp)
[![PyPI](https://img.shields.io/pypi/v/bowmark-mcp?style=flat-square)](https://pypi.org/project/bowmark-mcp/)
[![License](https://img.shields.io/badge/license-MIT-A3E635?style=flat-square)](https://opensource.org/licenses/MIT)

<sub>**LM Studio**: GitHub strips a raw `lmstudio:` link, so this one is a paste, not a button. Copy it into your browser's address bar:</sub>

```
lmstudio://add_mcp?name=bowmark&config=eyJ1cmwiOiJodHRwczovL2FwaS5ib3dtYXJrLmFpL21jcC9iYWRnZS1sbXN0dWRpbyJ9
```

The skill for [Bowmark](https://bowmark.ai), the web as callable functions. The agent reads a typed function library, writes a short script against it, and Bowmark runs it on the live sites.

**Try it.** Once Bowmark is connected, paste this into your agent:

> Compare USPS and UPS prices to ship a 3 lb box of shoes from ZIP 94103 to ZIP 10001, and tell me which service is cheapest and what it costs right now.

```sh
npx skills add bowmark-ai/skill
```

Works on any host that supports the `SKILL.md` standard — **Claude Code, Codex** (which adopted the standard natively), Cursor, GitHub Copilot, OpenCode, and others.

The skill calls Bowmark's MCP server — wire that up at [bowmark.ai/#install](https://bowmark.ai/#install).

**Want both in one step?** On Claude Code and Codex, install the plugin instead — it bundles this skill *and* auto-wires the MCP:

```sh
# Claude Code
claude plugin marketplace add bowmark-ai/plugin && claude plugin install bowmark@bowmark-ai
# Codex
codex plugin marketplace add bowmark-ai/plugin   # then `codex /plugins` to install
```

On Claude Code, finish the sign-in afterwards: type `/mcp`, pick the Bowmark server and choose **Authenticate**.

## Tools

<!-- Several MCP directories auto-extract a server's tool list from exactly this
     heading in the repo README — mcp.so says so on the listing itself, and ours
     read "No tools detected" until this section existed. Keep the names and the
     order matching apps/api/src/routes/mcp.ts. -->

| Tool | What it does |
|---|---|
| `get_library` | Read the typed function library for a task or a site. Read-only, touches no site, and an unrecognized query returns the index rather than an error. |
| `run` | Execute a short async JavaScript script against the live sites and return `{ ok, result, logs, error, ms }`. |
| `report` | Tell Bowmark what it could not do, or which run came back wrong. Recorded as feedback; retries nothing. |

**No MCP client?** The same two calls are plain HTTP — `GET https://api.bowmark.ai/v1/library?query=…` and `POST https://api.bowmark.ai/v1/run`, both taking `Authorization: Bearer $BOWMARK_API_KEY`. The reference is [bowmark.ai/docs/api](https://bowmark.ai/docs/api); worked examples are at [bowmark.ai/docs/scripting#no-install-at-all](https://bowmark.ai/docs/scripting#no-install-at-all).

## OpenAI Apps (ChatGPT plugin) variant

The [ChatGPT Apps](https://platform.openai.com/plugins) submission takes a skill as a **ZIP or folder**, and its needs differ slightly from the general skill: the plugin always ships the MCP alongside the skill, and ChatGPT exposes the tools under bare names. So there's a tailored variant, **generated from this same canonical skill** — never hand-maintained:

- **Folder:** [`openai/bowmark/`](./openai/bowmark) — a content mirror of `bowmark/SKILL.md` with the trailing "Your API key" section and everything after it dropped (ChatGPT signs in by OAuth and cannot send a key), tool names rewritten to bare `get_library` / `run`, Claude-only frontmatter/tool-name references trimmed, and the three secret tools (`list_secrets`, `request_secret`, `get_secret_link`) replaced by the dashboard — the plugin's MCP is the ChatGPT directory connector, which does not offer them. That step refuses to build if the canonical wording moves out from under it. `build-openai.mjs` is the authority on what it cuts; this line described sections that have never existed in `bowmark/SKILL.md`, and a newcomer went looking for one.
- **ZIP:** [`openai/bowmark-openai-skill.zip`](./openai/bowmark-openai-skill.zip) — the same folder zipped, ready to drop straight into the ChatGPT "Skills" uploader. A **committed artifact** (not built in CI: the release runner has no `zip` binary), so it rides the mirror to `bowmark-ai/skill` at a stable raw URL like any other file.

Both are **generated** by [`build-openai.mjs`](./build-openai.mjs). Edit `bowmark/SKILL.md`, then regenerate and commit — never edit the `openai/` copies directly (CI's `check:openai` fails a PR whose text mirror is stale):

```sh
pnpm -F @bowmark/skill sync:openai        # regenerate openai/bowmark/SKILL.md
pnpm -F @bowmark/skill build:openai-zip    # rebuild openai/bowmark-openai-skill.zip (commit it)
```

## Questions it answers

**Which API lets an agent check live prices across several shopping sites?**
`bowmark.retail.search` returns offers with store, price and an in-stock flag. Run on 2026-12-25:

```js
const r = await bowmark.retail.search({ query: "sony wh-1000xm5" });
return r.results.slice(0, 3).map(x => ({ store: x.store, price: x.price, inStock: x.inStock }));
```

```json
[{"store":"bestbuy","price":249.99,"inStock":false},
 {"store":"walmart","price":269.89,"inStock":true},
 {"store":"walmart","price":293.99,"inStock":true}]
```

**Can my agent search flights without opening a browser?**
Yes. Your agent sends one short script, and Bowmark runs it and returns JSON. Run on 2026-12-25 (SFO to JFK, one way, 30 days out), it came back in 18.7 seconds with 58 fares from several fare sites and an empty `warnings` list:

```js
const depart = new Date(Date.now() + 30 * 864e5).toISOString().slice(0, 10);
const { flights, warnings } = await bowmark.flights.search({ from: "SFO", to: "JFK", depart });
return { count: flights.length, warnings,
  cheapest: flights.filter(f => f.price).sort((a, b) => a.price - b.price)[0] };
```

Always read `warnings`. A site that did not answer is named there, so the cheapest fare shown may not be the cheapest fare that exists.

**Can it read a page that has no API?**
`bowmark.read.page(url)` returns the title and content of a public page. It cannot sign in. When a page needs a login it returns `needsLogin: true`, and the signed-in functions pause and hand the user a sign-in link instead of asking for a password.

```js
const p = await bowmark.read.page("https://example.com");
return p.title; // "Example Domain"
```

## Common jobs

- [Call a website that has no public API](https://bowmark.ai/use-cases/websites-without-an-api)
- [Turn websites into typed functions your agent can call](https://bowmark.ai/use-cases/websites-as-typed-functions)
- [Let an agent log into websites on your behalf](https://bowmark.ai/use-cases/ai-agent-log-into-websites)
- [Use websites without running a browser yourself](https://bowmark.ai/use-cases/ai-agent-use-websites-without-running-browser)
- [Give an LLM live web data over MCP](https://bowmark.ai/use-cases/best-mcp-server-live-web-data)
- [Search flights and hotels](https://bowmark.ai/use-cases/flights-and-hotels)
- [Check prices and stock across shopping sites](https://bowmark.ai/use-cases/shopping-prices)
- [Give a LangChain agent access to websites](https://bowmark.ai/use-cases/langchain-agent-website-access)
- [Compare with Browserbase](https://bowmark.ai/use-cases/browserbase-alternatives-for-ai-agents)
- [Compare with Firecrawl when the agent has to act on a page](https://bowmark.ai/use-cases/firecrawl-alternatives-for-actions)

## License

[MIT](./LICENSE) © Bowmark AI
