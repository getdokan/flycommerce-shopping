# Calling a store over HTTP

Use this when you cannot add the store's MCP server as a connector. It is the same server, called with one JSON-RPC POST per request. There is no session to open and no sign-in.

## The request

```bash
curl -s "{base}/api/v1/agent/mcp" \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"TOOL","arguments":{...}}}'
```

- Send one request per POST. Batches (a JSON array) are refused.
- The answer is in `result.content[0].text`, which is itself a JSON string. Parse it a second time.
- `result.isError: true` means the tool refused; the text says why.
- A dropped connection with no answer: retry once.
- An HTTP error (such as 429 for too many requests) or an `error` object instead of `result` means the call itself was refused. Do not retry in a loop; wait or tell the shopper.
- `tools/list` (no `params`) returns every tool with its input schema.

## Examples

Search:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_catalog","arguments":{"query":"red mug","limit":5}}}
```

Returns `{"products":[{"id","title","url","price":{"min","max","currency"},"in_stock","sold_by", ...}]}`. Leave out `query` to browse.

Open a product:

```json
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_product","arguments":{"id":"PRODUCT_ID_OR_SLUG"}}}
```

Returns the product with `items`: each has an `item_id`, its `options` (such as `{"Color":"Red"}`), `price` and `in_stock`.

Read policies:

```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"search_shop_policies_and_faqs","arguments":{}}}
```

Returns `{"policies":[{"name","url","text"}],"shipping":{"only","except"},"return_window_days"}` with every policy. A `query` filters by keyword but misses near matches, so prefer reading them all.

Build a cart:

```json
{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"update_cart","arguments":{"lines":[{"item_id":"ITEM_ID","quantity":1}]}}}
```

Returns `cart_id`, `lines`, `subtotal`, `currency` and `checkout_url`. To change the cart, send `cart_id` with the new `lines`. Give the shopper `checkout_url`.
