_This page contains the protocols of the weekly meetings that take place every Tuesday._

# Meeting 29.10.19
* General introduction to the topic and scope definition: the goal is to further develop the agent so that multiple text objects can be recognized in an image.
* Separation into two groups
* Discussion of the handout containing literature various resources regarding Reinforcement Learning, Deep Learning and Chainer
* Goal for next week: work through the fundamentals

# Meeting 05.11.19
* Discussion of some questions about IoU (Intersection over Union) as reward measure, Q-Learning
* Goal for next week: finish reading about fundamentals

# Meeting 12.11.19
* Questions about the data generator (it can already create images with multiple words and more complex backgrounds)
* Tip: check out ChainerRL examples as a start
* Batch norming with number of pictures for convergence in a deep NN
* Per word there is one bounty box to be detected
* Received credentials for "labshare"
* Goal for next week: get familiar with Chainer, train the agent, generate data set with data generator module

# Meeting 19.11.19
* Tip: use remote deployment with Pycharm Professional for local debugging
* (replace replay buffer) -> _edit_: use ChainerRL 0.7.0 instead
* Tip: save e.g. every 10 iterations a picture of the env to visualize subsequent actions the agent took
* Related paper: Christian will send it via email
* Content of the presentation (02.12.19): motivation, goal, fundamentals of RL, TDL, MonteCarloL, (QLearning), show our project as example, outline of ideas to reach goal (15 minutes overall)
* Goal for next week: save trained model for text detection, check out folder of previous group, read paper

# Meeting 26.11.19
* Current status: we trained and saved a model (bad performance however; probably due to too low gamma value leading to fast trigger action)
* Problem: tensorlogs are huge (25GB) -> remove optimizer hook (plots weights)
* Access tensorboard of server: <server>:6006
* Presentation next week: talk about RL basics (cf. previous meeting note), leave out QLearning
*  Goal for next week: read paper(!), find out how the agent currently deals with multiple text objects in single image, send slides until Friday noon, 29.11. 

# Meeting 03.12.19 (tbd)

