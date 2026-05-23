# Regression Results Summary

This report summarizes the fitted models stored in `regression_models.ipynb`. For OLS models, statistical significance is assessed using the overall model `Prob (F-statistic)` at the unadjusted `p < .05` threshold. The significance of individual predictors is based on `P>|t|`; intercept terms are not interpreted as findings. For negative binomial prompt-count models, the saved notebook output reports a Cox-Snell pseudo-R-squared but does not report an overall F-test p-value.

These models provide an exploratory participant-level regression analysis relevant to RQ2. They do not yet include task type/complexity controls or mixed effects, so they only partially address the reviewer's request to control for participant traits and task-level variance.

## Demographic Categorization

Sparse demographic response options were collapsed before regression.

| Variable | Collapsed category | Original survey categories | Count |
|---|---|---|---:|
| Age | `18-34` | `18-24`, `25-34` | 308 |
| Age | `35-44` | `35-44` | 113 |
| Age | `45+` | `45-54`, `55-64`, `65 or older` | 32 |
| Gender | `Female` | `Female` | 142 |
| Gender | `Male` | `Male` | 310 |
| Gender | `Other / withheld` | `Non-binary/Third gender`, `Prefer not to say` | 2 |
| Education | `Below bachelor's` | `Less than high school`, `High school graduate or equivalent`, `Some college, no degree`, `Associate degree` | 31 |
| Education | `Bachelor's` | `Bachelor's degree` | 314 |
| Education | `Postgraduate` | `Master's degree`, `Doctorate` | 109 |
| Employment | `Full-time employed` | `Employed full-time` | 392 |
| Employment | `Other employed` | `Self-employed`, `Employed part-time` | 56 |
| Employment | `Not employed / other` | `Unemployed`, `Student`, `Prefer not to say` | 6 |

One participant had missing age data. For dummy-coded demographic models, the reference categories are `18-34`, `Female`, `Bachelor's`, and `Full-time employed`.

Prior tool usage frequency was encoded as an ordered numeric predictor:

| Original response | Numeric code |
|---|---:|
| `Never/This is going to be my first time` or `Occasionally (less than once a week)` | 1 |
| `Regularly (once a week or more)` | 2 |
| `Frequently (daily or almost daily)` | 3 |

## RQ2 Behavioral Models

The outcomes in this table concern behavior during the chat interaction. `R2` denotes OLS R-squared; for prompt-count negative binomial models, it denotes the reported pseudo-R-squared.

| Notebook analysis | Independent variables | Dependent variable | N | Model | R2 | Adjusted R2 | Overall model p-value | Significant overall? | Significant predictors (`p < .05`) |
|---|---|---|---:|---|---:|---:|---:|---|---|
| 1 | Age, gender, education, employment | Prompt count | 454 | Negative binomial GLM | `.0025`* | N/A | Not reported* | Not determined | None among substantive predictors |
| 2 | Age, gender, education, employment | Average prompt length | 453 | OLS | `.011` | `-.006` | `.744` | No | None |
| 3a | Age, gender, education, employment | Average unique words | 453 | OLS | `.018` | `-.000` | `.440` | No | None |
| 3b | Age, gender, education, employment | Average prompt similarity | 452 | OLS | `.065` | `.048` | `.000199` | Yes | Postgraduate: `b = .0956`, `p < .001` |
| 4 | Age, gender, education, employment | Average prompt typing duration | 453 | OLS | `.004` | `-.014` | `.984` | No | None |
| 5a | Age, gender, education, employment | Average prompt rating | 453 | OLS | `.036` | `.019` | `.0345` | Yes | Other employed: `b = -.1898`, `p = .002` |
| 6a | ChatGPT, search engine, virtual assistant usage frequency | Prompt count | 441 | Negative binomial GLM | `.0022`* | N/A | Not reported* | Not determined | None among substantive predictors |
| 6b | ChatGPT, search engine, virtual assistant usage frequency | Average prompt length | 441 | OLS | `.002` | `-.005` | `.867` | No | None |
| 6c | ChatGPT, search engine, virtual assistant usage frequency | Average unique words | 441 | OLS | `.008` | `.001` | `.325` | No | None |
| 6d | ChatGPT, search engine, virtual assistant usage frequency | Average prompt typing duration | 441 | OLS | `.004` | `-.003` | `.674` | No | None |
| 6e | ChatGPT, search engine, virtual assistant usage frequency | Average prompt rating | 441 | OLS | `.023` | `.016` | `.0186` | Yes | No individual usage predictor reached `p < .05` |
| 7a | ChatGPT, search engine, virtual assistant usage frequency | Prompt count | 441 | Negative binomial GLM | `.0022`* | N/A | Not reported* | Not determined | None among substantive predictors |
| 7b | ChatGPT, search engine, virtual assistant usage frequency | Average prompt length | 441 | OLS | `.002` | `-.005` | `.867` | No | None |
| 7c | ChatGPT, search engine, virtual assistant usage frequency | Average prompt rating | 441 | OLS | `.023` | `.016` | `.0186` | Yes | No individual usage predictor reached `p < .05` |
| 7d | ChatGPT, search engine, virtual assistant usage frequency | Average time to rate response | 441 | OLS | `.018` | `.011` | `.0476` | Yes | ChatGPT usage: `b = -12.7319`, `p = .039`; search engine usage: `b = 13.3555`, `p = .024` |
| 8a | Age, gender | Prompt count | 453 | Negative binomial GLM | `.0022`* | N/A | Not reported* | Not determined | None among substantive predictors |
| 8b | Age, gender | Average prompt length | 453 | OLS | `.006` | `-.003` | `.636` | No | None |
| 8c | Age, gender | Average prompt rating | 453 | OLS | `.011` | `.002` | `.283` | No | None |
| 8d | Age, gender | Average time to rate response | 453 | OLS | `.045` | `.036` | `.000370` | Yes | Age 35-44: `b = 24.2232`, `p = .010`; Other / withheld gender: `b = 188.7889`, `p = .002` |
| 9a | Education, employment | Prompt count | 454 | Negative binomial GLM | `.0002`* | N/A | Not reported* | Not determined | None among substantive predictors |
| 9b | Education, employment | Average prompt length | 454 | OLS | `.005` | `-.004` | `.726` | No | None |
| 9c | Education, employment | Average prompt rating | 454 | OLS | `.028` | `.019` | `.0136` | Yes | Other employed: `b = -.1977`, `p = .001` |
| 9d | Education, employment | Average time to rate response | 454 | OLS | `.035` | `.026` | `.00319` | Yes | Postgraduate: `b = -24.7216`, `p = .009` |

