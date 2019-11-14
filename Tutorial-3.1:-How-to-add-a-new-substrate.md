
<br><br>
<p align="center"> 
<img src="addreservoir_workflow.png">
</p>
<br><br>

***

In this tutorial, we look at how to add a new reservoir system.

Adding a new reservoir requires only four functions to be defined. To help create these functions, four templates are provided [here](https://github.com/MaterialMan/CHARC/tree/master/Support%20files/reservoir-type/_Template%20Reservoir) and explained in this tutorial. Depending on the reservoir system, some of the functions might deviate from the templates, but the basic conventions should be kept to ensure things run smoothly.

***

## Step 1: Set function pointers

First, let's look at the function `selectReservoirType()`. This holds a list of function handles that will be called during each evolutionary run.

The 4 function handles are: 
* _createFcn_   -- Function that defines the genetic encoding and creates the initial population
* _assessFcn_   -- Function used to define, perturb and observe the reservoir system
* _mutFcn_      -- The mutation function. This contains the mechanism to mutate reservoir parameters.
* _recFcn_      -- The recombination function. Similar to the mutation function but only swaps genes between winner and loser.

**Important: None of the master scripts (runCHARC.m, MicrobialGA, etc.) in this repository will work if any of these are missing!**

To add a new reservoir system, a new case statement in `selectReservoirType.m` is needed. Here is an example:

<pre><code>
%% Types of reservoirs available
% If creating a new reservoir, add a case statement here to point to
% necessary functions

function config = selectReservoirType(config)

switch(config.res_type)
case 'reservoirName' 
   config.createFcn = @createReservoirName;
   config.assessFcn = @collectReservoirName;
   config.mutFcn = @mutateReservoirName;
   config.recFcn = @recombReservoirName;

......
</code></pre>

Place something similar to this in the function and the master scripts should call the new functions when running the main code.

***

## Step 2: Define the reservoir create function

Next, the _createFcn_ should be completed. This will describe each instance of the reservoir (parameters and general structure) and output a population of these reservoirs for later evaluation. In evolutionary algorithm terms, this will create and represent the _genotype_/genetic encoding.

As a guide, use the createFcn template: (found in ../reservoir-type/_Template Reservoir)
<pre><code>
%% create_ReservoirName_.m
% Template function to define reservoir parameters. Use this as a guide when
% creating a new reservoir.
%
% How this function looks at the end depends on the reservoir. However,
% everything below is typically needed to work with all master scripts.
% Tip: Try to maintain the order as structures keep this ordering.
% This is called by the @config.createFcn pointer.

function population = create_ReservoirName_(config)

%% Reservoir Parameters
for pop_indx = 1:config.pop_size
    
    % add performance placeholders
    population(pop_indx).train_error = 1;
    population(pop_indx).val_error = 1;
    population(pop_indx).test_error = 1;
    
    % add single bias node
    population(pop_indx).bias_node = 1;
    
    % assign input/output count
    if isempty(config.train_input_sequence)
        population(pop_indx).n_input_units = 1;
        population(pop_indx).n_output_units = 1;
    else
        population(pop_indx).n_input_units = size(config.train_input_sequence,2);
        population(pop_indx).n_output_units = size(config.train_output_sequence,2);
    end
    
    % iterate through subreservoirs
    for i = 1:config.num_reservoirs
        
        %define num of units
        population(pop_indx).nodes(i) = config.num_nodes(i);
        
        % Scaling and leak rate
        population(pop_indx).input_scaling(i) = 2*rand-1; %increases nonlinearity
        population(pop_indx).leak_rate(i) = rand;
        
        % input weights
        if config.sparse_input_weights
            input_weights = sprand(population(pop_indx).nodes(i),  population(pop_indx).n_input_units+1, 0.1);
            input_weights(input_weights ~= 0) = ...
                2*input_weights(input_weights ~= 0)  - 1;
            population(pop_indx).input_weights{i} = input_weights;
        else
            population(pop_indx).input_weights{i} = 2*rand(population(pop_indx).nodes(i),  population(pop_indx).n_input_units+1)-1;
        end
        
        % add other necessary parameters
        % e.g., population(pop_indx).param1(i) = rand
        
        % individual should keep track of final state for certain tasks
        population(pop_indx).last_state{i} = zeros(1,population(pop_indx).nodes(i));
    end
    
    %track total nodes in use
    population(pop_indx).total_units = 0;
    
    %% weights and connectivity of all reservoirs
    for i= 1:config.num_reservoirs
        
        for j= 1:config.num_reservoirs
            
            % If used, add internal connectivity weights 'W{i==j}' of networks here
            
            % Assign scaling for inner weights here, e.g. 'W_scaling(i) = rand'
            
            % If multiple reservoirs are connected, add connectivity weight matrix
            % `W{i!=j}` here. This should be place in off-diagnal positions
        end
        % count total nodes including sub-reservoir nodes
        population(pop_indx).total_units = population(pop_indx).total_units + population(pop_indx).nodes(i);
    end  
    % Add random output weights - these are typically trained for tasks but
    % can be evolved as well
    if config.add_input_states
        population(pop_indx).output_weights = 2*rand(population(pop_indx).total_units + population(pop_indx).n_input_units, population(pop_indx).n_output_units)-1;
    else
        population(pop_indx).output_weights = 2*rand(population(pop_indx).total_units, population(pop_indx).n_output_units)-1;
    end  
    % Add placeholder for behaviours
    population(pop_indx).behaviours = [];   
end
</code></pre>

Many of the variables defined are placeholders for other functions during the search/evaluation process. 

Remember to add all substrate-specific parameters that you want to manipulate during the search process. Other substrate parameters such as constants can be placed in another file [getAdditionalParameters.m](https://github.com/MaterialMan/CHARC/blob/working-branch/Support%20files/other/getAdditionalParameters.m) (more on this later).


***

## Step 3: Define the reservoir assess function 

In this function, we define how the reservoir will be perturbed, i.e., how the input will be provided and how states will be calculated. This is typically the most challenging part and requires domain knowledge for the best results.

This function can vary significantly depending on a number of factors, such as whether the system is discrete or continuous, and how the input will be injected into the system. In the latter, we might decide to provide a time-multiplexed signal, injecting the input only at certain time intervals, allowing the states of the system to settle or diverge.
 
It might be the case, that at first, adding multiple sub-reservoirs is an over-complication when starting with a new substrate. If so, remove the section that calculates and adds the previous states of other sub-reservoirs. 
 
Many of the design decisions here are therefore left to the user (tip: see other reservoir-types for examples). Keeping everything before and after the state calculation is typically the only thing required.

<pre><code>
%% assess_ReservoirName_.m
% Template function to collect reservoir states. Use this as a guide when
% creating a new reservoir.
%
% How this function looks at the end depends on the reservoir. However,
% everything below is typically needed to work with all master scripts.
%
% This is called by the @config.assessFcn pointer.

function[final_states,individual] = assess_ReservoirName_(individual,input_sequence,config)

%if single input entry, add previous state
if size(input_sequence,1) == 1
    input_sequence = [zeros(size(input_sequence)); input_sequence];
end

% pre-allocate state matrices
for i= 1:config.num_reservoirs
    if size(input_sequence,1) == 2
        states{i} = individual.last_state{i};
    else
        states{i} = zeros(size(input_sequence,1),individual.nodes(i));
    end
    x{i} = zeros(size(input_sequence,1),individual.nodes(i));
end

% pre-assign anything that can be calculated before running the reservoir

% Calculate reservoir states - general state equation for multi-reservoir system: x(n) = f(Win*u(n) + S)
for n = 2:size(input_sequence,1)
    
    for i= 1:config.num_reservoirs % cycle through sub-reservoirs      
        for k= 1:config.num_reservoirs % collect previous states of all sub-reservoirs and multiply them by the connecting matrices `W`
            x{i}(n,:) = x{i}(n,:) + ((individual.W{i,k}*individual.W_scaling(i,k))*states{k}(n-1,:)')';
        end
        
        % Calaculate current state when combined with input signal.
        % This line will depend on the reservoir, below is just an example: 
        % ... states{i}(n,:) = individual.activ_Fcn{1}(((individual.input_weights{i}*individual.input_scaling(i))*([individual.bias_node input_sequence(n,:)])')+ x{i}(n,:)');        
    end
end

% Add leak states, if used
if config.leak_on
    states = getLeakStates(states,individual,input_sequence,config);
end

% Concat all states for output weights
final_states = [];
for i= 1:config.num_reservoirs
    final_states = [final_states states{i}];  
    %assign last state variable
    individual.last_state{i} = states{i}(end,:);
end

% Concat input states
if config.add_input_states == 1
    final_states = [final_states input_sequence];
end

% Remove washout and output final states
final_states = final_states(config.wash_out+1:end,:); 
</code></pre>


***

## Step 4: Define the reservoir mutation function 

This function and the recombination function are relatively easy to implement. In most cases, the template will be enough unless you want to add more complicated mutation mechanisms. In general, the mutation mechanism used in the template performs fixed-point mutations set by the mutation rate constant (in each master script), i.e., selects random genes and changes them within user-defined bounds. 

<pre><code>
%% mutate_ReservoirName_.m
% Template function to mutate the offspring reservoir. Use this as a guide when
% creating a new reservoir.
%
% How this function looks at the end depends on the reservoir. However,
% everything below is typically needed to work with all master scripts.
%
% This is called by the @config.mutateFcn pointer.
%
% Additional details:
% - Number of weights mutated is based on mut_rate; 50% chance to change existing weight or remove it

function offspring = mutate_ReservoirName_(offspring,config)
     
% params - input scaling and leak rate
input_scaling = offspring.input_scaling(:);
pos =  randperm(length(input_scaling),sum(rand(length(input_scaling),1) < config.mut_rate));
input_scaling(pos) = 2*rand(length(pos),1)-1;
offspring.input_scaling = reshape(input_scaling,size(offspring.input_scaling));

leak_rate = offspring.leak_rate(:);
pos =  randperm(length(leak_rate),sum(rand(length(leak_rate),1) < config.mut_rate));
leak_rate(pos) = rand(length(pos),1);
offspring.input_scaling = reshape(leak_rate,size(offspring.leak_rate));

% mutate other parameters - template below
% temp_variable_name = offspring.parameter(:);
% pos =  randperm(length(temp_variable_name),sum(rand(length(temp_variable_name),1) < config.mut_rate));
% temp_variable_name (pos) = 2*rand(length(pos),1);
% offspring.parameter = reshape(temp_variable_name,size(offspring.parameter));

% cycle through all sub-reservoirs
for i = 1:config.num_reservoirs

    % mutate input weights
    input_weights = offspring.input_weights{i};
    pos =  randperm(length(input_weights),ceil(config.mut_rate*length(input_weights)));
    for n = 1:length(pos)
        if rand < 0.5 % 50% chance to zero weight
            input_weights(pos(n)) = 0;
        else
            input_weights(pos(n)) = 2*rand-1;
        end
    end
    offspring.input_weights{i} = reshape(input_weights,size(offspring.input_weights{i}));
        
    % Add additional sub-reservoir specific changes
    % e.g., connection matrix 'W'
    %     for j = 1:config.num_reservoirs
    %         W = offspring.W{i,j}(:);
    %         % select weights to change
    %         pos =  randperm(length(W),ceil(config.mut_rate*length(W)));
    %         for n = 1:length(pos)
    %             if rand < 0.5 % 50% chance to zero weight
    %                 W(pos(n)) = 0;
    %             else
    %                 W(pos(n)) = 2*rand-1;
    %             end   
    %         end
    %         offspring.W{i,j} = reshape(W,size(offspring.W{i,j}));
    %     end    
end

% mutate output weights
if config.evolve_output_weights
    output_weights = offspring.output_weights(:);
    pos =  randperm(length(output_weights),ceil(config.mut_rate*length(output_weights)));
 
    for n = 1:length(pos)
        if rand > 0.75 % 75% chance to zero weight
            output_weights(pos(n)) = 0;
        else
            output_weights(pos(n)) = 2*rand-1;
        end
    end
    offspring.output_weights = reshape(output_weights,size(offspring.output_weights));
end
</code></pre>
***

## Step 5: Define the reservoir recombination/infection function 

In this function, a percentage of genes (set by `config.rec_rate`) will be replaced in the losing individual with genes from the winning individual.

The recombination function is again simple to implement. Just use the template to manipulate/mix the substrate-specific parameters defined in each individual reservoir.

<pre><code>
%% recomb_ReservoirName_.m
% Template function to recombine/infect an individual to create the new offspring reservoir. Use this as a guide when
% creating a new reservoir.
%
% How this function looks at the end depends on the reservoir. However,
% everything below is typically needed to work with all master scripts.
%
% This is called by the @config.recombFcn pointer.

function loser = recomb_ReservoirName_(winner,loser,config)
% params - input_scaling, leak_rate,
W= winner.input_scaling(:);
L = loser.input_scaling(:);
pos = randperm(length(L),ceil(config.rec_rate*length(L)));         
L(pos) = W(pos);
loser.input_scaling = reshape(L,size(loser.input_scaling));

W= winner.leak_rate(:);
L = loser.leak_rate(:);
pos = randperm(length(L),ceil(config.rec_rate*length(L)));         
L(pos) = W(pos);
loser.leak_rate = reshape(L,size(loser.leak_rate));

% Template: recombine other parameters
% W= winner.parameter(:);
% L = loser.parameter(:);
% pos = randperm(length(L),ceil(config.rec_rate*length(L)));
% L(pos) = W(pos);
% loser.parameter = reshape(L,size(loser.parameter));

% cycle through sub-reservoirs
for i = 1:config.num_reservoirs
    
    % input weights
    W= winner.input_weights{i}(:);
    L = loser.input_weights{i}(:);
    pos = randperm(length(L),ceil(config.rec_rate*length(L)));         
    L(pos) = W(pos);
    loser.input_weights{i} = reshape(L,size(loser.input_weights{i}));
    
    % add additional sub-reservoir specific changes
    % e.g., inner weights
    %     for j = 1:config.num_reservoirs
    %         W= winner.W{i,j}(:);
    %         L = loser.W{i,j}(:);
    %         pos = randperm(length(L),ceil(config.rec_rate*length(L)));         
    %         L(pos) = W(pos);
    %         loser.W{i,j} = reshape(L,size(loser.W{i,j}));
    %     end   
end

% for output weights
if config.evolve_output_weights
    W= winner.output_weights(:);
    L = loser.output_weights(:);
    pos = randperm(length(L),ceil(config.rec_rate*length(L)));         
    L(pos) = W(pos);
    loser.output_weights = reshape(L,size(loser.output_weights));
end
</code></pre>


***

## Step 6: Define any additional constant parameters (getAdditionalParameters.m)

The last step is to add substrate-specific parameters that can be kept as constants, i.e., do not change during the search process.

There are a number of default parameters that are set every time the `getAdditionalParameters()` function is called. These can be replaced when a specific substrate is used. Examples of variables you might consider changing are: `config.leak_on` -> whether a leak rate will be applied, and `config.add_input_states` -> whether to add weighted inputs to the reservoir states.

<pre><code>
%% Define additional params for particular reservoirs and tasks
% overflow for params that can be changed. This is called by all main scripts
function [config] = getAdditionalParameters(config)       
.....

%% Set Default parameters
config.num_reservoirs = length(config.num_nodes);% num of subreservoirs. Default ESN should be 1.
config.leak_on = 1;                           % add leak states
config.add_input_states = 1;                  %add input to states
config.sparse_input_weights = 0;              % use sparse inputs
config.evolve_output_weights = 0;             % evolve rather than train

config.multi_activ = 0;                      % use different activation funcs
config.activ_list = {@tanh};                % what activations are in use when multiActiv = 1
config.training_type = 'Ridge';              % blank is psuedoinverse. Other options: Ridge, Bias,RLS

% default reservoir input scale
config.scaler = 1;                          % this may need to change for different reservoir systems that don't fit to the typical neuron range, e.g. [-1 1]
config.discrete = 0;
%% Change/add parameters depending on reservoir type
% This section is for additional parameters needed for different reservoir
% types. If something is not here, it is most likely in the
% reservoir-specific @createFcn

.......
</code></pre>


To replace the default parameters, add a case statement for the new substrate. Then, change/reset any desired parameters. As a guide, two examples are given below for ELMs and graph-based reservoirs:

<pre><code>
......
switch(config.res_type)
    
    case 'ELM'
        config.leak_on = 0;                           % add leak states
       
    case 'Graph'
        config.graph_type= {'Torus'};            % Define substrate. Add graph type to cell array for multi-reservoirs
        % Examples: 'Hypercube','Cube'
        % 'Torus','L-shape','Bucky','Barbell','Ring'
        % 'basicLattice','partialLattice','fullLattice','basicCube','partialCube','fullCube',ensembleLattice,ensembleCube,ensembleShape
        config.self_loop = [1];               % give node a loop to self. Must be defined as array.
        config.torus_rings = config.num_nodes;
        
        if length(config.graph_type) ~= length(config.num_nodes) && length(config.self_loop) ~= length(config.num_nodes)
            error('Number of graph types does not match number of reservoirs. Add more in getDataSetInfo.m')
        end

.......
</code></pre>

If parameters are required for certain tasks, they can also be added in this function. Again, add an additional case statement to initialise parameters for specific tasks. Two examples are given below:

<pre><code>
.......

%% Task parameters - now apply task-specific parameters
% If a task requires additional parameters, or resetting from defaults, add
% here.
switch(config.dataset)  
    case 'autoencoder'
        config.leak_on = 0;                          % add leak states
        config.add_input_states = 0;
        config.figure_array = [config.figure_array figure figure];
        config.sparse_input_weights = 0;
        
    case 'poleBalance'
        config.time_steps = 1000;
        config.simple_task = 2;
        config.pole_tests = 2;
        config.velocity = 1;
        config.run_sim = 0;
        config.testFcn = @poleBalance;
        config.evolve_output_weights = 1;
        config.add_input_states = 0;       
.......
</code></pre>

***

# Completed? now debug...

Once these functions are complete, there may be some debugging required to make sure everything works smoothly. Running the new substrate in `runCHARC.m` is a good first step. When doing this, set `config.res_type = reservoirName` and turn off `config.parallel = 0`. If the substrate works with CHARC, it most likely works with everything else. Tip: Typical errors are matrices mismatches and missing variables.