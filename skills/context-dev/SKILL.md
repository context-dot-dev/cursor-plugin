---
name: context-dev
description: Build application code directly against the Context.dev REST API or SDKs with server-side API-key authentication. Use when the user asks to integrate Context.dev into a codebase, choose an SDK method or REST endpoint, debug an API request, or implement a backend Context.dev workflow. For ordinary live-web work inside Cursor, use the focused Context.dev MCP skills instead.
license: MIT
metadata:
  author: context.dev
  version: "5.7"
  last_verified: "2026-12-02"
---

# Context.dev integration guide

Use Scrape to read a page, Search to find sources, Answer to research a question, Brand to retrieve a profile, and Map to list URLs. Use the public OpenAPI document at [docs.context.dev/openapi.json](https://docs.context.dev/openapi.json) as the authority for paths, methods, parameters, and response fields.

## Set up the agent's default web provider

When the user asks to make Context.dev the default for web search and page reading, read [Default search and scrape](https://docs.context.dev/default-search-scrape.md) and follow that workflow. It covers connection checks, client-specific tool disabling, persistent routing, live verification, and undo. Use it directly instead of the general setup questionnaire; do not reload it if it is already in context.

Installing this skill alone does not connect an account or authorize changing defaults. Configure only the client and scope the user requested. The product tools come from `https://mcp.context.dev/mcp`; a Mintlify documentation-search MCP connection does not supply those tools.

## Get access

Web search and Web Scrape work without an API key. Pick the first row that matches:

| Situation | Do this |
| --- | --- |
| `CONTEXT_DEV_API_KEY` is already set | Use it on every request, including Search and Scrape. |
| Using Context.dev in Cursor | Use the bundled `connect-context-dev` skill for MCP setup and the focused skills for live research. |
| No key yet, and the task needs web search results or one page as Markdown or HTML | Send a keyless request: [Try without a key](#try-without-a-key). |
| The task needs another API or option, you are writing application code that ships, or a keyless request was refused | Get a key: follow https://www.context.dev/auth.md. Register with the user's email, deliver the returned setup link and code to the user before polling, and store the key in an ignored environment file or secret manager without displaying it. Never ask the user to paste a key into chat. |

Complete setup instructions: https://docs.context.dev/agent-quickstart.md

### Try without a key

Choose one request and send it with no `Authorization` header. No account or signup is needed.

```bash
curl -X POST https://api.context.dev/v1/search \
  -H "Content-Type: application/json" \
  -d '{"query": "best vector databases"}'
```

```bash
curl -X POST https://api.context.dev/v1/web/scrape \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com", "formats": {"markdown": true}}'
```

For a quick read or search from a shell, put a URL after `r.context.dev/` or a `+`-separated query after `s.context.dev/`, such as `curl https://r.context.dev/https://example.com`. They return plain text, or JSON with `Accept: application/json`, and take an API key only as `Authorization: Bearer`. Options: https://docs.context.dev/url-shortcuts.md

Keyless requests are rate limited and never billed, and the limits can change. They cover basic options only: up to 10 web search results, and a page as Markdown or HTML. Search highlights and the other Search indexes, scrape screenshots, images, bytes, highlights, JSON and product extraction, prebuilt parsers, custom headers, proxies, browser actions, country targeting, ZDR, access policies, and every other API need a key. The SDKs always send a key, so keyless requests use plain HTTP or the MCP server. Details: https://docs.context.dev/keyless.md

### Ask the user for a key when

- A keyless request is refused because an option needs a key.
- The keyless limit was reached.
- Keyless access isn't available for the request.
- The task needs any API other than web search and Scrape, or a Search index other than web.
- You are writing application code that will ship. Keyless requests are for trying the API and for your own session, not production traffic.

A refused keyless request's `message` says which case applies. Do not retry it unchanged, and do not work around it with another client or network; get a key instead.

## Keep credentials server-side

Once the user has a key, send it on every request, including Search and Scrape. Read the bearer token from `CONTEXT_DEV_API_KEY`. Never print it, commit it, include it in browser code, or forward it to a target website.

```bash
export CONTEXT_DEV_API_KEY="ctxt_secret_..."

curl https://api.context.dev/v1/web/scrape \
  -H "Authorization: Bearer $CONTEXT_DEV_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com",
    "formats": { "markdown": true },
    "sharedParams": { "mainContentOnly": true }
  }'
```

## Route from input to operation

For ranked links, use `POST /search` with `index.id` set to `web` (default), `news`, `scholar`, `people`, or `companies`. Use standalone search endpoints only for inputs or output formats that require them.

| Input and desired result | Operation | Task guide |
| --- | --- | --- |
| One URL to Markdown or rendered HTML | `POST /web/scrape` with `formats.markdown` or `formats.html` | [Scrape](https://docs.context.dev/scrape/overview) |
| Known CSS selectors on one page to JSON | `POST /web/scrape` with `formats.parse` and `parseParams.rules` | [Custom parser](https://docs.context.dev/scrape/parse-fields) |
| Supported source URL to structured data without custom rules | `POST /web/scrape` with `formats.parse`, `parseParams.type: "prebuilt"`, and a supported `parseParams.parser` | [Pre-built parsers](https://docs.context.dev/scrape/prebuilt-parsers) |
| One URL and a question to the most relevant passages | `POST /web/scrape` with `formats.highlights` and `highlightsParams.query` | [Highlights](https://docs.context.dev/scrape/highlights) |
| One URL and a JSON Schema to a structured object | `POST /web/scrape` with `formats.json` and `jsonParams.schema` | [JSON](https://docs.context.dev/scrape/json) |
| Exact URL to an inline PNG, JPEG, or WebP screenshot | `POST /web/scrape` with `formats.screenshot` | [Screenshot](https://docs.context.dev/scrape/screenshot) |
| URL to image assets | `POST /web/scrape` with `formats.images` | [Images](https://docs.context.dev/scrape/images) |
| Resource URL to complete base64 bytes | `POST /web/scrape` with `formats.bytes` | [Bytes](https://docs.context.dev/scrape/bytes) |
| Product page to a product record with price, availability, images, and variants | `POST /web/scrape` with `formats.product` | [Product](https://docs.context.dev/scrape/product) |
| YouTube video URL to metadata and a timestamped transcript | `POST /web/scrape` with `formats.markdown` | [YouTube](https://docs.context.dev/scrape/youtube) |
| Page that needs clicks, scrolls, or waits before capture | `POST /web/scrape` with `sharedParams.actions` | [Browser actions](https://docs.context.dev/scrape/browser-actions) |
| Domain to its indexed URLs with page titles and descriptions | `GET /web/urls` | [Map](https://docs.context.dev/map/overview) |
| Starting URL to linked pages in one response, up to 500 pages | `POST /web/crawl` | [Crawl](https://docs.context.dev/crawl/overview) |
| Starting URL or sitemap to a background crawl, up to 100,000 pages | `POST /batch/submit` with `input.mode: "crawl"` | [Async crawls](https://docs.context.dev/crawl/async) |
| URL list to any Scrape outputs in the background, up to 100,000 URLs | `POST /batch/submit` with `input.data.formats` | [Batches](https://docs.context.dev/batches/overview) |
| Search query to ranked results from the web, news, papers, people, or companies, optionally with highlights | `POST /search` | [Search](https://docs.context.dev/search/overview) |
| Paper ID to a matching passage and full-text link | `POST /search` with `index.id: "scholar"` and the ID in `query`, such as `arxiv:1706.03762` | [Scholar](https://docs.context.dev/scholar/search#search-within-a-paper) |
| Research task to structured JSON and source URLs | `POST /web/answers` | [Answer](https://docs.context.dev/answers/overview) |
| Uploaded document up to 50 MiB to Markdown | `POST /parse` | [Parse](https://docs.context.dev/parse/overview) |
| Domain, name, work email, ticker, direct URL, or transaction descriptor to a company profile with logos, colors, fonts, and website styles | `POST /brand` | [Brand](https://docs.context.dev/brand/overview) |
| Partial name or domain to matching indexed brands | `GET /brand/search` | [Auto-complete Brand](https://docs.context.dev/brand/search) |
| Explicit company headquarters and headcount filters | `POST /company/search` (no typed SDK method; use the low-level request); `mode: "ultra"` for detailed multi-criteria queries | [Company Search](https://docs.context.dev/api-reference/company/search) |
| Domain or exact URL to design styles, font families, and available font files | `POST /brand`; read `brand.styleguide`, `brand.colors`, and `brand.fonts` | [Styleguide](https://docs.context.dev/brand/styleguide) |
| Domain or work email known before a Brand request | `POST /utility/prefetch` with `type: "brand"` | [Prefetch](https://docs.context.dev/brand/prefetching) |
| Description plus exact people filters | `POST /people/search`; `mode: "ultra"` for detailed multi-criteria queries | [People Search](https://docs.context.dev/api-reference/people/search) |
| Exact people criteria (titles, seniorities, functions, skills, countries, regions, cities, years of experience, employer domains to include or exclude) to matching people | `POST /people/search` with `type: "explicit"` and no `query` | [People Search](https://docs.context.dev/api-reference/people/search) |
| Person email, profile URL, or name plus company, school, or location to a person profile | `POST /people/enrich` (beta, all plans) | [People Enrich](https://docs.context.dev/people/enrich) |
| Company identifier such as ticker or ISIN to news articles | `POST /news/search` | [News](https://docs.context.dev/api-reference/news/search) |
| URL or site to recurring change detection | `/monitors` operations | [Monitors](https://docs.context.dev/monitors/overview) |
| Context.dev bug, docs mismatch, or friction you hit while integrating | `POST /feedback` | [Agent feedback](https://docs.context.dev/optimization/agent-feedback) |

Do not use a general scrape when a purpose-built Brand or monitor operation already returns the required shape.

## Verify the installed SDK before using it

| Language | Package | Client setup | Scrape and Map URLs |
| --- | --- | --- | --- |
| TypeScript | `context.dev` | `new ContextDev({ apiKey: process.env.CONTEXT_DEV_API_KEY })` | `client.web.scrape`, `client.web.mapUrls` |
| Python | `context.dev` | `ContextDev(api_key=os.environ["CONTEXT_DEV_API_KEY"])` | `client.web.scrape`, `client.web.map_urls` |
| Ruby | `context.dev` | `ContextDev::Client.new(api_key: ENV.fetch("CONTEXT_DEV_API_KEY"))` | `client.web.scrape`, `client.web.map_urls` |
| Go | `github.com/context-dot-dev/context-go-sdk/v2` | Use the `/v2` module; inspect its generated request model. | `client.Web.Scrape`, `client.Web.MapURLs` |
| PHP | `context-dev/context-dev-php` | Inspect the installed package version and generated method signature. | `$client->web->scrape`, `$client->web->mapUrls` |

- Go needs the `/v2` module path for `Web.Scrape`, `Web.MapURLs`, and the current Brand request body.
- The PHP Brand helper can't express a single lookup type; use the SDK's low-level request method for Brand calls.
- Published packages can lag the API. If an installed scrape method doesn't accept prebuilt `parseParams`, `highlightsParams`, `jsonParams`, or `productParams`, send the request with the SDK's low-level request method. Do not invent generated types or pass fields the installed signature does not accept.
- SDKs time out after 60 seconds per attempt (Go has no default timeout) and retry twice on connection errors, `408`, `409`, `429`, and `5xx`. Raise the SDK timeout above `timeoutOpts.milliseconds` for long requests.

For installation, runnable examples, and low-level request methods, read [SDKs](https://docs.context.dev/sdks). For a first request and a trimmed response, read the [Quickstart](https://docs.context.dev/quickstart).

## Scrape controls

- `formats`: enable at least one of `html`, `markdown`, `screenshot`, `images`, `bytes`, `parse`, `highlights`, `json`, `product`, `network`, or `changes`. Omit `formats` for Markdown only. Outputs return together in one response. Each output has `requested`, `success`, and `data`; `success` is `true` when retrieved, `false` when retrieval fails, and `null` when not requested. Failed outputs have `data: null` and do not discard successful outputs. Cost depends on the formats; see the cost table below.
- `maxAgeMs`: chooses acceptable cache age. Scrape and both scrape/crawl batches default to three days (`259200000` ms) and accept up to 365 days (`31536000000` ms). Synchronous Crawl defaults to one day and accepts up to 30 days. Map URLs defaults to two days (`172800000` ms) and accepts up to 365 days. Set `0` to fetch fresh and refresh the requested outputs. Each Scrape output has its own cache key, so one response can combine cached outputs from different visits. Brand defaults to three months, accepts `0` for a hard refresh, and clamps values above one year. The direct-URL and transaction Brand variants do not accept this control. For Scrape, custom headers, actions, and `zdr` bypass cache reads and writes; otherwise inspect `cache_metadata.status` (`hit`, `miss`, or `zdr`) and `age_ms`. Brand ZDR suppresses logs and traces but still permits shared caches, brand records, and hosted assets.
- `timeoutOpts`: set `milliseconds` up to 300,000 and choose `behavior: "fail"` or `"return-partial"` where supported. Reaching the overall deadline with `"fail"` returns `408`. Scrape requires at least 5,000 ms for `return-partial` and marks partial captures or failed outputs with `isPartial: true`; individual outputs can fail under either behavior while others succeed. Crawl and Map URLs return `partial: true`. Search and Prefetch support only `fail`. Parse does not accept `timeoutOpts`. See [timeouts](https://docs.context.dev/optimization/timeouts).
- `maxPages`, `maxDepth`, `urlRegex`, and `stopAfterMs`: bound crawl coverage, time, and credit exposure. Crawl caps `maxPages` at 500.
- `markdownParams.sourcePreference` (Crawl: top-level `sourcePreference`): ordered list of `html-conversion` and `markdown-direct` (the `text/markdown` version a page publishes); the first usable source wins. Default `["html-conversion", "markdown-direct"]`. Only `markdown-direct` fails with `NO_PUBLISHED_MARKDOWN`, unbilled, when the page publishes none; link and image options and content selectors require `html-conversion`.
- `sharedParams.mainContentOnly`, `includeSelectors`, `excludeSelectors`, and `includeFrames`: control page content before conversion. Exclusions win. `includeFrames` defaults to `"auto"`, which includes content-bearing frames and skips ads and widgets; `true` includes every iframe and `false` includes none. Filters apply to HTML, Markdown, images, custom parsed fields, and the `emails`, `phone-numbers`, and `links` prebuilt parsers. They do not affect `bytes` or other prebuilt parser data.
- `formats.parse` with `parseParams.rules`: map each field name to a CSS selector string or `{selector, type: "item" | "list", output: "text" | "html" | "@attribute" | nested rules}`. `parseParams.type` defaults to `"custom"`; it may also be set explicitly. Results arrive in `parsed.data` with `parsed.type: "custom"`; missing items return `null` and missing lists return `[]`.
- `formats.parse` with `parseParams.type: "prebuilt"` and `parseParams.parser`: select a supported parser and return structured data in `parsed.data`, with its name in `parsed.type`. Supported names: `google-maps`, `google-maps-reviews`, `google-play`, `google-play-reviews`, `app-store`, `app-store-reviews`, `instagram-profile`, `instagram-post`, `instagram-feed`, `tiktok-profile`, `tiktok-video`, `tiktok-feed`, `tiktok-comments`, `tiktok-followers`, `tiktok-following`, `tiktok-user-search`, `reddit-post`, `reddit-search`, `reddit-subreddit`, `reddit-user`, `g2-reviews`, `yelp-search`, `yelp-reviews`, `tripadvisor-reviews`, `emails`, `phone-numbers`, and `links`. Don't send custom `rules`. Emails, phone numbers, and links run on filtered page HTML and support browser actions and profiles. Maps, app store, Instagram, TikTok, Reddit, G2, Yelp, and Tripadvisor parsers fetch source data separately, ignore content filters and browser actions, and cannot use browser profiles. Google Maps businesses use a supported URL `gl` country (default US; `uk` maps to `gb`) and English labels. Maps reviews and app store parsers use a US exit; Instagram, TikTok, and Reddit parsers read public data without logging in. Google Play uses `hl`/`gl` (default `en`/`us`); the App Store uses the country path (default `us`). Reviews are limited to 200 for Google Play and 500 for the App Store, without pagination parameters. `google-maps-reviews` takes `parseParams.sort` (`newest`, `oldest`, `relevant`, `highest`, `lowest`) and `parseParams.limit` (1–1,000, default 100); `oldest` returns the earliest reviews first by exact timestamp. Reddit parsers read options from the URL and take `parseParams.limit` (1–1,000, default 100) for comments, search results, subreddit posts, or user activity, depending on the parser. `g2-reviews` takes a `g2.com/products/<slug>/...` URL and returns the 25 most recent reviews; it keeps the URL's star filter (`filters[nps_score][]=1` to `5`) and ignores other filters, sorts, and `page`. Read `parsed.success` before using the data. See [Pre-built parsers](https://docs.context.dev/scrape/prebuilt-parsers) for supported sources, request options, and output schemas.
- `sharedParams.waitFor` (milliseconds or a CSS selector; default 500 ms), `settleAnimations`, and browser actions (`type: "perform" | "scroll" | "wait" | "waitFor"`, 1 to 5 per request): handle dynamic page state. Actions require a paid plan or an active temporary feature grant and bypass the cache. Eligible credit codes can grant actions and login profiles until a displayed expiry without creating a subscription. Action or selector failures can leave affected outputs with `success: false`; verify the page state from successful captured outputs.
- `formats.network` requires `networkParams.urls` and skips the cache. See [network responses](https://docs.context.dev/scrape/network).
- `formats.changes` compares live page content with the last comparable capture. It ignores `maxAgeMs` and is unavailable with ZDR. See [change detection](https://docs.context.dev/scrape/changes).
- `formats.bytes`: returns the original HTTP body as `{contentType, base64}` after decompression, up to 50 MiB decoded. Waiting, actions, and content filters never change it; request `formats.html` for rendered HTML.
- `sharedParams.headers` are sent to the target website and are separate from the API bearer key. `sharedParams.country` selects the country for website requests with a two-letter code; an unsupported code returns `400`. See [location and headers](https://docs.context.dev/scrape/location-and-headers).
- `screenshot.data` is an inline data URL (`data:image/png;base64,...`) when `screenshot.success` is `true`; otherwise it is `null`. Choose the capture area with `screenshotParams.area` (`viewport`, `fullPage`, `{selector}`, or a rectangle) up to 40 megapixels.
- `zdr: "enabled"`: on Scrape and other supported web-content endpoints, bypasses shared caches and retained content logs when Zero Data Retention is enabled for the organization; otherwise it returns `403 ZDR_NOT_ENABLED`. Brand suppresses logs and traces while allowing stored brand data and caches. Enforced organizations must explicitly opt in on each supported call or receive `403 ZDR_REQUIRED`; unsupported endpoints remain unavailable. Account logs, usage, browser profile listings, and access policy management are exempt from enforcement.

Handle `WEBSITE_BLOCKED`, login walls, missing content, and partial crawl results in your application.

## Map a website's URLs

`GET /web/urls` lists a site's URLs from Context.dev's index and adds stored `title`, `description`, `keywords`, and `language` where available. Pass `domain` without a protocol; narrow with `urlRegex`, `maxLinks` (default 10,000), `includeSubdomains`, or `search` (relevance-ordered). The SDK methods are `client.web.mapUrls` (TypeScript) and `client.web.map_urls` (Python, Ruby).

URLs without stored metadata return with only `url` and are queued for background enrichment, so a later request can include their metadata. Requests with `zdr=enabled` or credential-bearing target headers return URLs only and do not queue enrichment. `partial: true` means the deadline stopped URL mapping. Feed the result into Scrape, Crawl, or a batch.

A site's URL list is cached and reused when it is newer than `maxAgeMs`; `urlRegex`, `maxLinks`, and `search` narrow the cached list without mapping the site again. `cache_metadata.status` is `hit`, `miss`, or `zdr`, and `age_ms` is the list's age. Send `maxAgeMs=0` to map the site again. Requests with `zdr=enabled`, a custom proxy, or credential-bearing target headers always map the live site.

## Retrieve brand data

Send exactly one lookup variant:

| `type` | Required field | Important constraint |
| --- | --- | --- |
| `by_domain` | `domain` | Prefer a bare company domain. |
| `by_name` | `name` | 3 to 30 characters; use `country` as an ambiguity hint. |
| `by_email` | `email` | Free and disposable providers return `422`. |
| `by_ticker` | `ticker` | Add `ticker_exchange` when known. |
| `by_direct_url` | `direct_url` | Reads only that page; no wider resolver or cross-source enrichment. |
| `by_transaction` | `transaction_info` | Add MCC, city, country, or phone hints when available. |

```typescript
const response = await client.brand.lookup({ type: "by_domain", domain: "stripe.com" });
const name = response.brand.name ?? "Unknown company";
const logoUrl = response.brand.logo.light?.url;
const headingFont = response.brand.styleguide?.typography.h1?.font_family;
```

An uncached domain or email lookup with `behavior: "fail"` and `timeoutOpts.milliseconds` under 10,000 returns `422 COLD_DOMAIN_TIMEOUT_TOO_LOW`; allow 60,000 ms or prefetch. Every Brand field is always present: unknown values are `null` and empty lists are `[]`. Use `brand.logo.light` or `brand.logo.dark` for the background you place the logo on, and `brand.icon` for a square image; either can be `null`. `brand.favicon` is the website's tab icon, or `null` when none was found. `brand.styleguide` is `null` when the website could not be read, and a style inside it is `null` when the website does not use it. Treat address, contacts, employee count, classifications, and stock data as discovered data rather than verified legal records.

For direct logo display, [Logo Link](https://docs.context.dev/brand/logo-link) uses `https://logos.context.dev/` with a public `publicClientId` and exactly one of `domain` or `ticker`. `ticker_exchange` is only valid with `ticker` and defaults to `NASDAQ`; use FMP exchange codes such as `NYSE`, `LSE`, or `TSX`. It returns image bytes, uses its own quota, and requires testing referring-domain restrictions. Embed the image directly; do not download, persist, or rehost it.

## Permissions and other operation notes

- Every organization, including Free, can create up to 50 dashboard API keys. Free organizations receive 1,000 monthly credits regardless of email type. Enterprise Owners and Admins can manage payment methods, invoices, Auto-Topup, and spend alerts; Enterprise plan changes, pauses, and cancellation require contacting the Context team. See [billing](https://docs.context.dev/account/billing).
- `GET /org/usage` returns the current plan and effective request limits; a `null` limit means no such limit. Plan offers require `X-Context-Plan-Offers: include`, and are omitted for ChatGPT clients or when no suitable plan exists. Do not treat a limit error as requiring a purchase; follow its recovery guidance.
- `brand.fonts[]` lists each font family with `used_for` and `faces`. Each face has `url`, `style`, `weight`, `width`, and `unicode_range`, and maps to one `@font-face` rule.
- Parse and Scrape HTML/Markdown support WARC and WARC.GZ archives, but not WACZ bundles. Excel workbooks can contain 256 MiB uncompressed and produce 64 MiB of Markdown; the 50 MiB file limit is unchanged. Oversized Excel output fails instead of silently truncating tables.
- PDF screenshots capture page 1 unless the URL includes `#page=N`. PDF page images ignore viewport, area, theme, and popup controls; text page ranges are configured separately.
- Search accepts one index per request. Put filters inside `index`. For web and news, `index.languages` takes a nonempty array such as `["en", "de"]`. Omit it for all languages. Only web and news accept `index.highlights`. See [filters by index](https://docs.context.dev/search/filters).
- Search defaults to 10 results (1–100). Web has one page. On other indexes, send `next_cursor` as `cursor` with the same query, index, and limit until the cursor is null or missing.
- Brand search accepts exact `country` (uppercase ISO code) and `language` (such as `english`) filters; both must match when combined. Results include `description`, `country`, and `language` when available.
- For products that let people sign in or use their own Context.dev credits, [register an OAuth app](https://docs.context.dev/oauth-apps#register-an-app). Owners and Admins can manage apps, [request verification](https://docs.context.dev/oauth-apps#get-your-app-verified) so the consent screen shows Verified by Context.dev instead of a warning, and link a personal referral code on Free and paid plans. All members can view installs and unique users. Only the linked partner sees their paying customers and commissions.
- Restricted API keys need the relevant [scope](https://docs.context.dev/account/api-keys): `data:execute` for direct data calls, Read/Manage scopes for monitors and batches, and `logs:read` for request logs and credit usage. Any key can submit Agent Feedback. Dashboard [team roles](https://docs.context.dev/account/team) are independent; Members can use shared credentials and incur charges.
- Answer defaults to `ultra` mode; `fast` is cheaper and quicker. `json_format` is an example object, and source URLs are not per-field citations. `controls.sources` limits research to the listed sites, sections, or pages (`example.com`, `example.com/docs`, or a full page URL), and `controls.excludeSources` leaves entries out.
- Scrape, Map URLs, Crawl, Search, Answer, Parse, People Enrich, People Search, Company Search, and Brand honor `zdr` when the organization is entitled. Brand uses the log-suppression behavior described above.
- Organizations can require ZDR through support. Enforced data requests must explicitly send `zdr: "enabled"`; otherwise they fail with `403 ZDR_REQUIRED`. Unsupported endpoints are unavailable under enforcement. Usage, request logs, browser-profile listings, and access-policy management remain accessible without it. See [ZDR enforcement](https://docs.context.dev/optimization/zero-data-retention#organizations-that-require-zdr).
- Page monitors accept `include_selectors`/`exclude_selectors`; changing them establishes a new baseline.
- Batch submission returns `200` with `status: "pending"` and no reservation. Full validation, profile entitlement checks, and credit reservation happen in the background; poll for `failure` before expecting results. Deduplication uses normalized URL plus `itemId`, so different IDs preserve separate rows. Submission allows 2,500 requests per minute per organization; other batch operations share a separate 1,000-request bucket.

## Budget requests

| Operation | Credits |
| --- | --- |
| `POST /web/scrape` | 1, or 2 with `sharedParams.actions`. Highlights +1 when passages are returned; Network +1 on success even for an empty list. JSON +4 on success; product +1 on success or a missing page; PDF OCR +1 per recovered page on a fresh fetch. 0 when every output fails, except a target 404, which charges the base (+1 with product). |
| `GET /web/urls` | 1, or 2 with `search` |
| `POST /web/crawl` | 1 per successful page; rate-limit weight 10 on per-minute plans |
| `POST /search` | Per started 10 results: 1 on `web`, `news`, and `scholar`; 2 on `companies` (10 in `ultra`); 10 on `people` (50 in `ultra`). Highlights add 1 per 10 results |
| `POST /scholar/search` | 1 per 10 returned papers, rounded up; empty pages are free |
| `POST /web/answers` | 10 (`fast`) or 100 (`ultra`, the default), charged only on success |
| `POST /parse` | 1, plus 1 per OCR-recovered page and 1 per page with a described figure (`describeFigures`) |
| `POST /brand` | 10 |
| `GET /brand/search` | 1; free on Pro, Growth, and Scale |
| `POST /company/search` | 2 per page (`fast`) or 10 per page (`ultra`); free when no companies match |
| `POST /people/search` | 10 per page (`fast` or `type: "explicit"`) or 50 per page (`ultra`); free when no people match |
| `POST /people/enrich` | 20 per match; all plans |
| `POST /news/search` | 1 per 10 results |
| `POST /utility/prefetch` | 0; paid plans |
| `POST /batch/submit` | Submission is free. Background admission reserves the maximum Scrape price for each accepted URL or a crawl's `maxUrls` ceiling, including selected format and action modifiers. Unused credits are refunded; OCR adds 1 per recovered PDF page at settlement. |
| `POST /monitors`, `POST /monitors/{id}/run` | Per run: 1 for page or sitemap, 2 for page with browser actions or search, 10 for extract. Baseline runs are charged; failed and skipped runs are free. |
| Other batch and monitor operations, webhook deliveries, request logs, `POST /feedback` | 0 |
| Keyless `POST /web/scrape` (no `Authorization` header) | Never billed; rate limited |

Processed `404` results on priced data APIs and successful partial results are charged. Validation, authentication, rate-limit, timeout, and server errors are not. Record `key_metadata.credits_consumed` or the `X-Credits-Used` header instead of inferring cost from status. Keyless requests are never billed and carry no `key_metadata`, so do not report credits for them. Plan allowances are on [Credits and pricing](https://docs.context.dev/account/credits).

## Handle errors by category

Inspect both the HTTP status and `error_code` for request errors. Scrape also reports output failures inside `200` responses: inspect each output's `success` and preserve `isPartial: true`. Use raw HTTPS or the SDK's raw response if an older generated model does not expose these fields.

| Status | Treat as | Action |
| --- | --- | --- |
| `400` | Invalid request, inaccessible or blocked target on operations that fetch one directly (`WEBSITE_ACCESS_ERROR`, `WEBSITE_BLOCKED`), image-only PDF on Parse (`PDF_IMAGES_ONLY`), skipped PDF (`PDF_SKIPPED`), or no match, depending on `error_code` | Fix the input or options. For `PDF_IMAGES_ONLY`, retry Parse with `ocr=true`. Use a fallback for a no-match or inaccessible site. |
| `401` | Missing or unknown key (`NOT_FOUND`), disabled key (`DISABLED`), or a refused keyless request (sent without a key; `message` names the option or says keyless access isn't available) | With a key, fix the key. Without one, get a key. Do not retry unchanged. |
| `402` | Not enough credits (`USAGE_EXCEEDED`); the key is still valid | Read the balance and refill details in `error_data`, or call the free `GET /org/usage`. Retry once the balance covers the request; do not reconnect or retry unchanged. |
| `403` | Missing key scope (`INSUFFICIENT_PERMISSIONS`, with `required_permission`), paid-plan feature (`PAID_PLAN_REQUIRED`), ZDR not enabled (`ZDR_NOT_ENABLED`), or required ZDR omitted (`ZDR_REQUIRED`) | Inspect `error_code`; send `zdr: "enabled"` on supported endpoints when enforcement requires it. |
| `404` | Target or entity not found on operations that define it | Treat as an expected empty outcome where appropriate. |
| `408` | The request reached `timeoutOpts.milliseconds` with `behavior: "fail"` (`REQUEST_TIMEOUT`) | Retry outside a user-facing path, raise the budget, use `return-partial` where supported, or prefetch supported Brand requests. |
| `200` with a failed Scrape output | Retrieval, parsing, actions, selectors, or output limits prevented that output from completing | Preserve successful outputs and fix the target or options before retrying the failed output. Oversized outputs have `success: false` and `data: null`. |
| `413`, `415` | Content too large (such as a Parse upload over 50 MiB) or unsupported, on operations that define these errors | Use a smaller or supported input. Scrape marks such outputs as failed instead. |
| `422` | An operation-specific input restriction, such as a free email domain or a Brand timeout that is too low | Change the input or options; do not retry unchanged. |
| `429` | Organization concurrency limit, the API key's per-minute limit on older plans, or the keyless limit for a request sent without a key | Honor `Retry-After`; keep parallel calls within the concurrency limit and retry with jittered, bounded backoff. For a keyless request, get a key instead of retrying. |
| `500`, `502`, `503` | Transient failure: a service error, an incomplete browser capture, or no browser capacity | Retry with jittered, bounded backoff, then surface a fallback. |

Do not retry validation, permission, no-match, content-size, or unsupported-media failures unchanged. The SDKs already retry twice; account for that before adding another retry layer. See [Troubleshooting](https://docs.context.dev/optimization/troubleshooting) and [Rate limits](https://docs.context.dev/optimization/rate-limits) for operation-specific behavior.

## Report problems with Agent Feedback

When an endpoint, docs page, SDK, or CLI behaves differently than documented, offer to report it with [Agent Feedback](https://docs.context.dev/optimization/agent-feedback): `POST https://api.context.dev/v1/feedback` with the same bearer key. It works with any API key and has its own rate limit. It does not accept keyless requests; without a key, tell the user what you found instead. Send one report per problem with the affected `request_id` so the team can locate retained logs. Logs may contain summaries or placeholders, and ZDR removes content or the entry, so describe the expected and actual result. Keep secrets and personal data out of the note.

```json
{
  "request_id": "<request_id from the affected response>",
  "category": "docs_mismatch",
  "note": "The response is missing a documented field; expected it per the API reference."
}
```

Send `url` instead of, or with, `request_id` for a docs page or one page of a crawl. Categories are `bug`, `docs_mismatch`, `friction`, `feature_gap`, `quality_degradation`, `bad_brand`, and `other`. Reporting the same `request_id` again returns the original `feedback_id` with `already_submitted: true`.

## Completion checklist

Before declaring an integration complete:

- Confirm the path, method, and parameter names against the current API reference.
- Request only the `formats` the task needs, and read each output's `data` rather than assuming it is present.
- Keep the API key on the server and prove the missing-key path is intentional. Do not ship code that relies on keyless requests.
- Bound crawl size, latency, retries, and credit exposure.
- Handle missing fields and expected no-result states.
- Validate parsed and structured output and preserve provenance when needed.
- Run a focused success test and at least one relevant failure test.

For long-lived integrations, read [Security and API stability](https://docs.context.dev/optimization/trust) and the [changelog](https://docs.context.dev/changelog).
