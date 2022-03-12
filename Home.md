# F.R.I.D.A.Y.

<p align="center">
  <img src="images/FRIDAY.jpg" width="250" height="250"/>
</p>

## Description

FRIDAY is The Fork new web automation testing framework that will replace the well-known JARVIS project. It will cover TFM3 and WNG tests. It is being developed by the QA team using Java, Gradle, Selenium and Zalenium.

## Quickstart

Assuming Google Chrome and Git installed:

```bash
# install java 11 (skip if already installed)
brew tap AdoptOpenJDK/openjdk
brew cask install adoptopenjdk11

# install chromedriver (skip if already installed)
brew cask install chromedriver

# clone the project and launch the tests
git clone git@github.com:lafourchette/e2e-web-tests.git
cd e2e-web-tests
./gradlew test -Dbrowser=chrome
```

This will execute all the tests using your local Chrome browser. For more information on the different command line options read [here](https://github.com/lafourchette/e2e-web-tests/wiki/Command-line-arguments).

## Developer Installation

Follow the instructions explained in our wiki: [Developer Installation Guide](https://github.com/lafourchette/e2e-web-tests/wiki/Developer-Installation-Guide)

Also, please read the [Changelog](CHANGELOG.md)

## Executing tests

All the different ways to execute the automated tests are described in our wiki: [Running tests](https://github.com/lafourchette/e2e-web-tests/wiki/Running-tests)

## Contributing

When contributing to this repository, please first discuss the change you wish to make with the QA team so that we can help you.

Don't forget to check our contributing guide: [Contributing to e2e-web-tests](CONTRIBUTING.md)

## Contact

For any questions, send us a slack message in the _#lf-qa_ channel.

## Credits

The QA team: [@lafourchette/thefork-qa](https://github.com/orgs/lafourchette/teams/thefork-qa)
