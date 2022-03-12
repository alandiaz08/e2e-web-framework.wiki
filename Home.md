

## Description

e2e-web-framework is an e2e demo framework. It was developed using Java, gradle, and Selenium.

## Quickstart

Assuming Google Chrome and Git installed:

```bash
# install java 11 (skip if already installed)
brew tap AdoptOpenJDK/openjdk
brew cask install adoptopenjdk11

# install chromedriver (skip if already installed)
brew cask install chromedriver

# clone the project and launch the tests
git clone clone https://github.com/alandiaz08/e2e-web-framework.git
cd e2e-web-tests
./gradlew test -Dbrowser=chrome
```

This will execute all the tests using your local Chrome browser. For more information on the different command line options read [here](https://github.com/lafourchette/e2e-web-tests/wiki/Command-line-arguments).

## Developer Installation

Follow the instructions explained in our wiki: [Developer Installation Guide](https://github.com/lafourchette/e2e-web-tests/wiki/Developer-Installation-Guide)

Also, please read the [Changelog](CHANGELOG.md)

## Executing tests

All the different ways to execute the automated tests are described in our wiki: [Running tests](https://github.com/lafourchette/e2e-web-tests/wiki/Running-tests)
