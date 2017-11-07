## In class exercise #

Task:
1. Show the graph in TensorBoard
1. Show the embedding result in TensorBoard
1. Change some parameters like Learning Rate then see the change in Loss
1. Restore the checkpoint

We started with source code for this assignment and were allowed to just play with the given code to get more familiar with TensorFlow and TensorBoard. The first part, showing the graph in TensorBoard, was fairly easy, as this was a task we had done in the previous class. See the TensorBoard graph for this lesson's source code below:
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP3/Wiki%20Images/Screen%20Shot%202017-11-06%20at%205.00.43%20PM.png?raw=true)

The second task was easy, once I knew what I was doing. It took me a couple minutes of looking through the code and the slides to figure this out, but below is the graph of the embedding results in TensorBoard (it's so pretty):
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP3/Wiki%20Images/Screen%20Shot%202017-11-06%20at%205.54.53%20PM.png?raw=true)

We then were instructed to change some parameters to observe how this would affect the change in loss. I changed the Learning Rate from 1.0 to 0.2. Below are images of the two graphs displaying the loss for each Learning Rate.

Learning Rate = 1.0
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP3/Wiki%20Images/Screen%20Shot%202017-11-06%20at%206.13.02%20PM.png?raw=true)

Learning Rate = 0.2
![](https://github.com/eldq5d/UMKC-490-Python/blob/master/DL%20ICP3/Wiki%20Images/Screen%20Shot%202017-11-06%20at%205.59.27%20PM.png?raw=true)

To change the learning rate and get accurate information to display in the graphs, I did have to delete the saved checkpoints so the training steps would start over instead of carrying on from where the program last left off.