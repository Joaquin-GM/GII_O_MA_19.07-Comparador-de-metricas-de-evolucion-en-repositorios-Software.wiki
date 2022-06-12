To add a new project, the connection type must be different from "No connection to GitLab", that is, there must be a connection. Select the "Add new" option from the "Project management" menu. A dialog will open. To exit the dialog you can press `Esc` or click outside the dialog.

There are three ways to add a project:
*  **Add by membership to a user.** The user name or GitLab ID of the project owner is requested in the left field of the form. A message will be displayed in red if the user does not exist "User not found" and a message if the user exists "User found", in that case a list of user projects will be loaded in the drop-down on the right. Select one of the projects and click on the "Add" button. Public repositories (including forks) of the user will be displayed. Private projects will not be displayed unless a connection with session has been established and the user specified in the field on the left matches the user who has logged in.

<img width="475" alt="AnexE-MN-Fig6-1" src="https://user-images.githubusercontent.com/33705076/173255045-ff83af32-ed8e-425e-b1a6-ac1ce11a3318.PNG">

*  **Add by group membership.**  The operation is the same as in the previous case, with the difference that the group name or group ID is requested in the left field. If the group is private and the type of connection is public or the user who is logged in does not have access to the group, a message in red will be displayed in the same way as if the group did not exist: "Group not found". If the group is found, the message "Group found" will be displayed and all projects belonging to the group will be loaded in the drop-down on the right. Select one of your projects and click on the "Add" button.

<img width="479" alt="AnexE-MN-Fig6-2" src="https://user-images.githubusercontent.com/33705076/173255057-ad3d1179-c7e3-4ece-8099-fb7088b28f89.PNG">

*  **Add by Web URL.** The Web URL of the GitLab project is requested. If it is not found, either because it does not exist or because of the current connection, a message will be displayed in red when you click on "Add": "Project not found. It doesn't exist or may be inaccessible due to your connection level".

<img width="476" alt="AnexE-MN-Fig6-3" src="https://user-images.githubusercontent.com/33705076/173255051-aa502cc7-196e-4a8b-baaa-46c95b5edc8c.PNG">

When adding a new project, its metrics will be calculated for the first time and evaluated according to the current metrics profile. If no profile has been created or imported, it will be evaluated according to the default profile.

It is not allowed to add an existing project.
