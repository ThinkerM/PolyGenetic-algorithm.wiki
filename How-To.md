## Launch Genetic Algorithm with Polygons

The app requires no installation. You can download the source of the newest release and navigate to `PolygonLauncher\bin\Release` and launch _PolygonLauncher.exe_

***

## Implement your own domain for a genetic algorithm

  - [ ] Reference the "*Genetic_Algorithm*" library (we are primarily interested in ```Genetic_Algorithm.GA.Generics```)
### Provide implementations for:
  - [ ] **IGene(s)**
  - [ ] **IIndividual(s)** using your implemented IGene
  - [ ] **GeneticAlgortihm Adapter** (supply a **Crossover** method between your IIndividuals, all other methods are already implemented)
  - [ ] **Fitness Calculator(s)** evaluating your IIndividual's fitness
  - [ ] *(Optional: some sort of **feedback** on the progress of your domain's GAs)*

### Launch Genetic Algorithm:
Using your selected _Fitness Calculator_, construct an instance of your implemented _GA Adapter_, then supply this instance to the _Genetic Algorithm_ class. The algorithm can then be started using the **Run** method.  
_Note: Subscribe to the **GaInitialised** and/or **GaGenerationFinished** events if you are interested in receiving feedback from the GA class._