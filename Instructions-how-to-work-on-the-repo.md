# Instructions on various topics

Project's official language is English. Code, UI, communication here on GitHub, everything is in English.

## Developing
When developing, we create a new branch for each feature/issue by selecting the "Create a branch" button in _Development_ section of the issue, like on the figure below.
![Figure on branching](https://github.com/foivz/pop-app/assets/11699688/5419fbcd-b81c-4fd3-bdf7-e74145decc2c)

Additional information such as API endpoints and JSON messages should be added to the corresponding issues when identified as important for the issue in question.

## Branching

The branch naming should go like: _dev/feature-#_suggested-name_
Which would in actual example be: _dev/feature-1_register-user_

Branches are **never** merged into the `main` branch directly! There should be a pull request for each branch and team members are QAs one to another. QAing is performed by checking the Definition of Done (DoD) for each issue.

## Commiting
Commit messages should follow the following convention:
- first line: name in imperative/order what the commit does to the repo
- other lines: Description if needed, what are the changes, why are they relevant, what caused them etc. **(#`{issue_number}`)**

Example:
* **Add login screen**
* Enables user to log in.
* Without this commit it wasn't possible. (#1)