## Deep Learning - ICE 5

***

### Name: Rajeswari Devi Namana
### Class ID: 29

***

## Task:
Change the dataset being used in the use case explain in the class.
1. Write down the code to save the graph then plot the graph in tensorboard
2. Write down the code to save  accuracy and loss then plot accuracy and loss in tensorboard
3. Change the parameters likeLearning rate
4. Change the n_inputand n_hiddenparameter and plot the result to see the change, also see the printed version changed.
5. Change the optimizer and plot to see the result
6. Change the code from one stack LSTM to two layer stack LSTM then see the result

## Solution:

### **Data set has been changed:** 
I have changed the dataset by entering " the little red ridding hood story".

![](https://raw.githubusercontent.com/rajeswari-namana/DeepLearningAssignments/master/ICE5/Documentation/2.PNG)

### 1. Code to save graph: 

I have defined a FileWriter and SummaryWriter in tensor board where the overall Summary is written to file path “./graphs/rnn” and SummaryWriters over loss and accuracy are merged and written to the above file path. This writer is attached to the graph after the session has been initialized and the parameters are running on the variables to give output.
my_writer = tf.summary.FileWriter("./graphs/rnn")
with tf.Session() as session: session.run(init) my_writer.add_graph(session.graph)
my_writer.add_summary(smm,step)
and finally, summary is written at each “display_step” for all the “training_iterations”
The screenshot is attached at the end of report.

### 2. Code to save and plot accuracy and loss:
 
loss_summary = tf.summary.scalar("loss", cost) acc_summary = tf.summary.scalar("accuracy", accuracy)

The screenshots are attached at the end of report.

### 3,4. Changing parameters like Learning rate, n_input and n_hidden:

![](https://raw.githubusercontent.com/rajeswari-namana/DeepLearningAssignments/master/ICE5/Documentation/3.PNG)

By increasing n_input and n_hidden and decreasing learning_rate accuracy decreased and loss increased.

![](https://raw.githubusercontent.com/rajeswari-namana/DeepLearningAssignments/master/ICE5/Documentation/4.PNG)

But by decreasing n_input and n_hidden and decreasing learning_rate accuracy increased and loss decreased.

![](https://raw.githubusercontent.com/rajeswari-namana/DeepLearningAssignments/master/ICE5/Documentation/5.PNG)

![](https://raw.githubusercontent.com/rajeswari-namana/DeepLearningAssignments/master/ICE5/Documentation/6.PNG)

**5. Changed the optimizer:**

The optimizer has been changed from RMSOptimizer to AdagradDAOptimizer. This optimizer takes care of regularization of unseen features in a mini batch by updating them when they are seen with a closed form update rule that is equivalent to having updated them on every mini-batch

![](https://raw.githubusercontent.com/rajeswari-namana/DeepLearningAssignments/master/ICE5/Documentation/6-1.PNG)


### 6. Changed the code from one stack LSTM to two layer stack LSTM:

 This increases the accuracy of the current Single -Layer stacked LSTM(Long term short memory)

![](https://raw.githubusercontent.com/rajeswari-namana/DeepLearningAssignments/master/ICE5/Documentation/7.PNG)

### Output on Tensorboard:

![](https://raw.githubusercontent.com/rajeswari-namana/DeepLearningAssignments/master/ICE5/Documentation/1.PNG)

![](https://raw.githubusercontent.com/rajeswari-namana/DeepLearningAssignments/master/ICE5/Documentation/2-2.jpg)

