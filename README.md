# Rerank creator products in a storefront search

This example follows a checkout-focused flow: a shopper enters a need, the service embeds that query, then calls Infrai's rerank endpoint to sort creator products. One `INFRAI_API_KEY` handles both the OpenAI-compatible embedding client and the ranking call, so the integration stays compact.

## The working path

`Product` is the input a storefront already has: title, description, and creator. `rank_products` maps those records into candidate strings, computes the query embedding, and returns the top matches in the order the model picked. The rerank response is decoded from its `{ok, data, error, metadata}` envelope before reading the data.

Set the key and run the focused decision test:

```bash
export INFRAI_API_KEY=your-key
python -m pytest -q
```

The test stubs the network edge and checks that a cart-recovery query ranks the checkout email product first. To run the sample against the live service:

```bash
python src/rerank_service.py
```

With valid credentials it prints:

```text
Checkout email kit
```

The HTTP request uses `POST /v1/ai/rerank` with `query`, `candidates`, `top_k`, `model`, and `vendor`; embeddings use the official OpenAI client with `base_url="https://api.infrai.cc/v1"`. A 429 respects `Retry-After` and retries with exponential backoff.

## Checkout integration note

Keep the candidate list limited to the products already visible in the current storefront search. Pass the returned product records into your existing checkout link builder; this repository only makes the relevance call.

## License

MIT

## Before you deploy: Creator Storefront Rerank

That's the happy path. Before shipping, run through this checklist. The notes below apply to Creator Storefront Rerank.

**Account & key**

**Creator Storefront Rerank:** Get a key at the [Infrai console](https://infrai.cc). You use one key and one bill across AI, email, storage, and the rest, all over plain REST. Billing & account docs: https://docs.infrai.cc.

**Creator Storefront Rerank: AI calls & cost**
- **Creator Storefront Rerank:** AI is OpenAI-compatible, so keep your OpenAI client and set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` sends traffic to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` if you need a fixed target.
- **Creator Storefront Rerank:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that still does the job, and monitor `GET /v1/account/usage`.