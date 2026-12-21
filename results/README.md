# Reading the OpinioRAG results

[Paper](https://arxiv.org/pdf/2509.00285#page=8) · [Interactive chart for all 18 metrics](https://tafseer-nayeem.github.io/OpinioRAG/#results) · [Hotel examples](../examples/)

## When do the judge and the reference disagree?

For each model, we compare two ways of retrieving ten sentences per query. ROUGE-L measures overlap with the expert’s **cons**. GPT-4o evaluates **overall usefulness** on a five-point scale. Compare retrievers within a metric.

| Model | ROUGE-L · BM25 | ROUGE-L · Dense | Usefulness · BM25 | Usefulness · Dense |
| --- | ---: | ---: | ---: | ---: |
| GPT-4o-mini | 24.42 | 23.52 | 3.12 | 3.25 |
| Gemini-2.0-flash | 22.67 | 22.23 | 3.18 | 3.32 |
| Claude-3.5-haiku | 23.48 | 22.37 | 3.19 | 3.31 |
| Gemma-2-9B | 27.34 | 26.84 | 3.11 | 3.18 |
| Mistral-7B | 26.17 | 24.94 | 3.19 | 3.33 |
| Llama-3.1-8B | 25.79 | 24.54 | 3.19 | 3.25 |

[Tables 2 and 3](https://arxiv.org/pdf/2509.00285#page=8). All six models scored higher on overlap with the expert’s wording for drawbacks under BM25, yet the judge preferred dense retrieval for overall usefulness across all six. The two measures reward different qualities.

## What does retrieving more evidence change?

| Retriever | Sentences per query | Aspect relevance | Sentiment factuality | Opinion faithfulness |
| --- | ---: | ---: | ---: | ---: |
| BM25 | 5 | 76.88% | 87.86% | 77.35% |
| BM25 | 10 | **77.81%** | 87.51% | 79.71% |
| Dense | 5 | 75.15% | 87.58% | 77.94% |
| Dense | 10 | 75.68% | **88.50%** | **80.47%** |

[Table 4](https://arxiv.org/pdf/2509.00285#page=9), means across six models. Increasing retrieval depth improved opinion faithfulness for both retrievers. With BM25, sentiment factuality dipped slightly. More detail about an opinion and better recognition of its polarity do not always go hand in hand.

## How often do the models capture drawbacks?

| Model | Pros: true positive rate | Cons: true negative rate |
| --- | ---: | ---: |
| GPT-4o-mini | 87.61% | 55.34% |
| Gemini-2.0-flash | 81.97% | 57.14% |
| Claude-3.5-haiku | 83.97% | 56.27% |
| Gemma-2-9B | 88.36% | 55.99% |
| Mistral-7B | 92.48% | 46.41% |
| Llama-3.1-8B | 90.04% | 52.27% |

[Table 5](https://arxiv.org/pdf/2509.00285#page=9), dense retrieval with ten sentences per query. Mistral 7B had the strongest alignment with expert positives and the weakest alignment with expert negatives in this setting. A reader deciding whether to book may need precisely the drawback the model omitted.

For five-sentence reference and judge results, see [Tables 8 and 9](https://arxiv.org/pdf/2509.00285#page=24).
