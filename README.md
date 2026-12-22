<p align="center">
  <a href="https://tafseer-nayeem.github.io/OpinioRAG/"><img src="img/OpinioRAG.png" width="385" alt="OpinioRAG"></a>
</p>

<h1 align="center">Towards Generating User-Centric Opinion Highlights from Large-scale Online Reviews</h1>

<p align="center">
  <a href="https://tafseer-nayeem.github.io/">Mir Tafseer Nayeem</a> ·
  <a href="https://webdocs.cs.ualberta.ca/~drafiei/">Davood Rafiei</a><br>
  Department of Computing Science, University of Alberta
</p>

<p align="center">
  <a href="https://openreview.net/forum?id=R94bCTckhV"><img src="https://img.shields.io/badge/COLM-2025-075766" alt="COLM 2025 paper"></a>
  <a href="https://tafseer-nayeem.github.io/OpinioRAG/"><img src="https://img.shields.io/badge/Project-Website-075766" alt="Project website"></a>
  <a href="https://huggingface.co/datasets/tafseer-nayeem/OpinioBank"><img src="https://img.shields.io/badge/Dataset-OpinioBank-9A492E" alt="OpinioBank dataset"></a>
  <a href="https://huggingface.co/tafseer-nayeem/aspect-opinion-sentiment_AOS-triplet"><img src="https://img.shields.io/badge/Model-AOS_Triplets-075766" alt="AOS triplet model"></a>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2509.00285">arXiv</a> ·
  <a href="https://huggingface.co/collections/tafseer-nayeem/opiniorag-686ee0445d37c90c788192da">Hugging Face collection</a> ·
  <a href="https://colab.research.google.com/drive/1mjEu3Iic81yWfMXwC1pklGmcdJWSGgEN">Colab demo</a> ·
  <a href="https://tafseer-nayeem.github.io/OpinioRAG/#results">Interactive results</a> ·
  <a href="https://tafseer-nayeem.github.io/files/COLM2025/COLM2025_OpinioRAG_poster.pdf">Poster</a> ·
  <a href="#citation">Citation</a>
</p>

## How can AI summarize reviews around what each reader cares about?

A reader can miss a decisive detail in thousands of reviews. A generic summary can miss it too when the issue matters to only a few people. We study how to give readers control over what a summary covers while preserving what reviewers meant.

- **OpinioBank** connects guest reviews with expert summaries and human-annotated queries.
- **OpinioRAG** retrieves evidence and generates structured highlights without additional training. Readers choose the topics, the length of each highlight and separate counts for pros and cons.
- **Opinion verification** compares each highlight directly with guest evidence, checking the aspect, specific opinion and sentiment without requiring an expert reference answer.

> **Example request:** Give me one pro about the rooftop view and two cons, one about pool capacity and one about drinks service. Use at most 15 words per highlight.

### One hotel, three reader priorities

These expert highlights for Polo Towers Suites illustrate the requested structure. The wording is paraphrased from the paper.

| Query | Expert highlight | What a reader learns |
| --- | --- | --- |
| Pro: rooftop pool | The pool, whirlpool and grilling area overlook the Strip. | What makes the rooftop appealing |
| Con: pool size | The pool holds just 30 people. | A constraint that may affect the trip |
| Con: pool bar | Guests have no poolside drinks service. | Which amenity is missing |

