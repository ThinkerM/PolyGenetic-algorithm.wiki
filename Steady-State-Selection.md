This selection type makes a larger part of every generation survive into the next generation.
The best-fitness part of the population (size depends on the set survival rate) is automatically copied over into the next generation, the remaining amount of required individuals is created as offspring from the current population using a fitness proportionate selection.  

In this implementation, every individual's fitness receives a random weight modifier, so some individuals may beat some "better" individuals if they happen to be lucky.