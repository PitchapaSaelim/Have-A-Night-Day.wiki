**Goal:** a web application has a basic calculator on the calculator page.

## Features
1. A web application has a basic calculator.

## Evaluation Criteria
1. The web application can runs.
2. The calculator page has a basic calculator.
3. The web application has CSS styling and texts are easy to read.
4. All code is committed to GitHub.

## Retrospective and TA Suggestions
- **Retrospective:** After we retrospective in this iteration, all works are done and the goal features that we want in this iteration are completed. 
    - **What went right?:** Renaming the "main" branch to "master", improve a calculator page and the code has unit tests.
    - **What went wrong?:** Long-standing branches.
    - **What can be improved?:** In iteration 3, our work is done quickly. So, we plan to add more tasks in the next iteration and add more details to the task.
    - **What we've done?:** A web application has a basic calculator on the calculator page.
    - **What we're going to work on next?:** Make a web application has a calculator that can calculate and can collect some data from users.
- **TA Suggestions:** In task details, TA comments that issues have assignees, some tasks have some detail, and tasks names are somewhat descriptive. TA suggests that don't use long-standing branches. Since you are using GitHub Flow, you should use feature branches instead of long-lived branches. Typically long-lived branches are used for release branches or maintaining different "maturity" meaning different "health" of the code. (e.g. In Git Flow, a 'develop' branch isn't guaranteed to be healthy while each release branch makes it healthy enough to release a new version in the 'master' branch.) Even Git Flow which uses long-lived branches uses feature branching when developing. Working with arbitrary long-standing branches provides no benefit over working directly with the mainline except for allowing reviews through PRs, which, makes no sense because PRs not for features but a lesser unit than that—so atomic commits—is makes no sense. That would introduce unnecessary friction, and won't include enough code to get a proper review if it's usable or not. Not to mention multiple people can't work on those– in your case, it's models or views at the same time.