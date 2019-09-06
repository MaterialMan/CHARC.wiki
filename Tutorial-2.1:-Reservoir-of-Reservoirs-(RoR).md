Under construction...

In this tutorial, we will look at the code for the Reservoir-of-Reservoirs (RoR) architecture and go through the different concepts being used.

## Background

<br>
<p align="center"> 
<img src="RoR.PNG">
</p>
<br><br>

The Reservoir-of-Reservoirs architecture was formulated as a way to tackle two fundamental hurdles in reservoir computing and one hurdle very specific to physical systems: 1) standard individual reservoirs cannot feature multiple timescales and dynamics, 2) constructing/searching/training for large complex architectures can be very challenging, and 3) constructing and interfacing with large physical reservoirs is a real challenge. The idea therefore was to construct a new type of reservoir out of smaller modular sub-reservoirs with potentially very different characteristics, i.e., timescales, activation functions, connectivity, substrates, etc. Then, construct/search/train these systems through evolutionary algorithms.

As of 2019, more research is still required to better understand this evolvable architecture. Typical unanswered questions include; is there a tipping point with inter-reservoir connectivity that can exhibit the same behaviour as a large equivalent network (very useful for physical systems)? can we disentangle the flow of information that has been evolved, i.e., does it flow "up" and "down" the system? are bottlenecks and long internal loops formed? do some sub-reservoirs function as "encoders" or complex projections for other sub-reservoirs? are the evolved networks homogeneous or very different in construction?

