# Dynamic Value Correlation

Correlation is the process of capturing dynamic values (e.g., session IDs, authentication tokens, CSRF tokens, order IDs, state parameters) from server responses and reusing them in subsequent requests. Without proper correlation, load tests will replay stale identifiers, leading to authentication errors, session mismatches, or invalid application states.

Apply these principles to JMeter, k6, Gatling, Locust, LoadRunner, or any other performance testing tool.

---

## 1. The Core Correlation Workflow

Every correlation task follows a four-step lifecycle:

1. **IDENTIFY** — Detect dynamic values by comparing diffs or analyzing errors.
2. **LOCATE & EXTRACT** — Find the value in headers/body and write an extraction rule.
3. **PARAMETERIZE (INJECT)** — Replace hardcoded values in subsequent requests with the extracted variable.
4. **VERIFY** — Run a single-user sanity check and log/assert the extracted value.

### What to Correlate vs. What to Skip

Not every value that changes between recordings needs correlation. Over-correlating wastes effort and makes scripts brittle.

**Correlate these** (dynamic per-session or per-request):
* Session identifiers (`JSESSIONID`, `ASP.NET_SessionId`, `PHPSESSID`)
* Anti-forgery / CSRF tokens (`_csrf`, `__RequestVerificationToken`, `authenticity_token`)
* Page state (`__VIEWSTATE`, `javax.faces.ViewState`)
* OAuth/OIDC artifacts (`code`, `state`, `nonce`, `access_token`, `refresh_token`)
* Transaction / order IDs generated server-side
* Timestamps or nonces used in request signing (HMAC, AWS SigV4)

**Do NOT correlate these** (static per-environment or cosmetic):
* Build version strings, Git commit hashes
* Static asset fingerprints (e.g., `main.a3f2b1.js`)
* Server hostnames in headers (`X-Served-By`)
* Analytics/tracking IDs that do not affect application flow
* Feature flag values (unless they gate the flow under test)
* Values that differ only because of test data differences (usernames, emails)

**Rule of thumb**: If removing the value causes a functional failure (HTTP 4xx, redirect to login, business error), it needs correlation. If removing it only affects logging or cosmetics, skip it.

### Chained / Multi-Hop Correlation

Real-world flows often require multi-hop correlation chains where each step depends on a value from a prior step:

```
Login → sessionId → Browse → productId → Add to Cart → cartId → Checkout → orderId → Payment
```

**Rules for chained correlation:**
1. **Map the full chain before scripting.** Draw the dependency graph: which response feeds which request. Missing one link breaks everything downstream.
2. **Fail fast on broken links.** If step 2 fails to extract `productId`, steps 3–5 will all fail with confusing errors. Add assertions/checks after every extraction to verify the variable is non-empty.
3. **Use descriptive default values.** Set defaults like `PRODUCT_ID_NOT_FOUND` (not empty string) so failures are immediately visible in logs.
4. **Consider conditional flow control.** In JMeter, use an If Controller to skip downstream requests when extraction fails. In k6/Gatling/Locust, use early returns or conditional blocks.

---

## 2. Strategies for Identifying Dynamic Values

### Diffing Strategy (Record Twice)
1. **Record the same scenario twice** using identical test data but different sessions/credentials (or simply run it twice consecutively).
2. **Export both recordings** to a text format (e.g., JMeter JMX, HTTP Archive HAR, or k6 scripts).
3. **Compare/Diff the files** using a diff tool.
4. **Flag values that change** (e.g., `session_id`, `state`, `__VIEWSTATE`, `csrf_token`, timestamps). These are prime candidates for correlation.

### Error Analysis Strategy
* **HTTP 401 Unauthorized / HTTP 403 Forbidden**: Check for missing or stale CSRF tokens, JWTs, or session cookies.
* **HTTP 302 Redirecting to Login**: The session token was not propagated correctly; subsequent requests are rejected.
* **HTTP 200 with "Session Expired" or "Invalid Transaction" in body**: The application returns a successful status code but fails at the business logic layer due to uncorrelated transaction/order IDs.

