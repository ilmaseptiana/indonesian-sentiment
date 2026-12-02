# README

# Indonesian Sentiment Annotation: Human vs. AI Labels

A small human-in-the-loop project: how closely does a chatbot agree with my labels on Indonesian comments, and does a written annotation guideline in the prompt help?

- **Data:** 100 Indonesian comments from NusaX-senti, labeled Positive, Negative, Neutral, or Mixed
- **Chatbot tested:** Gemini (Auto), 2 December 2026, with and without the guideline in the prompt
- **Scope:** practice project on a small dataset. It shows a method and its reasoning, not a general finding about AI.

How each method compares

![How each method compares](https://app.notion.comresults/results_ladder.png)

How each method compares

## Key results

| Measure | Result |
| --- | --- |
| My consistency, day 1 vs. day 2 (re-labeled blind a few days later) | 99% agreement, Cohen’s kappa 0.99 |
| Random guess / always predicting the most common label | 25% / 37% |
| Baseline model (TF-IDF + logistic regression, 3-fold cross-validation) | 64% (macro F1 0.48) |
| Gemini without guideline | 85% (macro F1 0.77, kappa 0.78) |
| Gemini with guideline | 93% (macro F1 0.85, kappa 0.90) |
| Same comparison on the 62 comments not used to write the rules | 85% without, 95% with the guideline |

Agreement is measured against my reference labels: the day 1 labels, with two corrections from the review (comments 72 and 24).

## What I found

1. **Most plain errors were Neutral comments.** Without the guideline, 11 of Gemini’s 15 errors were advertisements, news, and plain facts that it labeled Positive or Negative.
2. **The guideline mainly helped there.** Errors on Neutral comments fell from 11 to 4. The guideline fixed 10 comments in total.
3. **Rules can also hurt.** The guideline made 2 comments worse: one rule about warnings was too broad (medical information read as criticism), and playful remarks were not covered. Both are listed as proposed changes for a v3 that has not been tested.
4. **The baseline misses context.** It predicted Negative for 65 of 100 comments, found none of the 4 Mixed comments, and gave both sentences the same label in 4 of 4 “same words, different meaning” pairs.
5. **Mixed is too rare to judge.** Only 4 comments are Mixed, and 3 of them are borderline, so no conclusion about Mixed is possible.

## Method

1. Sample 100 comments (up to 150 characters) from the NusaX-senti Indonesian training split. The dataset’s own labels were hidden while labeling.
2. Label every comment (day 1) and re-label blind a few days later (day 2).
3. Write an annotation guideline, review the hard cases, and review the 36 comments where a baseline model disagreed with my labels.
4. Run Gemini on all 100 comments in batches of 10: once with labels only, once with a compact 10-rule version of the guideline at the top of the prompt.
5. Compare both runs with the reference labels, then review the 7 comments that were still wrong with the guideline.

## Running the notebook

Install the packages in `requirements.txt` and open `notebooks/llm_eval_pipeline.ipynb`. The notebook reads `id_labeled.xlsx` from its working folder. The Gemini answers were pasted in manually, so running the notebook from the top does not recreate them. Load `data/comments_with_ai.csv` to see the table with all answers.

## Limitations

- Small dataset (100 comments), one annotator, one language, one chatbot, and one run. A difference of a few comments can be chance.
- The guideline was written from 38 of the 100 comments, so its result may be optimistic. This is why the 62 untouched comments are reported separately.
- Day 2 labels came from the same person on mostly clear-cut comments, so 99% consistency says little about the hard cases.
- Each Gemini condition was run in one chat session, so the chatbot could see earlier batches in that session.
- Some source comments are not opinions (advertisements, news-style statements).

## Data

The comments come from [NusaX-senti](https://huggingface.co/datasets/indonlp/NusaX-senti) (IndoNLP), Indonesian training split, licensed CC BY-SA 4.0. The data files keep the comments as they appear in the dataset, which includes a few common first names. My labels and derived files are shared under the same license.

## Transparency

The code was written with AI assistance. The labels, the guideline, the hard-case decisions, and the conclusions are my own.