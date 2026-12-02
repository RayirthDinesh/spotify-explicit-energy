**By:** Rayirth Dinesh and Rayan Mohammad

## Introduction

Spotify tags every song with a set of audio features (energy, danceability, and so on) and also marks whether it's explicit. We wanted to know if explicit songs actually *sound* different. Our dataset has 114,000 Spotify tracks from 114 genres, but we narrowed it down to five that sound very different from each other: **pop, rock, classical, hip-hop, and jazz**. Hip-hop and rock are loud and vocal heavy, while classical and jazz are quieter and mostly instrumental. We thought about lumping hip-hop in with pop since both are mainstream, but we kept them apart because hip-hop is rap based and much more likely to be explicit.

**Our question: do explicit tracks have higher average energy than non-explicit tracks?**

Why care? If explicit songs have a recognizable sound, a streaming service could use that to catch songs that were uploaded without an explicit label. We try to build exactly that kind of model later on.

After cleaning, our five genres have **4,794 tracks**. These are the columns we used:

| Column | Description |
| --- | --- |
| `explicit` | Whether the track has explicit content |
| `energy` | How intense the track feels, from 0 to 1. Fast, loud, noisy songs score high |
| `track_genre` | The genre Spotify assigned to the track |
| `danceability` | How easy the track is to dance to, from 0 to 1 |
| `speechiness` | How much spoken word is in the track, from 0 to 1 |
| `loudness`, `valence`, `acousticness`, `instrumentalness` | Other audio features |
| `tempo` | Estimated beats per minute (some values are missing) |
| `release_date` | Release date, written as `YYYY`, `YYYY-MM`, or `YYYY-MM-DD` |
| `artists` | The credited artists, separated by `;` |

## Data Cleaning and Exploratory Data Analysis

Here's what we did to clean the data:
1. **Kept only our five genres**, which left 5,000 rows.
2. **Removed duplicate `track_id`s.** Spotify sometimes files the same song under two genres, so 206 songs showed up twice. We kept one copy of each so no song gets counted twice in our averages, and so the same song can't land in both our training and test sets later.
3. **Made a `release_year` column** from `release_date`. The date shows up in three different formats depending on how detailed Spotify's info is, but the first four characters are always the year.
4. **Changed a tempo of 0 BPM to `NaN`.** No song really has a tempo of 0, so this just means the beat detector failed, same as the tempos that were already missing.
5. Added `duration_min` (length in minutes) and `n_artists` (how many artists are credited).
6. **Didn't join `artists.csv`.** We only needed track level info. Also, artist follower counts are from whenever the data was collected, not from when each song came out, so using them in our model would leak information from the future.

| track_name | track_genre | release_year | explicit | energy | danceability | speechiness | tempo |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Zara Zara | classical | 2001 | False | 0.268 | 0.643 | 0.0900 | NaN |
| Kajra Re | classical | 2005 | False | 0.898 | 0.484 | 0.1640 | NaN |
| Zara Zara - Lofi | classical | 1984 | False | 0.638 | 0.608 | 0.0292 | 140.109 |
| Vaseegara | classical | 1972 | False | 0.293 | 0.695 | 0.0431 | NaN |
| Zara Zara - LoFi Chill | classical | 1987 | False | 0.308 | 0.583 | 0.0465 | 118.226 |

One thing we noticed: Spotify's "classical" genre includes a lot of Indian film and classical music, not just Western orchestra pieces.

### Univariate Analysis

<iframe src="assets/energy_hist.html" width="100%" height="500" frameborder="0"></iframe>

Energy covers almost the whole range from 0 to 1, with a median of 0.53. There's a long tail of really low energy tracks below 0.3, and most of those are classical or jazz.

Only **8.8%** of the tracks are explicit, so explicit songs are rare in our data.

### Bivariate Analysis

<iframe src="assets/energy_by_genre.html" width="100%" height="500" frameborder="0"></iframe>

Hip-hop, rock, and pop all have median energy above 0.6. Classical is by far the calmest, and jazz falls somewhere in the middle. So genre alone explains a lot of the differences in energy.

<iframe src="assets/energy_by_explicit.html" width="100%" height="500" frameborder="0"></iframe>

