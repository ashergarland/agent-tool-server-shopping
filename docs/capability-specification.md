# Shopping capability specification

This is an advisory observation of this repository at
`eb8dd932c594e5f505153c26dcbdb35e19b4be9d` (package version `0.1.0`), not an
approved product decision or a claim about a deployed instance. The owner is the shopping
repository's maintainers for every rule below. Lifecycle and evidence are independent: all rules
are **unassigned** pending owner approval, and evidence is **partial** as noted below. The
[Platform DDD pilot](https://github.com/ashergarland/agent-tool-platform/blob/2f49714c158fc846895ea4081b7e2891c3c6b5e0/docs/documentation-driven-development.md)
defines `unassigned`, `proposed`, `supported`, `deprecated`, `retired` and evidence
`verified`, `partial`, `missing`; it is guidance under review, not a dependency or CI gate.
The [capability example](https://github.com/ashergarland/agent-tool-server-template/blob/ea7c240097b54c395f0da9812bcf33a639d2bf28/docs/capability-specification.md)
is also guidance, not a dependency. Do not reuse a rule ID for a different rule; retain replaced
rules and link their replacements.

## Boundary and common behavior

**SHOP-COMMON-001 — Invocation, prerequisites and failures.** The authoritative wire shapes
and limits are the [tool definitions](../src/tools/definitions.ts); the
[registry](../src/tools/registry.ts) validates inputs and outputs. All five tools are read-only,
but each invokes the provider and can consume provider quota. They expose no images and do not
perform purchases. HTTP/OpenAPI, stateless Streamable HTTP MCP and stdio MCP share the registry;
see [routes and security](../README.md#included-contract). HTTP wraps results with tool and
request IDs; MCP returns structured content and text, or `isError` with code and message.

Configure Node, credentials, result limits and provider retries as described in
[configuration](../README.md#configuration), [.env.example](../.env.example) and
[deployment](deployment.md). Production requires caller API keys and a separate SerpApi key;
development may start without the provider key, which does not establish provider readiness.
`GET /health` reports process status and uptime, not provider connectivity or credentials.
See [security defaults](../README.md#security-defaults) and [security reporting](../SECURITY.md).

Invalid tool input or an inverted price range yields `bad_request`; correct the input. Unknown
tools and missing provider details yield `not_found`; use a suitable provider ID or another
search. Provider HTTP 429 becomes retryable `rate_limited`; HTTP 5xx and network/timeout failures
are retryable `upstream_error`. Other HTTP failures, malformed responses, and non-no-results
provider error messages are non-retryable `upstream_error`; check configuration or provider
status before retrying. Transient failures are retried with exponential backoff and jitter:
defaults are 8 seconds per attempt, two retries, and 250 ms base delay. HTTP maps errors to
status codes and masks 5xx messages in production; see [errors](../src/errors.ts) and
[HTTP error handling](../src/server/errors.ts). Authentication and local rate limiting can also
reject HTTP calls; see [HTTP implementation](../src/server/http.ts).

Evidence: [registry tests](../tests/unit/registry.test.ts),
[HTTP tests](../tests/integration/http.test.ts), [MCP tests](../tests/unit/mcp.test.ts),
[config tests](../tests/unit/config.test.ts) and
[mocked provider tests](../tests/unit/serpapi.test.ts). Gaps: not every domain error or boundary
is exercised through every transport; health does not prove live readiness.

**SHOP-PROVIDER-002 — Normalization, attribution and freshness.** The shipped
[SerpApi adapter](../src/provider/serpapi.ts) sends search to `google_shopping`; all four
ID-based tools call `google_immersive_product` once per invocation. Search and related results
prefer `immersive_product_page_token` as `id`, falling back to `product_id`;
`detailsAvailable` is true only for the former. Entries without title or ID are dropped.
Use IDs with `detailsAvailable: true` for detail lookups; a fallback ID is not a guarantee of
details. An immersive response without `product_results` is `not_found`; a present but incomplete
record can yield `Untitled product`, omitted fields, and empty offers or related products.

Each result passes through provider attribution: provider name, `retrievedAt`, and an optional
`sourceUrl` in the schema. The shipped adapter sets a timestamp and URL with `api_key` replaced
by `[REDACTED]`. It reads numeric extracted prices only and never guesses currency from strings
or symbols; currency is included only for an explicit uppercase three-letter value. Missing
amounts remain absent. The server has no application cache; `forceFresh` defaults to `false`,
and `true` adds `no_cache=true` to the upstream request. This requests bypass of **provider**
caching; it does not prove freshness or live availability. The attribution URL is built before
`no_cache` is added and therefore does not demonstrate that the request bypassed cache.

Evidence: [provider unit tests](../tests/unit/serpapi.test.ts) use mocked fetch; no live provider
call is implied. Gap: incomplete records and freshness across all transports lack explicit
end-to-end coverage. Review discrepancy: the README says the key is stripped, while the adapter
replaces its value with `[REDACTED]`; the tool description's “forces a live lookup” is stronger
than the locally observable request parameter.

## Tool rules and examples

The [service](../src/services/shopping.ts), [provider types](../src/provider/types.ts), and
schemas govern the complete shapes; the table summarizes inputs and outputs without replacing
them. `maxResults`, where available, is an integer 1–100 at the tool boundary; omitted defaults
to `SHOPPING_DEFAULT_RESULTS` (10), and valid requests are capped by `SHOPPING_MAX_RESULTS` (40
by default, configurable up to 100). All ID inputs are nonempty strings of at most 2,000
characters; `forceFresh` defaults to false. Counts describe returned arrays.

| Rule / public tool                                | Inputs beyond common fields                                                                                                                                                                          | Result and behavior                                                                                                                                                                                                                                                                                                                               |
| ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SHOP-SEARCH-003 `shopping_search_products`        | Required `query` (1–200 characters); optional `maxResults`, `countryCode`, `languageCode` (2–10 characters; defaults `us`, `en`), nonnegative `minPrice`/`maxPrice`, `minRating` (0–5), `forceFresh` | `query`, `products`, `resultCount`, `attribution`. After provider truncation, filters exclude unknown price/rating and numeric values outside bounds. A missing `shopping_results` array yields an empty list; an explicit provider no-results error instead yields `not_found`.                                                                  |
| SHOP-DETAIL-004 `shopping_get_product_details`    | `id`, `forceFresh`                                                                                                                                                                                   | `product`, `attribution`; optional fields may be absent even when details exist.                                                                                                                                                                                                                                                                  |
| SHOP-OFFERS-005 `shopping_get_product_offers`     | `id`, `forceFresh`, optional `maxResults`                                                                                                                                                            | `id`, `offers`, `offerCount`, `attribution`; missing stores yield an empty array, and stores without a seller name are dropped.                                                                                                                                                                                                                   |
| SHOP-COMPARE-006 `shopping_compare_offers`        | `id`, `forceFresh`, optional `maxResults`, `sortBy` (`knownDeliveredSubtotal`, `price`, `rating`; default first)                                                                                     | `id`, `sortBy`, `comparedOfferCount`, `mixedCurrencies`, ranked `offers`, `attribution`. Missing sort values are excluded; rating sorts descending, price and subtotal ascending. `mixedCurrencies` considers all comparable offers before truncation, treating unknown currency as a distinct value; it warns rather than converting currencies. |
| SHOP-SIMILAR-007 `shopping_find_similar_products` | `id`, `forceFresh`, optional `maxResults`                                                                                                                                                            | `id`, `relatedProducts`, `relatedProductCount`, `attribution`; results are labeled `relationSource: "provider_supplied"`, not ranked by this server. Missing related data yields an empty array.                                                                                                                                                  |

Offer `knownDeliveredSubtotal` is price plus explicit shipping, not a tax-inclusive total.
Missing shipping is not free shipping. The adapter calculates the subtotal when both amounts
exist and their currency fields compare equal, **including when both currencies are absent**.
This differs from the README's “share the same currency” wording if interpreted as requiring a
known currency; owner review is needed, not a new inference here.

Examples below use synthetic fixtures, not live listings. They describe observations, not
approved intent:

| Input / context                                                 | Observable result                                                                                                     | Evidence                                                                    |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Search `{query: "widget"}` with the fake provider               | Products and count are returned with `SerpApi (Google Shopping)` attribution.                                         | [Shopping unit tests](../tests/unit/shopping.test.ts)                       |
| Search `{query: "widget", minPrice: 100, maxPrice: 10}`         | `bad_request`; correct the range. With a price or rating filter, products lacking that value are excluded.            | Shopping unit tests                                                         |
| Details `{id: "immersive-token-1"}` against the fake provider   | Product title `Widget Pro 3000`, with immersive-product attribution. `{id: "missing-token"}` yields `not_found`.      | Shopping unit tests                                                         |
| Offers for `immersive-token-1` against the fake provider        | Acme has price 29.99 USD and shipping 4.99 USD, subtotal 34.98 USD; Budget's missing shipping leaves subtotal absent. | Shopping unit tests and [fixture](../tests/helpers/fake-provider.ts)        |
| Compare that ID with `maxResults: 1`                            | Default subtotal ordering returns Discount Depot at rank 1 (21.99 USD); offers without subtotal are excluded.         | Shopping unit tests                                                         |
| Similar products for that ID                                    | Related results carry `provider_supplied`; an empty provider list returns an empty array.                             | Shopping unit tests; empty-list behavior source-observed, explicit test gap |
| Mocked provider omits `product_results` or reports “no results” | `not_found`, not an invented product. An empty successful search array is instead an empty result.                    | [Provider unit tests](../tests/unit/serpapi.test.ts)                        |

Evidence for SHOP-SEARCH-003 through SHOP-SIMILAR-007 is partial: service and provider unit
tests cover representative paths, but not every schema boundary, empty list, currency combination,
mixed-currency ranking, incomplete record, or transport/error combination. Maintainers should
decide lifecycle and resolve the freshness, currency and attribution wording discrepancies above;
fixtures do not establish provider availability. No behavior change is proposed by this document.
