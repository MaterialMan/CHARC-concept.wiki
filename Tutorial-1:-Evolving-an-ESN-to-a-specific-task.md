In this first tutorial, we will evolve a basic Echo State Network (ESN) to solve the _Santa Fe laser time-series_ prediction task.

**Step 1:** Setup the environment and set the parameters
- Add the repository to the Matlab path.
- Open the script CHARC-Framework/Evolve to Task/**EvolveSubstrateToTask.m** 

When implementing a basic ESN we use the Reservoir of reservoirs (RoR) architecture. Details about RoR can be found in Tutorial $. To set the type of reservoir, change "config.resType" to the string 'RoR'. The most basic RoR (consisting of only one reservoir) implements an ESN. To implement an ESN set "maxMajorUnits=1", then decide the size of the network, say 25 neurons, using "config.maxMinorUnits = 25;":

_%% Setup_
_% type of network to evolve_
_config.resType = 'RoR';                     % Using the Reservoir of reservoirs (RoR) architecture_
_config.maxMinorUnits = 25;                  % num of nodes in subreservoirs_
_config.maxMajorUnits = 1;                   % num of subreservoirs. For basic ESN this should be 1._
_config = selectReservoirType(config);       % get correct functions for type of reservoir_
_config.nsga2 = 0;                           % set to 1 if using the NSGA-II algorithm_

Next, set specific details for the network. In this example, we are only interested in: applying leaky neurons (config.leakOn) 

_%% Network details_
_config.leakOn = 0;                          % add leak states_
_config.AddInputStates = 0;                  % concat the input to the reservoir states, i.e. used by the readout_
_config.regParam = 10e-5;                    % training regulariser. Reduces magnitude of output weights_
_config.sparseInputWeights = 0;              % define a sparse input layer_
_config.restricedWeight = 0;                 % restrict weights between [0.2 0.4. 0.6 0.8 1]_
_config.evolvedOutputStates = 0;             % sub-sample the reservoir states to produce output (is evolved)_
_config.evolveOutputWeights = 0;             % evolve readout rather than train_



_%% Evolutionary parameters_
_config.numTests = 1;                        % num of runs_
_config.popSize = 100;                       % large pop better_
_config.totalGens = 2000;                    % num of gens_
_config.mutRate = 0.1;                       % mutation rate_
_config.deme_percent = 0.2;                  % speciation percentage_
_config.deme = round(config.popSize*config.deme_percent);_
_config.recRate = 0.5;                       % recombination rate_

_%% Task parameters_
_config.dataSet = 'autoencoder';                 % Task to evolve for_
_[config.trainInputSequence,config.trainOutputSequence,config.valInputSequence,config.valOutputSequence,..._
    _config.testInputSequence,config.testOutputSequence,config.nForgetPoints,config.errType,config.queueType] = selectDataset(config.dataSet);_

_[config,figure3,figure4] = getDataSetInfo(config);_

_%% general params_
_config.genPrint = 10;                       % gens to display achive and database_
_config.startTime = datestr(now, 'HH:MM:SS');_
_figure1 =figure;_
_config.saveGen = 1000;                        % save at gen = saveGen_
_config.parallel = 1;                        % use parallel toolbox_
_config.multiOffspring = 0;                  % multiple tournament selection and offspring in one cycle_
_config.numSyncOffspring = config.deme;      % length of cycle/synchronisation step_
_config.use_metric =[1 1 0];                 % metrics to use = [KR GR LE]_
_config.record_metrics = 0;_