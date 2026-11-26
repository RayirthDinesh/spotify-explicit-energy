**By:** Rayirth Dinesh and Rayan Mohammad

## Introduction

Spotify labels each track with audio features such as energy and danceability, and with a flag for explicit content. This project uses a Spotify dataset of 114,000 tracks across 114 genres. I focus on five musically distinct genres: **pop, rock, classical, hip-hop, and jazz**. They span loud, vocal-heavy music (hip-hop, rock) and quiet, mostly instrumental music (classical, jazz). I kept hip-hop separate from pop because hip-hop is rap-driven and far more often explicit.

**Central question: Do explicit tracks have higher average energy than non-explicit tracks?**

This matters for playlist curation and content filtering. If explicit content has a recognizable sound, a streaming service could flag unlabeled explicit tracks automatically, which I try to do later in this project.

After cleaning, the five genres contain **4,794 tracks**. The relevant columns are:

| Column | Description |
| --- | --- |
| `explicit` | Whether the track contains explicit content |
| `energy` | Perceptual intensity, 0–1; fast, loud, noisy tracks score high |
| `track_genre` | Spotify's genre label |
| `danceability` | How suitable the track is for dancing, 0–1 |
| `speechiness` | Presence of spoken words, 0–1 |
| `loudness`, `valence`, `acousticness`, `instrumentalness` | Other audio features |
| `tempo` | Estimated beats per minute (has missing values) |
| `release_date` | Release date as `YYYY`, `YYYY-MM`, or `YYYY-MM-DD` |
| `artists` | Credited artists, separated by `;` |

## Data Cleaning and Exploratory Data Analysis

Cleaning steps:
1. **Kept only the five genres** listed above (5,000 rows).
2. **Dropped duplicate `track_id`s.** Spotify can file the same song under more than one genre, so 206 songs appeared twice. Keeping each song once means no song counts twice in averages or appears in both the training and test sets later.
3. **Parsed `release_year`** from `release_date`. The date comes in three formats depending on how precise Spotify's metadata is, but the first four characters are always the year.
4. **Replaced a tempo of 0 BPM with `NaN`.** A tempo of 0 is not a real tempo; it means the beat detector failed, just like the tempos that are already missing.
5. Added `duration_min` (duration in minutes) and `n_artists` (number of credited artists).
6. **Did not join `artists.csv`.** My question and model only use track-level information. Artist follower counts are a current snapshot, not what was known when a track was released, so using them would leak information into the model.

| track_name | track_genre | release_year | explicit | energy | danceability | speechiness | tempo |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Zara Zara | classical | 2001 | False | 0.268 | 0.643 | 0.0900 | NaN |
| Kajra Re | classical | 2005 | False | 0.898 | 0.484 | 0.1640 | NaN |
| Zara Zara - Lofi | classical | 1984 | False | 0.638 | 0.608 | 0.0292 | 140.109 |
| Vaseegara | classical | 1972 | False | 0.293 | 0.695 | 0.0431 | NaN |
| Zara Zara - LoFi Chill | classical | 1987 | False | 0.308 | 0.583 | 0.0465 | 118.226 |

Note that Spotify's "classical" label also includes Indian film and classical music, not only Western orchestral works.

### Univariate Analysis

<iframe src="assets/energy_hist.html" width="100%" height="500" frameborder="0"></iframe>

Energy is spread across almost the full 0–1 range (median 0.53). A long tail of very low-energy tracks, mostly classical and jazz, sits below 0.3.

Only **8.8%** of tracks are explicit, so the explicit class is rare.

### Bivariate Analysis

<iframe src="assets/energy_by_genre.html" width="100%" height="500" frameborder="0"></iframe>

Hip-hop, rock, and pop have median energy above 0.6. Classical is by far the calmest genre, and jazz sits in between. Genre explains much of the variation in energy.

<iframe src="assets/energy_by_explicit.html" width="100%" height="500" frameborder="0"></iframe>

