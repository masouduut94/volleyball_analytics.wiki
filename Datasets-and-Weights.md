# Game Status Classification
---------------
Dataset Link

**train:**

| no-play | play | service |
| :---: | :---: | :---: |
| 7136 | 4886 | 2447 |

**test:**

| no-play| play | service |
| :---: | :---: | :---: |
| 794 | 544 | 273 |

**weights:** [Google Drive ](https://drive.google.com/file/d/18vtJSLIpaRHOlvXNmwvSd9stYYAEsMcK/view?usp=sharing)

**Dataset:** [Google Drive link](https://drive.google.com/file/d/1bhGTMQUIUPYMlwhNS4z6DwsnMaGKIBpn/view?usp=sharing)

Note that the dataset shared above is not the whole dataset and some of the dataset is wasted. This dataset consists of videos and xml files with CVAT format for image **labels**. the labels are `serving-start`, `serving-end`, `in-game-end`. I made a jupyter notebook file which extracts random clips from serve-start -> serve-end (for category service), serve-end -> in-game-end (in-play category) , and in-game-end -> serve-start (no-play category).

# Ball Segmentation
-----------

<img src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/labels.jpg" width="800" height="500">

| train set | test set |
| :---: | :---: |
| 3062 images | 384 images |

**weights:** [Google Drive ](https://drive.google.com/file/d/1KXDunsC1ALOObb303n9j6HHO7Bxz1HR_/view?usp=sharing)

**Datasets:** [Google Drive](https://drive.google.com/file/d/10el9KW4MW-vLNf8sPJvlHjIfAIMgwnlX/view?usp=sharing)

# Ball Detection

[volleyVision ball detection](https://universe.roboflow.com/split/clean2/dataset/2)

| train set | test set |
| :---: | :---: |
| 23052 images | 857 images |


# Action Detection
--------------

Dataset1: 

<img src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/action_detection/version-1/labels.jpg" width="800" height="500">

| train set | validation set |
| :---: | :---: |
| 4032 images | 448 images |

**weights:** [Google Drive](https://drive.google.com/file/d/1o-KpRVBbjrGbqlT8tOjFv91YS8LIJZw2/view?usp=sharing)

**Dataset** [Google Drive](https://drive.google.com/file/d/1Xb4P7s9NmSNkeAIY4a9dkznsoVKfwCCg/view?usp=sharing)

# Court Segmentation
--------------

[court segmentation](https://universe.roboflow.com/thesis-r4nbe/volleyball-court-seg)

| train set | validation set | test set|
| :---: | :---: | :---: | 
| 1952 images | 557 images | 279 images |

<img src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/labels.jpg" width="800" height="500">

**weights:** [Google Drive](https://drive.google.com/file/d/1bShZ7hxNw_AESEgKf_EyoBXdFqCuL7V-/view?usp=sharing)
