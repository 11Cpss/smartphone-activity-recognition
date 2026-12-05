---
layout: default
title: Could Instagram Tell If I’m Scrolling in Bed?
permalink: /
---

# Could Instagram Tell If I’m Scrolling in Bed?

Jaden Wu · DSC 80, UC San Diego

## Introduction

When I scroll through Instagram Reels late at night in bed, I always get some clips relating to getting your life together and how to fix your bad habits. A couple of days ago, I read how Instagram Reels uses a ton of ML models to personalize your feed, however the one that stood out to me was how they were able to personalize your feed based on what you were doing. So whether you were laying down in bed, or sitting on the toilet, they would give you different types of feeds. So that made me wonder how much a phone could figure out about my situation before an app even decided what to show me.

**Could a phone distinguish walking, sitting, and lying down without using a microphone or GPS?** 

Walking gives the phone a repeated motion pattern. Sitting on the couch and lying in bed can both look almost motionless, so telling those two apart is a harder and more interesting test. I also tried detecting whether someone was talking, because a person can talk in any posture and the phone might barely move while they do it.

To study this, I used 377,346 recording windows from 60 people in the [UCSD ExtraSensory dataset](https://extrasensory.ucsd.edu/). It pairs phone and optional watch sensor summaries with activity labels reported by participants. The study tests what a model can infer from those signals. How Instagram actually ranks my Reels remains an open question.

| Input or label | What it tells me |
| --- | --- |
| Phone acceleration | How much the phone moves and the direction of that motion |
| Phone gyroscope | How much the phone rotates |
| Watch acceleration | How the wrist moves, when the reading is available |
| Timestamp and charging status | Context about the phone’s routine, used in the posture model |
| Activity labels | The recorded posture or talking status used to train and evaluate the models |

## Data Cleaning and Exploratory Data Analysis

I combined the participant files, sorted each person's recordings by timestamp, and checked for repeated participant and timestamp pairs. There were none. I kept missing labels separate from known negatives. For the posture model, I used windows with exactly one of the three target postures marked positive and excluded windows explicitly marked as sleeping.

The first problem I've encountered was that the first five cleaned rows all have a known sitting label and an unknown talking label. They can help train the posture model, while the talking model needs a known yes or no. Treating unknown as “not talking” would give that model answers the participants never provided, which would be bad

| Physical state | Talking label | Mean phone acceleration | Phone acceleration SD | Phone rotation SD | Watch acceleration SD |
| --- | --- | ---: | ---: | ---: | ---: |
| Sitting | Unknown | 0.996815 | 0.003529 | 0.001510 | 17.195149 |
| Sitting | Unknown | 0.996864 | 0.004172 | 0.001256 | 18.901671 |
| Sitting | Unknown | 0.996825 | 0.003667 | 0.001790 | 17.119299 |

| Recorded posture | Windows | Participants | Median phone acceleration SD |
| --- | ---: | ---: | ---: |
| Walking | 22,136 | 60 | 0.1345 |
| Sitting | 134,245 | 60 | 0.0039 |
| Lying down | 23,464 | 53 | 0.0025 |

Sitting makes up about three quarters of the posture windows. Counting participants as well as windows shows that walking and sitting had the same participant coverage despite the large difference in recording counts.

<iframe src="{{ '/assets/posture-counts.html' | relative_url }}" title="Recorded windows by physical state" width="100%" height="430" style="border:0" loading="lazy"></iframe>

<iframe src="{{ '/assets/motion-by-posture.html' | relative_url }}" title="Phone movement by physical state" width="100%" height="430" style="border:0" loading="lazy"></iframe>

The movement chart shows why a walking detector can look promising early. Walking is shifted toward higher motion, while sitting and lying down overlap at lower motion. If I want to tell whether someone is sitting on the couch or lying in bed, movement intensity alone gives me little leverage. That is why I added features that describe the direction of acceleration and the phone’s orientation.

## Assessment of Missingness

Watch motion may be **NMAR** if participants remove the watch during activities whose wrist motion differs from the motion recorded while wearing it. A wear indicator or watch charging log could help explain that pattern. I used missing watch acceleration as a sign that wrist data was unavailable for that window. That matters for the app idea: a phone needs to be able to make a prediction when the wrist data is absent.

<iframe src="{{ '/assets/watch-missingness.html' | relative_url }}" title="Missing watch data by physical state" width="100%" height="430" style="border:0" loading="lazy"></iframe>

I used paired permutation tests to compare each participant's watch-missing rates across conditions. For the 22 participants with both conditions, the watch was missing **68.9 percentage points** more often on average when the phone gyroscope was also missing (**p = 0.0001**). A split at each participant's typical phone movement gave **p = 0.1019**, so I did not detect a dependency for that comparison.

## Hypothesis Testing

I asked whether the phone typically moves more while walking than while sitting or standing. For each comparison, the null was that walking is equally likely to have higher or lower median phone acceleration variability among participants with unequal medians. The alternative was that walking is more likely to have higher variability.

I counted the participants whose median variability was higher while walking and used a one-sided sign test at α = 0.05. Comparing each participant with themselves gives each person one vote and accounts for differences in how people carry their phones.

| Comparison | Participants with higher movement while walking | p-value |
| --- | ---: | ---: |
| Walking vs. sitting | 59 of 60 | 5.29 × 10⁻¹⁷ |
| Walking vs. standing | 58 of 60 | 1.59 × 10⁻¹⁵ |

I rejected both null hypotheses. The standing comparison matters because standing and walking are both upright, yet walking still typically moves the phone more. This supports movement as a feature for detecting walking and leaves the quieter distinction between sitting and lying down for the classifier.

## Framing a Prediction Problem

The primary task is **multiclass classification** of walking, sitting, and lying down. I evaluate with macro F1, which gives each class equal weight so the large sitting class cannot dominate the score. The secondary task is **binary classification** of talking versus not talking. I use average precision to evaluate how well the model ranks the less common talking windows across decision cutoffs.

Both models use sensor readings available when a recording window ends. The posture model can also use a nearby earlier reading, charging status, and the local time. I use participant IDs to keep people separate between training and testing.

Macro F1 gives walking and lying down the same weight as sitting, even though sitting is the most common label. For talking, average precision combines the precision–recall trade-off across cutoffs. It helps answer whether the model tends to rank talking windows above other windows before I decide how strong a score should trigger a prediction.

## Baseline Model

The baseline for each task is logistic regression using two quantitative inputs, mean phone acceleration magnitude and its standard deviation. The pipeline fills missing values with training medians and standardizes both inputs. There are zero ordinal and zero nominal inputs, so categorical encoding is unnecessary.

The posture baseline scored **0.392 macro F1**, compared with **0.278** for always predicting the most common class. It recalled only 15.5% of sitting windows, many of which it predicted as lying down. The talking baseline scored **0.144 average precision**, compared with **0.112** for a constant score.

<iframe src="{{ '/assets/baseline-posture-results.html' | relative_url }}" title="Baseline posture confusion matrix" width="100%" height="435" style="border:0" loading="lazy"></iframe>

**Read each row as the actual posture.** The middle row shows the biggest mistake: the baseline labeled about 76% of sitting windows as lying down. It recognized a lot of lying-down windows, but used that label too often. This is where features describing the direction of motion and phone tilt can help.

## Final Model

### What the baseline was missing

The baseline sees how much acceleration there is and how much it varies. A mostly still phone might be tilted differently in bed than while its owner is sitting, so I added two features that express the phone’s Z-axis acceleration and Z-axis movement variability relative to all three axes. The first gives the model a clue about tilt. The second helps describe the direction of motion separately from its overall intensity.

I also gave the posture model recent movement to help distinguish a sustained activity from a single movement, and charging state and time of day to provide clues about routines. The phone–watch movement difference can also distinguish cases where the phone and wrist move together from cases where one stays still. Both models can use watch readings when available. I chose gradient-boosted trees so the models could learn combinations such as **low movement with a particular tilt**.

### How I evaluated the models

I held out entire participants because people can carry their phones in distinctive ways. Within the development group, I used three-fold grouped cross-validation to compare 15 and 31 maximum leaves per tree. Both models selected 15. I then refit on all development participants and scored the final models on the same held-out people as the baselines.

### What improved

<iframe src="{{ '/assets/baseline-final-results.html' | relative_url }}" title="Baseline and final results for posture and talking" width="100%" height="445" style="border:0" loading="lazy"></iframe>

The left panel compares how often each actual posture was correctly recognized. The right panel shows talking average precision, including the constant-score reference. Comparing the posture bars by class makes the trade-off easy to see: sitting improved sharply, while lying-down recall fell. The final model achieved a better balance across the three classes overall.

| Task | Metric | Baseline | Final |
| --- | --- | ---: | ---: |
| Posture | Macro F1 | 0.392 | 0.656 |
| Talking | Average precision | 0.144 | 0.164 |

Sitting recall rose from **15.5% to 80.3%**. Lying-down recall fell from **88.9% to 52.2%**, as the model stopped using lying down as often. The baseline's high recall for lying down came with only **21.9% precision**, compared with **57.8%** in the final model. Talking improved more modestly. A sensor can pick up someone shifting or moving a wrist, but those movements can happen in a conversation or while doing something else. Earlier posture feature trials used the same holdout, so I treat the posture result as exploratory.

### Why I raised the talking cutoff

If an app changed what it shows every time the model predicted talking, a false alarm would interrupt the usual recommendations at the wrong time. Missing a conversation would simply leave the recommendations as they were. In this example I care more about **precision**, the share of flagged windows that really contain talking, than **recall**, the share of actual talking windows the model catches.

I tested cutoffs from 0.51 to 0.99. Each score in the chart comes from a prediction for a development participant left out of that model’s training fold. I selected **0.61** because it had the highest validation F₀.₅ among those cutoffs. That metric gives precision more weight than recall while still rewarding the model for catching actual talking windows.

<iframe src="{{ '/assets/talking-cutoff.html' | relative_url }}" title="Precision, recall, and F0.5 by talking score cutoff" width="100%" height="445" style="border:0" loading="lazy"></iframe>

| Cutoff on held-out participants | Talking precision | Talking recall | F₀.₅ |
| --- | ---: | ---: | ---: |
| 0.50 | 15.4% | 55.8% | 0.180 |
| 0.61 | 16.8% | 32.2% | 0.186 |

At 0.61, more flagged windows were genuine conversations, but the model caught far fewer conversations overall. A precision of 16.8% would still produce many false alarms, even for a feature where missing some conversations is acceptable. The chart below shows how the same cutoff performed across the three recorded postures.

<iframe src="{{ '/assets/talking-by-posture.html' | relative_url }}" title="Talking predictions by recorded posture" width="100%" height="420" style="border:0" loading="lazy"></iframe>

## Fairness Analysis

Someone whose watch is off, charging, or missing from the dataset may get a different experience from someone with wrist readings. I compared posture accuracy with and without watch readings for the same 10 held-out participants, using at least 20 windows per condition. This makes the comparison within each person, so a person who contributes many windows cannot outweigh everyone else. The null was that swapping conditions within each participant makes no systematic difference in accuracy. The alternative was that accuracy is lower without watch data.

The test statistic was the mean participant-level accuracy difference, with watch minus without watch. Mean accuracy was **76.4% with watch readings** and **68.2% without**, a gap of 8.16 percentage points. The paired permutation test gave **p = 0.1152**, so I did not find sufficient evidence of lower accuracy without watch readings at the 5% level.

The accuracy gap is worth noting even though the test leaves substantial uncertainty. People may also do different activities with and without watch readings, which makes it hard to separate sensor availability from what they were doing.