Explicit tracks are concentrated between about 0.45 and 0.85 energy (median 0.65). Non-explicit tracks are spread much more widely (median 0.51) and include many very low-energy tracks.

### Interesting Aggregates

| track_genre | tracks | explicit_rate | mean_energy | mean_speechiness |
| --- | --- | --- | --- | --- |
| hip-hop | 991 | 0.317 | 0.682 | 0.130 |
| pop | 890 | 0.070 | 0.601 | 0.077 |
| rock | 991 | 0.043 | 0.680 | 0.050 |
| jazz | 989 | 0.003 | 0.353 | 0.055 |
| classical | 933 | 0.000 | 0.195 | 0.051 |

Mean energy by genre and explicit status:

| track_genre | not explicit | explicit |
| --- | --- | --- |
| classical | 0.195 | — |
| hip-hop | 0.703 | 0.639 |
| jazz | 0.352 | 0.635 |
| pop | 0.599 | 0.636 |
| rock | 0.675 | 0.780 |

Almost all explicit tracks are hip-hop (about a third of hip-hop is explicit), while classical has none. Within hip-hop, explicit tracks are actually slightly *less* energetic. This means genre is a confounder in the overall comparison.

## Assessment of Missingness

### NMAR Analysis

I believe `tempo` is plausibly **NMAR**. Spotify estimates tempo automatically, and the estimate fails when there is no steady beat to detect, for example in rubato classical pieces or free-form jazz. In that case, whether the value is missing depends on the tempo itself, which is not well defined for those tracks. If we had additional data such as a beat-regularity or "rhythm stability" score from the audio analysis, the missingness could be explained by that observed column, and it would become MAR.

### Missingness Dependency

`tempo` is missing for 1,133 of 4,794 tracks (about 24%). I ran permutation tests (1,000 shuffles each) on whether its missingness depends on other columns:

| Column | Test statistic | Observed | p-value | Result |
| --- | --- | --- | --- | --- |
| `track_genre` | TVD | 0.202 | 0.000 | **depends** |
| `duration_min` | absolute difference in means | 0.010 | 0.893 | does not depend |
| `key` | TVD | 0.058 | 0.113 | does not depend |

<iframe src="assets/missing_genre.html" width="100%" height="500" frameborder="0"></iframe>

Tracks with missing tempo are much more likely to be classical or jazz.

<iframe src="assets/missing_tvd.html" width="100%" height="500" frameborder="0"></iframe>

The observed TVD of 0.202 is far larger than any TVD produced by shuffling. So tempo missingness is MAR given genre, while track length and key do not appear to be related to it.

## Hypothesis Testing

- **Null hypothesis:** Explicit and non-explicit tracks in these genres have the same energy distribution; the observed difference is due to chance.
- **Alternative hypothesis:** Explicit tracks have higher average energy than non-explicit tracks.
- **Test statistic:** mean energy (explicit) − mean energy (non-explicit). The alternative is one-directional, so a signed difference fits.
- **Significance level:** 0.05.

I used a permutation test: shuffling the `explicit` labels 10,000 times simulates a world where explicit status has no relation to energy.

<iframe src="assets/hyp_test.html" width="100%" height="500" frameborder="0"></iframe>

The observed difference is **0.163**, and none of the 10,000 simulated differences was that large (**p-value < 0.0001**). I reject the null hypothesis. The data are consistent with explicit tracks being more energetic on average across these genres. This does not show that explicit content *causes* higher energy. The aggregates above suggest much of the gap comes from genre, because classical and jazz are both calm and almost never explicit.

## Framing a Prediction Problem

**Can we predict whether a track is explicit from its audio and metadata?** This is a **binary classification** problem, and the response variable is `explicit`. A model like this could flag tracks that were uploaded without an explicit label.

At the time of prediction (upload time, before anyone listens), Spotify has the audio features, the genre label, the release date, and the credited artists. I do **not** use `popularity`, because it builds up from plays after release.

