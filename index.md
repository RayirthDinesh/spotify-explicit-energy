**By:** Rayirth Dinesh and Rayan Mohammed

## Introduction

Each track in our dataset has been tagged with a number of audio attributes (such as energy and danceability) as well as whether or not the song is explicit. Our goal was to find out whether explicit songs differ acoustically in any way. Our dataset includes 114,000 Spotify songs from 114 different genres but we limited ourselves to just five genres which were acoustically very different from one another: pop, rock, classical, hip-hop, and jazz. While rock and hip-hop songs are loud and vocal-oriented, classical and jazz songs are quiet and largely instrumental. While we could have combined hip-hop with pop, we didn’t, as hip-hop songs are rap-based and more often explicit than pop in our sample.

**Do explicit tracks have higher average energy than non-explicit tracks?**

Why should you care? If there is such a thing as explicit songs and there is a specific sound of those songs, a streaming platform can utilize that in identifying tracks that lack an explicit tag. We will attempt to develop this kind of model.

After cleaning, we have 4,794 tracks for five different genres. The columns are as follows:

| Column | Description |
| --- | --- |
| `explicit` | If the track has explicit content |
| `energy` | Intensity of the track from 0 to 1. High intensity songs are fast, loud, and noisy |
| `track_genre` | Genre of the track according to Spotify |
| `danceability` | Danceability of the track from 0 to 1 |
| `speechiness` | Speechiness of the track from 0 to 1 |
| `loudness`, `valence`, `acousticness`, `instrumentalness` | Loudness in dB scale, valence (musical positiveness), acousticness (how acoustic the track is), instrumentalness (likelihood of containing no vocals) |
| `key` | Estimated musical key (-1 means no key was detected) |
| `duration_min` | Track length in minutes, derived from `duration_ms` |
| `tempo` | Tempo of the song in estimated beats per minute (there are some missing values) |
| `release_date` | Date when the song was released in format YYYY, YYYY-MM, or YYYY-MM-DD |
| `artists` | Artists credited with the track separated by `;` |

## Data Cleaning and Exploratory Data Analysis

This is what we did for cleaning the data:

1. Filtered by keeping only five genres, reducing to 5,000 rows.
2. Dropped duplicates by `track_id`, since some tracks are categorized as belonging to two genres and therefore show up as duplicates. There are 206 duplicates, and dropping them ensures that each track does not get counted twice in the average calculations and does not show up twice in the training and testing set splits.
3. Created `release_year` variable by extracting year from `release_date`, which comes in three different formats based on how much information is provided by Spotify, but the first four characters will always be the year.
4. Converted 0 BPM tempos into `NaN`, since no song can have zero BPM and this indicates that beat detector failed, as is the case with all other missing tempos.
5. Created `duration_min` (in minutes) and `n_artists` (number of artists) variables.
6. Did not join `artists.csv` file, because we need track level data only. Besides, the number of followers of an artist is recorded at the time of data collection, not at the time of the release of that particular track, so the use of this information in our analysis will lead to leakage from the future.

| track_name | track_genre | release_year | explicit | energy | danceability | speechiness | tempo |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Zara Zara | classical | 2001 | False | 0.268 | 0.643 | 0.0900 | NaN |
| Kajra Re | classical | 2005 | False | 0.898 | 0.484 | 0.1640 | NaN |
| Zara Zara - Lofi | classical | 1984 | False | 0.638 | 0.608 | 0.0292 | 140.109 |
| Vaseegara | classical | 1972 | False | 0.293 | 0.695 | 0.0431 | NaN |
| Zara Zara - LoFi Chill | classical | 1987 | False | 0.308 | 0.583 | 0.0465 | 118.226 |

What we realized: In Spotify’s “classical” genre, there is quite an abundance of Indian film and classical music apart from western orchestra tracks.

### Univariate Analysis

<iframe src="assets/energy_hist.html" width="100%" height="500" frameborder="0"></iframe>

Energy spans almost the entire range from 0 to 1, with the median of 0.53. There is a large proportion of extremely low-energy songs that fall under the value of 0.3, and most of them are classical or jazz.

The percentage of explicit songs among all the tracks is quite low and amounts only to 8.8%.

### Bivariate Analysis

<iframe src="assets/energy_by_genre.html" width="100%" height="500" frameborder="0"></iframe>

Hip-hop, rock, and pop tracks have median energy higher than 0.6. Classical is clearly the most calm genre, while jazz is somewhere between classical and hip-hop. Thus, energy varies by genre.

