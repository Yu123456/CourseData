# National Course Recognition on China University MOOC

This repository provides the data for *What Can Platform Data Tell Us About MOOC Quality? An Explainable Machine Learning Study of National Course Recognition in China*.

## Dataset

`third_data.csv` contains public course information collected from China University MOOC on April 7, 2022. The study grouped 6,114 preprocessed records by course ID to obtain **5,874 distinct courses across 15 disciplines**.

The data cover course background, teaching teams, offering history, enrollment, learner ratings, and course descriptions. The study used no individual learner records.

## Recognition label

The `category` field records whether the course page displayed the “National First-Class Course” label on April 7, 2022.

| Value | Label status | Courses |
| --- | --- | ---: |
| `1` | Displayed | 1,236 |
| `0` | Not displayed | 4,638 |

A value of `0` does not imply that the course failed a review. The label does not measure teaching quality or learning outcomes directly.