### Unconventional & Advanced Identification Strategies

#### 1. Runtime Hooking (Browser Storage & Network Interception)
* **How it works**: Instead of comparing static recordings, you inject a monkey-patch/hook script into the browser console during your manual recording session (via Tampermonkey, Playwright, or Selenium).
* **Mechanism**: The hook intercepts `window.localStorage.setItem`, `window.sessionStorage.setItem`, and `XMLHttpRequest.send`/`fetch`. Whenever a token is stored or read, the hook logs exactly which response key/value maps to which request header/payload.
* **Benefit**: Pinpoints exactly where the token is stored and how it is used at runtime, eliminating the need to search through hundreds of recorded HTML/JSON responses.

#### 2. Self-Healing Runtime Scavenging
* **How it works**: Write a tool-specific global pre-processor or failure handler (e.g., a JMeter JSR223 Listener or k6 custom response handler).
* **Mechanism**: When a request fails with an HTTP 401/403 (or contains a known error message), the handler automatically scans the response history or the current response body for keywords like `csrf`, `token`, `nonce`, or input fields. It extracts the value on the fly, updates the thread's variable, and retries the failed request.
* **Benefit**: The script continues working even if the developer changes the page layout or login flow.

#### 3. OpenAPI/Swagger Contract Dependency Mapping
* **How it works**: Parse the target application's OpenAPI/Swagger specification JSON/YAML file.
* **Mechanism**: Use a script to build a dependency graph of all endpoints. Look for endpoints where Response Schemas define a field (e.g., `id` or `token`) that matches the Request Schema parameter name of a subsequent endpoint.
* **Benefit**: Discovers potential correlation points *before* recording a single request.

#### 4. Semantic LLM Extraction (Hybrid Execution)
* **How it works**: During script maintenance or runtime validation, feed the raw response headers or HTML directly to an LLM agent.
* **Mechanism**: Ask the model to "Locate the dynamic CSRF or session identifier in this response and output the JSONPath/CSS Selector/Regex."
* **Benefit**: Excellent for dealing with structurally unstable layouts or highly obfuscated legacy web forms.

#### 5. SPA / Client-Side Rendered App Detection
* **How it works**: Modern SPAs (React, Angular, Vue, Next.js) embed dynamic values in JavaScript rather than HTML forms.
* **Where to look**:
  - `window.__INITIAL_STATE__` or `window.__NEXT_DATA__` inside `<script>` tags (hydration data)
  - JSON payloads in `<script type="application/json">` elements
  - Response headers from XHR/fetch API calls (not the initial HTML page load)
  - `localStorage` / `sessionStorage` writes from initialization scripts
* **Extraction approach**: Regex on the raw response body targeting the JS object (e.g., `__NEXT_DATA__\s*=\s*({.+?})\s*</script>`), then parse the extracted JSON with a JSONPath extractor as a second step.
* **Pitfall**: The initial page HTML may not contain the token at all - it arrives in a subsequent XHR call. Record network traffic at the API level, not just page loads.

---

## 3. Extractor Selection Guide

**Golden rule: if a structured extractor exists for the response format, use it instead of regex.** JSONPath for JSON, CSS Selectors for HTML, Header Extractor for headers. Regex should be the last resort - used only for unstructured text, mixed formats, or inline JavaScript.

