# Ledger — setup guide

**Live demo → [safihzn.github.io/Ledger](https://safihzn.github.io/Ledger/)**

Runs entirely in your browser, stores everything in `localStorage`, and works without any n8n setup
(FX-only fallback). Nothing you type is sent anywhere until you configure your own endpoints.

A multi-category investment allocation tracker backed by two n8n AI agents that fetch live
exchange rates and share prices via SerpAPI.

```
index.html                       the app (single file, no build step)
n8n/ledger-market-data.json      agent 1+2 — FX rates and share prices
n8n/ledger-ticker-lookup.json    agent 3 — resolve a company name to a ticker
README.md                        this file
```

---

## 1. What the agents do

### `Ledger — Market Data`

Called every time you open the income screen. It receives the tickers and currencies the app is
currently tracking and returns one flat payload.

```
Webhook → Parse Request → FX via Frankfurter → FX Gap Check → FX Agent → Quote Agent
        → Build Response → Respond
```

- **FX via Frankfurter** is tried first. It's free, deterministic and instant, and covers the
  ~30 major currencies. No point paying for a search when the ECB will just tell you.
- **FX Agent** (AI + SerpAPI) only runs for currencies Frankfurter couldn't answer. When there are
  no gaps it's told to return an empty array and skip tool calls entirely, so it costs almost nothing.
- **Quote Agent** (AI + SerpAPI) prices each ticker. Its system prompt handles the GBX/pence trap
  (London listings quote in pence, not pounds) and is told to omit anything it can't verify rather
  than hallucinate a number.

Request:

```json
{ "base": "ILS", "tickers": ["AAPL", "VWCE.DE"], "currencies": ["USD", "EUR"] }
```

Response:

```json
{
  "ok": true,
  "base": "ILS",
  "fetchedAt": "2026-08-11T09:14:22.401Z",
  "rates": { "ILS": 1, "USD": 0.271, "EUR": 0.249 },
  "prices": {
    "AAPL": { "price": 212.45, "currency": "USD", "name": "Apple Inc.",
              "exchange": "NASDAQ", "asOf": null, "confidence": "high" }
  },
  "missingRates": [],
  "missingPrices": []
}
```

### `Ledger — Ticker Lookup`

Called from the **Look up** button when you add or edit a split. You type "Apple" or "vanguard all
world", it returns the canonical symbol, exchange, currency and current price, plus alternative
listings on other exchanges.

```json
{ "query": "vanguard all world", "base": "ILS" }
```

---

## 2. Import into n8n

1. **Workflows → Import from File** — import both JSON files.
2. Add credentials. Each file has two placeholder credential IDs to replace:
   - **SerpAPI** — open the `SerpAPI` node, pick or create your SerpAPI credential.
   - **OpenAI** — open the `OpenAI Chat Model` node, pick your credential. The model is set to
     `gpt-4.1-mini` at temperature 0; any tool-calling model works.
3. **Activate** both workflows. Inactive workflows only respond on the test URL.
4. Copy the two production webhook URLs. They'll look like:
   ```
   https://your-n8n.example.com/webhook/ledger/market-data
   https://your-n8n.example.com/webhook/ledger/ticker-lookup
   ```

Both webhooks are set to `allowedOrigins: *` and the respond nodes send
`Access-Control-Allow-Origin: *`, so a browser page can call them cross-origin. Tighten that to
your actual domain once you know it.

---

## 3. Wire up the app

Open `index.html`, go to the **Settings** tab, paste both URLs, and hit
**Save settings** then **Test connection**.

Optionally set a **shared key** — it's sent as an `x-ledger-key` header. To enforce it, add an IF
node right after each webhook comparing `{{ $request.headers['x-ledger-key'] }}` against a value,
and route mismatches to a Respond node returning 401.

Everything is stored in `localStorage`:

| Key | Contents |
|---|---|
| `ledger_v3` | categories, splits, balances, history |
| `ledger_config_v1` | endpoint URLs, key, base currency, autofetch |

Use **Settings → Backup → Export** before clearing site data or moving domains.
**Import** replaces everything, so it asks first when there is data to lose. If the browser refuses to
save a change, a warning stays at the top of the page until a save works.

---

## 4. How money flows

**Tier 1 — income to categories.** You enter one ILS figure. Each category takes its % as an ILS
slice, the fee comes off that slice (defaults to 0, set as either % of slice or a flat ₪ amount),
and the remainder converts at the fetched rate into the category's own currency.

**Tier 2 — category to splits.** Each category distributes its net amount across its own splits by
%, exactly as before. The opportunistic split absorbs rounding leftovers and pays down debt first.

**Execution.** For a split with a share price, the app buys whole-share multiples only:

```
banked $430, price $190  →  2 shares = $380,  $50 stays banked in that split
```

The remainder is *not* swept to the opportunistic split — it compounds toward the next purchase.
Splits without a share price keep the old behaviour, where the difference routes to opportunistic.

**Undoing an income.** **Undo** next to the latest entry on the Overview tab puts every balance and debt
back to what it was and removes the entry from the history. It is refused if a split was marked as
executed or an opportunistic spend was logged after that income, because that money has already moved.
Income applied before this feature existed can't be undone.

**Price currency mismatch.** If the agent returns a price in USD but the category runs in EUR, the
app converts using the fetched rates before storing. If no conversion path exists, that ticker is
skipped and named in the status line rather than silently written wrong.

---

## 5. Failure behaviour

Income entry is never blocked by a network problem:

| Situation | What happens |
|---|---|
| Market data endpoint unreachable | Falls back to calling Frankfurter directly for FX only. Status line turns amber and says so. |
| No endpoints configured | Same FX-only fallback. The app is fully usable without n8n. |
| Agent can't resolve a ticker | That ticker is listed in `missingPrices` and shown in the status line. Its stored price is left untouched. |
| Rate missing for a category | Its rate field stays empty and **Apply** refuses with a message naming the category. Type the rate in manually to proceed. |

Share prices carry an age badge in the splits table — green under 24h, amber beyond — so a stale
price is visible rather than assumed current.

---

## 6. Publishing

The app is a single file with no build step, no bundler and no server. Drop it on Netlify, Vercel,
Cloudflare Pages, GitHub Pages or any static host as `index.html`.

Things already handled for that: versioned and migrating storage schema, all user strings escaped
before hitting `innerHTML`, export/import for moving between domains, `prefers-reduced-motion`
respected, visible focus rings, responsive to mobile, and no inline event handlers.

**Injecting config at deploy time.** Rather than making every visitor paste URLs, define
`window.LEDGER_CONFIG` before the app script — anything saved in Settings still takes precedence:

```html
<script>
  window.LEDGER_CONFIG = {
    marketDataUrl:   'https://n8n.example.com/webhook/ledger/market-data',
    tickerLookupUrl: 'https://n8n.example.com/webhook/ledger/ticker-lookup',
    baseCurrency:    'ILS'
  };
</script>
```

**Before making it public, be aware of two things.** A shared key placed in the browser is readable
by anyone who loads the page — if the site is genuinely public, put a small server-side proxy in
front of n8n and let it hold the secret. And an open webhook that triggers SerpAPI and OpenAI calls
is someone else's free API budget, so keep rate limiting in mind on the n8n side.

This build stores data per-browser. Multi-device sync would mean adding a backend, which is a
different piece of work — the export/import round-trip covers moving between machines for now.

---

## 7. Deploying your own copy

The hosted demo above is usable as-is — it just has no endpoints configured, so it runs in FX-only
fallback mode. To get live share prices you need your own n8n instance. Your own deployment also
means your data stays in your browser, under your own origin.

### 7.1 Fork and turn on Pages

1. **Fork** this repo to your own account (top-right **Fork** on GitHub).
2. In your fork: **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, then pick branch
   `main` and folder `/ (root)`. Save.
4. Wait for the green check in the **Actions** tab, then load
   `https://<your-username>.github.io/Ledger/`.

`index.html` sits at the repo root precisely so Pages serves it at the domain root with no
configuration. There is no build step to run and no Actions workflow to keep alive.

### 7.2 Import the two workflows into n8n

Works with n8n Cloud or a self-hosted instance.

1. **Workflows → Import from File**, once for each of `n8n/ledger-market-data.json` and
   `n8n/ledger-ticker-lookup.json`.
2. Both files ship with **placeholder credential IDs** — `REPLACE_OPENAI_CRED_ID` and
   `REPLACE_SERPAPI_CRED_ID`. These are deliberate dummies, not real credentials, and no real key
   should ever be committed back into this repo. Open the `OpenAI Chat Model` node and the
   `SerpAPI` node in each workflow and select (or create) your own credentials from n8n's own
   credential store, where they stay encrypted and out of version control.
3. **Activate** both workflows — an inactive workflow only answers on its `/webhook-test/` URL.
4. Copy the two production webhook URLs (see §2 for their shape).

### 7.3 Point the app at your webhooks

Two ways, and they compose — Settings wins over the baked-in default:

| | **Settings tab** | **`window.LEDGER_CONFIG` in `index.html`** |
|---|---|---|
| Where it lives | `localStorage`, per browser | committed in the page source |
| Good for | trying it out, private use, keeping URLs off GitHub | your own deployment, so a fresh browser works with nothing to paste |
| Cost | re-enter on every new browser, and after clearing site data | URLs are public to anyone who views source |

**Option A — Settings tab (nothing to edit).** Open your Pages URL, go to **Settings**, paste both
webhook URLs, **Save settings**, then **Test connection**. Stored under `ledger_config_v1`; see §3.

**Option B — bake it into the page.** `index.html` has a commented-out block near the bottom, just
above the main `<script>`. Uncomment it and fill in your URLs:

```js
window.LEDGER_CONFIG = {
  marketDataUrl:   'https://your-n8n.example.com/webhook/ledger/market-data',
  tickerLookupUrl: 'https://your-n8n.example.com/webhook/ledger/ticker-lookup',
  baseCurrency:    'ILS'
};
```

Values saved in Settings still override these, so Option B is a *default*, not a lock-in.

### 7.4 Before you publish a fork with real URLs

Worth repeating from §6, because a fork makes it concrete:

- **A public repo publishes your webhook URLs.** Anyone who reads the page source can POST to them,
  and every call spends *your* OpenAI and SerpAPI budget. Rate-limit on the n8n side, or keep the
  URLs in Settings (Option A) rather than in the committed page.
- **The shared key is not a secret in the browser.** `x-ledger-key` is sent from client-side JS, so
  it is readable by anyone loading the page. It deters idle scanning, nothing more. For a genuinely
  public deployment, put a small server-side proxy in front of n8n and let it hold the real secret.
- **Tighten CORS.** Both webhooks ship with `allowedOrigins: *`. Once you know your Pages URL,
  narrow it to that origin.