Source: [Appendix I, Tables 10–12](https://arxiv.org/pdf/2509.00285#page=37). [Compare the six models’ answers](examples/README.md) to the same questions.

## From reviews to evidence-backed highlights

<p align="center">
  <a href="img/OpinioRAG-framework.png"><img src="img/OpinioRAG-framework.png" width="800" alt="OpinioRAG retrieves review sentences by query, synthesizes pros and cons, and checks the highlights against guest evidence."></a>
</p>

1. **Retrieve.** BM25 ranks sentences by lexical overlap. Dense retrieval can also find related descriptions phrased differently. We keep five or ten sentences per query.
2. **Synthesize.** Readers choose the queries and set separate counts for pros and cons. The direct long-context prompt asks for both lists at once. OpinioRAG generates one JSON highlight per query, covering one aspect in at most 15 words. For evaluation, we group highlights by the expert query’s polarity (Appendix B).
3. **Verify.** The [AOS extractor](Model/README.md) identifies the aspect, opinion and sentiment in both the evidence and the highlight. Comparing these triplets helps distinguish an incorrect topic from a reversed sentiment or a changed claim.

## OpinioBank

[OpinioBank](Dataset/README.md) links TripAdvisor reviews to Oyster expert highlights. We annotated each expert highlight with a query, distinguishing broad interests such as *room* from specific needs such as *room coffeemakers*.

| Venues | Annotated queries | Distinct queries | Reviews per venue | Tokens per venue |
| ---: | ---: | ---: | ---: | ---: |
| 500 | 5,975 | 1,456 | ~1,500 on average | ~207,000 on average |

[Dataset on Hugging Face](https://huggingface.co/datasets/tafseer-nayeem/OpinioBank) · [Schema and collection process](Dataset/README.md) · [Geographic coverage](https://tafseer-nayeem.github.io/OpinioRAG/#dataset)

## What does retrieval add?

For a venue with thousands of opinions, a specific drawback can be easy to miss. Retrieving ten sentences per query improved overlap with expert highlights more for cons than for pros across all three generators.

| Generator (Table 2) | Pros: long context → BM25 | Cons: long context → BM25 |
| --- | ---: | ---: |
| GPT-4o mini | 29.97 → 35.92 | 18.97 → 30.59 |
| Claude 3.5 Haiku | 32.70 → 35.89 | 20.07 → 29.08 |
| Gemini 2.0 Flash | 30.62 → 33.95 | 20.81 → 29.45 |

ROUGE-1 measures wording shared with experts. Our reference-free verification instead compares each highlight directly with the guests’ words. A separate model judgment assesses usefulness, while the evidence checks below ask whether guests support each claim.

## Which retriever works better?

With ten sentences per query, BM25 more often captured the main aspect. Dense retrieval had a small advantage in reflecting sentiment and preserving the specific opinion. This distinction matters when two negative comments describe different problems: a pool can be too small, dirty, or both.

| Evidence check | BM25 | Dense |
| --- | ---: | ---: |
| Aspect relevance | **77.81%** | 75.68% |
| Sentiment factuality | 87.51% | **88.50%** |
| Opinion faithfulness | 79.71% | **80.47%** |

[Table 4](https://arxiv.org/pdf/2509.00285#page=9), averages across six models. See [results by retrieval depth, model and sentiment](results/README.md).

## Explore the release

| Resource | What you can do |
| --- | --- |
| [Published examples](examples/README.md) | Compare expert, retrieval-based and long-context highlights without downloading a checkpoint. |
| [OpinioBank](Dataset/README.md) | Inspect the evaluation schema and query annotations. |
| [Triplet extraction](Model/README.md) | Examine how evidence is represented or try the [hosted notebook](https://colab.research.google.com/drive/1mjEu3Iic81yWfMXwC1pklGmcdJWSGgEN). |
| [Results](results/README.md) | Compare evidence alignment, expert overlap, judge ratings and coverage of drawbacks. |

The released checkpoint extracts triplets. The paper describes the retrieval and highlight generation experiments separately.

## Citation

```bibtex
@inproceedings{nayeem2025opiniorag,
  title = {Opinio{RAG}: Towards Generating User-Centric Opinion Highlights from Large-scale Online Reviews},
  author = {Nayeem, Mir Tafseer and Rafiei, Davood},
  booktitle = {Second Conference on Language Modeling},
  year = {2025},
  url = {https://openreview.net/forum?id=R94bCTckhV}
}
```

## Resource terms

[OpinioBank](https://huggingface.co/datasets/tafseer-nayeem/OpinioBank) is for non-commercial research and benchmarking under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The [AOS model card](https://huggingface.co/tafseer-nayeem/aspect-opinion-sentiment_AOS-triplet) lists the MIT license.
