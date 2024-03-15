# Game Status Detection
-------
In sports analytics, it's often important to catch the events. In volleyball, just like any other sport, there are a lot of gaps between the events. We need to catch the volleyball events when the game is in play, so to do this, we need to formulate it.

In this repo, we formulated it this way:

we sliced each video into **1-second clips** and extracted each clip **into its frames**, which would become **30 frames each**. Then we input them into a **fine-tuned version of [VideoMAE model](https://huggingface.co/MCG-NJU/videomae-huge-finetuned-kinetics) on a custom dataset**, and it **outputs 1 label** denoting `service`, `in-play` and `no-play`. 

The label `service` is the state of the game that **the player tosses the ball**, and hits it to **start the rally**.

The label `in-play` denotes the game states that the **players are playing, the event is in progress**, and it hasn't been stopped.

The label `no-play` denotes the game states that there is no event or the players are just warming up and not playing for the score. 

#### Model Architecture:

![videomae architecture](https://github.com/masouduut94/volleyball_analytics/blob/main/assets/readme/videomae_architecture.jpeg)

Dataset:

**train:**

| no-play| play | service |
| :---: | :---: | :---: |
| 7136 | 4886 | 2447 |

**test:**

| no-play| play | service |
| :---: | :---: | :---: |
| 794 | 544 | 273 |

#### The training results

**Confusion matrix:**

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/gamestate_classification/3-states/confusion_matrix_model.jpg">

**The evaluation results:**

| eval_accuracy | eval_precision | eval_recall | eval_f1 | eval_loss |
| :---: | :---: | :---: | :---: | :---: | 
| 0.9906890130353817 | 0.9911190984494304 | 0.9883168656922177 | 0.9896984571368996 | 2.413252830505371 |


# Ball Segmentation
-------
Yolov8 is the state-of-the-art architecture in the object detection realm and it's developed by ultralytics group and is used for all object detection/segmentation tasks in this repo.

**Datasets:**

Dataset1: 

[volleyVision ball detection](https://universe.roboflow.com/split/clean2/dataset/2)

| train set | test set |
| :---: | :---: |
| 23052 images | 857 images |

Dataset2:

The 2nd dataset is customizedly annotated by myself and it's a segmentation-type annotation.

| train set | test set |
| :---: | :---: |
| 3062 images | 384 images |

<img src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/labels.jpg" width="800" height="500">



#### The training results:

<img width="1000" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/results.png">

#### Box-related results:

#### Box PR-curve:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/BoxPR_curve.png">

#### F1 Curve:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/BoxF1_curve.png">


#### Mask-Related results:

#### Box PR-curve:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/MaskPR_curve.png">

#### F1 Curve:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/MaskF1_curve.png">

#### confusion Matrix:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/confusion_matrix.png" />

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/confusion_matrix_normalized.png" />

#### Validation results

![validation results](https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/val_batch0_labels.jpg)


# Action Detection
-------


**Datasets:**

Dataset1: 

[volleyVision ball detection](https://universe.roboflow.com/split/clean2/dataset/2)

| train set | validation set |
| :---: | :---: |
| 4032 images | 448 images |

<img src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/action_detection/version-1/labels.jpg" width="800" height="500">

#### The training results:

<img width="1000" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/action_detection/version-1/results.png">

#### Box-related results:

#### Box PR-curve:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/action_detection/version-1/PR_curve.png">

#### F1 Curve:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/action_detection/version-1/F1_curve.png">


#### confusion Matrix:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/action_detection/version-1/confusion_matrix.png" />

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/action_detection/version-1/confusion_matrix_normalized.png" />


# Court Segmentation
-------

Dataset:

[court segmentation](https://universe.roboflow.com/thesis-r4nbe/volleyball-court-seg)

| train set | validation set | test set|
| :---: | :---: | :---: | 
| 1952 images | 557 images | 279 images |

<img src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/ball_segmentation/model1/labels.jpg" width="800" height="500">



#### The training results:

<img width="1000" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/court_segmentation/model1/results.png">

#### Box-related results:

#### Box PR-curve:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/court_segmentation/model1/BoxPR_curve.png">

#### F1 Curve:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/court_segmentation/model1/BoxF1_curve.png">


#### Mask-Related results:

#### Box PR-curve:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/court_segmentation/model1/MaskPR_curve.png">

#### F1 Curve:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/court_segmentation/model1/MaskF1_curve.png">

#### confusion Matrix:

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/court_segmentation/model1/confusion_matrix.png" />

<img width="800" height="500" src="https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/court_segmentation/model1/confusion_matrix_normalized.png" />

#### Validation results

![validation results](https://github.com/masouduut94/volleyball_analytics/blob/main/assets/wiki/court_segmentation/model1/val_batch0_labels.jpg)





# Player Detection
-------
we use pre-trained yolov8n for the detection and tracking of players.

