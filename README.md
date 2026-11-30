# Team_A5 — BA305 Term Project

Predicting whether an adult earns over $50K from 1994 Census data (UCI Adult), and choosing a cost-based cutoff for a tax-prep firm flagging likely high earners at client intake.

## Final notebook
**[Combined_Final.ipynb](Combined_Final.ipynb)** is the final, complete notebook: the descriptive and predictive questions in one file, with all outputs saved.

**How to run:** open it in Colab with the button at the top of the notebook, then Runtime → Restart session and run all. A full run takes about an hour because of the grid searches. Random seeds are fixed, so results reproduce.

## Notebook sections
| Section | Contents | Author |
|---|---|---|
| 1 | Loading and investigating data | Lydia Pelton |
| 2 | Cleaning and encoding | Lydia Pelton |
| 3 | Descriptive analysis | Julio Fuentes |
| 4 | Train/test split and leakage check | Lydia Pelton |
| 5 | Outliers, baseline and missing-value test | Lydia Pelton |
| 6 | Six models: tuning | Lydia Pelton |
| 7 | Final comparison and test (all features) | Lydia Pelton |
| 8 | Fairness and errors (full model, cutoff 0.50) | Lydia Pelton |
| 9 | Application: intake-only model and cost cutoff | Lydia Pelton |
| 10 | Data composition and report figures | Kavia Mallik |
| 11 | Robustness checks: capital gains and the gender gap | Kavia Mallik |

## Data frames at each cleaning stage
| Name | Step | Shape |
|---|---|---|
| `ogdf` | original data (features + income) | 48,842 × 15 |
| `df_no_na` | dropped rows with blank workclass, occupation or native-country | 47,621 × 15 |
| `df_50k_fix` | removed the trailing "." from income labels | |
| `df_q_fix` | converted "?" to missing and dropped those rows | 45,222 × 15 |
| `dfbinaryinc` | income coded 0/1 (starting point for the descriptive analysis) | 45,222 × 15 |
| `df_no_catedu` | dropped the text education column, kept education-num | 45,222 × 14 |
| `df_country` | native-country grouped into US / Other | 45,222 × 14 |
| `encodeddf` | one-hot encoded the text columns | 45,222 × 43 |
| `dfclean` | dropped fnlwgt, the final modeling data | 45,222 × 42 |

## AI use
Code cells written or debugged with AI help are labeled `# AI-assisted (Claude)` or `# AI-assisted (ChatGPT)`. Details are in the report's AI appendix.
