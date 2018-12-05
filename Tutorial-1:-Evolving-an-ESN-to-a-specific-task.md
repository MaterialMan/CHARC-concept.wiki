
***

# Evolving an ESN for chaotic time-series prediction

In this first tutorial, we will evolve a basic _Echo State Network_ (ESN) to predict data one time-step into the future given the _Santa Fe laser time-series_ prediction data set. 

General information about ESNs can be found on Jaeger's scholarpedia page [here](http://www.scholarpedia.org/article/Echo_state_network). A useful practical guide to creating and training ESNs can be found [here.](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.720.616&rep=rep1&type=pdf)

The example task we will look at is the Santa Fe time-series Competition Data (dataset A) which can be found in MATLABs Deep learning Toolbox [sample data sets](https://uk.mathworks.com/help/deeplearning/gs/deep-learning-toolbox-sample-data-sets.html).

<br><br>
<p align="center"> 
<img src="ESN.png">
</p>
<br><br>

***

## Step 1: Setup the environment 
- Add the repository to the Matlab path.
- Open the script CHARC-Framework/Evolve to Task/**EvolveSubstrateToTask.m** 

<br>
<p align="center"> 
<img src="AddtoPath.PNG">
</p>
<br><br>

***

## Step 2: Load the ESN reservoir

When implementing a basic ESN we use the Reservoir of reservoirs (RoR) architecture. More details about RoR can be found in Tutorial $. 

To set the type of reservoir we want to use, change `config.resType` to the string _'RoR'_. The most basic RoR (consisting of only one reservoir) implements a basic ESN. To do this, set `config.maxMajorUnits = 1` then decide the size of the network. For example, say 25 neurons, using `config.maxMinorUnits = 25`


`config.resType = 'RoR';                     % type of network to evolve`

`config.maxMinorUnits = 25;                  % num of nodes in subreservoirs`

`config.maxMajorUnits = 1;                   % num of subreservoirs. For basic ESN this should be 1.`

`config = selectReservoirType(config);       % get correct functions for type of reservoir`

`config.nsga2 = 0;                           % set to 1 if using the NSGA-II algorithm`


The function `selectReservoirType()` collects and casts the relevant functions that will be needed to run the script. We don't need to worry about this at the moment as these are already defined for us.

The last parameter here `config.nsga2` is linked to a multi-objective evolutionary algorithm which will be discussed in Tutorial $.

***

## Step 3: Define the ESN network

Next, we will set specific details for our network. In this example, we will implement an ESN with leaky neurons (LI-ESN) -- details on leaky ESNs can be found in the [practical guide to ESNs](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.720.616&rep=rep1&type=pdf) and [Jaeger's paper.](https://www.sciencedirect.com/science/article/pii/S089360800700041X) )


`config.leakOn = 1;                           % add leak states`

`config.AddInputStates = 1;                   % concat the input to the reservoir states, i.e. used by the readout`

`config.regParam = 10e-5;                     % training regulariser. Reduces magnitude of output weights`

`config.sparseInputWeights = 0;               % define a sparse input layer`

`config.restricedWeight = 0;                  % restrict weights between [0.2 0.4. 0.6 0.8 1]`

`config.evolvedOutputStates = 0;              % sub-sample the reservoir states to produce output (is evolved)`

`config.evolveOutputWeights = 0;              % evolve readout rather than train`

The first parameter `config.leakOn` sets up our LI-ESN. The next parameter `config.AddInputStates` concatenates the inputs to the reservoir states, i.e. they are supplied and have weights assigned at the readout layer. This often improves performance as the readout has access to the original input data.

The default training algorithm used in all of my work is ridge regression with _Tikhonov regularization_. The parameter `config.regParam` relates to the default regularisation coefficient (Beta) used in the training process. A sufficiently low value will reduce the magnitude of the output weights, thus reducing over-fitting to the data.

> Note: During the validation step, Beta is automatically picked. This often makes `config.regParam` redundant.

The rest of the parameters are all set to zero as they will not be used in this tutorial. If you are interested, check out the little descriptions given for each in the code.

***

## Step 4: Setup the Microbial Genetic Algorithm (M-GA)

The genetic algorithm used in this script is the Microbial GA. Details on the M-GA can be found in Harvey's [paper](http://users.sussex.ac.uk/~inmanh/MicrobialGA_ECAL2009.pdf). The M-GA is a powerful and simple _steady-state_ genetic algorithm that provides Elitism for free and speciation through the _deme_ parameter. It also works really well for distributed, asynchronous applications.

<br>
<p align="center"> 
<img src="M_GA.png" alt="Microbial GA" width="500">
</p>
<br><br>

It works using horizontal gene transfer where the weakest individuals are not wiped from the population after each generation, instead, they are "infected" taking on the genetic makeup of the fitter individuals.

The psuedo code for the tournament selection process is as follows: 
<br>
<p align="center"> 
<img src="tournGA.PNG" width="500">
</p>
<br>

For the M-GA, the population is distributed geographically on a ring. The deme size parameter effectively defines the size of subpopulations, limiting selection and recombination.
  
<br>
<p align="center"> 
<img src="deme.PNG" width="500">
</p>
<br>

The following parameters define the basic population size, the number of generations, recombination rate, mutation rate and deme size:

`config.numTests = 1;                        % num of runs`

`config.popSize = 100;                       % large pop better`

`config.totalGens = 2000;                    % num of gens`

`config.mutRate = 0.1;                       % mutation rate`

`config.deme_percent = 0.2;                  % speciation percentage`

`config.deme = round(config.popSize*config.deme_percent);`

`config.recRate = 0.5;                       % recombination rate`



***


%% Task parameters_
config.dataSet = 'autoencoder';                 % Task to evolve for
[config.trainInputSequence,config.trainOutputSequence,config.valInputSequence,config.valOutputSequence,...
    config.testInputSequence,config.testOutputSequence,config.nForgetPoints,config.errType,config.queueType] = selectDataset(config.dataSet);

[config,figure3,figure4] = getDataSetInfo(config);

***

%% general params
config.genPrint = 10;                       % gens to display achive and database
config.startTime = datestr(now, 'HH:MM:SS');
figure1 =figure;
config.saveGen = 1000;                        % save at gen = saveGen
config.parallel = 1;                        % use parallel toolbox
config.multiOffspring = 0;                  % multiple tournament selection and offspring in one cycle
config.numSyncOffspring = config.deme;      % length of cycle/synchronisation step
config.use_metric =[1 1 0];                 % metrics to use = [KR GR LE]
config.record_metrics = 0;