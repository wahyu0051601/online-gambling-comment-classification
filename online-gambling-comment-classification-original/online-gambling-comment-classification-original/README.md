# Indonesian YouTube Online Gambling Comment Classification Dataset

## Overview
This repository contains the original dataset used in the study **“Performance Evaluation of Naive Bayes and Support Vector Machine Algorithms for Online Gambling Comment Classification.”**

The dataset file is `dataset/youtube_comments_original.csv`.

## Dataset summary
- Number of records: 10,230
- Number of columns: 9
- Language: Indonesian
- Source: YouTube comments collected for the research

## Columns
- `video_id`
- `title`
- `channel_name`
- `tanggal`
- `author`
- `komentar`
- `label`
- `komentar_clean`
- `predicted_label`

## Label definition
- `0`: Non-gambling
- `1`: Online gambling

## Class distribution
- Label 0: 6,021
- Label 1: 4,209

## Research context
The associated study compares Multinomial Naive Bayes and Linear Support Vector Machine (SVM) using TF-IDF unigram and bigram features. The manuscript reports five-fold Stratified Group Cross-Validation. The `predicted_label` column was not used as an input feature in the reported experiments because its origin and generation process could not be independently verified.

## Important privacy and responsible-use notice
This is the **original, unredacted research file**. It may contain account identifiers, channel/video metadata, dates, and user-generated comment text. Public availability may expose information associated with YouTube accounts and may be subject to platform terms, privacy laws, and third-party rights. Before making this repository public, the authors should ensure they have the right and an appropriate basis to redistribute these data. Do not use the dataset to identify, contact, profile, or harass commenters. If redistribution rights or privacy basis are uncertain, use an anonymized version instead.

## Usage
```python
import pandas as pd
data = pd.read_csv("dataset/youtube_comments_original.csv")
print(data.shape)
print(data["label"].value_counts())
```

## Citation
Please cite the associated article when it is published. Update `CITATION.cff` with the final publication details.
