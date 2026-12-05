---
layout: default
title: Can Your Phone Tell What You Are Doing?
permalink: /
---

# Can Your Phone Tell What You Are Doing?

Jaden Wu · DSC 80, UC San Diego

## Introduction

Could an app tell whether you are walking, sitting, or lying down using motion readings alone? Could it tell whether you are talking? I used the [UCSD ExtraSensory dataset](https://extrasensory.ucsd.edu/) to explore how much a phone can infer without microphone or GPS data.

The dataset contains 377,346 recording windows from 60 participants. I used phone acceleration to measure movement and orientation, phone gyroscope readings to measure rotation, and watch acceleration when available. The recorded activity labels gave me the outcomes to predict. The posture model also used the phone's clock and charging state.

## Data Cleaning and Exploratory Data Analysis

I combined the participant files, sorted each person's recordings by timestamp, and checked for repeated participant and timestamp pairs. There were none. I kept missing labels separate from known negatives. For the posture model, I used windows with exactly one of the three target postures marked positive and excluded windows explicitly marked as sleeping.

The first five cleaned rows show why a missing talking label has to stay unknown.

| Physical state | Talking label | Mean phone acceleration | Phone acceleration SD | Phone rotation SD | Watch acceleration SD |
| --- | --- | ---: | ---: | ---: | ---: |
| Sitting | Unknown | 0.996815 | 0.003529 | 0.001510 | 17.195149 |
| Sitting | Unknown | 0.996864 | 0.004172 | 0.001256 | 18.901671 |
| Sitting | Unknown | 0.996825 | 0.003667 | 0.001790 | 17.119299 |
| Sitting | Unknown | 0.996874 | 0.003541 | 0.001577 | 17.796377 |
| Sitting | Unknown | 0.997371 | 0.037653 | 0.340573 | 121.591905 |

| Recorded posture | Windows | Participants | Median phone acceleration SD |
| --- | ---: | ---: | ---: |
| Walking | 22,136 | 60 | 0.1345 |
| Sitting | 134,245 | 60 | 0.0039 |
| Lying down | 23,464 | 53 | 0.0025 |

Sitting makes up about three quarters of the posture windows. Counting participants as well as windows shows that walking and sitting had the same participant coverage despite the large difference in recording counts.

<iframe src="{{ '/assets/posture-counts.html' | relative_url }}" title="Recorded windows by physical state" width="100%" height="430" style="border:0" loading="lazy"></iframe>

<iframe src="{{ '/assets/motion-by-posture.html' | relative_url }}" title="Phone movement by physical state" width="100%" height="430" style="border:0" loading="lazy"></iframe>

Walking generally has more phone motion than sitting or lying down. The two quieter postures overlap, which motivated the use of phone orientation as an additional clue.

## Assessment of Missingness

Watch motion may be **NMAR** if participants remove the watch during activities whose wrist motion differs from the motion recorded while wearing it. A wear indicator or watch charging log could help explain that pattern.

<iframe src="{{ '/assets/watch-missingness.html' | relative_url }}" title="Missing watch data by physical state" width="100%" height="430" style="border:0" loading="lazy"></iframe>

I used paired permutation tests to compare each participant's watch-missing rates across conditions. For the 22 participants with both conditions, the watch was missing **68.9 percentage points** more often on average when the phone gyroscope was also missing (**p = 0.0001**). A split at each participant's typical phone movement gave **p = 0.1019**, so I did not detect a dependency for that comparison.

## Hypothesis Testing

I asked whether the phone typically moves more while walking than while sitting or standing. For each comparison, the null was that walking is equally likely to have higher or lower median phone acceleration variability among participants with unequal medians. The alternative was that walking is more likely to have higher variability.

I counted the participants whose median variability was higher while walking and used a one-sided sign test at α = 0.05. Comparing each participant with themselves gives each person one vote and accounts for differences in how people carry their phones.

| Comparison | Participants with higher movement while walking | p-value |
| --- | ---: | ---: |
| Walking vs. sitting | 59 of 60 | 5.29 × 10⁻¹⁷ |
| Walking vs. standing | 58 of 60 | 1.59 × 10⁻¹⁵ |

I rejected both null hypotheses. The results support using phone movement to identify walking.

## Framing a Prediction Problem

The primary task is **multiclass classification** of walking, sitting, and lying down. I evaluate with macro F1, which gives each class equal weight so the large sitting class cannot dominate the score. The secondary task is **binary classification** of talking versus not talking. I use average precision to evaluate how well the model ranks the less common talking windows across decision cutoffs.

Both models use sensor readings available when a recording window ends. The posture model can also use a nearby earlier reading, charging status, and the local time. I use participant IDs to keep people separate between training and testing.

## Baseline Model

The baseline for each task is logistic regression using two quantitative inputs, mean phone acceleration magnitude and its standard deviation. The pipeline fills missing values with training medians and standardizes both inputs. There are zero ordinal and zero nominal inputs, so categorical encoding is unnecessary.

The posture baseline scored **0.392 macro F1**, compared with **0.278** for always predicting the most common class. It recalled only 15.5% of sitting windows, many of which it predicted as lying down. The talking baseline scored **0.144 average precision**, compared with **0.112** for a constant score.

## Final Model

I used histogram gradient boosting so the model could learn interactions between sensor readings. Two engineered features capture the Z-axis share of mean acceleration and the Z-axis share of movement variability. These help describe how the phone is tilted and which direction it moves. The posture model also uses recent movement, charging status, time of day, and how closely phone and watch motion agree. Both models use watch readings when available.

I compared 15 and 31 leaves per tree using three-fold cross-validation grouped by participant. Both tasks selected 15 leaves. I refit the models on their training participants and evaluated them on the same held-out participants as the baselines.

| Task | Metric | Baseline | Final |
| --- | --- | ---: | ---: |
| Posture | Macro F1 | 0.392 | 0.656 |
| Talking | Average precision | 0.144 | 0.164 |

The posture model improved substantially, especially for sitting. Talking was harder to detect from motion alone. Earlier posture feature trials used the same holdout, so I treat the posture result as exploratory.

In a hypothetical app that adjusts recommendations after detecting conversation, a false alarm would change what someone sees at the wrong time. I used grouped cross-validation to pick a talking cutoff of **0.61** using F₀.₅, which favors precision. On the held-out participants, talking precision rose from 15.4% to 16.8% while recall fell from 55.8% to 32.2%.

<iframe src="{{ '/assets/talking-by-posture.html' | relative_url }}" title="Talking predictions by recorded posture" width="100%" height="420" style="border:0" loading="lazy"></iframe>

## Fairness Analysis

I compared posture accuracy in windows with and without watch readings for the same 10 held-out participants, using at least 20 windows per condition. The null was that swapping conditions within each participant makes no systematic difference in accuracy. The alternative was that accuracy is lower without watch data.

The test statistic was the mean participant-level accuracy difference, with watch minus without watch. Mean accuracy was **76.4% with watch readings** and **68.2% without**, a gap of 8.16 percentage points. The paired permutation test gave **p = 0.1152**, so I did not find sufficient evidence of lower accuracy without watch readings at the 5% level.
