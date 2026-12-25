# Shopify's Jan 15, 2027 AI Shopping Cutoff (Field Notes & `curl` Tests)

I audited a handful of big Shopify Plus stores ahead of Shopify's **January 15, 2027** shutdown of the Knowledge Base app and legacy `/api/mcp` policy tool. Most of them are quietly failing checks that ChatGPT Shopping and Google AI Mode use to render product cards:

- **allbirds.com (57/100):** `ask_business` works, but a single shoe page fires **79 duplicate `@type: "Product"` JSON-LD blocks** and omits both `OfferShippingDetails` and `MerchantReturnPolicy`.
- **gymshark.com (43/100):** Missing shipping/return schema on product pages plus an incomplete native checkout policy gate.

If billion-dollar DTC teams are missing this, smaller stores definitely are. Below are the exact gotchas catching people off guard before Jan 15—and the `curl` test to check your own store in 10 seconds.

*(Got tired of running 10 manual probes per store, so I wrapped all of them into a free read-only web checker here: **[agentlint.auditpane.dpdns.org](https://agentlint.auditpane.dpdns.org/)**. Zero Shopify login required.)*

## 4 Shopify Gotchas Catching Devs Off Guard

1. **The old `/api/mcp` tool lies to you.** Shopify's deprecated `search_shop_policies_and_faqs` doesn't actually read your new Admin Knowledge Base facts—so testing against `/api/mcp` gives false confidence before it shuts off on Jan 15, 2027.
2. **Every storefront-scanned fact starts unpublished.** When Shopify moved Knowledge Base into `Sales channels → Agentic → Knowledge base` on Oct 26, 2026, scanned facts landed in `suggested_*` / draft state. `ask_business` completely skips unpublished facts.
3. **Stores over 1,000 facts were skipped.** If your legacy Knowledge Base app held more than 1,000 facts, Shopify did **not** transfer them. You have until Jan 15, 2027 to re-enter the ones that matter (returns, shipping cutoffs, cancellations).
4. **Custom policy pages break AI checkout.** Putting returns, privacy, or terms on `/pages/returns` or a JS-rendered help widget instead of native `Settings → Policies` (`/policies/refund-policy`, `/policies/privacy-policy`, `/policies/terms-of-service`) leaves non-JS agents empty-handed.

## Test Your Own Store Right Now (`curl`)

Swap `yourstore.com` for your live domain to hit Shopify's new UCP Ask MCP endpoint (`/api/ucp/mcp`):

~~~bash
curl -s -X POST "https://yourstore.com/api/ucp/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "ask_business",
      "arguments": {
        "meta": {
          "ucp-agent": {
            "profile": "https://shopify.dev/ucp/agent-profiles/examples/draft/ask.json"
          }
        },
        "ask": {
          "query": "What is your return window, return shipping cost, and standard delivery time?"
        }
      }
    }
  }'
~~~

Check `result.structuredContent.answer.plain` in the JSON output:
- **Good:** A concrete answer citing exact days and costs (e.g., *"30 days from delivery, free return shipping"*).
- **Broken:** `ask_unavailable`, a WAF/bot-challenge HTML page, or a vague *"I don't have information about..."* reply.

## Fast Pre-Jan-15 Audit List

- Check `https://yourstore.com/.well-known/ucp` returns `200 OK` on your main domain (no cross-host redirect).
- Open `Sales channels → Agentic → Knowledge base` and publish verified drafts (kill outdated BFCM/promo dates).
- Confirm native plain text lives at `/policies/refund-policy`, `/policies/shipping-policy`, `/policies/privacy-policy`, and `/policies/terms-of-service`.
- State **when** your return clock starts (*"30 days from delivery"*, not just *"30-day returns"*).
- Inspect a live product page for duplicate `@type: "Product"` JSON-LD blocks (review apps like Judge.me, Loox, and Yotpo often collide with themes) and verify `OfferShippingDetails`, `MerchantReturnPolicy`, and `gtin` match `/products.json`.
- Make sure `/robots.txt` isn't blocking `OAI-SearchBot`, `ChatGPT-User`, or `PerplexityBot`.

## Don't Want to Run All 10 Checks by Hand?

- **Run a 5-second live store audit (free, read-only):** https://agentlint.auditpane.dpdns.org/
- **Full Jan 15, 2027 migration breakdown:** https://agentlint.auditpane.dpdns.org/shopify-ucp-checklist

Found a weird headless Shopify edge case or a different `ask_business` error code? Open an Issue here and I'll add it to the notes.
