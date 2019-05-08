## Welcome to the **CHARC-Framework** wiki!

This repository contains MATLAB code to run the basic CHARC framework proposed in [1]. 

The following version of the framework creates a 3-dimensional _behaviour space_ using measured values of _Kernel Rank_ (KR), _Generalisation Rank_ (GR) and _Memory Capacity_ (MC). This can, of course, be adapted to take into account other "metrics" of interest too.

The _novelty search_ (NS) algorithm used to explore the behaviour space is relatively simple, based on a _**k**_-nearest neighbour search of previous behaviours. It incorporates an _archive_ (A) of previous behaviours (forming behaviour "markers" or "signposts") used to assess novelty, and a _database_ (D) to record all behaviours visited throughout the search.

This particular version of NS evolves over time using an adapted version of the _Microbial Genetic Algorithm_ (MGA). This features a steady-state population where individuals with lower fitness (novelty) are infected by individuals with greater novelty. 

Throughout the search, the explored space is measured and recorded for the final quality measure. The quality measure is designed to evaluate the substrates dynamical freedom (in terms of defined metrics), and thus its' ability to realise behaviourally unique reservoirs from the same substrate.

A total of four tasks (NARMA-10, NARMA-30, Santa Fe Laser, Nonlinear Channel Equalisation) were used in the paper for the "evaluation level". These can be found in and applied using the script: _assessDBonTasks.m_

Some basic scripts are also provided to learn the relationships between performance and properties/metrics (see /Support files/Prediction/). 

## **Characterising ESNs** (/Characterise quality/ESN)

The MATLAB script _noveltySearchGA_KRGRMC.m_ runs the framework on an ESN substrate of size _**N**_, determined by the user. 

An additional parallel version is also available, where MATLABs parallel toolbox can be used. However, if using this, you should be aware the population dynamics are slightly different, i.e. it may take more evaluations to explore a greater space, but this is offset somewhat by the number of parallel evaluations that can be done in the same time.

At the beginning of the script, various hyperparameters are set for both the novelty search algorithm and ESN substrate. These include, no. of generations to evolve, mutation and recombination rates, type of reservoir<sup>1</sup>, _k_-nearest neighbours (for novelty calculation), activation functions, etc.

<sup>1</sup> This code also integrates the Reservoir of Reservoirs (**RoR**) architecture proposed in [2]. 

## **Characterising a physical substrate** (/Characterise quality/Physical)

In this case study, a carbon nanotube/polymer mixture is characterised using NI DAQ cards interfacing with MATLAB.

The novelty search process is functionally the same, however, several additional functions are required to perturb and collect states from the material. These can be found in the support folder.


---------------------------------------------------------------------------------------------------------------
[1] Dale, Matthew, et al. "A Substrate-Independent Framework to Characterise Reservoir Computers." arXiv preprint arXiv:1810.07135 (2018).

[2] Dale, Matthew. "Neuroevolution of hierarchical reservoir computers." Proceedings of the Genetic and Evolutionary Computation Conference. ACM, 2018.