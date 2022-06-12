In the body of the main page you can manage the projects. It consists of a search bar, two menus, and a table that displays the metrics of the projects that are added.

In the search box, the repositories will be filtered by name as you type in the box.

In the "Project management" menu there are the following options:<br>
<img width="367" alt="AnexE-MN-Fig5-1" src="https://user-images.githubusercontent.com/33705076/173254950-cd276ab0-ab05-499a-b5cb-c9ef6d4b53b2.PNG"><br>


*  **Add new.** It allows adding one or several projects (available only when there is a connection to GitLab).

*  **Import.** It allows you to import projects from a previously exported file.

*  **Export.** It allows exporting all existing projects to a file, which will allow their subsequent import. It is stored in a file with `.emr` format

*  **Export to CSV.** It allows to generate a CSV file that contains all the information in the project table. This file will not be used to import the projects later.

In the "Evaluate projects" menu there are the following options:<br>
<img width="365" alt="AnexE-MN-Fig5-2" src="https://user-images.githubusercontent.com/33705076/173254960-eac4100c-79f8-4d8a-add9-8353120e9406.PNG"><br>

*  **Evaluate with new profile.** It allows evaluating projects by calculating the threshold values of each metric from the current repositories.

*  **Evaluate with default profile.** It allows evaluating projects with a default profile created from a set of data from an [empirical study of software evolution metrics in final degree projects](https://github.com/clopezno/clopezno.github.io/tree/master/agile_practices_experiment).

*  **Evaluate with imported profile.** It allows evaluating projects based on a previously exported metric profile.

*  **Export current profile.** It allows you to export the current metrics profile for later import. It is stored in a file with `.emmp` format.

The table shows the measured values of the metrics for each project.

![M1_ComparativaNuevaIteracion](https://user-images.githubusercontent.com/33705076/173254987-b86a4fde-c20c-410f-9437-e9d6dbb158ff.png)

The table presents the following columns:
*  **Delete button.** It allows you to remove the selected project from the table.

*  **Project.** Name of the project with link to the GitLab repository. If the name is too long and is cut, you can use the tooltip that appears when you hover the name of the project. The link may not work if the project has been deleted or if you do not have access permissions depending on the BROWSER session of GitLab (not the application connection).

*  **Date.** Date of the last time the project metrics were obtained.

*  **Metrics.** Measured value of the metrics and a color that evaluates the measurement in relation to a metric profile. Metrics are classified by category: Process Orientation, Time Constraints and Continuous Integration-Continuous Delivery (CI/CD). The name of the metric is shown in the header but the description will appear in tooltip when the mouse pointer hover the name. A metric profile is a set of minimum and maximum values ​​defined for each metric. The values ​​that are under each name of the metrics in the header are their minimum and maximum values ​separated by a hyphen for the active profile. The tooltip shows the minimum value as Q1 and the maximum value as Q3.

*  **Metric recalculate button.** It allows to obtain the project metrics again (if possible according to the current connection to the application's GitLab) and evaluate the new metrics according to the current profile. A message will be displayed if they have been correctly recalculated and an error message otherwise.