Most explicit tracks have energy between about 0.45 and 0.85 (median 0.65). Non-explicit tracks are much more spread out (median 0.51) and include a lot of very quiet songs.

### Interesting Aggregates

| track_genre | tracks | explicit_rate | mean_energy | mean_speechiness |
| --- | --- | --- | --- | --- |
| hip-hop | 991 | 0.317 | 0.682 | 0.130 |
| pop | 890 | 0.070 | 0.601 | 0.077 |
| rock | 991 | 0.043 | 0.680 | 0.050 |
| jazz | 989 | 0.003 | 0.353 | 0.055 |
| classical | 933 | 0.000 | 0.195 | 0.051 |

Mean energy by genre, split by whether the track is explicit:

| track_genre | not explicit | explicit |
| --- | --- | --- |
| classical | 0.195 | none |
| hip-hop | 0.703 | 0.639 |
| jazz | 0.352 | 0.635 |
| pop | 0.599 | 0.636 |
| rock | 0.675 | 0.780 |

Most explicit songs are hip-hop (about a third of all hip-hop tracks are explicit), and classical has zero. The surprising part is that inside hip-hop, explicit songs are actually a little *less* energetic than clean ones. That tells us genre is a confounder when we compare all tracks together.

## Assessment of Missingness

### NMAR Analysis

We think `tempo` could be **NMAR**. Spotify figures out tempo automatically, and that only works if there's a steady beat to find. A slow classical piece that speeds up and slows down, or a free form jazz track, doesn't really have one tempo. So whether tempo is missing depends on the tempo itself, which isn't well defined for those songs. If we also had something like a "beat regularity" score from Spotify's audio analysis, we could explain the missing values using that column, and then the missingness would be MAR instead.

### Missingness Dependency

`tempo` is the only column in our cleaned data with missing values: it is missing for 1,133 of the 4,794 tracks (about 24%). In the full dataset, `artists`, `album_name`, and `track_name` are each missing for one row, but that row isn't in our five genres. We ran a permutation test (1,000 shuffles each) to see whether that missingness depends on other columns:

| Column | Test statistic | Observed | p-value | Result |
| --- | --- | --- | --- | --- |
| `track_genre` | TVD | 0.202 | < 0.001 | **depends** |
| `duration_min` | absolute difference in means | 0.010 | 0.893 | does not depend |
| `key` | TVD | 0.058 | 0.113 | does not depend |

<iframe src="assets/missing_genre.html" width="100%" height="500" frameborder="0"></iframe>

When tempo is missing, the track is a lot more likely to be classical or jazz.

<iframe src="assets/missing_tvd.html" width="100%" height="500" frameborder="0"></iframe>

Our observed TVD of 0.202 is much larger than anything we got from shuffling. So the missingness of tempo depends on genre (MAR given genre), but song length and key don't seem to be related to it.

## Hypothesis Testing

- **Null hypothesis:** In these genres, explicit and non-explicit tracks have the same energy distribution, and the difference we see is just random chance.
- **Alternative hypothesis:** Explicit tracks have higher average energy than non-explicit tracks.
- **Test statistic:** mean energy of explicit tracks minus mean energy of non-explicit tracks. Our alternative only goes one way, so we used a signed difference instead of an absolute one.
- **Significance level:** 0.05

We used a permutation test because we are comparing two groups from the same sample and don't want to assume energy follows any particular distribution. The difference in means fits because energy is numeric and our question is about averages. Shuffling the `explicit` labels 10,000 times shows us what the difference would look like if explicit status had nothing to do with energy.

<iframe src="assets/hyp_test.html" width="100%" height="500" frameborder="0"></iframe>

The observed difference was **0.163**, and not one of our 10,000 shuffles got a difference that big (**p-value < 0.0001**). So we reject the null hypothesis. The data are consistent with explicit tracks being more energetic on average in these genres. That doesn't mean explicit content *causes* higher energy, though. Based on the tables above, a lot of the gap probably comes from genre, since classical and jazz are calm and almost never explicit.

## Framing a Prediction Problem

**Can we predict whether a track is explicit from its audio and metadata?** This is a **binary classification** problem, and the response variable is `explicit`. We picked it because a model like this could flag songs that got uploaded without an explicit label.

