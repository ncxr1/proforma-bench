# ProForma-Bench v1.0

ProForma-Bench measures how well language models handle pro forma corporate finance and
personal finance calculations. Every question has one numeric answer that is checked
against a fixed answer key. There is no judge model and no partial credit.

## Results

Official set: 1,899 questions plus 3,413 follow-ups, which makes 5,312 scored answers. A score is the share of those 5,312 answers that are right.

| Model | Right | Score |
|---|---|---|
| [Digby Dart 1](https://cql.ca/digby-dart-1) | 3,259 / 5,312 | **61.4%** |
| [DeepSeek V4.1 Flash 1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | — | in progress |
| [Muse Glimmer 1.5](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | — | in progress |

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

## Acknowledgements

Thanks to [Canada Quant Labs](https://cql.ca) (CQL) for the API credits used to run these models. CQL did not request or sponsor this benchmark and is not involved in it.

The filings questions are built on pages from [FinQA](https://github.com/czyssrs/FinQA) (Chen et al., 2021) and [ConvFinQA](https://github.com/czyssrs/ConvFinQA) (Chen et al., 2022), both released under the MIT License. Their authors are not involved in this benchmark.