<iframe src="assets/energy_by_explicit.html" width="100%" height="500" frameborder="0"></iframe>

Explicit songs have energy mostly ranging between 0.45 and 0.85 (median 0.65), while non-explicit songs have larger variance (median 0.51) and contain a large amount of extremely calm tracks.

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

Within hip-hop, explicit tracks have lower mean energy than non-explicit tracks. This makes genre a potential confounder in the overall comparison.

## Assessment of Missingness

### Analysis of NMAR

Tempos are estimated using audio data in Spotify. Genre helps explain why some tracks lack tempo estimates; thus, MCAR is unlikely. It can be MAR if the observed variables determine why the algorithm failed. We think tempo missingness is plausibly NMAR because beat detection may depend on the unobserved tempo itself. A measure of beat regularity or manual beat grids will help differentiate between these cases. Some tracks that have varying rhythms may not have a tempo.

The source file has one row where the values in the `artists`, `album_name`, and `track_name` variables are missing. The row also has the only recorded duration of 0 ms. It is possible to have MAR given the recorded duration. With just one affected row and an exploratory comparison, it is hard to determine the mechanism. Collection logs or another metadata record will be helpful in determining the cause.

### Dependency Between Missingness and Other Variables

In the five-genre dataset, out of 4,794 tracks, 1,133 (approximately 24%) have no tempo estimate due to missing values after coding 0 BPM as missing. Independence was tested for the following variables with 1,000 shuffles in the sample with five genres. TVD is the distance between categorical distributions.

| Column | Test statistic | Observed | p-value | Result at 0.05 |
| --- | --- | --- | --- | --- |
| `track_genre` | TVD | 0.202 | 0.001 | Evidence of an association |
| `duration_min` | Absolute difference in means | 0.010 | 0.890 | Insufficient evidence of an association |
| `key` | TVD | 0.058 | 0.090 | Insufficient evidence of an association |

<iframe src="assets/missing_genre.html" width="100%" height="500" frameborder="0"></iframe>

In case there is no tempo, the track is more likely to be classical or jazz music.

<iframe src="assets/missing_tvd.html" width="100%" height="500" frameborder="0"></iframe>

None of the 1,000 shuffled TVDs reached 0.202. The full source file also shows a connection between the genre and missing tempo estimate (22,203 missing estimates, TVD = 0.182, p ≈ 0.001).

The row with the missing name does not belong to the five selected genres. In regard to every field, the source data have been compared to genre where the missing value label was put into all possible rows. As a result, the genre TVD was 0.991 in each case, and exact p = 1.000. The TVD is the same in all possible placements because all genre groups are equally sized in the source data. Besides, the duration of the song in the selected row is 3.801 minutes shorter than the average duration of the remaining songs. We compared this difference with the differences under all possible placements of the missing value label. It is rather doubtful that a track could have zero duration, so this value might be used as an indicator of missing data. Exact two-sided p-value is 0.022 before any correction due to exploratory testing. All three fields use a single missingness indicator, so they yield the same results.

## Hypothesis Testing

- **Null hypothesis:** Explicit and non-explicit tracks in these genres have identical energy distributions; thus, the difference between their means is random.
- **Alternative hypothesis:** Tracks containing explicit language tend to have a higher mean energy.
- **Test statistic:** Mean energy of explicit tracks minus mean energy of non-explicit tracks. Our alternative hypothesis is one-sided, and therefore we used signed difference instead of absolute difference as our test statistic.
- **Significance level:** 0.05

We chose to use a permutation test since we are comparing the means for two groups in a single sample without making assumptions about the distribution of energy. The difference in means is a reasonable choice of statistic since energy is numeric and we are interested in its average value. Randomly permuting explicitness 10,000 times provides us with the distribution of the difference if explicit status does not impact energy.

<iframe src="assets/hyp_test.html" width="100%" height="500" frameborder="0"></iframe>

The observed difference was 0.163, and not a single shuffle out of 10,000 generated a difference greater than that (adjusted Monte Carlo p-value ≈ 0.00010). Therefore, we reject the null hypothesis. The data provide evidence for the idea that explicit tracks are more energetic on average in these genres. However, it does not imply causation between explicit content and higher energy. Based on the tables above, a lot of the gap probably comes from genre, since classical and jazz are calm and almost never explicit.

## Framing a Prediction Problem

Is it possible to forecast the explicitness of a track based on audio and metadata? The target variable is `explicit` and it is a binary classification task. We chose such a response variable due to the fact that such a classifier may detect the songs that have been loaded without an explicit label.

