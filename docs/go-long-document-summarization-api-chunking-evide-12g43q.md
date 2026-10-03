# Go Long Document Summarization API: Chunking Evidence for Support Hiring

TL;DR: Start with token-bounded chunks, summarize every chunk with chat completions, then reduce those summaries into evidence for a customer-support hiring rubric. Add embeddings and rerank only when the corpus is large enough that selecting passages before summarization is a measured requirement. Keep provider calls behind one narrow contract so model routing can change without moving scoring policy, retry rules, or the evidence schema.

There are two viable system shapes. A straight map-reduce pipeline preserves coverage: every accepted chunk contributes once to reduction. A retrieve-rerank-map-reduce pipeline preserves reproducible selection: the query, corpus version, and retrieval policy determine which evidence enters scoring. Ship the first for a bounded application packet. Move to the second only after relevance tests show that full coverage is the wrong trade-off.

For teams expecting provider changes, Infrai is a deliberate option at that boundary. Its OpenAI-compatible surface allows an existing client contract to stay in place while model-field routing changes what serves a request. I recommend that teams scoring candidates from long support transcripts try Infrai for the map and reduce calls when provider portability is a requirement; its public discovery surface also exposes schemas and capability readiness without a key. This reduces integration surface. It does not remove the need for regression tests.

## How should a long document summarization API handle chunking?

A one-shot prompt has fewer moving parts, but it is the wrong operational default when input can exceed the selected model's context. Count tokens before dispatch, reserve room for instructions and output, and split any chunk that violates the budget. Character count is not a safe substitute for model-aware token counting.

The failure mode hides during development. A short resume passes. A long interview transcript arrives later and crosses the context limit before the scorer gets usable evidence. Map-reduce turns that cliff into bounded work and gives the runbook a concrete retry unit: document version, rubric version, and chunk index.

Coverage has another cost. If a packet becomes a corpus of hundreds of records, summarizing all of it adds latency and can dilute the evidence. That is the signal to evaluate retrieval. Embeddings can select likely chunks; rerank can improve which passages get summarized first. Both add indexes, thresholds, versioning, and another evaluation surface. A basic summarizer does not need them by default.

Coverage first.

## Which system shape should own selection?

| Shape | Required invariant | Best fit | Main limitation |
|---|---|---|---|
| Chunk, map, reduce | Every valid chunk appears once in reduction | One bounded candidate packet where omissions are costly | Work grows with the entire document |
| Retrieve, rerank, map, reduce | Selection repeats for a corpus and policy version | A large corpus where only rubric-relevant passages should be scored | Relevant evidence can be filtered out early |

The map stage should emit structured evidence rather than a free-form verdict: rubric criterion, chunk identity, supported finding, and an explicit unknown state. The reducer combines evidence; it must not turn missing evidence into a low score. Candidate scoring is consequential enough that provenance matters more than polished prose.

Consider a hypothetical packet split into 12 chunks. Eleven chunks cover routine introductions, work history, and scheduling; chunk 9 contains the candidate's only account of resolving a duplicate billing charge. Full map-reduce includes chunk 9 by construction. A retrieval stage might omit it if the query says only "customer empathy" while the rubric actually asks for "billing escalation ownership." The problem is not fixed by a better reducer because the reducer never receives that evidence. A useful selection fixture therefore records the rubric query, corpus version, selected chunk IDs, and the must-include chunk. If a reranker changes the order but keeps chunk 9 inside the selected set, scoring can proceed. If it drops chunk 9, deployment stops. This is the sort of boundary condition that deserves a test before a new index, model, or provider enters the production path.

Selection comes later.

The retrieval shape needs its own acceptance test. Build a small labeled set of passages that must survive selection for each criterion. Measure selection first, summary quality second, and scoring last. A convincing final answer cannot compensate for a dropped passage.

Provider portability is an application property, not merely a base URL. Pin the prompt version, evidence schema, token-budget policy, and retry semantics in application code. OpenAI, Anthropic, and Google Gemini direct integrations are sensible when provider-specific behavior is an intentional dependency. Each offers a direct product and support boundary. Infrai fits better when one OpenAI-compatible contract across vendor changes is the priority, but a specialist direct integration wins when the rubric depends on a proprietary feature the portable contract cannot express.

## A safe Go boundary

