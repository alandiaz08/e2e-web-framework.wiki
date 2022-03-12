
## How to run a failed test in jenkins job

When you launch **Cerberus** or **TFM/WNG - Full Regression/Smoke** you might
have sometimes 1 to 3 failed tests due to timeouts - delays - selenium issue
or a temporary error... In this case QA team run the tests locally to double 
check that they are working again correctly.  In order to allow the devs to
verify on their own these tests, we have created a [Jenkins job](https://jenkins.tools.thefork.tech/job/test/job/qa/job/RUN-FAILED-TESTS/)
to re-run thefailures and check them with a generated report for traceability purpose.

![Run Failed test](images/run-failed-tests.png)

Once the build is green, you can join the link to the successful build in the failure Slack message