At the time of prediction, meaning when a song is uploaded and before anyone has played it, Spotify already has the audio features, the genre, the release date, and the credited artists. We did **not** use `popularity` because it only builds up after people start listening.

**Metric: F1-score** for the explicit class. Only 8.8% of tracks are explicit, so a model that just says "not explicit" every time would get 91% accuracy and still be useless. F1 looks at both precision (not wrongly flagging clean songs) and recall (actually catching the explicit ones), which is what we care about here.

We split the data 75/25 into training and test sets, stratified on `explicit`.

## Baseline Model

Our baseline is a logistic regression with balanced class weights (to account for explicit songs being rare), all inside one `sklearn` `Pipeline`. It uses:
- 2 **quantitative** features: `energy` and `danceability`, left as is
- 1 **nominal** feature: `track_genre`, one hot encoded
- 0 ordinal features

| Metric | Test set |
| --- | --- |
| F1 | 0.438 |
| Precision | 0.297 |
| Recall | 0.830 |

We don't think this is a good model. It catches most of the explicit songs, but mostly by flagging huge chunks of hip-hop, so about 70% of the songs it flags are actually clean. Train and test F1 are close (0.394 vs. 0.438), which points to underfitting. Energy and genre just aren't enough to tell what makes a song explicit.

## Final Model

We added features based on how explicit songs actually get made:
- **Vocal and production features** (`speechiness`, `loudness`, `valence`, `acousticness`, `instrumentalness`). You can't have explicit lyrics without vocals, and rap, which is where most of the explicit songs are, sounds a lot like speech. Acoustic and instrumental tracks are almost never explicit.
- **Release year**, pulled out of `release_date` inside the pipeline. Explicit music has gotten a lot more common over the last few decades, and older recordings are rarely explicit.
- **Number of credited artists**, counted from the `artists` column inside the pipeline. Features and collabs are really common in modern hip-hop and pop, which is where explicit songs show up the most.

We switched to a **random forest** because it can pick up combinations that a linear model can't, like "high speechiness means explicit in hip-hop, but not in classical." We tuned hyperparameters with 5-fold `GridSearchCV` (scored on F1), using only the training set:
- `max_depth` (5, 10, 20, or None) and `min_samples_leaf` (1, 3, or 5): control how complex each tree gets
- `n_estimators` (100 or 300): more trees means less variance
- `class_weight` (None or balanced): whether to give the rare explicit class more weight

`GridSearchCV` then refit the best model on the whole training set. The best combination was `max_depth=20`, `min_samples_leaf=1`, `n_estimators=100`, `class_weight=None`, with a CV F1 of 0.644.

| Metric (test set) | Baseline | Final |
| --- | --- | --- |
| F1 | 0.438 | **0.639** |
| Precision | 0.297 | **0.883** |
| Recall | 0.830 | 0.500 |

<iframe src="assets/confusion.html" width="100%" height="500" frameborder="0"></iframe>

On the same test set, F1 went up from 0.438 to 0.639. The final model is much more precise: almost 9 out of 10 songs it flags really are explicit. It catches about half of the explicit songs.

## Fairness Analysis

We wanted to check whether our model does worse on older music.

- **Group X:** tracks released before 2000. **Group Y:** tracks released in 2000 or later.
- **Evaluation metric:** recall, meaning the share of actually explicit songs that the model catches. For a content filter, missing an explicit song is the worse mistake.
- **Null hypothesis:** The model is fair. Its recall for older and newer tracks is about the same, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its recall is lower for older tracks than for newer ones.
- **Test statistic:** recall for 2000+ tracks minus recall for pre-2000 tracks. **Significance level:** 0.05

| Group | Explicit tracks in test set | Recall |
| --- | --- | --- |
| Pre-2000 | 25 | 0.480 |
| 2000+ | 81 | 0.506 |

<iframe src="assets/fairness.html" width="100%" height="500" frameborder="0"></iframe>

The observed difference was 0.026 and the p-value was **0.381**, so we fail to reject the null hypothesis. We didn't find strong evidence that the model's recall is worse for older songs. That said, there are only 25 old explicit songs in the test set, so our test could easily miss a small difference.
