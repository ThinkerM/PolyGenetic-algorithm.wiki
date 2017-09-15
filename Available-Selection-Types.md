Selection types determine the way individuals are chosen to breed/continue into the next generation.

Currently, the following types are implemented:
* [Fitness Proportionate Selection](https://github.com/ThinkerM/PolyGenetic-algorithm/wiki/Available-Selection-Types#fitness-proportionate-selection)
* [Steady State Selection](https://github.com/ThinkerM/PolyGenetic-algorithm/wiki/Available-Selection-Types#steady-state-selection)

# Fitness Proportionate Selection
Also known as "Roulette selection" (if you are in the more casino-minded bunch), this selection type gives each individual a chance to get selected for breeding into the next generation proportionately to the individual's fitness.

Every individual's probability for being selected is the fraction of its fitness and the sum of all fitnesses in the whole population.

![Roulette selection graphic](http://www.edc.ncl.ac.uk/assets/hilite_graphics/rhjan07g02.png)  
_Stolen from: http://www.edc.ncl.ac.uk/_

# Steady State Selection
This selection type makes a larger part of every generation survive into the next generation.
The best-fitness part of the population (size depends on the set survival rate) is automatically copied over into the next generation, the remaining amount of required individuals is created as offspring from the current population using a fitness proportionate selection.  

In this implementation, every individual's fitness receives a random weight modifier, so some individuals may beat some "better" individuals if they happen to be lucky.