---
license: mit
language:
- en
base_model:
- allenai/tk-instruct-base-def-pos
pipeline_tag: text-generation
tags:
- Aspect Relevance (AR)
- Sentiment Factuality (SF)
- Opinion Faithfulness (OF)
- Aspect Opinion Sentiment (AOS) triplets
- sentiment-analysis
- opinion-mining
- aspect-sentiment
library_name: transformers
---

# Aspect–Opinion–Sentiment triplet extraction

**[OpinioRAG: Towards Generating User-Centric Opinion Highlights from Large-scale Online Reviews](https://openreview.net/forum?id=R94bCTckhV)**<br>
Mir Tafseer Nayeem and Davood Rafiei · University of Alberta · COLM 2025

[Project website](https://tafseer-nayeem.github.io/OpinioRAG/) · [GitHub](https://github.com/tafseer-nayeem/OpinioRAG) · [OpinioBank](https://huggingface.co/datasets/tafseer-nayeem/OpinioBank) · [AOS model](https://huggingface.co/tafseer-nayeem/aspect-opinion-sentiment_AOS-triplet) · [Colab](https://colab.research.google.com/drive/1mjEu3Iic81yWfMXwC1pklGmcdJWSGgEN)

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

## Inference

The checkpoint uses an instruction followed by a single example. The output is generated text.

```python
from transformers import AutoTokenizer, AutoModelForSeq2SeqLM

model_name = "tafseer-nayeem/aspect-opinion-sentiment_AOS-triplet"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForSeq2SeqLM.from_pretrained(model_name)

instruction = (
    "Definition: The output will be the aspects (both implicit and explicit), "
    "the corresponding opinion/describing terms, and the sentiment polarity (positive, negative, neutral). "
    "Use the format aspect:opinion:sentiment. \n\n"
    "Example 1-\n"
    "input: Free Wi-Fi throughout the hotel\n"
    "output: wi-fi:free:positive\n\n"
    "Now complete the following example-\ninput: "
)

text = "The gym is outdated and the rooms are dirty."
inputs = tokenizer([instruction + text + " \noutput:"], return_tensors="pt")
outputs = model.generate(inputs.input_ids, max_new_tokens=250)
decoded = tokenizer.decode(outputs[0], skip_special_tokens=True)
print(decoded)
```

Sentiment labels are positive, negative or neutral. The examples focus on hospitality reviews; check extraction quality before applying the model to another domain.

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