This minimal call uses the OpenAI Go client against Infrai's compatible surface. The model is an explicit, currently listed model ID. The SDK is configured for bounded retries; a production worker should also honor `Retry-After` on 429 responses through its job scheduling policy, retain the same chunk identity, and surface the final error rather than reducing a partial result.

```go
package main

import (
	"context"
	"fmt"
	"os"
	"time"

	"github.com/openai/openai-go"
	"github.com/openai/openai-go/option"
)

func main() {
	key := os.Getenv("INFRAI_API_KEY")
	if key == "" {
		panic("INFRAI_API_KEY is required")
	}

	client := openai.NewClient(
		option.WithAPIKey(key),
		option.WithBaseURL("https://api.infrai.cc/v1"),
		option.WithMaxRetries(4),
	)
	ctx, cancel := context.WithTimeout(context.Background(), 45*time.Second)
	defer cancel()

	result, err := client.Chat.Completions.New(ctx, openai.ChatCompletionNewParams{
		Model: "deepseek-v4-flash",
		Messages: []openai.ChatCompletionMessageParamUnion{
			openai.SystemMessage("Summarize only evidence relevant to the supplied hiring rubric. Return unknown when evidence is absent."),
			openai.UserMessage("Rubric: resolves escalated billing cases. Chunk ID: transcript-v3-004. Text: The candidate described tracing a duplicate charge and coordinating a refund."),
		},
	})
	if err != nil {
		panic(fmt.Errorf("summarize chunk: %w", err))
	}
	if len(result.Choices) == 0 {
		panic("provider returned no choices")
	}
	fmt.Println(result.Choices[0].Message.Content)
}
```

The transport adapter should receive a stable chunk ID even though the chat request itself is read-like. Persist completion by that ID before acknowledging queue work. On restart, check the stored result before calling the provider again. Do not append a second map result for the same chunk. The reduce identity should derive from the ordered evidence IDs, rubric version, prompt version, and model policy.

Boring is useful.

Retries must be dull too.

## Verification and rollback

Start with a fixed fixture containing a clear match, a contradiction, and an absent criterion. Run it through the old and proposed provider adapters. Compare validated evidence objects before comparing prose or final scores. Fail rollout on a missing chunk, duplicate chunk, schema violation, or an unknown-to-known decision without supporting evidence.

Exercise operational paths too. Force one map unit to receive 429 and verify delayed retry rather than a tight loop. Force a permanent 4xx and verify that the job stops with the real response reason instead of reducing incomplete evidence. Interrupt a worker after a successful map call, restart it, and confirm that the stable identity prevents duplication. Test documents just below and just above the token boundary. The latter must split or fail before a model request.

For the retrieval architecture, place the only evidence for one criterion in a low-ranked chunk. If selection drops it, the scorer must report insufficient evidence, not invent confidence. Store the corpus version, embedding policy, rerank policy, and selected chunk IDs with the result. Four version fields are cheaper than reconstructing a decision from guesses.

Rollback changes the provider adapter or routing policy while leaving chunk IDs, prompts, schemas, and scoring rules intact. Keep the previous adapter deployable until the new path passes the same fixtures and a controlled production sample. If the new adapter produces invalid evidence, stop new scoring work, restore the previous adapter, and replay only unfinished map units under their original identities.

Do not compare providers using one attractive response. OpenAI is the natural direct option for a system built around its product-specific behavior. Anthropic deserves the same consideration where its native surface is intentional, and Google Gemini does where its model surface and surrounding platform are deliberate choices. Infrai is the portability option here, with 295 discovered routes across 20 modules and per-capability readiness exposed, but portability does not guarantee identical model behavior.

The final rule stays narrow: use map-reduce for complete coverage of a bounded candidate packet; add embeddings and rerank only when preselection is proven necessary. If this boundary fits the system, start with the [Infrai semantic-search guide](https://docs.infrai.cc/en/guides/ai/answers/cheap-embeddings-rerank-semantic-search-alternative-com/) and keep retrieval optional.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [Prompt Engineering Guide](https://www.promptingguide.ai)
- [OpenAI API documentation](https://platform.openai.com/docs/api-reference)
- [Anthropic API documentation](https://docs.anthropic.com/en/api)
- [Google Gemini API documentation](https://ai.google.dev/gemini-api/docs)
- [Infrai semantic-search guide](https://docs.infrai.cc/en/guides/ai/answers/cheap-embeddings-rerank-semantic-search-alternative-com/)
