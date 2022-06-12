# Home
**Welcome to the application Wiki**  

## About Evolution Metrics Gauge

<img src="https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/blob/main/Memoria/img/_LOGOAPP.png" alt="logo" width="200" height="200" />

Java application developed using the Vaadin framework that takes as input a set of addresses of public or private repositories and calculates measures of evolution of the development proccess.</br>
The aplication takes repositories as input and calculates evolution metrics using the statistical calculation of quartiles. These metrics can be used to compare process.

## Index
1.  [Fundamental concepts](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Fundamental-concepts)
    1.  [Metrics](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metrics)
        1.  [I1 - Total number of issues](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-I1-Total-number-of-issues)
        1.  [I2 - Commits per issue](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-I2-Commits-per-issue)
        1.  [I3 - Percentage of closed issues](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-I3-Percentage-of-closed-issues)
        1.  [TI1 - Average of days to close an issue](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-TI1-Average-of-days-to-close-an-issue)
        1.  [TC1 - Average of days between commits](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-TC1-Average-of-days-between-commits)
        1.  [TC2 - Days between the first and the last commit](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-TC2-Days-between-the-first-and-the-last-commit)
        1.  [TC3 - Change Activity Range](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-TC3-Change-Activity-Range)
        1.  [C1 - Peak Change Count](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-C1-Peak-Change-Count)
        1.  [IC1 - total number of jobs executed](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-IC1-Total-Number-of-jobs)
        1.  [IC2 - number of jobs executed last year](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-IC2-number-of-jobs-executed-last-year)
        1.  [IC3 - number of executed job types](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-IC3-Total-Number-of-job-types)
        1.  [DC1 - total number of releases](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-DC1-Total-number-of-releases)
        1.  [DC2  -number of releases released last year](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Metric:-DC2-Number-of-releases-released-last-year)
1.  [Usage requirements](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Usage-requirements)
1. [Running the app](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Running-the-app)
1. [Application startup: Stablish connections](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Application-startup:-Stablish-connections)
1. [Main screen](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Main-screen)
    1. [Change connections](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Change-connections)
    1. [Help button](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Help-button)
    1. [List of projects](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/List-of-projects)
    1. [Add a project](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Add-a-project)
    1. [Delete a project](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Delete-a-project)
    1. [Recalculate project metrics](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Recalculate-project-metrics)
    1. [Import projects](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Import-projects)
    1. [Export projects](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Export-projects)
    1. [Evaluate the projects with metrics profile](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Evaluate-the-projects-with-metrics-profile)
    1. [Export metrics profile](https://github.com/Joaquin-GM/GII_O_MA_19.07-Comparador-de-metricas-de-evolucion-en-repositorios-Software/wiki/Export-metrics-profile)
