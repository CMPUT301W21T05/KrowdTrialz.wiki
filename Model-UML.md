![](https://github.com/CMPUT301W21T05/KrowdTrialz/blob/main/doc/Model_UML.png)


## Planned changes:

  - Remove experiments attribute from ExperimentController class
  - Rename ExperimentController to Database
  - Create new class StatisticsExperiment that inherits from Experiment and is superclass to MeasurementExperiment and IntegerExperiment
    -Handles all quartile, stdev, median, and mean calculations