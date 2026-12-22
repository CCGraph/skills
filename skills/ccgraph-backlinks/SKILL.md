---
name: ccgraph-backlinks
description: Look up which domains link to a domain, its authority and how its referring domains have changed since 2017, with CCGraph (ccgraph.com, the Common Crawl web graph at the level of domains). Use when the user asks about a site's backlinks, referring domains, link profile, domain authority or link history, wants the strongest domains that link to a site, or wants to compare who links to two sites. Works through the CCGraph MCP server or, without it, through the CCGraph API with curl.
license: MIT
compatibility: Needs access to the internet and one of two things, the CCGraph MCP server (https://ccgraph.com/mcp) connected to the agent, or curl with a CCGraph API Key in the CCGRAPH_API_KEY environment variable.
metadata:
  author: CCGraph.com
  version: "0.1.0"
---

# Backlinks from the Common Crawl web graph

CCGraph (ccgraph.com) answers questions about links between domains from the web graph that Common Crawl publishes. It only reads. An account is free while the site is in beta.

## How to reach the data

Use the first of these that you have:

1. **The MCP tools** `get-domain`, `list-ref-domains` and `list-releases` of the `ccgraph` server. A client may show them with a prefix, such as `mcp__ccgraph__get-domain`.
2. **The API with curl**, when the environment variable `CCGRAPH_API_KEY` is set. The endpoints take the same arguments and give the same answers as the tools: see [references/api.md](references/api.md).

If you have neither, stop and tell the user how to get one:

- Connect the MCP server at `https://ccgraph.com/mcp`. In Claude Code that is `claude mcp add --transport http ccgraph https://ccgraph.com/mcp`, then `/mcp` to sign in through the browser. <https://ccgraph.com/mcp> has the setup for Cursor, VS Code and other clients.
- Or create an API Key at <https://ccgraph.com/settings/api-keys> and put it in the environment as `CCGRAPH_API_KEY`.

Never ask the user to paste a key into the conversation, and never print the key.

## What the data is, and what it is not

- It is at the level of domains. One domain refers to another when at least one of its crawled pages links there. The graph has no pages, no anchors and no nofollow, and it does not count the links between two domains. When the user asks for any of those, say the data does not have them. Do not guess.
- It comes in releases, one a quarter since May to July 2017. A link made today shows up months later. Say which release an answer came from (`release.label`).
- It is incomplete. Common Crawl crawls a part of the web, so a link that exists may be missing. Present the numbers as what this graph has, not as every backlink of the site.
- `authority` is CCGraph's own score from 0 to 100, made from Common Crawl's harmonic centrality rank on a logarithmic scale. It is not Ahrefs DR and not Moz DA, so do not compare the numbers with those.
- `in_graph: false` means no release has a domain that links to it. Report that as it is. A new or very small site is often missing.

## The three calls

`get-domain` takes `domain` and an optional `release`. It answers with `ref_domains` (the domains that link to it in that release), `ref_domains_added` and `ref_domains_removed` (against the release before), `ref_domains_all_time`, `authority`, `harmonic_centrality_rank`, `pagerank_rank`, `hosts` and `first_linked_in`.

`list-ref-domains` takes `domain`, and optionally `limit` (up to 1,000, 100 if left out), `min_authority`, `cursor` and `release`. Each row has `domain`, `authority` and `hosts`. The order is fixed and is not by authority. `meta.ref_domains` is the count of all referring domains, and `meta.next_cursor` is what to pass as `cursor` for the next chunk while it is not null.

`list-releases` takes nothing and lists every release, the latest first, with its `id`, `name`, `label`, `domains` and `links`. Either the `id` or the `name` goes into `release` of the other two calls. Without `release` they answer from the latest one.

A domain may be given as a URL or with `www.`: the server reduces it to the registered domain.

## How to answer common questions

**An overview of a domain.** Call `get-domain`. Give the referring domains, how many appeared and disappeared since the release before, the authority and the release's label.

**The strongest domains that link to it.** Call `list-ref-domains` with `min_authority`, starting at 80. If too few come back, lower it to 60, then 40. Do not read the whole list to sort it: a large site has hundreds of thousands of referring domains.

**How the links changed over time.** Call `list-releases`, pick the releases to compare (one a year is usually enough), then call `get-domain` for each with `release`. Show the result as a table, or as a chart if you can draw one.

**Who links to one site and not to another.** Read `list-ref-domains` for both with the same `min_authority` and compare the two lists. Keep `min_authority` high enough that each list is a few chunks at most.

**A page to open.** The report of a domain is `https://ccgraph.com/backlinks/<domain>`, and a comparison is `https://ccgraph.com/backlinks/<domain>/vs/<competitor>`. Offer the link when the user would rather look than read.

## Limits

The service limits the requests of an account. Make the calls one after another, and do not start many at once. Over the limit it answers 429 with a `Retry-After` header: wait those seconds before the next call. A call sent before they are over gets no answer and doubles the wait, so never retry a 429 in a loop.

Before a walk through a long list, look at `meta.ref_domains` of the first chunk. If the walk would take more than about twenty calls, narrow it with `min_authority` or tell the user the size and ask.

When a call does not accept an argument, its answer says which: an MCP tool answers with `isError: true`, the API with status 422. Correct the call and try once more.

## What to tell the user about the numbers

The data is Common Crawl's, processed by CCGraph and provided as it is. When the answer feeds a decision that costs money, such as buying a domain or paying for links, say that it should be checked against another source.
