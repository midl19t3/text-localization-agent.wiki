_This page contains the protocols of the weekly meetings that take place every Tuesday._

# Meeting 29.10.19
* General introduction to the topic and scope definition: the goal is to further develop the agent so that multiple text objects can be recognized in an image.
* Separation into two groups
* Discussion of the handout containing literature various resources regarding Reinforcement Learning, Deep Learning and Chainer
* **Goal** for next week: work through the fundamentals

# Meeting 05.11.19
* Discussion of some questions about IoU (Intersection over Union) as reward measure, Q-Learning
* **Goal** for next week: finish reading about fundamentals

# Meeting 12.11.19
* Questions about the data generator (it can already create images with multiple words and more complex backgrounds)
* Tip: check out ChainerRL examples as a start
* Batch norming with number of pictures for convergence in a deep NN
* Per word there is one bounty box to be detected
* Received credentials for "labshare"
* **Goal** for next week: get familiar with Chainer, train the agent, generate data set with data generator module

# Meeting 19.11.19
* Tip: use remote deployment with Pycharm Professional for local debugging
* (replace replay buffer) -> _edit_: use ChainerRL 0.7.0 instead
* Tip: save e.g. every 10 iterations a picture of the env to visualize subsequent actions the agent took
* Related paper: Christian will send it via email
* Content of the presentation (02.12.19): motivation, goal, fundamentals of RL, TDL, MonteCarloL, (QLearning), show our project as example, outline of ideas to reach goal (15 minutes overall)
* **Goal** for next week: save trained model for text detection, check out folder of previous group, read paper

# Meeting 26.11.19
* Current status: we trained and saved a model (bad performance however; probably due to too low gamma value leading to fast trigger action)
* Problem: tensorlogs are huge (25GB) -> remove optimizer hook (plots weights)
* Access tensorboard of server: <server>:6006
* Presentation next week: talk about RL basics (cf. previous meeting note), leave out QLearning
*  **Goal** for next week: read paper(!), find out how the agent currently deals with multiple text objects in single image, send slides until Friday noon, 29.11. 

# Meeting 03.12.19
* Current status: evaluated multi word performance of current agent
* Learnings from scene detection paper: maybe consider the different approach on actions (3^2 actions: 3 for each corner of rectangle), extended history (up to 25 recent actions), dense reward function vs our sparse one
* Problem: Loss increases the first 300k steps although epsilon decreases -> inspect how the loss is calculated in detail in chainer
* maybe two kinds of triggers: one for "found word" and one for "found all words"
* **Goal** for next week: implement IoR and train (modify environment to insert one marker on a ground truth box; thus no second training is needed to learn from marked pictures). Check current setup's performance for that
* for testing: compute avg precision (check existing implementations in ChainerCV)
* next steps: try out different markers and compare results, modify reward function to give negative reward for revisiting already marked areas

# Meeting 10.12.19
* if time in the end: when good performance is reached during training, present agent not perfectly marked words/his own marking for that image -> agent may learn better from own marking decision
* Current status: implemented IoR: agent detects multiple word instances in same image well in simple data set
* **Goal** for next week: train on difficult sign data set, use evaluation framework (e.g. avg precision; _deteval_), test different IoR markers (black box, blurr, denoising, white noise), refine marking after trigger, 2nd trigger

# Meeting 17.12.19
- Progress since last week: Evaluation Metrics, Image Masker
    * couldn't train because of missing sign dataset
- Discussion: Evaluation Metrics
    * Avg Precision requires sorting by confidence scores which we don't have (only action values), for now just set confidence=1 for all trigger boxes
    * Current implementation not based on Deteval, but may be needed later for split/merge
- Experiment Evaluation
    * Problem: Agent sometimes zooms in too narrow on single word leaving a remaining character that it will recognize again
        *💡Preprocessing: Make bounding boxes larger (wider) - proposed by Christian
        *💡Change reward depending on overlap situation (i.e. prefer fully overlapping, slightly larger bounding boxes)
- **TODOs** for next time
    * Run many experiments with training & evaluation
        1) Sign dataset
        2) Different marker types rectangle, gauss
        3) Full playout training
        4) 2nd trigger action
    * Look into evaluation metrics for Robos Reading Challenge 2015 (ICDAR) @Janusch 
    * Setup project on D05 @EricFischer 
    * Find & implement solution for partial word problem @all

# Meeting 14.01.20
- Current status: trained on sign dataset showing a quite good performance
- Problems:
   * agent zooming in too much leaving out a character (old problem)
   * agent "hopping around" unneccesarily steps after detecting all text instances
   * agent detecting leftover letters that are not covered by IoR marker
- Idea for postprocessing by Christian: use non-max suppression to remove highly overlapping bboxes
   * -> e.g. IoU > 0.5 with the bbox that the agent received the highest reward which is considered the "best" bbox

**Goal** for next week:
   * Get baseline metrics for generate_data (to compare with sign data) @JanuschJacoby 
   * Get evaluation metrics for sign_3 (train, validation) @ErikZiegler
   * Approach 1: Make ground truth bboxes larger during training (preprocessing) @ErikZiegler 
   * Approach 2: Reward based on overlap @JanuschJacoby
   * Fix 2nd termination trigger, train+evaluate on sign dataset and generate_data @EricFischer

# Meeting 21.01.20
   * Current status:
      1) good perfermance on sign dataset (90+% precision; overlap reward config was a bit unclear)
      2) 2nd trigger: quite bad performance on sign dataset (57% precision [later remark])
   * Ideas for final presentation (until next week for feedback a priori)
   * Reduce RAM usage by processing numpy file instead of json

**Goal** for next week:
   * specify unclear config (overlap reward; Approach 2)
   * evaluate Approach 1: (Make ground truth bboxes larger during training)
   * improve 2nd trigger
   * train on synth dataset

# Meeting 28.01.20
   * TODO

# Meeting 04.02.20
   * Idea from Christian: if Q value stagnates: automatically lower learning rate for smaller steps (cf. ada optimizer)
   * Deadline for report: 29.02.20-23:59:59
   * Structure for report: base paper in method (not in related work); research gap?; text loc with reinforcement learning differences
   * send paper 1 week before deadline for brief feedback
   * Goals for next weeks: do more experiments, merge all tested methods to one combined approach; test this approach against synthtext dataset, sign1 dataset
   * 