**Metric: F1-score** for the explicit class. Only 8.8% of tracks are explicit, so a model that always predicts "not explicit" gets 91% accuracy while being useless. F1 balances precision (not wrongly flagging clean songs) and recall (catching explicit songs).

I split the data into 75% training and 25% test, stratified on `explicit`.

## Baseline Model

The baseline is a logistic regression (with class weights balanced for the rare explicit class) in a single `sklearn` `Pipeline`. It uses:
- 2 **quantitative** features: `energy` and `danceability`, left as-is
- 1 **nominal** feature: `track_genre`, one-hot encoded
- 0 ordinal features

| Metric | Test set |
| --- | --- |
| F1 | 0.438 |
| Precision | 0.297 |
| Recall | 0.830 |

This is **not a good model**. It catches most explicit tracks, but it does so by flagging large parts of hip-hop, so about 70% of its flags are wrong. Train and test F1 are similar (0.394 vs. 0.438), which suggests underfitting: energy and genre alone cannot capture what makes a track explicit.

## Final Model

I added features that relate to how explicit content is produced:
- **Vocal and production features** (`speechiness`, `loudness`, `valence`, `acousticness`, `instrumentalness`). Explicit lyrics need vocals, and rap, where most explicit content is found, is very speech-like. Instrumental, acoustic tracks are almost never explicit.
- **Release year**, parsed from `release_date` inside the pipeline. Explicit content became much more common in recent decades, and older catalog recordings are rarely explicit.
- **Number of credited artists**, counted from the `;`-separated `artists` string inside the pipeline. Features and collaborations are typical of modern hip-hop and pop, where explicit tracks are concentrated.

I switched to a **random forest**, which can learn interactions such as "high speechiness signals explicit content in hip-hop but not in classical", which a linear model cannot. I tuned the hyperparameters with 5-fold `GridSearchCV` (scored by F1) on the training set only:
- `max_depth` ∈ {5, 10, 20, None} and `min_samples_leaf` ∈ {1, 3, 5}: control tree complexity
- `n_estimators` ∈ {100, 300}: more trees reduce variance
- `class_weight` ∈ {None, balanced}: whether to up-weight the rare explicit class

The best settings were `max_depth=20`, `min_samples_leaf=1`, `n_estimators=100`, `class_weight=None` (CV F1 = 0.644).

| Metric (test set) | Baseline | Final |
| --- | --- | --- |
| F1 | 0.438 | **0.639** |
| Precision | 0.297 | **0.883** |
| Recall | 0.830 | 0.500 |

<iframe src="assets/confusion.html" width="100%" height="500" frameborder="0"></iframe>

On the same test set, F1 improved from 0.438 to 0.639. The final model is much more precise: nearly 9 in 10 tracks it flags really are explicit. It catches about half of the explicit tracks.

## Fairness Analysis

Does the model perform worse on older music?

- **Group X:** tracks released before 2000. **Group Y:** tracks released in 2000 or later.
- **Evaluation metric:** recall, the share of truly explicit tracks the model catches. For a content filter, missing an explicit track is the costly error.
- **Null hypothesis:** The model is fair. Its recall for older and newer tracks is roughly the same, and any difference is due to chance.
- **Alternative hypothesis:** The model is unfair. Its recall for older tracks is lower than for newer tracks.
- **Test statistic:** recall(2000+) − recall(pre-2000). **Significance level:** 0.05.

| Group | Explicit tracks in test set | Recall |
| --- | --- | --- |
| Pre-2000 | 25 | 0.480 |
| 2000+ | 81 | 0.506 |

<iframe src="assets/fairness.html" width="100%" height="500" frameborder="0"></iframe>

The observed difference is 0.026, and the p-value is **0.381**, so I fail to reject the null hypothesis. There is no significant evidence that the model's recall is worse for older tracks. The pre-2000 group is small, though, so a modest difference could go undetected.