`*` Negative binomial GLM rows use Cox-Snell pseudo-R-squared rather than OLS R-squared. An F-statistic p-value is not applicable and is not present in the saved notebook summary.

Analysis 7 is labeled as topic familiarity in the notebook heading, but its implemented independent variables are the same three prior tool-usage frequency predictors used in Analysis 6. Its overlapping outcome results repeat Analysis 6.

## Post-Session Outcome Models

These dependent variables are more directly related to whole-session evaluation and therefore align more closely with RQ3 than with the behavioral focus of RQ2.

| Notebook analysis | Independent variables | Dependent variable | N | Model | R2 | Adjusted R2 | Overall model p-value | Significant overall? | Significant predictors (`p < .05`) |
|---|---|---|---:|---|---:|---:|---:|---|---|
| 5b | Age, gender, education, employment | Overall experience | 453 | OLS | `.046` | `.029` | `.00709` | Yes | Age 35-44: `b = .3397`, `p = .001`; Age 45+: `b = .5044`, `p = .003` |
| 5c | Age, gender, education, employment | Response satisfaction | 453 | OLS | `.081` | `.064` | `9.11e-06` | Yes | Age 35-44: `b = .4832`, `p < .001`; Age 45+: `b = .5458`, `p = .001`; Postgraduate: `b = -.2555`, `p = .010` |
| 5d | Age, gender, education, employment | Objective achievement | 453 | OLS | `.060` | `.043` | `.000566` | Yes | Age 35-44: `b = .3007`, `p = .002`; Age 45+: `b = .4716`, `p = .003`; Other employed: `b = -.4261`, `p = .001` |

## Brief Interpretation for RQ2

Most core prompt-production behaviors were not significantly explained by the participant-level predictors tested here: prompt count, prompt length, average unique words, and prompt typing duration showed no significant overall OLS models. Significant but modest models were found for average prompt similarity, average prompt rating, and average time to rate responses.

For the RQ2 revision, the most relevant current findings are:

- Participants with postgraduate education had higher average prompt similarity than those with bachelor's education, controlling for the other included demographics (`b = .0956`, `p < .001`), indicating less variation across their prompts.
- Other-employed participants had lower average prompt ratings than full-time employed participants in both the full demographic model (`b = -.1898`, `p = .002`) and the education/employment-only model (`b = -.1977`, `p = .001`).
- In the prior-usage model for average response rating time, greater ChatGPT usage frequency was associated with shorter rating time (`b = -12.7319`, `p = .039`), whereas greater search-engine usage frequency was associated with longer rating time (`b = 13.3555`, `p = .024`).

The large significant estimate for `Other / withheld` gender in the rating-time model should not be emphasized because it is based on only two participants. All reported p-values are uncorrected across the collection of regression models and should be described as exploratory unless an appropriate multiple-testing correction is applied.
