
In this tutorial, we will look at how the code in [Tutorial 1](https://github.com/MaterialMan/CHARC-Framework/wiki/Tutorial-1:-Evolving-an-ESN-to-a-task) works.

***

First, we will look at what the function `selectReservoirType()` does. This basically holds a list of function handles that will be called during each evolutionary run.

The four function handles that are always needed are: 
* _createFcn_   -- Function that defines the genetic encoding and creates the initial population
* _assessFcn_   -- Function used to define, perturb and observe the reservoir system
* _mutFcn_      -- The mutation function. This will contain the mechanism to mutate reservoir parameters.
* _recFcn_      -- The recombination function. Similar to the mutation function but only swaps genes bewteen winner and loser.

None of the evolutionary algorithms used in this repository will work if any of these are missing.

The last parameter seen in some of these case statements is `config.hierarchy`. This is set to '1' if the reservoir system being evolved has a hierarchical structure. Only the neural network-based reservoirs currently have this architecture type, e.g. RoR, ensemble, deepESN (pipeline) and ELM.

To add a new reservoir system, we need to create a new case statement and create the accompanying functions. Here are some examples:
<br>
<p align="center"> 
<img src="selectRes.PNG">
</p>
<br>


***

## createFcn - Define genotype for Reservoir
<br>
<p align="center"> 
<img src="createDNA.PNG">
</p>
<br>


***

## _assessFcn_ - Simulate Reservoir
<br>
<p align="center"> 
<img src="assessDNA.PNG">
</p>
<br>


***

## _mutFcn_ - Mutation Function
<br>
<p align="center"> 
<img src="mutDNA.PNG">
</p>
<br>


***

## recFcn - Recombination Function
<br>
<p align="center"> 
<img src="recDNA.PNG">
</p>
<br>


***
