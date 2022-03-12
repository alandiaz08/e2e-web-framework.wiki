| Command Line Option        | Argument           | Documentation  |
| :-------------: |-------------| -----|
| -Dbrowser      | The browser used to execute the tests. | Possible values: chrome, firefox. If no option is provided, Google Chrome will be used.|
| -Denvironment      | Environment where the tests will be executed. | Possible values are: prod, preprod. Default value: preprod |
| -Ddomain      | Domain of WebNextGen where the tests will be executed. | The list of domains are defined in [config/preprod.yaml](https://github.com/lafourchette/e2e-web-tests/blob/master/config/preprod.yaml) and [config/prod.yaml](https://github.com/lafourchette/e2e-web-tests/blob/master/config/prod.yaml). The default domain is: _fr_FR_ |
| -DwngURL      | Base URL of WebNextGen. | This value takes precedence over -Denvironment and -Ddomain, and it will set the base url of webnextgen. Example _-DwngURL=<https://www.thefork.com.ar/>_ |
| -DtfmURL      | Base URL of TheForkManager. | This value takes precedence over -Denvironment and -Ddomain, and it will set the base url of tfm. Example _-DtfmURL=<https://manager.preprod.thefork.com.ar/>_ |
| -DgridURL      | The URL of the Selenium Grid. | The grid must be running before executing the tests. If no value is provided, then the tests will be executed with the local browser installed in the machine. Example: _<http://127.0.0.1:4444/wd/hub>_ |
| -Dthreads      | Number of threads used to run the tests. | This sets the number of threads to use for running tests in parallel. The default value is 1. |
| --tests      | Allows to execute a single test class or test method. | To execute a single test class: _--tests wng.MapTests_. To execute a single test method: _--tests wng.MapTests.areaWithFewRestaurants_.|

## Examples

Launch the tests using Google Chrome installed locally

```bash
./gradlew clean test
```

Launch the tests using Firefox installed locally

```bash
./gradlew clean test -Dbrowser=firefox
```

Execute a single test class with Google Chrome

```bash
./gradlew clean test --tests wng.MapTests
```

Execute a single test with Google Chrome

```bash
./gradlew clean test --tests wng.MapTests.mapGenevaCity
```

Launch the tests using Google Chrome with 3 threads in parallel

```bash
./gradlew clean test -Dbrowser=chrome -Dthreads=3
```

Launch the tests using Firefox with 3 threads in parallel using Selenium Grid

```bash
docker-compose up
./gradlew clean test -Dbrowser=firefox -Dthreads=3 -DgridURL=http://127.0.0.1:4444/wd/hub
```

Launch the tests in PROD

```bash
./gradlew clean test -Denvironment=prod
```

Launch the tests in PREPROD with domain es_ES <http://www.eltenedor.es>

```bash
./gradlew clean test -Denvironment=preprod -Ddomain=es_ES
```

Launch the tests with WNG base url <https://www.thefork.com.ar>

```bash
./gradlew clean test -DwngURL=https://www.thefork.com.ar/
```

Launch a single test method with Firefox, 3 threads, in PROD with domain IT_it, using the selenium grid

```bash
docker-compose up
./gradlew clean test -Dbrowser=firefox -Dthreads=3 -Denvironment=prod -Ddomain=IT_it -DgridURL=http://127.0.0.1:4444/wd/hub --tests wng.MapTests.areaWithFewRestaurants
```
