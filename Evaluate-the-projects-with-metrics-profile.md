Evaluating a project is compare the metrics that have been measured from the projects in relation to a profile of metrics in which the minimum and maximum values of each metric are defined. The result of the evaluation can be good (the measurement is painted in green in the table), bad (the measurement is painted in red) or warning (the measurement is equivalent to the minimum or maximum value and is painted in orange).

To evaluate the projects (all are evaluated), you must choose the profile of metrics with which you are going to evaluate. By default, a profile of metrics is taken in which the minimum values correspond to quartiles Q1 and maximum values with quartiles Q3 of a set of measures taken on other TFGs ([link](https://github.com/clopezno/clopezno.github.io/tree/master/agile_practices_experiment)). You can choose another profile of metrics according to the option chosen in the "Evaluate projects" menu:

<img width="365" alt="AnexE-MN-Fig5-2" src="https://user-images.githubusercontent.com/33705076/173255405-dd5f7d74-af9e-4891-9286-d53d8b7e8e31.PNG">

*  **Evaluate with new profile.** Take as input all the metrics in the table and calculate, for each metric, quartiles Q1 and Q3 and define them as the minimum value and maximum value of the metric.

*  **Evaluate with default profile.** It allows evaluating projects with the default profile mentioned above.

*  **Evaluate with imported profile.** It allows to import the profile of metrics from an `.emmp` file.

Metrics are evaluated as good if:
* I1: The measured value exceeds the minimum threshold (Q1)
* I2: The measured value is between the minimum and maximum threshold (Q3)
* I3: The measured value exceeds the minimum threshold
* TI1: The measured value is between the minimum and maximum threshold
* TC1: The measured value is between the minimum and maximum threshold
* TC2: The measured value is between the minimum and maximum threshold
* TC3: The measured value is between the minimum and maximum threshold
* C1: The measured value is between the minimum and maximum threshold

* IC1: The measured value exceeds the minimum threshold
* IC2: The measured value exceeds the minimum threshold
* IC3: The measured value exceeds the minimum threshold
* DC1: The measured value exceeds the minimum threshold
* DC2: The measured value exceeds the minimum threshold

Together with the metrics, an indicator (Calif.) Of the percentage of issues that have been evaluated as good (in green) is provided.