By the moment of prediction, that is, by the moment of uploading the song and until its first play, Spotify has such information about the track as audio features, genre, release date and the names of credited artists. We decided not to use the popularity metric because it starts to accumulate only with the first listens.

**Metric:** F1-score for the explicit class. Only 8.8% of songs are marked as explicit, therefore, a classifier that will predict all classes as 'non-explicit' will have the accuracy of 91%, but will be completely meaningless. F1 score takes into account precision and recall – two aspects of interest in the problem statement.

The data is split into train and test datasets (75%/25%) in a stratified way by the `explicit` column.

## Baseline Model

The starting point is logistic regression with balanced class weights to reflect the scarcity of explicit songs, all within a single `sklearn` `Pipeline` that contains:

- 2 numerical variables: `energy` and `danceability`, kept as-is
- 1 categorical variable: `track_genre`, one-hot encoded
- 0 ordinal variables

| Metric | Test set |
| --- | --- |
| F1 | 0.438 |
| Precision | 0.297 |
| Recall | 0.830 |

This is not a very good model according to us, since it detects most of the explicit songs, however by marking large parts of the hip-hop tracks as explicit, which means that roughly 70% of those marked as explicit are in fact clean. The train and test F1 are quite close: 0.394 and 0.438 respectively.

## Final Model

Feature selection was guided by the way explicit songs were created in reality:

- Vocal and production features (`speechiness`, `loudness`, `valence`, `acousticness`, `instrumentalness`). To have explicit lyrics, you need vocals; rap, where the majority of explicit songs occur, sounds very much like speech. It's also extremely rare for acoustic and instrumental tracks to be explicit.
- Year of release, extracted from `release_date` inside the pipeline. Explicit music has become more popular during the last decades, and old recordings almost never include explicit content.
- Number of artists mentioned in the artist field inside the pipeline. We expected artist count to matter because collaborations are common in hip-hop and pop. In our sample, explicit tracks averaged fewer credited artists than non-explicit tracks in both hip-hop (1.54 vs. 1.72) and pop (1.61 vs. 1.77). The model may use artist count as a marker of style in combination with other features.

We decided to use the random forest model since it could detect interactions that would never be captured by the logistic regression (e.g., high speechiness implies explicit in hip-hop but not in classical). Hyperparameters tuning was done via 5-fold `GridSearchCV` (by F1 score) on the training data only:

- `max_depth` (5, 10, 20 or None) and `min_samples_leaf` (1, 3 or 5): the level of complexity for each individual tree;
- `n_estimators` (100 or 300): the number of trees;
- `class_weight` (None or balanced): whether to give the rare explicit class more weight

`GridSearchCV` then refitted the best model using all of the training data. The optimal parameter set was `max_depth=20`, `min_samples_leaf=1`, `n_estimators=100`, `class_weight=None`, yielding a CV F1 score of 0.644.

| Metric (test set) | Baseline | Optimal |
| --- | --- | --- |
| F1 | 0.438 | 0.639 |
| Precision | 0.297 | 0.883 |
| Recall | 0.830 | 0.500 |

<iframe src="assets/confusion.html" width="100%" height="500" frameborder="0"></iframe>

On the test set, the F1 score increased from 0.438 to 0.639. The optimal model is much more precise: almost nine out of ten songs it flags as explicit are actually explicit. It identifies about half of the explicit songs.

## Fairness Analysis

We sought to determine whether our model has lower performance on older music.

- **Group X:** songs released prior to 2000. **Group Y:** songs released in 2000 or later.
- **Performance measure:** recall, i.e., proportion of explicitly labelled songs which are predicted as explicit by our model. For the content filtering task, making false negative predictions about explicit songs is the most harmful error.
- **Null hypothesis:** the final model has equal recall for older and newer songs.
- **Alternative hypothesis:** the final model has lower recall for older songs compared to the newer ones.
- **Test statistic:** difference between recall for 2000+ and pre-2000 songs. **Significance level:** 0.05

| Group | Number of explicitly labelled songs in test set | Recall |
| --- | --- | --- |
| Pre-2000 | 25 | 0.480 |
| 2000+ | 81 | 0.506 |

<iframe src="assets/fairness.html" width="100%" height="500" frameborder="0"></iframe>

We randomly permuted era labels for explicit songs 10,000 times, while holding fixed predictions from the fitted model and sizes of both groups. The value of the test statistic was 0.026 and its p-value was 0.507. Thus, we failed to reject the null hypothesis. We did not find sufficient evidence that the recall of the model is lower for older songs. However, note that there are only 25 explicitly labeled old songs in the test set.
