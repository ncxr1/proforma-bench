# ProForma-Bench v1.0

ProForma-Bench measures how well language models handle pro forma corporate finance and
personal finance calculations. Every question has one numeric answer that is checked
against a fixed answer key. There is no judge model and no partial credit.

v1.0 is built to separate small and mid-size models on multi-step finance work. Large frontier-class models are included for reference.

## Results

Official set: 1,899 questions plus 3,413 follow-ups, which makes 5,312 scored answers. A score is the share of those 5,312 answers that are right.

| Model | Size | Right | Score |
|---|---|---|---|
| [Digby Dart 1](https://cql.ca/digby-dart-1) | ~40B (est.)* | 3,259 / 5,312 | **61.4%** |
| [DeepSeek V4.1 Flash 1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | 552B MoE | — | in progress |
| [Muse Glimmer 1.5](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | 30B dense | — | in progress |

\* Not published. Estimated from its 37.26 GiB of FP8 weights, at one byte per weight.

## Results by category

A category's score is its right answers divided by all of its answers, follow-ups included.

| Category | Questions | Answers | Digby Dart 1 | DeepSeek V4.1 Flash 1214 | Muse Glimmer 1.5 |
|---|---|---|---|---|---|
| Reading filings | 349 | 1,082 | 92.4% | — | — |
| Personal finance | 300 | 780 | 72.7% | — | — |
| Deals & valuation | 600 | 1,800 | 46.7% | — | — |
| Debt & credit | 330 | 930 | 64.0% | — | — |
| Accounting & financial statements | 320 | 720 | 35.6% | — | — |

## About the benchmark

- **Size:** 1,899 questions. Most are followed by follow-up questions in the same
  conversation (3,413 in all), such as what-ifs that change one condition. Every follow-up is
  scored as its own answer, so the set holds **5,312 scored answers**.
- **What it asks:** pro forma deal work (LBO, merger, purchase price allocation and more),
  personal finance (loans, tax, retirement and more), and questions on real annual-report
  pages from FinQA and ConvFinQA.
- **Tools:** models can run Python up to 5 times for each answer.
- **Scoring:** one numeric answer per question, checked against a fixed key. Generated
  questions must be within 0.1%; filing questions within 1%. There is no judge model.
- **Fixed set:** every model gets the same questions in the same order.

## Limits

- **Served precision:** every model was run through CQL's API at the precision CQL serves it:
  Digby Dart 1 in FP8, DeepSeek V4.1 Flash 1214 in NVFP4 · W4A8, and Muse Glimmer 1.5 in
  NVFP4 + DFlash-2. Scores at full precision, or through another provider, may differ.
- **One run per model:** each score comes from a single pass over the set, so a second run
  could land a little higher or lower.
- **Little room at the top:** large models score above 90%, so v1.0 separates them poorly.
- **Public filing pages:** the FinQA and ConvFinQA pages have been public since 2021 and 2022,
  so models may have seen them in training. Pages with wrong upstream keys were removed, but
  others could still hold errors.
- **Re-asked questions:** 14 Digby Dart 1 questions were asked again after a fix to how the
  runner handles code written as tool-call text. The other models ran with the fix from the
  start.

## Acknowledgements

Thanks to [Canada Quant Labs](https://cql.ca) (CQL) for the API credits used to run these models. CQL did not request or sponsor this benchmark and is not involved in it.

The filings questions are built on pages from [FinQA](https://github.com/czyssrs/FinQA) (Chen et al., 2021) and [ConvFinQA](https://github.com/czyssrs/ConvFinQA) (Chen et al., 2022), both released under the MIT License. Their authors are not involved in this benchmark.