| Response Format | Extractor Type | Best For | Brittle/Fragile For |
| :--- | :--- | :--- | :--- |
| **JSON** | **JSONPath / jq** | REST APIs, microservices, token payloads | Structurally fluid JSON (e.g., dynamic key names) |
| **HTML / XML** | **CSS Selectors / XPath** | Web pages, forms, SOAP, legacy XML APIs | Brittle if using deep absolute paths (e.g., `/html/body/div[2]/div/form`) |
| **HTTP Headers** | **Regex / Header Extractor** | `Location`, `Set-Cookie`, custom headers | Header order changes |
| **GraphQL** | **JSONPath on `data` envelope** | `{"data":{...}}` responses | Deeply nested or aliased queries - use the alias name in the path, not positional indices |
| **Unstructured / Mixed** | **Regular Expression** | Quick captures, custom patterns | Overly broad matching, changing HTML structure |
| **Plain Text** | **Boundary Extractor** | Delimited strings (e.g., `id="123"`) | When left/right boundaries are not unique |

### Cookie-Based Correlation

Most tools provide automatic cookie management (JMeter's HTTP Cookie Manager, k6's cookie jar, Gatling's cookie store, Locust's `requests.Session`). **Rely on the cookie manager by default** - manual cookie extraction is only needed when:

* **Multi-domain SSO**: Cookies set on `auth.example.com` need to be forwarded to `app.example.com`. Cookie managers scope by domain and will not transfer automatically.
* **SameSite / Secure flags**: Cookies with `SameSite=Strict` or `Secure` may not attach on cross-origin or non-HTTPS requests during testing.
* **Cookie path mismatch**: A cookie scoped to `/api/v2` will not attach to `/api/v3` requests.
* **Non-cookie transport**: Some frameworks return session IDs in response bodies or `Location` headers instead of `Set-Cookie` (e.g., URL-rewritten `JSESSIONID`).

**Debugging**: In JMeter, add a Debug Sampler to view `CookieManager` contents. In k6, inspect `http.cookieJar().cookiesForURL(url)`. In Locust, log `self.client.cookies.get_dict()`.

---

## 4. Tool-Specific Correlation Syntax

Example: capture `$.data.token` from a JSON login response and inject it as `Authorization: Bearer <token>` on the next request. (For full script templates, see the tool files in `../tools/`.)

| Tool | Extraction | Injection |
| :--- | :--- | :--- |
| **JMeter** | JSON Extractor (child of sampler): Variable `authToken`, Path `$.data.token`, Match `1`, Default `TOKEN_NOT_FOUND` | HTTP Header Manager: `Authorization: Bearer ${authToken}` |
| **k6** | `const token = res.json('data.token');` | `{ headers: { Authorization: \`Bearer ${token}\` } }` |
| **Gatling (Java/Scala)** | `.check(jsonPath("$.data.token").saveAs("authToken"))` | `.header("Authorization", "Bearer #{authToken}")` |
| **Locust** | `self.auth_token = resp.json()["data"]["token"]` | `self.client.get("/profile", headers={"Authorization": f"Bearer {self.auth_token}"})` |
| **Artillery** | `capture: [{ json: '$.data.token', as: 'token' }]` | `headers: { authorization: 'Bearer {{ token }}' }` |
| **LoadRunner** | `web_reg_save_param_json("ParamName=authToken", "QueryString=$.data.token", SEARCH_FILTERS, LAST);` (before request) | `web_add_header("Authorization", "Bearer {authToken}");` |

### Multi-Value / Array Extraction

When extracting multiple values (e.g., all product IDs from a search result) rather than a single scalar:

```json
{ "results": [{ "id": "P001" }, { "id": "P002" }, { "id": "P003" }] }
```

| Tool | Extraction | Random Selection |
| :--- | :--- | :--- |
| **JMeter** | JSON Extractor with `Match No.` = `-1` → creates `productId_1`, `productId_2`, ..., `productId_matchNr` | `${__Random(1,${productId_matchNr})}` or ForEach Controller |
| **k6** | `let ids = res.json('results.#.id');` → returns JS array | `ids[Math.floor(Math.random() * ids.length)]` |
| **Gatling** | `.check(jsonPath("$.results[*].id").findAll.saveAs("ids"))` → List in session | `session.getList("ids").get(rnd.nextInt(size))` |
| **Locust** | `ids = [r["id"] for r in resp.json()["results"]]` | `random.choice(ids)` |

