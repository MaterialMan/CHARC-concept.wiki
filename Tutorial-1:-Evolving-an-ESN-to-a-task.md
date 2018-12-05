
***

# Evolving an ESN for chaotic time-series prediction

In this first tutorial, we will evolve a basic _Echo State Network_ (ESN) to predict data one time-step into the future given the _Santa Fe laser time-series_ prediction data set. 

General information about ESNs can be found on Jaeger's Scholarpedia page [here](http://www.scholarpedia.org/article/Echo_state_network). A useful practical guide to creating and training ESNs can be found [here.](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.720.616&rep=rep1&type=pdf)

The example task we will look at is the Santa Fe time-series Competition Data (dataset A) which can be found in MATLABs Deep learning Toolbox [sample data sets](https://uk.mathworks.com/help/deeplearning/gs/deep-learning-toolbox-sample-data-sets.html).

<br><br>
<p align="center"> 
<img src="ESN.png">
</p>
<br><br>

***

## Step 1: Setup the environment 
* Add the repository to the Matlab path.
* Open the script CHARC-Framework/Evolve to Task/**EvolveSubstrateToTask.m** 

<br>
<p align="center"> 
<img src="AddtoPath.PNG">
</p>
<br><br>

***

## Step 2: Load the ESN reservoir

When implementing a basic ESN we use the Reservoir of reservoirs (RoR) architecture. More details about RoR can be found in Tutorial $. 

To set the type of reservoir we want to use, change `config.resType` to the string _'RoR'_. The most basic RoR (consisting of only one reservoir) implements a basic ESN. To do this, set `config.maxMajorUnits = 1` then decide the size of the network. For example, say 25 neurons, using `config.maxMinorUnits = 25`


&nbsp;&nbsp;`config.resType = 'RoR';                     % type of network to evolve`

&nbsp;&nbsp;`config.maxMinorUnits = 25;                  % num of nodes in subreservoirs`

&nbsp;&nbsp;`config.maxMajorUnits = 1;                   % num of subreservoirs. For basic ESN this should be 1.`

&nbsp;&nbsp;`config = selectReservoirType(config);       % get correct functions for type of reservoir`

&nbsp;&nbsp;`config.nsga2 = 0;                           % set to 1 if using the NSGA-II algorithm`


The function `selectReservoirType()` collects and casts the relevant functions that will be needed to run the script. We don't need to worry about this at the moment as these are already defined for us.

The last parameter here `config.nsga2` is linked to a multi-objective evolutionary algorithm which will be discussed in Tutorial $.

***

## Step 3: Define the ESN network

Next, we will set specific details for our network. In this example, we will implement an ESN with leaky neurons (LI-ESN) -- details on leaky ESNs can be found in the [practical guide to ESNs](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.720.616&rep=rep1&type=pdf) and [Jaeger's paper.](https://www.sciencedirect.com/science/article/pii/S089360800700041X) )


&nbsp;&nbsp;`config.leakOn = 1;                           % add leak states`

&nbsp;&nbsp;`config.AddInputStates = 1;                   % concat the input to the reservoir states, i.e. used by the readout`

&nbsp;&nbsp;`config.regParam = 10e-5;                     % training regulariser. Reduces magnitude of output weights`

&nbsp;&nbsp;`config.sparseInputWeights = 0;               % define a sparse input layer`

&nbsp;&nbsp;`config.restricedWeight = 0;                  % restrict weights between [0.2 0.4. 0.6 0.8 1]`

&nbsp;&nbsp;`config.evolvedOutputStates = 0;              % sub-sample the reservoir states to produce output (is evolved)`

&nbsp;&nbsp;`config.evolveOutputWeights = 0;              % evolve readout rather than train`

The first parameter `config.leakOn` sets up our LI-ESN. The next parameter `config.AddInputStates` concatenates the inputs to the reservoir states, i.e. they are supplied and have weights assigned at the readout layer. This often improves performance as the readout has access to the original input data.

The default training algorithm used in all of my work is ridge regression with _Tikhonov regularization_. The parameter `config.regParam` relates to the default regularisation coefficient (Beta) used in the training process. A sufficiently low value will reduce the magnitude of the output weights, thus reducing over-fitting to the data.

> Note: During the validation step, Beta is automatically picked. This often makes `config.regParam` redundant.

The rest of the parameters are all set to zero as they will not be used in this tutorial. If you are interested, check out the little descriptions given for each in the code.

***

## Step 4: Setup the Microbial Genetic Algorithm (M-GA)

The genetic algorithm used in this script is the Microbial GA. Details on the M-GA can be found in Harvey's [paper](http://users.sussex.ac.uk/~inmanh/MicrobialGA_ECAL2009.pdf). The M-GA is a powerful and simple _steady-state_ genetic algorithm that provides Elitism for free and speciation through the _deme_ parameter. It also works really well for distributed, asynchronous applications.

Here is a basic overview of the algorithm: 
<br>
<p align="center"> 
<img src="M_GA.png" alt="Microbial GA" width="500">
</p>
<br><br>

It works using horizontal gene transfer where the weakest individuals are not wiped from the population after each generation, instead, they are "infected" taking on the genetic makeup of the fitter individuals.

The psuedo code for the tournament selection process is: 
<br>
<p align="center"> 
<img src="tournGA.PNG" width="500">
</p>
<br>

For the selection process, the population is distributed geographically on a ring. The deme size parameter effectively defines the size of subpopulations, limiting selection and recombination.
<br>
<p align="center"> 
<img src="deme.PNG" width="500">
</p>
<br>


In this code, the following parameters define the basic population size, the number of generations, recombination rate, mutation rate and deme size:

&nbsp;&nbsp;`config.numTests = 1;                        % num of runs`

&nbsp;&nbsp;`config.popSize = 100;                       % large pop better`

&nbsp;&nbsp;`config.totalGens = 1000;                    % num of gens`

&nbsp;&nbsp;`config.mutRate = 0.1;                       % mutation rate`

&nbsp;&nbsp;`config.deme_percent = 0.2;                  % speciation percentage`

&nbsp;&nbsp;`config.deme = round(config.popSize*config.deme_percent);`

&nbsp;&nbsp;`config.recRate = 0.5;                       % recombination rate`



***

## Step 5: Retrieve the dataset
 
To retrieve the data set, we call the function `selectDataset()`. Inside this function, there are multiple predefined tasks related to reservoir computing and machine learning in general.

Set `config.dataSet = 'Laser' and this retrieve the relevant data, such as training and test data, as well as washout period (required in systems with memory that start from a zero state) and the measure to calculate error/fitness.

&nbsp;&nbsp;`config.dataSet = 'Laser';                 % Task to evolve to`

&nbsp;&nbsp;`[config.trainInputSequence,config.trainOutputSequence,config.valInputSequence,config.valOutputSequence,...`
  &nbsp;&nbsp;  `config.testInputSequence,config.testOutputSequence,config.nForgetPoints,config.errType,config.queueType] = selectDataset(config.dataSet);`

&nbsp;&nbsp;`[config,figure3,figure4] = getDataSetInfo(config);`

The last function `getDataSetInfo()`, retrieves additional parameters that are defined elsewhere. This is currently a little cumbersome, and possibly confusing. The parameters here are little more specific to individual reservoir types and tasks. If in doubt, check and modify these as you wish. Most don't need modifying. 

***

## Step 6: Set other general parameters

There are a number of general parameters that can be modified. These include: visualising the current fitness, using the MATLABs parallel toolbox, reservoir metrics to apply at the end of a run, and using an asynchronous population.


&nbsp;&nbsp;`config.genPrint = 10;                       % gens to display achive and database`

&nbsp;&nbsp;`config.startTime = datestr(now, 'HH:MM:SS');`

&nbsp;&nbsp;`figure1 =figure;`

&nbsp;&nbsp;`config.saveGen = 1000;                       % save at gen = saveGen`

&nbsp;&nbsp;`config.parallel = 1;                        % use parallel toolbox`

&nbsp;&nbsp;`config.multiOffspring = 0;                  % multiple tournament selection and offspring in one cycle`

&nbsp;&nbsp;`config.numSyncOffspring = config.deme;      % length of cycle/synchronisation step`

&nbsp;&nbsp;`config.use_metric =[1 1 0];                 % metrics to use = [KR GR LE]`

&nbsp;&nbsp;`config.record_metrics = 0;`

***

## Step 7: Run the code

Now we are set up, let's run the code!


First, it will evaluate the initial population. 

<br>
<p align="center"> 
<img src="laser_popEval.PNG" width="1000">
</p>
<br>

Then, it will run through the generations until it reaches 1000 gens:

<br>
<p align="center"> 
<img src="laser_100gens.PNG" width="1000">
</p>
<br>

<br>
<p align="center"> 
<img src="laser_1000gens.PNG" width="1000">
</p>
<br>

And that's it!

Next, we will look into a bit more detail about how it works. This will then help us to design new reservoirs and use them with M-GA... 

***

