<div align = "center">
<img src = "https://cloud.githubusercontent.com/assets/9697877/10632759/386c127a-77de-11e5-8dbd-e3c042d27d9e.png" />
</div>
#Overview

PROFET is an open source Java based GUI software application that creates Dynamic Bayesian Networks (DBN) based on mathematical models and infers model parameters over time. It provides implementations of standard ﬁxed time step **Particle Filtering** and **Adaptive Time Particle Filtering** algorithms on DBNs derived from Ordinary Differential Equations (ODEs).

A set of deterministic ODEs is entered by the user and PROFET maps them to a DBN, which incorporates the effects of noise, data and model uncertainty. PROFET generates solutions using a ﬁrst order Euler solver. The resulting DBN framework can be used to individualize model parameters over time using temporal data streams.

Mathematical models of dfferent physical systems are generally available in the form of ODEs in engineering, medical and biomedical text books and research publications. They embody existing Expert Knowledge. But these models are usually idealizations and are limited in their applicability in the real world. For example, in the ﬁeld of medicine, mathematical models are published for all approved drugs and used to determine safe dosage regimes for the average patient. However critically ill patients’ unique parameters can vary considerably from those of the average patient. To account for the uncertainty that exists in the real world, we map mathematical models in the form of ODEs to a DBN to infer model parameters over time. The framework explicitly models noise as measurement uncertainty and parameter uncertainty and then reduces the uncertainty over time by individualizing model parameters using real-time evidence. By doing this we bypass the knowledge elicitation bottleneck typically associated with building DBNs.

***
For further information and user documentation, click on the following links:

* [Download and Run](https://github.com/HamdaBinteAjmal/PROFET/wiki/1.-Download-and-Run)
  * [Running the Application](https://github.com/HamdaBinteAjmal/PROFET/wiki/1.-Download-and-Run)
  * [Compiling Source Code](https://github.com/HamdaBinteAjmal/PROFET/wiki/1.-Download-and-Run)
* [Getting Started](https://github.com/HamdaBinteAjmal/PROFET/wiki/2.-Getting-Started)
* [Generating the DBN Structure](https://github.com/HamdaBinteAjmal/PROFET/wiki/3.-Generating-DBN-Structure)
  * [Entering Mathematical Models](https://github.com/HamdaBinteAjmal/PROFET/wiki/3a.-Entering-Mathematical-Models)
  * [Choosing Model Parameters](https://github.com/HamdaBinteAjmal/PROFET/wiki/3.-Generating-DBN-Structure)
  * [Setting Natural Time step of the DBN](https://github.com/HamdaBinteAjmal/PROFET/wiki/3.-Generating-DBN-Structure)
  *[Setting Parameter Values for DBN Nodes](https://github.com/HamdaBinteAjmal/PROFET/wiki/3.-Generating-DBN-Structure)
* [Viewing the Structure of the DBN](https://github.com/HamdaBinteAjmal/PROFET/wiki/4.-Viewing-the-Structure-of-the-DBN)
  * [Installing GraphViz] (https://github.com/HamdaBinteAjmal/PROFET/wiki/4.-Viewing-the-Structure-of-the-DBN)
* [Running Inference](https://github.com/HamdaBinteAjmal/PROFET/wiki/5.-Running-Inference)
  * [Setting Constant Values] (https://github.com/HamdaBinteAjmal/PROFET/wiki/5.-Running-Inference)
  * [General Settings] (https://github.com/HamdaBinteAjmal/PROFET/wiki/5.-Running-Inference)
  * [Adding the Evidence for the Evidence Nodes] (https://github.com/HamdaBinteAjmal/PROFET/wiki/5.-Running-Inference)
  * [Selecting Output Nodes] (https://github.com/HamdaBinteAjmal/PROFET/wiki/5.-Running-Inference)
  * [Setting Tolerance for Delta Nodes] (https://github.com/HamdaBinteAjmal/PROFET/wiki/5.-Running-Inference)
* [Plotting Inferred Data](https://github.com/HamdaBinteAjmal/PROFET/wiki/6.-Plotting-Inferred-Data)
* [Saving, Opening and Creating a New Project](https://github.com/HamdaBinteAjmal/PROFET/wiki/7.-Saving,-Opening-and-Creating-a-new-Project)