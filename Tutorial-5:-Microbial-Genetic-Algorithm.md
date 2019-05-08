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

...to be continued.