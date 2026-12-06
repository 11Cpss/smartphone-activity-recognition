---
layout: default
title: Could Instagram Tell If I’m Scrolling in Bed?
permalink: /
---

# Could Instagram Tell If I’m Scrolling in Bed?

Jaden Wu · DSC 80, UC San Diego

## Introduction

When I scroll through Instagram Reels late at night in bed, I keep getting videos about getting my life together and fixing my bad habits. A couple of days ago, I read a claim that Reels might show people different videos depending on whether they were lying in bed or sitting on the toilet. It made me wonder what my phone could tell about what I was doing before I even opened the app.

**Could a phone distinguish walking, sitting, and lying down without using a microphone or GPS?** 

Walking gives the phone a repeated motion pattern. Sitting on the couch and lying in bed can both look almost motionless, so telling those two apart is a harder and more interesting test. I also tried detecting whether someone was talking, because a person can talk in any posture and the phone might barely move while they do it.

I used 377,346 recording windows from 60 people in the [UCSD ExtraSensory dataset](https://extrasensory.ucsd.edu/). The data includes phone and optional watch readings alongside activities the participants reported. I used those readings to predict the recorded activities. How Instagram ranks my Reels remains an open question.

| Input or label | Example columns | What they measure |
| --- | --- | --- |
| Phone acceleration | `raw_acc:magnitude_stats:mean`, `raw_acc:magnitude_stats:std`, `raw_acc:3d:mean_z` | How much the phone moves and its orientation |
| Phone gyroscope | `proc_gyro:magnitude_stats:std` | How much the phone's rotation varies |
| Watch acceleration | `watch_acceleration:magnitude_stats:std` | How much the wrist moves, when a reading is available |
| Clock and charging | `timestamp`, `discrete:battery_state:is_charging` | Time of day and whether the phone is charging |
| Activity labels | `label:FIX_walking`, `label:SITTING`, `label:LYING_DOWN`, `label:TALKING` | The recorded activities used to train and evaluate the models |

## Data Cleaning and Exploratory Data Analysis

I combined the participant files, sorted each person's recordings by timestamp, and checked for repeated participant and timestamp pairs. There were none. I kept missing labels separate from known negatives. For the posture model, I used windows with exactly one of the three target postures marked positive and excluded windows explicitly marked as sleeping.

The first five rows all say the person was sitting, but the talking label is unknown. I can use those rows to train the posture model. For the talking model, I kept only rows where the label gives a clear yes or no.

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

About three quarters of the posture windows are sitting. All 60 people contributed both sitting and walking windows, even though there are about six times as many sitting windows.

<iframe src="{{ '/assets/posture-counts.html' | relative_url }}" title="Recorded windows by physical state" width="100%" height="430" frameborder="0" style="border:0" loading="lazy"></iframe>

<iframe src="{{ '/assets/motion-by-posture.html' | relative_url }}" title="Phone movement by physical state" width="100%" height="430" frameborder="0" style="border:0" loading="lazy"></iframe>

Walking windows tend to have more phone movement, while sitting and lying down overlap at low motion. If I want to tell whether someone is sitting on the couch or lying in bed, movement intensity alone gives me little to work with. That is why I later added features for the direction of acceleration and the phone's tilt.

## Assessment of Missingness

I counted wrist data as unavailable whenever the watch acceleration reading was missing. Watch motion may be **NMAR** if people take the watch off during activities with unusually low or high wrist motion. Whether a reading is missing could then depend on the motion we would have recorded. A log of when the watch was worn or charging could help explain the gaps. This matters for the app idea: a phone has to make a prediction even when the wrist data is absent.

<iframe src="{{ '/assets/watch-missingness.html' | relative_url }}" title="Missing watch data by physical state" width="100%" height="430" frameborder="0" style="border:0" loading="lazy"></iframe>

I first used paired permutation tests to compare how often the watch data was missing when phone movement was higher or lower (p = 0.1019), when Z-axis acceleration was higher or lower (p = 0.3743), and when someone was walking or sitting (p = 0.0723). All three p-values were above 0.05.

I then checked the phone gyroscope. Among the 22 people who had windows both with and without a gyroscope reading, watch motion was missing 68.9 percentage points more often on average when that reading was missing too (p = 0.0001). Since the missingness of watch motion depends on whether the gyroscope reading is missing, watch motion is MAR with respect to that column. The two readings may drop out together because of a recording-session or app-level problem rather than anything about the person's activity, though the data doesn't let me confirm the cause.

## Hypothesis Testing

I asked whether the phone typically moves more while walking than while sitting or standing. For each comparison, the null was that walking is equally likely to have higher or lower median phone acceleration variability among participants with unequal medians. The alternative was that walking is more likely to have higher variability.

I counted the participants whose median variability was higher while walking and used a one-sided sign test at α = 0.05. Comparing each participant with themselves gives each person one vote and accounts for differences in how people carry their phones.

| Comparison | Participants with higher movement while walking | p-value |
| --- | ---: | ---: |
| Walking vs. sitting | 59 of 60 | 5.29 × 10⁻¹⁷ |
| Walking vs. standing | 58 of 60 | 1.59 × 10⁻¹⁵ |

I rejected both null hypotheses. People are upright when standing and when walking, so the standing comparison supports using phone movement to pick up walking. It also leaves the quieter distinction between sitting and lying down for the classifier to figure out.

## Framing a Prediction Problem

I trained a multiclass classifier to predict `physical_state` (walking, sitting, or lying down) and a binary classifier to predict `label:TALKING` (talking or not talking). I used macro F1 for posture so walking and lying down count as much as sitting. Accuracy would be misleading here: about three quarters of posture windows are sitting, so a model that always guessed sitting would look decent while never recognizing walking or lying down. For talking, I used average precision to see how well the model ranks the less common talking windows across cutoffs.

Both models use sensor readings available when a recording window ends. The posture model can also use a nearby earlier reading, charging status, and the local time. I use participant IDs to keep people separate between training and testing.

## Baseline Model

The baseline for each task is logistic regression using two quantitative inputs, mean phone acceleration magnitude and its standard deviation. The pipeline fills missing values with training medians and standardizes both inputs. There are zero ordinal and zero nominal inputs, so categorical encoding is unnecessary.

The posture baseline scored **0.392 macro F1**, compared with **0.278** for always predicting the most common class. It correctly identified only 15.5% of sitting windows. The talking baseline scored **0.144 average precision**, compared with **0.112** for a constant score.

<iframe src="{{ '/assets/baseline-posture-results.html' | relative_url }}" title="Baseline posture confusion matrix" width="100%" height="435" frameborder="0" style="border:0" loading="lazy"></iframe>

In the middle row, you can see that the baseline labeled about 76% of sitting windows as lying down. I don't consider this a good model. It beats the majority-class baseline mostly by calling still windows "lying down," which means it can't really tell sitting from lying down, the distinction my question cares most about. I tested whether adding the direction of motion and phone tilt would help separate those two classes.

## Final Model

### What the baseline was missing

The baseline sees how much acceleration there is and how much it varies. A mostly still phone might be tilted differently in bed than while its owner is sitting, so I added two features that express the phone’s Z-axis acceleration and Z-axis movement variability relative to all three axes. The first gives the model a clue about tilt. The second helps describe the direction of motion separately from its overall intensity.

I gave the posture model the phone's recent movement so it could pick up sustained activity. I also included time of day and charging status because both may reflect daily routines. With watch data, the model can compare how much the phone and wrist moved within the same window. I chose gradient-boosted trees because they can learn combinations such as low movement with a particular tilt.

### How I evaluated the models

I held out entire participants because people can carry their phones in distinctive ways. Within the development group, I used three-fold grouped cross-validation to compare 15 and 31 maximum leaves per tree. Both models selected 15.

<iframe src="{{ '/assets/tree-size-validation.html' | relative_url }}" title="Validation scores by maximum leaves per tree" width="100%" height="430" frameborder="0" style="border:0" loading="lazy"></iframe>

The larger trees did not score better on new participants (posture macro F1 0.613 vs. 0.610; talking average precision 0.198 vs. 0.191), so the extra flexibility mostly fit individual people rather than general patterns. I then refit on all development participants and scored the final models on the same held-out people as the baselines.

### What improved

<iframe src="{{ '/assets/baseline-final-results.html' | relative_url }}" title="Baseline and final results for posture and talking" width="100%" height="445" frameborder="0" style="border:0" loading="lazy"></iframe>

The left panel shows recall for each posture. The right panel compares talking average precision with the baseline and the constant-score reference. Sitting improved sharply while lying-down recall fell, and overall the final model balances the three classes much better.

| Task | Metric | Baseline | Final |
| --- | --- | ---: | ---: |
| Posture | Macro F1 | 0.392 | 0.656 |
| Talking | Average precision | 0.144 | 0.164 |

For the final posture model, the last column counts the windows with each recorded label.

| Recorded posture | Precision | Recall | F1 | Test windows |
| --- | ---: | ---: | ---: | ---: |
| Walking | 0.493 | 0.750 | 0.595 | 3,698 |
| Sitting | 0.847 | 0.803 | 0.824 | 25,115 |
| Lying down | 0.578 | 0.522 | 0.548 | 6,252 |

Sitting recall rose from **15.5% to 80.3%**. Lying-down recall fell from **88.9% to 52.2%**, as the model stopped using lying down as often. The baseline's high recall for lying down came with only **21.9% precision**, compared with **57.8%** in the final model. Talking scores improved less. Someone can move their wrist while talking or while doing something else. I used the same holdout during earlier posture feature trials, so I treat the posture result as exploratory.

### Why I raised the talking cutoff

If an app changed what it shows every time the model predicted talking, a false alarm would interrupt the usual recommendations at the wrong time. Missing a conversation would simply leave the recommendations as they were. In this example I care more about **precision**, the share of flagged windows that really contain talking, than **recall**, the share of actual talking windows the model catches.

I tested cutoffs from 0.51 to 0.99. Each score in the chart comes from a prediction for a development participant left out of that model’s training fold. I selected **0.61** because it had the highest validation F₀.₅ among those cutoffs. That metric gives precision more weight than recall while still rewarding the model for catching actual talking windows.

<iframe src="{{ '/assets/talking-cutoff.html' | relative_url }}" title="Precision, recall, and F0.5 by talking score cutoff" width="100%" height="445" frameborder="0" style="border:0" loading="lazy"></iframe>

| Cutoff on held-out participants | Talking precision | Talking recall | F₀.₅ |
| --- | ---: | ---: | ---: |
| 0.50 | 15.4% | 55.8% | 0.180 |
| 0.61 | 16.8% | 32.2% | 0.186 |

At 0.61, the model was right more often when it flagged talking, but it found fewer of the actual talking windows. With 16.8% precision, about five out of six flags were still false alarms. The chart below breaks the same cutoff down by recorded posture.

<iframe src="{{ '/assets/talking-by-posture.html' | relative_url }}" title="Talking predictions by recorded posture" width="100%" height="420" frameborder="0" style="border:0" loading="lazy"></iframe>

The talking model caught 54% of talking windows while the person was walking, but only 26% while sitting and 11% while lying down. Talking while walking probably comes with extra arm and body movement, while talking in bed looks almost the same to the phone as lying still. That is the situation my Reels question is about, and it is where this model is weakest.

## Fairness Analysis

Someone whose watch is off, charging, or missing may get a different experience from someone with wrist readings, so I wanted to see how well the posture model worked with only phone readings.

- **Group X:** windows with watch readings
- **Group Y:** windows without watch readings
- **Evaluation metric:** accuracy, the share of windows whose posture the model labeled correctly

I used accuracy rather than macro F1 because some participants have very few windows of a given posture in one group, which makes per-class F1 unstable at the individual level. I compared the two groups within the same 10 held-out participants, each with at least 20 windows in both groups.

My null hypothesis was that the two conditions were exchangeable within each participant. My alternative was that the model was less accurate without the watch. For the one-sided paired permutation test, I calculated each person's accuracy with watch data minus their accuracy without it, then averaged the differences. I used a significance level of 0.05.

Mean accuracy was **76.4% with watch readings** and **68.2% without**, a gap of **8.16 percentage points** using the unrounded values. The p-value was **0.1152**, so I failed to reject the null. With only 10 paired comparisons, the test may have had too little power to detect a difference. The same person may also have done different activities with and without the watch.
