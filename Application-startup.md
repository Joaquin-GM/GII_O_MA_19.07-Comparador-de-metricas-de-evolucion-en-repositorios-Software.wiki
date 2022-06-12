The user has to set the connections to GitLab and/or GitHub in order to import repositories. It can be achieved using the connection buttons which will trigger a dialog will that is displayed asking the user to choose a type of connection.

## GitLab
For GitLab there are 4 possibilities, which allow to establish a connection with the session initiated (by username and password or by *PA Token*), a public connection or use the application offline:

*  **Log in to GitLab using username and password.** A connection to GitLab is established by logging in using a username and password. In this way, all public and private repositories accessible by the user can be accessed from the application.
*  **Log in to GitLab using *Personal Access Token*.** A connection to GitLab is established by logging in using a *Personal Access Token*. In this way the user logged can access all public and private repositories accessible by him, as the previous case. If you access GitLab from an **external account to GitLab** such as Google or GitHub, this option is the only way to log in with your GitLab account. [See](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html) how to generate a GitLab *Personal Access Token*.
*  **Use a public connection to GitLab.** A public connection to GitLab is established without logging in, so you can only access public repositories, not private ones.
*  **Do not use any connection.** Use de app without connection to GitLab, so you cannot add new repositories from GitLab or recalculate metrics for existing projects. However, it is possible to manage existing projects and import projects from a file with extension `.emr`. It is also allowed to use the metrics profile system without any restrictions: you can create a new profile, import, export and use the default profile of the application.

<img width="469" alt="AnexE-MN-Fig1-1" src="https://user-images.githubusercontent.com/33705076/173253582-683b80d7-95bc-4829-850d-f5015ae1a0a9.PNG">


## GitHub
For GitHubthere is only one possibilty cause user + password method is [deprecated](https://docs.github.com/es/rest/overview/other-authentication-methods):

*  **Log in to GitHub using *Personal Access Token*.** A connection to GitHub is established by logging in using a *Personal Access Token*. In this way the user logged can access all public and private repositories accessible by him, as the previous case.
[See](https://docs.github.com/es/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) how to generate a GitHub *Personal Access Token*.

<img width="467" alt="AnexE-MN-Fig1-2" src="https://user-images.githubusercontent.com/33705076/173253779-e5636222-070d-4232-9770-e0a25e69d2eb.png">
