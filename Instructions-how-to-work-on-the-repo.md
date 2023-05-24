# Instructions on various topics

The project's official language is English.
The code, UI, communications here on GitHub; everything is in English.

## Developing
When developing, we create a new branch for each feature/issue by selecting the "Create a branch" button in the _Development_ section of the issue, as shown in the figure below.
![Figure on branching](https://github.com/foivz/pop-app/assets/11699688/5419fbcd-b81c-4fd3-bdf7-e74145decc2c)

Additional information such as API endpoints and JSON messages should be added to the corresponding issues when identified as important for the issue in question.

## Branching

Branch naming convention: _dev/feature-#_suggested-name_
For example: _dev/feature-1_register-user_

Branches are **never** merged into the `main` branch directly! There should be a pull request for each branch and team members are QAs one to another. QA is performed by checking the Definition of Done (DoD) for each issue.

## Committing
Commit messages should follow the following convention:
- first line: commit message in imperative explaining what the commit does to the repository
- other lines: description if needed, what changes were made, why are they relevant, what caused them etc. followed by **(#`{issue_number}`)**

Example:
* **Add login screen**
* Enables user to log in.
* Without this commit it wasn't possible to login. (#1)