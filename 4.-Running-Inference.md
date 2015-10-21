After adding the relevant data to generate the DBN structure, you can run inference on it. 
###Setting the Constant Values
You can set the values of the constants in the mathematical model by double clicking the ‘Set Constants’ Node in the left hand side tree. A window will open that lists all the constants of the system. You can set the value of each constant by entering the value in their respective text fields. 

![image](https://cloud.githubusercontent.com/assets/9697877/10635393/57787322-77f0-11e5-940b-2bef15341e79.png)

After setting the values, click the update button ![image](https://cloud.githubusercontent.com/assets/9697877/10635400/646250c6-77f0-11e5-97ed-cc1ed6180fd6.png).

![image](https://cloud.githubusercontent.com/assets/9697877/10635409/74fe8436-77f0-11e5-9b14-235145279575.png)

###General Setting
The ‘General Setting’ window can be opened by double clicking the ‘General Setting’ node at the left hand side tree.

![image](https://cloud.githubusercontent.com/assets/9697877/10635464/dde8611a-77f0-11e5-9eaa-a698fa4eb3aa.png)

You can choose the algorithm to run inference on the DBN.

####Standard Fixed Time Step Particle Filtering Inference on DBN Incorporating First Order Euler Solver
If this option is selected inference is performed using standard fixed-time step Particle Filtering algorithm. When filtering and prediction is carried out, the results are reported at each step.

#####Choosing Number of Particles (Samples)
An important consideration when running inference with a particle filtering algorithm is determining the appropriate number of particles to use. Keep in mind that if you are using too few particles, the complete search space will not be explored and the DBN may not converge to the true solution. However using a very large number of particles will significantly increase time and space requirements.
You can set the desired number of samples in its corresponding text field 
![image](https://cloud.githubusercontent.com/assets/9697877/10635515/344c857c-77f1-11e5-9f6a-d04be6dcc087.png)
and clicking the ‘set’ button ![image](https://cloud.githubusercontent.com/assets/9697877/10635524/41fd193e-77f1-11e5-81ee-345993abde02.png). No. of samples setting is common for both fixed time step, and adaptive time step inference algorithms.

#####Setting Time span
You can set the total time to run the inference (starting from time t = 0) in minutes by entering the value in the corresponding text field ![image](https://cloud.githubusercontent.com/assets/9697877/10635558/8b15e0ba-77f1-11e5-88f1-2c130d46f4e2.png) and clicking the ‘set’ button ![image](https://cloud.githubusercontent.com/assets/9697877/10635567/971ca2f4-77f1-11e5-8829-86c56f6ba761.png).  
Time span setting is also common for both fixed time step, and adaptive time step inference algorithms.

#####Setting the Step Size 
You can set the step size (length of the time step) to be used in inference. In fixed time step Particle Filtering inference, this value has to be selected by the user. However, in Adaptive-Time Particle Filtering inference, the appropriate number of variable-length time steps to use is automatically selected by the algorithm. Hence this field will be greyed out in case ‘Adaptive time step inference’ algorithm is selected to run the inference. 
You can enter the value in its respective text field ![image](https://cloud.githubusercontent.com/assets/9697877/10635640/1d41fae6-77f2-11e5-9e40-fa5640779a4a.png)

In this example, step size of 0.04 means that there are 1/0.04 = 25 sub steps in each fixed time slice. If time span is set to 10, it means there will be 250 total sub steps in 10 time slices.
For each step size, the standard deviation on the Gaussian transition probabilities is scaled relative to the original time step (See Section <<TODO>>) using formula:

![image](https://cloud.githubusercontent.com/assets/9697877/10635666/5c31568e-77f2-11e5-934c-4adb4033812f.png)

####Adaptive Time Particle Filtering Inference on DBN Incorporating First Order Euler Solver
Adaptive time particle filtering inference algorithm adapts the step size according to the dynamics of each step. User does not have to enter the step size, as you can see; the step size text field is greyed out when this algorithm is selected.
![image](https://cloud.githubusercontent.com/assets/9697877/10635696/93b78416-77f2-11e5-9acd-8bf089d4d5f9.png)

#####Setting the Summary Interval
The user can specify the intervals at which the results should be reported, as the results are not reported at each step. In certain situations, the adaptive algorithm may choose very small step sizes to capture rapidly changing dynamics, for example 0.01 minutes, but the user may only be interested in the predicted values at a larger time interval, for example every 10 minutes. The user can specify this summary interval by entering the value in the respective text field ![image](https://cloud.githubusercontent.com/assets/9697877/10635710/ada1b374-77f2-11e5-88c6-13a8d5d5cd87.png) and clicking the ‘set’ button ![image](https://cloud.githubusercontent.com/assets/9697877/10635717/b97904b8-77f2-11e5-9573-455850c7c7fb.png).

####Adding the Evidence for the Evidence Nodes
You can attach the evidence files in Comma Separated Values (.csv) format for the evidence nodes. To do this, double click the ‘Attach Evidence’ node on the left hand side tree.
#####Attaching the Evidence File

![image](https://cloud.githubusercontent.com/assets/9697877/10635743/e1bb4e18-77f2-11e5-90fc-703cf76fb1e4.png)

Click the browse button to browse to the .csv file containing the appropriate evidence data.

![image](https://cloud.githubusercontent.com/assets/9697877/10635754/f2c80ba6-77f2-11e5-8e2e-114aeabe1c1d.png)

Once you have selected the evidence file, you will be able to see its name on the window.

![image](https://cloud.githubusercontent.com/assets/9697877/10635761/00709110-77f3-11e5-80e1-4d68c90cd054.png)

#####Selecting the type of Evidence
Evidence can be of 2 types; continuous or instantaneous.
######Continuous Evidence
Continuous evidence is defined as evidence that remains constant until a new value is reported. 
######Instantaneous Evidence
Instantaneous evidence is defined as evidence with a value at a particular moment in time. You can select the type of evidence by selecting the appropriate radio button on the window.
######Format of the .csv File
Conforming to the required format of the .csv is very important, as Profet will only be able to read the files in the standard format. Each observation should be written inside the file in a single row, enclosed by round brackets. Each row must have 2 terms, the first term represents the time, and the second term represents the value of the observation at that time. The figure below shows a sample of data of a valid evidence file containing instantaneous evidence.

![image](https://cloud.githubusercontent.com/assets/9697877/10635792/42a049c2-77f3-11e5-92bb-61e56630d0b9.png)

The following figure shows a sample of data of a valid evidence file containing continuous evidence.

![image](https://cloud.githubusercontent.com/assets/9697877/10635798/4ff9d304-77f3-11e5-895d-4939bf03473f.png)

As you can see, each row contains 2 terms. First one represents the time and the second represents the value of the variable at that time. Both are separated by space(s) and are enclosed in round brackets. The file must be saved in .csv format. **It must be located on a local hard drive, not on a remote network drive. PROFET cannot read files located in remote network drives.**

###Selecting Output Nodes
You can select the nodes for which you want to run inference. Open the window by double clicking the ‘Select Output’ node on the left hand side tree.

![image](https://cloud.githubusercontent.com/assets/9697877/10635872/bf924f0c-77f3-11e5-9f9f-76e1e261f816.png)

By default, all nodes are selected. You can select/Deselect the nodes as you desire. The output file that is generated after inference will only contain inferred values of nodes selected for output in this window.
To select all or deselect all nodes at once, you can use the toggle button on the top ![image](https://cloud.githubusercontent.com/assets/9697877/10635876/cd676568-77f3-11e5-838e-6dd53f5933d4.png).

###Setting Tolerance for Delta Nodes
Adaptive-time Particle Filtering inference algorithm aims to control the numeric error introduced at each time step. To make it possible, local error must be estimated.  This local error is estimated using delta nodes. This estimated error is compared to a prescribe tolerance. If tolerance is met, the current step is accepted and a new step size is proposed for the next step, which may be bigger. If tolerance is exceeded, the current step is rejected and a reduce step size is proposed. To set the value of tolerance, double click the ‘Set Tolerance’ node on the left hand side tree. Enter the value of the tolerance in the text field and click the ‘Update’ button. Select at least one delta node that needs to conform to this tolerance criterion.

![image](https://cloud.githubusercontent.com/assets/9697877/10635924/0dc77828-77f4-11e5-89ce-4b2d8e5a22c0.png)

Tolerance is not required in case of standard fixed time step Particle Filtering inference. If fixed time step inference algorithm is selected in ‘General Settings’ window, you will see this message when you try to open the ‘Set Tolerance’ Window.

![image](https://cloud.githubusercontent.com/assets/9697877/10635938/245f13fc-77f4-11e5-8ef1-3469512e7c29.png)

###Running the Inference
After everything is configured and all parameters set, you can run the inference. To do that, double click the ‘Run’ node on the left hand side tree, or click the ![image](https://cloud.githubusercontent.com/assets/9697877/10635950/3867b5e8-77f4-11e5-880a-dc1d388fd4d4.png) button on the toolbar. ‘Run’ window will open.

![image](https://cloud.githubusercontent.com/assets/9697877/10635959/4275d6dc-77f4-11e5-81e1-d52e1282161d.png)

Click the ‘Run’ Button to run the inference. Depending upon the number of particles and step size, inference may take a while, ranging from a few seconds to hours.

![image](https://cloud.githubusercontent.com/assets/9697877/10635971/53fbece8-77f4-11e5-8605-e8fa70a58b69.png)

 Once completed, you will be able to see the path to the output file in the window.

![image](https://cloud.githubusercontent.com/assets/9697877/10635980/63d8c410-77f4-11e5-8c3c-35e661afabab.png)

This is the location where the output file has been saved. 