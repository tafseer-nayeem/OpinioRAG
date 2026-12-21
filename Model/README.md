# Aspect–Opinion–Sentiment extraction

[OpinioRAG](../README.md) · [Paper](https://openreview.net/forum?id=R94bCTckhV) · [Results](../results/)

The [AOS checkpoint](https://huggingface.co/tafseer-nayeem/aspect-opinion-sentiment_AOS-triplet) extracts **aspect, opinion and sentiment** from English text. OpinioRAG uses it on both retrieved sentences and generated highlights. A highlight can get the subject and tone right while changing the substance of the complaint.

## Three questions about one claim

Suppose the recurring guest complaint is that the pool is small. These illustrative contrasts show what each check looks for.

| Check | Candidate highlight | What changed? |
| --- | --- | --- |
| Aspect relevance | The rooms are small. | The complaint moved from the pool to the rooms. |
| Sentiment factuality | The pool is spacious. | The highlight turned criticism into praise. |
| Opinion faithfulness | The pool is dirty. | Both claims are negative, but size and cleanliness describe different problems. |

The verifier identifies the most frequent aspect, checks the prevailing sentiment for that aspect, then compares the meanings of opinions that share the same aspect and sentiment. These comparisons use the retrieved sentences directly, without requiring an expert summary.

## Reading the output

The model uses the format `aspect:opinion:sentiment`. One sentence can contain several opinions. The following examples summarize the [published model card](https://huggingface.co/tafseer-nayeem/aspect-opinion-sentiment_AOS-triplet).

| Review topic | Aspect | Opinion | Sentiment |
| --- | --- | --- | --- |
| Parking costs | parking | high fee | negative |
| Nearby subway lines | location | great | positive |
| A breakfast review | breakfast | free | positive |
| Same breakfast review | pastries | fresh | positive |
| Same breakfast review | coffee | good | positive |

The sequence-to-sequence model builds on [Tk-Instruct](https://huggingface.co/allenai/tk-instruct-base-def-pos). It can merge separate attributes or split one opinion into several triplets. For complex reviews, inspect the extraction alongside the original sentence.

[Open the hosted notebook](https://colab.research.google.com/drive/1mjEu3Iic81yWfMXwC1pklGmcdJWSGgEN) · [Study results](https://tafseer-nayeem.github.io/OpinioRAG/#verification)

The checkpoint is listed under the MIT license. [OpinioBank](../Dataset/) has separate terms.
