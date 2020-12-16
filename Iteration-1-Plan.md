**Goal:** a web application that has a login page and web application visitors can create accounts and login to the Have A Night Day website. 
 
## Features
1. Web application visitors can create accounts to Have A Night Day website. 
2. Web application visitors can log in to the Have A Night Day website. 

## Evaluation Criteria
1. The web application can runs.
2. Web application visitors can create accounts.
3. Web application visitors can log in with created accounts.
4. The web application has CSS styling and texts are easy to read.
5. All code is committed to GitHub.

## Retrospective and TA Suggestions
- **Retrospective:** In iteration 1, after we retrospective, all works are finished.
    - **What went right?:** The project repositories have created, the project proposal has mockups, a web application was started with Django, the databases were set up, a web application has the first model and a basic login page.
    - **What went wrong?:** Long-standing branches and using branches with the same names in our GitHub.
    - **What can be improved?:** Rename branches and squashed commits together before publishing.
    - **What we've done?:** We've done on the project repositories, the project proposal, the mockups of a web application, started a web application with Django, set up the databases, the first model, and basic login page.
    - **What we're going to work on next?:** Web application visitors can access the registration page and a web application can collect some data from users.
- **TA Suggestions:** Don't use long-standing branches. If you are not using long-standing branches and are just using branches with the same names, stop doing that also. It's confusing to people reading the commit history. To enable screen reader support, press Ctrl+Alt+Z To learn about keyboard shortcuts, press Ctrl+slash. Some commits could be squashed together before publishing (those commtis with the same names doing the same things). Could have better messages in some commits and PRs could use more detail. In task details, TA comments that issues have assignees, some tasks have some detail, and tasks names are somewhat descriptive. TA suggests that don't use long-standing branches. Since you are using GitHub Flow, you should use feature branches instead of long-lived branches. Typically long-lived branches are used for release branches or maintaining different "maturity" meaning different "health" of the code. (e.g. In Git Flow, a 'develop' branch isn't guaranteed to be healthy while each release branch makes it healthy enough to release a new version in the 'master' branch.) Even Git Flow which uses long-lived branches uses feature branching when developing. Working with arbitrary long-standing branches provides no benefit over working directly with the mainline except for allowing reviews through PRs, which, makes no sense because PRs not for features but a lesser unit than that—so atomic commits—is makes no sense. That would introduce unnecessary friction, and won't include enough code to get a proper review if it's usable or not. Not to mention multiple people can't work on those– in your case, it's models or views at the same time.
