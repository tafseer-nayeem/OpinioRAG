# OpinioBank

[OpinioRAG](../README.md) · [Dataset on Hugging Face](https://huggingface.co/datasets/tafseer-nayeem/OpinioBank) · [Published examples](../examples/) · [Citation](../README.md#citation)

OpinioBank connects guest reviews to expert highlights for 500 venues. The query is the link between them: it identifies which part of the guest experience a reader wants to understand.

## Access

Use the [dataset viewer](https://huggingface.co/datasets/tafseer-nayeem/OpinioBank/viewer/default/test) to inspect records. For programmatic access, the dataset ID is `tafseer-nayeem/OpinioBank` and the split is `test`.

## Record structure

Each record represents a venue. The expert review maps queries to short highlights under `pros` and `cons`. The user reviews supply the evidence for retrieval.

Illustrative schema with synthetic values, shortened to one review:

```json
{
  "entity_id": 1,
  "entity_name": "Example Hotel",
  "expert_review": {
    "pros": {"location": "A short walk from the station."},
    "cons": {"pool size": "The pool is small."}
  },
  "user_reviews": [
    {
      "review_id": 1,
      "text": "We walked from the station. The pool felt small.",
      "rating": 4,
      "helpful_votes": 2,
      "publication_date": "2022-03-24",
      "user_review_posted": 10,
      "user_cities_visited": 9,
      "user_helpful_votes": 12
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `entity_id`, `entity_name` | Venue identifier and display name |
| `expert_review.pros`, `expert_review.cons` | Query-to-highlight mappings grouped by polarity |
| `review_id`, `text` | Review identifier and guest account |
| `rating`, `helpful_votes`, `publication_date` | Star rating, votes on this review and date of publication |
| `user_review_posted`, `user_cities_visited`, `user_helpful_votes` | Reviewer activity: reviews posted, cities visited and cumulative helpful votes |

## How the annotations were created

1. Link Oyster expert reviews to TripAdvisor venues using addresses and postal codes.
2. Assign a topic to each expert highlight. A general query such as *room* can be refined to *room coffeemakers* when the detail matters.
3. Check that the query terms occur in the guest reviews. Remove queries without a match and their corresponding expert highlights.

A query match establishes that the topic appears in the evidence. A separate comparison is needed to determine whether guests and the expert agree.

## Dataset statistics

| Measure | Value |
| --- | ---: |
| Evaluation split | 500 venues |
| Annotated queries | 5,975 |
| Distinct queries | 1,456 |
| Mean reviews per venue | ~1,500 |
| Mean sentences per venue | ~10,500 |
| Mean / maximum tokens per venue | ~207K / ~975K |
| Mean expert highlights | 11.95 (8.30 pros, 3.65 cons) |
| Mean / maximum expert summary tokens | 103.53 / 190 |

| Query length | One word | Two words | Three words | Four or more |
| --- | ---: | ---: | ---: | ---: |
| Annotations | 1,721 | 3,441 | 640 | 173 |

[Table 6](https://arxiv.org/pdf/2509.00285#page=23) reports the statistics. Hotels and resorts account for 88% of venues, restaurants 10% and casinos 2%. [Explore the country and region breakdown](https://tafseer-nayeem.github.io/OpinioRAG/#dataset).

## Responsible use

The authors collected public reviews and removed identifying metadata such as usernames. Free text may still contain personal details or inappropriate language. Avoid redistributing identifiable excerpts. Reviewer activity describes participation, not the accuracy of an opinion.

OpinioBank is an English **test split for evaluation and benchmarking**. The release is restricted to non-commercial research under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Evaluation ideas

- **Retrieval:** For a query such as *shuttle service*, do the retrieved sentences name the destinations a traveler needs?
- **Summarization:** Does the highlight preserve specific details while respecting the requested length and polarity?
- **Verification:** Does the generated opinion agree with the [retrieved evidence](../Model/README.md), even when the expert describes a different experience?

For comparable experiments, keep the expert highlight as a reference and retrieve from the guest reviews.

