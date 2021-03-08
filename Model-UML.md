![](https://github.com/CMPUT301W21T05/KrowdTrialz/blob/main/doc/Model_UML.png)


## Planned changes:

  - Remove experiments attribute from ExperimentController class
  - Rename ExperimentController to Database
  - Create new class StatisticsExperiment that inherits from Experiment and is superclass to MeasurementExperiment and IntegerExperiment
    -Handles all quartile, stdev, median, and mean calculations
  - Add a method to Database to register a callback for when the database is updated
    - This method should take some sort of function as an argument
  - Change "created" attribute of Trial class to "creationTime"
  - Change "id" attribute of Experiment class from Integer to String
  - Add "id" String attribute to User class
  - Add "type" String attribute to Experiment Class
  - Add methods to Database class:
    - +verifyID(localID:String, callback:GenerateIDCallback)
    - +addTrial(trial:Trial, experiment:Experiment)
  - add "status" attribute to Experiment class
    - +getExperimentsBySearch(term:String):Collection<Experiment>
    - +updateExperiment(experiment:Experiment)
    - +deleteExperiment(experiment:Experiment)
  - Remove getExperimentsById() method from Database class