---

## 5. Correlation Failure Debugging

### Diagnostic Playbook

When correlation fails, work through this checklist in order:

| Symptom | Root Cause | Fix |
| :--- | :--- | :--- |
| Variable is empty / shows default value | Extractor did not match - wrong path, format changed, or extractor attached to wrong request | Inspect raw response body. Verify path against actual response. |
| Variable has a value, but it is wrong | Matched wrong occurrence (e.g., `Match No. 1` picked a different element) | Use more specific path/selector. Debug Sampler (JMeter) to see all candidates. |
| Variable correct, request still fails | Injection target wrong - encoding mismatch, wrong header/field, Content-Type mismatch | Compare injected request against a successful manual request byte-for-byte. |
| Works with 1 VU, fails with N VUs | Thread safety / scope issue - variable shared or overwritten across VUs | See Thread Safety section below. |
| Works first iteration, fails on second | Token is single-use (nonce) or expired. Needs re-extraction every iteration. | Move extraction inside the iteration loop. Verify token TTL. |
| Works locally, fails distributed | Variable extracted on one node unavailable on another | Ensure extraction and injection happen within same node's request chain. |
| Intermittent failures under load | Race condition - response arrives before prior extraction completes (async) | Add explicit waits / ordering. Check for HTTP/2 multiplexing reordering. |

### Thread Safety / VU Scope

Each tool scopes variables differently. Getting this wrong causes User A's token to leak to User B:

| Tool | Default Scope | Cross-VU Sharing Trap |
| :--- | :--- | :--- |
| **JMeter** | Thread-local (`vars`) | `__setProperty`/`props` is global - never use for session tokens. |
| **k6** | VU-scoped (inside `default()`) | Module-level `let`/`var` outside `default()` is shared - keep state inside `default()`. |
| **Gatling** | Session-scoped (per user) | `global` feeders with `.circular` can cause two users to get same row. |
| **Locust** | Instance-scoped (`self.*`) | Module-level variables are shared across all User instances. |
| **LoadRunner** | Vuser-scoped (`lr_save_string`) | Shared data tables with `Unique` allocation can exhaust rows. |

### Encoding & Escaping

Mismatched encoding is the #1 cause of "variable is correct but request fails":

| Scenario | Problem | Solution |
| :--- | :--- | :--- |
| Value in URL query string | `=`, `&`, `+`, spaces break URL parsing | URL-encode: JMeter `${__urlencode()}`, k6 `encodeURIComponent()` |
| Value in JSON body | Quotes, backslashes, newlines break JSON | JSON-escape: k6 `JSON.stringify()`, JMeter `${__groovy()}` |
| Value in XML/SOAP body | `<`, `>`, `&` break XML parsing | XML-escape: JMeter `${__escapeXml()}` |
| ViewState / SAML from HTML | HTML-entity-encoded (`&amp;` vs `&`) | Decode entities before injection: JMeter `${__unescapeHtml()}` |
| URL-encoded form with pre-encoded values | Double-encoding: `%253D` instead of `%3D` | Extract raw value, let the tool's form encoder handle it |
| Base64 tokens in URL | `+`, `/`, `=` are URL-unsafe | Use base64url encoding for URLs; raw base64 for headers/body |

---

## 6. Brittle Regex Patterns vs. Robust Regex Patterns

When Regular Expressions are necessary, follow these practices to avoid brittle matches that break on minor code changes:

