## Welcome to the **CHARC-Framework** wiki!

This repository contains MATLAB code to run the basic CHARC framework proposed in [1]. It also includes scripts to evolve any supported reservoir directly to a single task, or multiple tasks at the same time (using multi-objective optimisation). 

The following version of the framework uses a 3-dimensional _behaviour space_ measuring values for _Kernel Rank_ (KR), _Generalisation Rank_ (GR) and _Memory Capacity_ (MC). The framework also allows other "metrics" of interest too, however, currently these need to be added manually.

The adapted _novelty search_ (NS) algorithm used for the exploration process is relatively simple, based on a _**k**_-nearest neighbour search of previous behaviours. It incorporates an _archive_ (A) of previous behaviours (forming behaviour "markers" or "signposts") used to assess novelty, and a _database_ (D) to record all behaviours visited throughout the search.

This particular version of NS uses an adapted version of the _Microbial Genetic Algorithm_ (MGA). This features a steady-state population where individuals with lower fitness (novelty) are infected by individuals with greater novelty. 

During the search, the explored space is divided up into voxels and measured to give a quality value. The quality measure is designed to evaluate the substrates dynamical freedom and therefore its' ability to realise behaviourally unique reservoirs from the same substrate.

A total of four tasks (NARMA-10, NARMA-30, Santa Fe Laser, Nonlinear Channel Equalisation) were used in [1] for the "evaluation level". These can be found and applied in the script: _assessDBonTasks.m_

Some basic scripts are also provided to learn the relationships between performance and properties/metrics (see /Support files/Prediction/). 

## **Characterising ESNs** (/Characterise quality/ESN)

The MATLAB script _noveltySearchGA_KRGRMC.m_ runs the framework on any supported substrate of size _**N**_, determined by the user. 

An additional parallelised version is also available, where MATLABs parallel toolbox is used. However, if using this, be aware the population dynamics are slightly different, i.e. it may take more evaluations to explore a greater space, but this is usually offset by the number of parallel evaluations carried out in the same time-frame.

At the beginning of the script, various hyperparameters are set for both the novelty search algorithm and reservoir substrate. These include: no. of generations to evolve, mutation and recombination rates, type of reservoir<sup>1</sup>, _k_-nearest neighbours (for novelty calculation), activation functions, etc.

<sup>1</sup> This code also integrates hierarchical architectures such as the Reservoir of Reservoirs (**RoR**) architecture proposed in [2]. 

## **Characterising a physical substrate** (/Characterise quality/Physical)

As well as code for simulated reservoirs, we also have code for physical reservoirs using the National Instruments (NI) toolbox.

In the case study [1], a carbon nanotube/polymer mixture is characterised using NI DAQ cards interfacing with MATLAB.

The novelty search process is functionally the same, however, several additional functions are required to perturb and collect states from the material. These can be found in the support folder.

---------------------------------------------------------------------------------------------------------------
[1] Dale, Matthew, et al. "A Substrate-Independent Framework to Characterise Reservoir Computers." arXiv preprint arXiv:1810.07135 (2018).

[2] Dale, Matthew. "Neuroevolution of hierarchical reservoir computers." Proceedings of the Genetic and Evolutionary Computation Conference. ACM, 2018.