## Semantic pull requests titles

The title of the pull request must be semantic, that is, it must contain one of the following keywords:

![Pull request titles](images/PR-titles.png)

Jira tickets can be added between parentheses after the semantic keyword. See examples below.

### Examples of PR titles

1. feat(QAL-XXX): added new page object
1. fix(BRE-123): updated selectors
1. docs(QAL-123): updated readme.md and contributing.md
1. build: updated dependencies
1. ci: added new step in jenkinsfile
1. refactor: renamed some tests

## Danger

Danger is a task that runs in the CI and helps automate some common code review chores. For more information: <https://danger.systems/ruby/>

* **Danger will fail the PR if the main files or test files are modified but the changelog is not updated** (this can be skipped writing #trivial on the PR body or title).
* **Danger will fail the PR if the Changelog does not follow the format of [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).**

Danger will also generate a warning if the PR title does not contain a Jira issue, for example:

![Danger Jira](images/Danger-Jira.png)

## Checkstyle

Our repo follows the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html). Checkstyle will fail the PR if there are issues found in the new code. The errors will be marked with comments in the source code using [ReviewDog](https://github.com/reviewdog/reviewdog).

## Jenkins build

The pull request will be blocked if the Jenkins build fails. The Jenkins job url is: <https://jenkins.tools.thefork.tech/job/qa/job/github-ci/job/e2e-web-tests/>

The main reasons of a build failure are:

* **Sonarqube Quality Gate fail:** Sonarqube found bugs, code smells, duplicated code or vulnerabilities. More information can be found here: <https://sonarqube.lafourchette.io/dashboard?id=e2e-web-tests>. 
* **Failed tests:** There is one or more failed tests.

There may be other reasons, please check the Jenkins job console log or ask a member of the QA team.
