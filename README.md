# CCGraph for AI agents

Backlinks at the level of domains, from the [Common Crawl](https://commoncrawl.org) web graph, for your AI agent. Ask which domains link to a site, how much authority it has and how its links have changed since 2017. The agent answers from [ccgraph.com](https://ccgraph.com), which is free while it is in beta.

This repository is two things at once:

- a plugin for Claude Code, with the CCGraph MCP server and a skill;
- the same skill on its own, for any agent that reads [Agent Skills](https://agentskills.io), installed with the [skills](https://skills.sh) CLI.

## In Claude Code

Add this repository as a marketplace and install the plugin from it:

```sh
claude plugin marketplace add CCGraph/skills
claude plugin install ccgraph@ccgraph
```

Then sign in: run `/mcp`, pick `ccgraph` and allow the connection. Your browser opens ccgraph.com, where you sign in or sign up. The plugin holds no API Key.

The plugin adds:

- the MCP server `ccgraph` at `https://ccgraph.com/mcp`, with three tools that only read: `get-domain`, `list-ref-domains` and `list-releases`;
- the skill `ccgraph-backlinks`, which tells Claude how to use the tools, what the data does not have and how to stay inside the rate limit. Claude picks it up when you ask about backlinks, and you can call it yourself with `/ccgraph:ccgraph-backlinks`.

## In other agents

Install the skill with the skills CLI, which knows where Cursor, Codex, Gemini CLI and many other agents keep their skills:

```sh
npx skills add CCGraph/skills
```

The skill then needs a way to reach CCGraph. Either one works:

- Connect the MCP server at `https://ccgraph.com/mcp` to your agent. [ccgraph.com/mcp](https://ccgraph.com/mcp) has the config for Cursor, VS Code and other clients.
- Or create an API Key in the site's Settings, under API Keys, and put it in the environment as `CCGRAPH_API_KEY`. The skill then calls the [API](https://ccgraph.com/api) with curl.

## What to ask

- How many domains link to heise.de, and how many of them are new since the last release?
- Which domains with an authority of 80 or more link to heise.de?
- How has the number of domains linking to example.com changed since 2017?
- Is example.org in the graph at all, and when did the first domain link to it?

## What it sends

A call sends ccgraph.com the domain you asked about and the call's other arguments (a release, a limit, a minimum authority, a cursor), with the access token of your sign-in or your API Key. It sends nothing else: no files, no code and none of the conversation.

The site logs each call with your account: the tool or endpoint, the domain, the release, the status and the time it took. It uses the log to count your usage, which you see on your dashboard, and to keep the rate limit. A log entry is kept for a year. The [Privacy Policy](https://ccgraph.com/privacy) has the rest.

You can disconnect an application or revoke a key at any time in the site's Settings, under API Keys.

## What the data is

The graph says that one domain links to another. It has no pages, no anchors and no nofollow, and a link made today shows up months later, in one of the releases that come once a quarter. Common Crawl crawls a part of the web, so the graph is not every backlink of a site. Authority is CCGraph's own score from 0 to 100 and is not Ahrefs DR or Moz DA. [How it works](https://ccgraph.com/how-it-works) says how the graph is made and what it leaves out.

The [MCP Docs](https://ccgraph.com/docs/mcp) list every tool with its arguments, an example call and its answer.

The service comes under its [Terms of Service](https://ccgraph.com/terms), which give the data as it is. For questions write to info@ccgraph.com.

## License

MIT. See [LICENSE](LICENSE).
