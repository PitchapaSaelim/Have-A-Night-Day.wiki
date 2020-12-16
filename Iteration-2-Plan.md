**Goal:** web application visitors can access the registration page and a web application can collect some data from users.

## Features
1. A web application has all blank pages.
2. A web application has a basic navigation bar of all pages.
3. A web application can collect first and last names from users’ profiles.

## Evaluation Criteria
1. The web application can runs.
2. Users' data(only first and last name) are stored in the database.
3. All pages of the web application have a basic navigation bar.
4. The web application has CSS styling and texts are easy to read.
5. All code is committed to GitHub.

## Retrospective and TA Suggestions
- **Retrospective:** In iteration 2, after we retrospective, all works are finished.
    - **What went right?:** The web application can collect data from users' profiles (name and last name), add the input field (name, surname, birth date, and gender), web visitors are not allowed to visit other pages if they aren't logged in, add TravisCI, add all basic blank pages and add a basic navigation bar to all pages, and fixed the bugs.
    - **What went wrong?:** After we review some code, we found bugs in the registration page and bugs in the navigation bar. 
    - **What can be improved?:** The name of the branches and add more details to PRs.
    - **What we've done?:** The databases of a web application can collect data from user and the repositories of a web application has TravisCI and has navigation bar.
    - **What we're going to work on next?:** A web application has a basic calculator on the calculator page. 
- **TA Suggestions:** Don't use long-standing branches. If you are not using long-standing branches and are just using branches with the same names, stop doing that also. It's confusing to people reading the commit history. To enable screen reader support, press Ctrl+Alt+Z To learn about keyboard shortcuts, press Ctrl+slash. Some commits could be squashed together before publishing (those commtis with the same names doing the same things). Could have better messages in some commits and PRs could use more detail. In task details, TA comments that issues have assignees, some tasks have some detail, and tasks names are somewhat descriptive. TA suggests that don't use long-standing branches. Since you are using GitHub Flow, you should use feature branches instead of long-lived branches. Typically long-lived branches are used for release branches or maintaining different "maturity" meaning different "health" of the code. (e.g. In Git Flow, a 'develop' branch isn't guaranteed to be healthy while each release branch makes it healthy enough to release a new version in the 'master' branch.) Even Git Flow which uses long-lived branches uses feature branching when developing. Working with arbitrary long-standing branches provides no benefit over working directly with the mainline except for allowing reviews through PRs, which, makes no sense because PRs not for features but a lesser unit than that—so atomic commits—is makes no sense. That would introduce unnecessary friction, and won't include enough code to get a proper review if it's usable or not. Not to mention multiple people can't work on those– in your case, it's models or views at the same time.