# Scry for agents

[Search with Scry](https://scry.io) · [Read the skill](skills/scry/SKILL.md) · [Query examples](skills/scry/references.md)

*Who talked about Bitcoin on Hacker News first? What did they think it was for?*

Scry lets an agent search public archives with SQL and embeddings. The skill shows it how to find the right tables, check which years they cover, and bring back the original posts.

## Install

### Claude Code

Install the skill and the hosted MCP server together:

```text
/plugin marketplace add UnflattenHQ/skills
/plugin install scry@unflatten
```

### Other agents

For Codex, Cursor, and other [compatible agents](https://github.com/vercel-labs/skills):

```sh
npx --yes skills@latest add UnflattenHQ/skills --skill scry
```

Add `https://mcp.scry.io` to your agent’s MCP servers and sign in. The [Scry dashboard](https://scry.io/dashboard) has setup instructions and API keys for direct HTTP queries.

## Try it

Ask your agent the Bitcoin question above, or run this query in Scry:

```sql
SELECT hn_id, original_author, original_timestamp, title
FROM hackernews.items
WHERE hasToken(search_text_lc, 'bitcoin')
ORDER BY original_timestamp ASC, hn_id ASC
LIMIT 5
```

The earliest match in Scry’s archive is [tomh’s post on February 3, 2009](https://news.ycombinator.com/item?id=463793). The title calls it a “Research Paper on Peer-to-Peer Electronic Cash.” That tells you how one reader introduced Bitcoin. What did the next four call it?

## Go further

[Find evidence from buyers](skills/scry/references.md#buyer-evidence-queries) · [Compare two groups](skills/scry/references.md#comparative-study-design) · [Keep a search log](skills/scry/references.md#probe-ledger)

<details>
<summary>When does an agent load this skill?</summary>

<!-- skills:begin -->
| Skill | Use when |
|-------|----------|
| **scry** | Use Scry's read-only analytical SQL (/v1/scry/schema, /v1/scry/query) to date phrases in public archives, count matches, compare rates, sample passages and follow replies or citations. Includes market research, competitive analysis, customer discovery and vector search. Use for diverse, orthogonal sources, angles, hypotheses or probe phrasings, including model-perm-rand (MCP creativity, field inquiry; /v1/creativity/outsized). Use Scry chat for a second opinion or to challenge one hypothesis across models via OpenRouter presets or full model IDs. Kimi Abliterated requires an explicit request. Also use whenever the user says "use Exa", "use Parallel" or "use Tavily": Scry runs them on its own keys at cost (MCP `exa`, `parallel`, `tavily`; POST /v1/scry/vendor/{exa,parallel,tavily}), no vendor account needed. |
<!-- skills:end -->

</details>


[Unflatten](https://unflatten.com) · [Report a problem](CONTRIBUTING.md) · [Privacy](https://scry.io/legal/privacy) · [MIT license](LICENSE)