To learn more about the Reservoir-of-Reservoirs (RoR) architecture see my paper [here](https://dl.acm.org/citation.cfm?id=3205520).

*In this tutorial we will refer to the functions: createFcn(), assessFcn() etc. If you are not sure what these refer to, go to [Tutorial 3.1: How to add a new substrate](https://github.com/MaterialMan/CHARC/wiki/Tutorial-3.1:-How-to-add-a-new-substrate). 

***

## The RoR createFcn()

First, we define "local" parameters for each sub-reservoir, such as the number of nodes, input weights and input scaling. In the current code, it is possible to have sub-reservoirs with different sizes, defined by the array 'config.num_nodes'. However, these sizes are fixed and not yet evolvable.

The code looks like this:
~~~~
% iterate through sub-reservoirs
    for i = 1:config.num_reservoirs
        
        %define num of units
        population(pop_indx).nodes(i) = config.num_nodes(i);

        % Scaling and leak rate
        population(pop_indx).input_scaling(i) = 2*rand-1; %increases nonlinearity
        population(pop_indx).leak_rate(i) = rand;
        
       %inputweights
        if config.sparse_input_weights
            input_weights = sprand(population(pop_indx).nodes(i),  population(pop_indx).n_input_units+1, 0.1); 
            input_weights(input_weights ~= 0) = ...
                2*input_weights(input_weights ~= 0)  - 1;
            population(pop_indx).input_weights{i} = input_weights;
        else
            population(pop_indx).input_weights{i} = 2*rand(population(pop_indx).nodes(i),  population(pop_indx).n_input_units+1)-1; 
        end
~~~~   
     
The next part of code assigns what activation function will be used by each sub-reservoir, and if set, each node within the sub-reservoir. This process can be turned on or off using 'config.multi_activ'. Turning this process off, and only providing one activation function, will set a global activation function for all sub-reservoirs. 

The activation function for each sub-reservoir can be set in 'getAdditionalParameters()' using 'config.activ_list'. The activation function to use is given as a pointer to a MatLab function and stored in a cell array, e.g., 'config.activ_list = {@tanh}'. In this example, the activation function will be a tanh() across all sub-reservoirs. As another example, if you had two sub-reservoirs and set the activation list to 'config.activ_list = {@sin,@cos}', one sub-reservoir would start with sine wave activation and the second, cosine activation. In this configuration, evolution will be free to set any sub-reservoir to any activation in the list if it produces a better fitness.  

If you want to evolve individual node activations, set 'config.multi_activ = 1'. As shown in the code below, a random activation function from the list will be assigned to individual nodes.

The last bit of code in this section initialises the variable 'total_units'. This will be used in the next section.

~~~~      
        %assign different activations, if necessary
        if config.multi_activ 
            activ_positions = randi(length(config.activ_list),1,population(pop_indx).nodes(i));
            for act = 1:length(activ_positions)
                population(pop_indx).activ_Fcn{i,act} = config.activ_list{activ_positions(act)};
            end
        else
            population(pop_indx).activ_Fcn = config.activ_list;
        end
        
        population(pop_indx).last_state{i} = zeros(1,population(pop_indx).nodes(i)); % recorded and used for certain tasks
    end
    
    %track total nodes in use
    population(pop_indx).total_units = 0;
~~~~

In the next part, we define each connectivity matrix for each sub-reservoir (diagonals in the cell matrix), as well as the inter-reservoir connectivity between sub-reservoirs (the off-diagonal cells in the cell matrix).

The code runs through each sub-reservoir creating a sparse connectivity matrix, setting non-zero weights between [-0.5, 0.5]. The current weight ranges and connectivity ratio can be changed manually, if needed.

The code in this section currently produces a large homogeneous network (in terms of connectivity), making it identical to a single large network. However, each weight matrix has its own scaling parameter. As the system evolves, the connectivity ratio of all sub-reservoirs and inter-reservoir connections will change.

In the last snippet of code, the total number of nodes are counted and stored in 'total_units'. This tells us how many states will be accessible for training. 

~~~~
  %% weights and connectivity of all reservoirs
    for i= 1:config.num_reservoirs
        
        for j= 1:config.num_reservoirs
            
            population(pop_indx).connectivity(i,j) =  10/population(pop_indx).nodes(i); 
            
            internal_weights = sprand(population(pop_indx).nodes(i), population(pop_indx).nodes(j), population(pop_indx).connectivity(i,j));
            internal_weights(internal_weights ~= 0) = ...
                internal_weights(internal_weights ~= 0)  - 0.5;
            
            % assign scaling for inner weights 
            population(pop_indx).W_scaling(i,j) = 2*rand;            
            population(pop_indx).W{i,j} = internal_weights; 

        end
            population(pop_indx).total_units = population(pop_indx).total_units + population(pop_indx).nodes(i); 
    end
~~~~

## The RoR assessFcn()

In this section, we discuss how the RoR states are calculated and how the sub-reservoirs affect each other.

The first bit of code which is different from the assessFcn() template is the preallocation of the activation functions. This is used when we want to evolve individual activation functions for each node. This basically speeds up the calculation in the main for loop.

~~~~
% preassign activation function calls
if config.multi_activ
    for i= 1:config.num_reservoirs
        for p = 1:length(config.activ_list)
            index{i,p} = findActiv({individual.activ_Fcn{i,:}},config.activ_list{p});
        end
    end
end
~~~~

The next part is the main for loop calculating each state for every sub-reservoir. The general update equation first calculates the inter-reservoir weights multiplied by the previous states of all sub-reservoirs; 'x{i}(n,:)'. Then, depending on what activation functions are used, we calculate the current state based on the input, input weights/scaling, node input bias and the previous sub-reservoir states.  

If only one sub-reservoir is given at creation, we can see this update equation turns into the typical Echo State Network update equation.

~~~~
%equation: x(n) = f(Win*u(n) + S)
for n = 2:size(input_sequence,1)
    
    for i= 1:config.num_reservoirs
        
        for k= 1:config.num_reservoirs
            x{i}(n,:) = x{i}(n,:) + ((individual.W{i,k}*individual.W_scaling(i,k))*states{k}(n-1,:)')';
        end
        
        if config.multi_activ
            for p = 1:length(config.activ_list)
                states{i}(n,index{i,p}) = config.activ_list{p}(((individual.input_weights{i}(index{i,p},:)*individual.input_scaling(i))*([individual.bias_node input_sequence(n,:)])')+ x{i}(n,index{i,p})');
            end
        else
           states{i}(n,:) = individual.activ_Fcn{1}(((individual.input_weights{i}*individual.input_scaling(i))*([individual.bias_node input_sequence(n,:)])')+ x{i}(n,:)');
        end
        
    end
end
~~~~

## The RoR recombFcn() and mutateFcn()

In the recombination function, much is the same as the template function. The only additions are how the internal weights and the activation functions are recombined:

~~~~
% cycle through sub-reservoirs
for i = 1:config.num_reservoirs
    
    % input weights
    W= winner.input_weights{i}(:);
    L = loser.input_weights{i}(:);
    pos = randperm(length(L),ceil(config.rec_rate*length(L)));         
    L(pos) = W(pos);
    loser.input_weights{i} = reshape(L,size(loser.input_weights{i}));
       
    % inner weights
    for j = 1:config.num_reservoirs
        W= winner.W{i,j}(:);
        L = loser.W{i,j}(:);
        pos = randperm(length(L),ceil(config.rec_rate*length(L)));         
        L(pos) = W(pos);
        loser.W{i,j} = reshape(L,size(loser.W{i,j}));
    end   
    
    % mutate activ fcns
    if config.multi_activ
        W= winner.activ_Fcn(i,:);
        L = loser.activ_Fcn(i,:);
        pos = randperm(length(L),ceil(config.rec_rate*length(L)));         
        L(pos) = W(pos);
        loser.activ_Fcn(i,:) = reshape(L,size(loser.activ_Fcn(i,:)));
    else
        W= winner.activ_Fcn;
        L = loser.activ_Fcn;
        pos = randperm(length(L),ceil(config.rec_rate*length(L)));         
        L(pos) = W(pos);
        loser.activ_Fcn = reshape(L,size(loser.activ_Fcn));
    end
end

~~~~

In the mutation function, only a little more is happening; mutation of activations depends on whether individual nodes are to be evolved, and a simple global mutation strategy used on both inter-reservoir and internal sub-reservoir weights.

~~~~
% cycle through all sub-reservoirs
for i = 1:config.num_reservoirs

    % input weights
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
        
    % hidden weights
    for j = 1:config.num_reservoirs
        W = offspring.W{i,j}(:);
        % select weights to change
        pos =  randperm(length(W),ceil(config.mut_rate*length(W)));
        for n = 1:length(pos)
            if rand < 0.5 % 50% chance to zero weight
                W(pos(n)) = 0;
            else
                W(pos(n)) = rand-0.5;;
            end   
        end
        offspring.W{i,j} = reshape(W,size(offspring.W{i,j}));
    end
    
    % mutate activ fcns
    if config.multi_activ
        activFcn = offspring.activ_Fcn(i,:);
        pos =  randperm(length(activFcn),sum(rand(length(activFcn),1) < config.mut_rate));
        activFcn(pos) = {config.activ_list{randi([1 length(config.activ_list)],length(pos),1)}};
        offspring.activ_Fcn(i,:) = reshape(activFcn,size(offspring.activ_Fcn(i,:)));
    else
        activFcn = offspring.activ_Fcn;
        pos =  randperm(length(activFcn),sum(rand(length(activFcn),1) < config.mut_rate));
        activFcn(pos) = {config.activ_list{randi([1 length(config.activ_list)],length(pos),1)}};
        offspring.activ_Fcn = reshape(activFcn,size(offspring.activ_Fcn));
    end
end
~~~~

At this point, you should have a good basic understanding of the RoR architecture and how the system states are calculated. There are many little parameters and bits of code to play with, for example, maybe you want to initialise the inter-reservoir connectivity to be different from the internal sub-reservoir, or change the weight range from [-0.5,0.5] to [-1,1].  

Remember, to use the RoR architecture set 'config.res_type = 'RoR''. To define the number of sub-reservoirs and their size use the array 'config.num_nodes', e.g. 'config.num_nodes = [10,8,12];'. Lastly, check 'getAdditionalParameters()' for any additional parameters you want to change from the defaults.

***
             
