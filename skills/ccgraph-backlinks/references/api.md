# The CCGraph API with curl

Use this when the MCP tools are not connected and `CCGRAPH_API_KEY` is set. Every request sends the key as a bearer token and gets JSON back. The key stays in the environment: do not print it and do not put its value into a command by hand.

Base address: `https://ccgraph.com/api/v1`

## get-domain

```sh
curl -sS -H "Authorization: Bearer $CCGRAPH_API_KEY" -H "Accept: application/json" \
  "https://ccgraph.com/api/v1/domains/heise.de"
```

Add `?release=29` or `?release=cc-main-2026-jun-jul-aug` for another release. The answer is under `data`:

```json
{
    "data": {
        "domain": "heise.de",
        "in_graph": true,
        "ref_domains": 45214,
        "ref_domains_added": 12928,
        "ref_domains_removed": 12976,
        "ref_domains_all_time": 206928,
        "authority": 61,
        "harmonic_centrality_rank": 1503,
        "pagerank_rank": 1371,
        "hosts": 79,
        "first_linked_in": { "id": 0, "name": "cc-main-2017-may-jun-jul", "label": "May–Jul 2017" },
        "release": { "id": 30, "name": "cc-main-2026-sep-oct-nov", "label": "Sep–Nov 2026", "domains": 145593231 }
    }
}
```

`hosts` is null in the 2017 releases, which were published without them.

## list-ref-domains

```sh
curl -sS -H "Authorization: Bearer $CCGRAPH_API_KEY" -H "Accept: application/json" \
  "https://ccgraph.com/api/v1/domains/heise.de/ref-domains?min_authority=80&limit=100"
```

| Parameter | Meaning |
| --- | --- |
| `limit` | Referring domains in a chunk, from 1 to 1,000; 100 if left out. |
| `min_authority` | Only the referring domains with at least this authority, from 0 to 100. |
| `cursor` | `meta.next_cursor` of the previous chunk, as it is; left out for the first chunk. |
| `release` | The release by number or name, the latest if left out. A cursor carries its own. |

The rows are under `data`, each with `domain`, `authority` and `hosts`. `meta` has `ref_domains` (the count of all referring domains), `release`, `limit` and `next_cursor`, which is null in the last chunk.

## list-releases

```sh
curl -sS -H "Authorization: Bearer $CCGRAPH_API_KEY" -H "Accept: application/json" \
  "https://ccgraph.com/api/v1/releases"
```

The releases come the latest first, each with its `id`, `name`, `label`, `domains` and `links`. `release=0` is the first one, of May to July 2017.

## Statuses

| Status | Meaning | What to do |
| --- | --- | --- |
| 401 | No key, or one that was revoked. | Tell the user to create a key at <https://ccgraph.com/settings/api-keys> and set `CCGRAPH_API_KEY`. |
| 422 | Not a domain, a release the API does not serve, a cursor it did not give or a limit out of range. | `errors` in the answer says which. Correct the request and try once. |
| 429 | Over the rate limit. | Wait the seconds of the `Retry-After` header, then go on. Add `-i` to curl to see the header. |

A request that comes before the `Retry-After` of a 429 is over gets no answer: the server closes the connection, which curl reports as an empty reply or a 5xx error. That request also doubles the wait, up to an hour. After an empty reply, wait at least as long as the last `Retry-After` said before trying again.

The API and the MCP server count their limits apart. <https://ccgraph.com/api> has the whole reference, and <https://ccgraph.com/docs/api.json> is the same as an OpenAPI 3.1 document.
