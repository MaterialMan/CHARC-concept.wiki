In this first tutorial, we will evolve a basic Echo State Network (ESN) to solve the _Santa Fe laser time-series_ prediction task.

**Step 1:** Setup the environment and set the parameters
- Add the repository to the Matlab path.
- Open the script CHARC-Framework/Evolve to Task/**EvolveSubstrateToTask.m** 

When implementing a basic ESN we use the Reservoir of reservoirs (RoR) architecture. Details about RoR can be found in Tutorial $. To set the type of reservoir, change "config.resType" to the string 'RoR'. The most basic RoR (consisting of only one reservoir) implements an ESN. To implement an ESN set "maxMajorUnits=1", then decide the size of the network, say 25 neurons, using "config.maxMinorUnits = 25;":

%% Setup
% type of network to evolve
config.resType = 'RoR';                     % Using the Reservoir of reservoirs (RoR) architecture
config.maxMinorUnits = 25;                  % num of nodes in subreservoirs
config.maxMajorUnits = 1;                   % num of subreservoirs. For basic ESN this should be 1.
config = selectReservoirType(config);       % get correct functions for type of reservoir
config.nsga2 = 0;                           % set to 1 if using the NSGA-II algorithm

Next, set specific details for the network:

%% Network details
config.leakOn = 0;                          % add leak states
config.AddInputStates = 0;                  % add input to states
config.regParam = 10e-5;                    % training regulariser
config.sparseInputWeights = 0;              % use sparse inputs
config.restricedWeight = 0;                  % restrict weights between [0.2 0.4. 0.6 0.8 1]
config.evolvedOutputStates = 0;             % sub-sample the states to produce output (is evolved)
config.evolveOutputWeights = 0;             % evolve rather than train