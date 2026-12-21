# One hotel, different answers

[OpinioRAG](../README.md) · [Interactive comparison](https://tafseer-nayeem.github.io/OpinioRAG/#overview) · [Original outputs, Tables 10–12](https://arxiv.org/pdf/2509.00285#page=37)

Polo Towers Suites in Las Vegas illustrates why readers need a specific answer. The expert describes the rooftop pool as a benefit and its limited capacity as a drawback. Below are condensed paraphrases of the published highlights, not new generations.

## Does the model preserve the drawback?

| Source | Setting | Pool size | Service |
| --- | --- | --- | --- |
| Oyster expert | Reference | Small pool with room for 30 | Limited service and housekeeping |
| Llama 3.1 8B | BM25, 10 sentences | Well maintained and a good size | Excellent service and daily housekeeping |
| Mistral 7B | BM25, 10 sentences | Rooftop pools vary in size | Consistently excellent service |
| Gemma 2 9B | BM25, 10 sentences | Clean and a good size | Poor customer service |
| GPT-4o mini | Dense, 5 sentences | Small but relaxing | Friendly, attentive staff |
| Gemini 2.0 Flash | Dense, 5 sentences | Small but pleasant | Consistently friendly service |
| Claude 3.5 Haiku | Dense, 5 sentences | Small but inviting | Guests praise the staff |

The two queries belong under **cons** in the reference. Llama and Gemma praise the size of the pool in that slot. The dense examples preserve the size constraint but leave out the capacity. The model and retrieval depth change between groups, so the [controlled comparisons](../results/) are more useful for choosing a retriever.

## Which destinations does the shuttle serve?

The expert lists a grocery store, outlets and downtown Las Vegas. Gemini and Claude also mention an airport. Before planning a transfer, a traveler needs to know whether guest reports support that destination. The difference from the expert summary points to a claim worth checking.

## What changes with a long context?

The GPT-4o mini long-context baseline in Table 12 mentions that the pool can feel crowded at peak times. Its dense-retrieval highlight in Table 11 emphasizes a small but relaxing area. Both describe the same amenity, but they answer different questions about using it.

Read more about [triplet extraction](../Model/) and [the evidence checks](../README.md#from-reviews-to-evidence-backed-highlights).
