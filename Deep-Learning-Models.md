# Game Status Detection
-------
In sports analytics, it's often important to catch the events. In volleyball, just like any other sport, there are a lot of gaps between the events. We need to catch the volleyball events when the game is in play, so to do this, we need to formulate it.

In this repo, we formulated it this way:

we sliced each video into **1-second clips** and extracted each clip **into its frames**, which would become **30 frames each**. Then we input them into a **fine-tuned version of [VideoMAE model](https://huggingface.co/MCG-NJU/videomae-huge-finetuned-kinetics) on a custom dataset**, and it **outputs 1 label** denoting `service`, `in-play` and `no-play`. 

The label `service` is the state of the game that **the player tosses the ball**, and hits it to **start the rally**.
The label `in-play` denotes the game states that the **players are playing, and the event is in progress**, and it hasn't been stopped.
The label `no-play` denotes the game states that there is no event or the players are just warming up and not playing for the score.  

#### Model Architecture:

![videomae architecture](https://github.com/masouduut94/volleyball_analytics/blob/main/assets/readme/videomae_architecture.jpeg)

#### The training results



# Ball Segmentation
-------




# Action Detection
-------

# Court Segmentation
-------

# Player Detection
-------