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

The activation function for each sub-reservoir can be set in 'getAdditionalParameters()' using 'config.activ_list'. The activation function to use is given as a pointer to a matlab function and stored in a cell array, e.g., 'config.activ_list = {@tanh}'. In this example, the activation function will be a tanh() across all sub-reservoirs. As another example, if you had two sub-reservoirs and set the activation list to 'config.activ_list = {@sin,@cos}', one sub-reservoir would start with sinewave activation and the second, cosine activation. In this configuration, evolution will be free to set any sub-reservoir to any activation in the list if it produces a better fitness.  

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