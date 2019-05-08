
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

When implementing a basic ESN we use the Reservoir of reservoirs (RoR) architecture. More details about RoR can be found in Tutorial 1.3. 

To set the type of reservoir we want to use, change `config.resType` to the string _'RoR'_. The most basic RoR (consisting of only one reservoir) implements a basic ESN. To do this, set `config.maxMajorUnits = 1` then decide the size of the network. For example, say 25 neurons, using `config.maxMinorUnits = 25`

~~~~
config.resType = 'RoR';                     % type of network to evolve
config.maxMinorUnits = 25;                  % num of nodes in subreservoirs
config.maxMajorUnits = 1;                   % num of subreservoirs. For basic ESN this should be 1.
config = selectReservoirType(config);       % get correct functions for type of reservoir
config.nsga2 = 0;                           % set to 1 if using the NSGA-II algorithm
~~~~

The function `selectReservoirType()` here collects the relevant function handles that will be needed to run the script. We don't need to worry about this at the moment as these are already defined for us (see Tutorial 4.1).

The last parameter here `config.nsga2` is linked to a multi-objective evolutionary algorithm which will be discussed in Tutorial 2.

***

## Step 3: Define the ESN network

Next, we will set specific details for our network. In this example, we will implement an ESN with leaky neurons (LI-ESN) -- details on leaky ESNs can be found in the [practical guide to ESNs](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.720.616&rep=rep1&type=pdf) and [Jaeger's paper.](https://www.sciencedirect.com/science/article/pii/S089360800700041X) )

~~~~
config.leakOn = 1;                           % add leak states
config.AddInputStates = 1;                   % concat the input to the reservoir states, i.e. used by the readout
config.regParam = 10e-5;                     % training regulariser. Reduces magnitude of output weights
config.sparseInputWeights = 0;               % define a sparse input layer
config.restricedWeight = 0;                  % restrict weights between [0.2 0.4. 0.6 0.8 1]
config.evolvedOutputStates = 0;              % sub-sample the reservoir states to produce output (is evolved)
config.evolveOutputWeights = 0;              % evolve readout rather than train
~~~~

The first parameter `config.leakOn` sets up our LI-ESN. The next parameter `config.AddInputStates` concatenates the inputs to the reservoir states, i.e. they are supplied and have weights assigned to them at the readout layer. This often improves performance as the readout has access to the original input data.

The default training algorithm used in this repository is ridge regression with _Tikhonov regularization_. The parameter `config.regParam` relates to the default regularisation coefficient (Beta) used in the training process. A sufficiently low value will reduce the magnitude of the output weights, thus reducing over-fitting to the data.

> Note: During the validation step, Beta is automatically picked. This often makes `config.regParam` redundant.

The rest of the parameters are all set to zero as they will not be used in this tutorial. If you are interested, check out the little descriptions given for each in the comments next to the code.

***

## Step 4: Setup the Microbial Genetic Algorithm (M-GA)

The genetic algorithm used in this script is the Microbial GA. Details on the M-GA can be found in Harvey's [paper](http://users.sussex.ac.uk/~inmanh/MicrobialGA_ECAL2009.pdf). The M-GA is a powerful and simple _steady-state_ genetic algorithm that provides Elitism for free and speciation through the _deme_ parameter. It also works really well for distributed, asynchronous applications.

Here is Harvey's basic overview of the algorithm including the selection, recombination and mutation phase: 
<br>
<p align="center"> 
<img src="M_GA.png" alt="Microbial GA" width="500">
</p>
<br><br>

It works using horizontal gene transfer where the weakest individuals are not removed from the population after each generation, instead, they are "infected" taking a percentage of the fitter individuals genes.

The selection phase is simple and usually consists of a tournament of size two. The psuedo code for the tournament selection process is: 
<br>
<p align="center"> 
<img src="tournGA.PNG" width="500">
</p>
<br>

In the selection process, the population is distributed geographically on a ring providing a notion of distance between indivduals. This distance allows us to evolve and define subpopulations, or species, that may possess similar features/genes. The deme size parameter effectively defines the size of subpopulations, thus limiting selection and recombination within a subpopulation/s.
<br>
<p align="center"> 
<img src="deme.PNG" width="500">
</p>
<br>


Next, we define parameters that govern the evolutionary algorithm. Here, the following parameters define the basic population size, the number of generations, recombination rate, mutation rate and deme size:

~~~~
config.numTests = 1;                        % num of runs
config.popSize = 100;                       % large usually pop better
config.totalGens = 1000;                    % num of gens
config.mutRate = 0.1;                       % mutation rate
config.deme_percent = 0.2;                  % speciation percentage
config.deme = round(config.popSize*config.deme_percent);
config.recRate = 0.5;                       % recombination rate
~~~~

These can be modified and experimented with, however, in general, I have found this set to be a good basis to start from. As with all GA's, you will want to find a good compromise between recombination (similar to crossover) and mutation. A big population will also work better with the deme parameter, providing bigger subpopulations.

***

## Step 5: Retrieve the dataset
 
To retrieve the working dataset, we call the function `selectDataset()`. Inside this function, there are multiple predefined tasks related to reservoir computing and machine learning. The list is not exhaustive. At the moment there is also minimal preprocessing applied, such as feature normalisation (giving data zero-mean and unit variance) and dividing the dataset into three sets; training, validation and test sets.

To apply the task, set `config.dataSet = 'Laser' and this will retrieve the relevant data. This will include the training and test data as well as values for washout period (required in systems with memory that start from a zero state) and the measure to calculate error/fitness.

~~~~
config.dataSet = 'Laser';                 % Task to evolve to

[config.trainInputSequence,config.trainOutputSequence,config.valInputSequence,config.valOutputSequence,...
  config.testInputSequence,config.testOutputSequence,config.nForgetPoints,config.errType,config.queueType] = selectDataset(config.dataSet);

[config,figure3,figure4] = getDataSetInfo(config);
~~~~

The last function `getDataSetInfo()`, retrieves additional parameters that are defined elsewhere. This is currently a little cumbersome, and maybe a little confusing. The parameters here are slightly more specific to individual reservoir types and tasks. They allow more freedom to test and play around with each reservoir. If in doubt, check and modify these as you wish. Most have descriptions and don't need modifying. 

***

## Step 6: Set other general parameters

In this code and other scripts, you will notice a set of general "house-keeping" parameters. These include: visualising the current fitness in the command window, using the MATLABs parallel toolbox (exploiting multiple cores in your PC), reservoir metrics to apply at the end of a run and whether to evaluate them and using an asynchronous population. 

The asynchronous population may be useful to some as this will allow you to further parallelise the search process, however, in my experience, I have found this results in more local searches and more evaluations, but this is usually negated by it being parallel and thus taking less time.

~~~~
config.genPrint = 10;                       % gens to display archive and database
config.startTime = datestr(now, 'HH:MM:SS');
figure1 =figure;
config.saveGen = 1000;                       % save at gen = saveGen
config.parallel = 1;                        % use parallel toolbox
config.multiOffspring = 0;                  % multiple tournament selection and offspring in one cycle
config.numSyncOffspring = config.deme;      % length of cycle/synchronisation step
config.use_metric =[1 1 0];                 % metrics to use = [KR GR LE]
config.record_metrics = 0;
~~~~

***

## Step 7: Run the code

Now we are set up, let's run the code!

First, the script will evaluate the initial population. This will loop through each individual, applying the training, validation and test data, which will assign the errors for each back in the genotype of the individual. After this, the "fittest", i.e. the one with the smallest [validation] error, will be printed in the command window. The fitness of the whole population is then stored for later use. In this example, the validation error is used as fitness, however, you are free to change this (check out the `storeError` variable). 

<br>
<p align="center"> 
<img src="laser_popEval.PNG" width="1000">
</p>
<br>

Next, it will run through each generation, performing selection, recombination and mutation until it reaches the maximum generation. In between generations, some figures/plots may appear when using different reservoir types -- you can also add your own preferred plots in here too.

Here are some screenshots at ~100 gens and 1000 gens:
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

And when we reach 1000 generations, that's it!

In this example, we don't evaluate any reservoir metrics. These can be useful for further analysis and will make sense if you play with the CHARC framework (see Tutorial 3), but for now, you can ignore them.

In general, this is the process you would use to evolve an ESN to any task. Just change the `config.dataSet' to another string, say 'NARMA10', and it will try to evolve an ESN for that task.

***

## Brief analysis

There are many parameters to play with here to improve the evolutionary search. You may also want to do further analysis on what has been evolved. For this, the MATLAB structure `genotype` will be useful. This holds all the weights and scaling parameters that have been evolved including: `genotype.esnMinor.inputWeights`, `genotype.esnMinor.spectralRadius`, `genotype.outputWeights`, etc.

Because we are using the RoR architecture, the genotype structure may look a little confusing. The most important things here are:
*  `genotype.esnMinor`: this is a structure itself and represents a sub-reservoir in the RoR architecture. A basic ESN is essentially a single sub-reservoir. It holds all the details about that individual sub-reservoir.
*  `genotype.connectWeights`: this is a cell containing sparse weight matrices that define the internal connectivity of the ESN. When a hierarchical structure is used, you will see more than one weight matrix in here. 


### Plot error vs spectral radius 

As an example of what we can do, let's plot the test set error of the population versus spectral radius. It is important to mention at this moment that the spectral radius (SR) is actually simplified in this code just to represent the internal weight **W** scaling parameter and is not the same as the absolute maximum eigenvector of the internal weight matrix, which is commonly used.

~~~~
esn = [genotype.esnMinor];  %group ESNs together
x = [genotype.testError];   %extract all test errors
y = [esn.spectralRadius];   %extract spectal radius

figure
scatter(x,y)
grid on

xlabel('Test error')
ylabel('Spectral Radius')
~~~~

<br>
<p align="center"> 
<img src="plot_laser_SR_testError.PNG" width="450">
</p>
<br>

What see in this plot, which is true in many of the tasks, is that relating single parameters directly to performance can be non-trivial. For example, we see a cluster of low errors around an SR of 0.5, but we also see a similar cluster around an SR of 1.75.

Let's add the input scaling (IS) parameter into the mix:

~~~~
x = [esn.inputScaling];
y = [esn.spectralRadius];
c = [genotype.testError];

scatter(x,y,40,c,'filled')
~~~~

<br>
<p align="center"> 
<img src="laser_ISvsSRvstestError.PNG" width="450">
</p>
<br>

Here, the test error is now represented by colour. Again, it is difficult to say what the best values are, although we can see an input scaling close to zero is not very good. The problem here is that the lowest merge with other low errors. Let's try plotting error along the x-axis again but put input scaling as the colour:

~~~~
x = [genotype.testError];
c = [esn.inputScaling];

scatter(x,y,40,c,'filled')
~~~~

<br>
<p align="center"> 
<img src="laser_testErrorvsSRvsIS.PNG" width="450">
</p>
<br>

Now we see that lowest errors appear to be around an SR of 1.8 and an IS of -0.6. In this example, it is a little hard to see the trend because the size of the ESN is quite small. Typically, when the network size increases it gets a little easier.

As I mentioned, it can be quite difficult to find exact trends. Here is another example of what you could do. First, get the mean internal weight and multiply this by the spectral radius -- this will then provide the mean weight of the network. 

~~~~
cw = [genotype.connectWeights];
for i = 1:length(cw)
 mean_cw(i) = mean(mean(full(cw{i})));
end

x = mean_cw.*[esn.spectralRadius];
y = [genotype.testError];
c = [esn.inputScaling];

figure
scatter(x,y,40,c,'filled','MarkerEdgeColor',[0 .5 .5])
grid on
xlabel('Mean(W) x Spectral Radius')
ylabel('Test error')
colormap(colorcube)
colorbar
~~~~

When we plot this in relation to test error and input scaling, we see a cluster for the lowest errors with IS around -0.6 and a mean weight of around 0.03 to 0.035.

<br>
<p align="center"> 
<img src="laser_meanWvsTestErrorvsIS.PNG" width="450">
</p>
<br>

***

## Next tutorial....

Next, we will look at how to evolve the Reservoir of reservoirs (RoR) architecture and the other hierarchical reservoirs to a task.

***