| Target Value | Brittle Regex | Robust Regex | Rationale |
| :--- | :--- | :--- | :--- |
| **CSRF Token in HTML input** | `value="(.+?)"` | `<input[^>]*name="_csrf"[^>]*value="([^"]+)"` | Brittle regex matches the first input value it encounters. Robust regex anchors specifically to the `_csrf` input element. |
| **Session ID in URL** | `jsessionid=(.*)` | `jsessionid=([a-zA-Z0-9\-]+)` | Brittle regex matches greedily, capturing trailing URL pathing. Robust regex restricts matching to hexadecimal or alphanumeric characters. |
| **JSON Attribute** | `"id":(\d+)` | `"id"\s*:\s*(\d+)` | Brittle regex breaks if the server formatter adds or removes spaces around the colon. |

---

## 7. Known Correlation Rules by Tech Stack

| Stack | Dynamic Values | Extraction Rule / Notes |
| :--- | :--- | :--- |
| **ASP.NET** (WebForms / MVC) | `__VIEWSTATE`, `__EVENTVALIDATION`, `__VIEWSTATEGENERATOR`, `__RequestVerificationToken` | CSS: `input[name=__VIEWSTATE]`, `input[name=__EVENTVALIDATION]`, `input[name=__VIEWSTATEGENERATOR]`. Regex fallback: `name="__VIEWSTATE"\s+id="__VIEWSTATE"\s+value="([^"]+)"`. |
| **Java** (JSF / Spring / Liferay) | `javax.faces.ViewState`, `_csrf`, `JSESSIONID` | CSS: `input[name*='ViewState']` or `[id$='ViewState']`; `input[name=_csrf]` or `meta[name="_csrf"]`. Correlate `;jsessionid=VALUE` in paths if cookies are disabled. |
| **Oracle** (ADF / PeopleSoft) | `_afrLoop`, `Adf-Page-State-Id`, `PS_TOKEN` | Regex: `_afrLoop=([a-zA-Z0-9\-]+)`. `PS_TOKEN` is an SSO cookie. |
| **SAP** (NetWeaver / WebDynpro) | `sap-contextid`, `sap-wd-secure-id`, `sap-ext-sid`, `jSessionID` / `sap-j2ee-engine` | Capture from JS script blocks, XML redirects, or cookies. |
| **OAuth 2.0 / OIDC / SAML** | `code`, `state`, `SAMLResponse` | `code=([^&]+)` from `Location` header/redirect; `state` must match authorize request; CSS `input[name=SAMLResponse]` (base64 XML). |
| **Django** | `csrfmiddlewaretoken`, `csrftoken` | CSS: `input[name=csrfmiddlewaretoken]`; verify cookie manager handles `csrftoken`. |
| **Ruby on Rails** | `authenticity_token` | CSS: `input[name=authenticity_token]` or `meta[name="csrf-token"]` (AJAX). |
| **PHP / Laravel** | `_token`, `XSRF-TOKEN` | CSS: `input[name=_token]`; extract `XSRF-TOKEN` from `Set-Cookie`, URL-decode, inject as `X-XSRF-TOKEN` header. |
| **Next.js / React SSR** | `__NEXT_DATA__`, XHR tokens | Regex: `<script id="__NEXT_DATA__"[^>]*>({.+?})</script>` then parse JSON. Client-side tokens often arrive via post-load XHR, not initial HTML. |

---

## 8. When Helping a User Correlate

1. Identify the response format (JSON, HTML, XML, Headers, or inline JS) and ask for the source response + destination request if missing.
2. Pick the least-brittle extractor (structured parser first, anchored regex last).
3. Provide exact extraction + injection syntax for the user's tool (`${var}`, `#{var}`, `{{ var }}`, `{var}`).
4. Add a fail-fast assertion/check on the extracted variable with a descriptive default (e.g., `TOKEN_NOT_FOUND`).
5. Flag encoding/escaping and VU thread-safety pitfalls if applicable.

---

> **See also:** Tool-specific extractor syntax in `../tools/jmeter.md`, `../tools/k6.md`, `../tools/gatling.md`, `../tools/locust.md`, `../tools/loadrunner.md`, `../tools/artillery.md`. Script-level correlation patterns in `script-generation.md`.
