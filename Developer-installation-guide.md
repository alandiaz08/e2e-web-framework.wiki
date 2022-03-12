## Table of Contents
1. [Installation guide for IntelliJ IDEA](#Installation-guide-for-IntelliJ-IDEA)
1. [Installation guide for Visual Studio Code](#Installation-guide-for-Visual-Studio-Code)
1. [Change the environment](#Change-the-environment)
1. [Run Tests](#Run-Tests)


## Installation guide for IntelliJ IDEA

To install the dependencies we use *brew*. You can install it from here: <https://brew.sh/>

## 1. Install git

```bash
brew install git
```

## 2. Install Java 11 SDK

```bash
brew tap AdoptOpenJDK/openjdk
brew cask install adoptopenjdk11
```

Test that java 11 is correctly installed with

```bash
java -version
```

If it was correctly installed you should see something like

 ```bash
openjdk version "11.0.6" 2020-01-14
OpenJDK Runtime Environment AdoptOpenJDK (build 11.0.6+10)
OpenJDK 64-Bit Server VM AdoptOpenJDK (build 11.0.6+10, mixed mode)
```

## 3. Install Gradle

```bash
brew install gradle
```

## 4. Install IntelliJ IDEA CE

IntelliJ IDEA CE can be install from the jetbrains website: <https://www.jetbrains.com/idea/download/#section=mac>  
It can also be installed using brew:

```bash
brew cask install intellij-idea-ce
```

For latest brew versions, please use 

```bash
brew install --cask intellij-idea-ce
```

## 5. Install chromedriver

```bash
brew cask install chromedriver
```

For latest brew versions, please use 

```bash
brew install --cask chromedriver
```

## 6. Install geckodriver

To test with firefox we need to install the geckodriver

```bash
brew install geckodriver
```

## 7. Install selenium server standalone

```bash
brew install selenium-server-standalone
```

## 8. Install docker

Docker can be installed from this website: <https://docs.docker.com/docker-for-mac/install/>

## 9. Install IntelliJ IDEA plugins

Download the following IntelliJ IDEA plugins:

1. checkstyle
1. sonarlint
1. docker

## 10. Sonarqube create token

- Go to <https://sonarqube.lafourchette.io> and log in with your TheFork account (name_lastname).
- Once logged in, go to your profile -> security -> generate a token
- Copy this token somewhere in your computer and keep it safe (you can only copy it once)

## 11. Generate an ssh key (optional, you might have already a ssh key)

Follow the instructions on this webpage: <https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent>

## 12. Add the ssh key to your github account (optional, you might have already a ssh key)

Follow the instructions on this webpage: <https://help.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account>

## 13. Clone this project

**Before cloning the project you must have access to the github TheFork organization and you must have linked the ssh key to your github profile (Step 13). Ask a member of the QA team to help you with this.**

```bash
mkdir ~/projects
cd ~/projects
git clone git@github.com:lafourchette/e2e-web-tests.git
```

Open intelliJ and open the project e2e-web-tests.

## 14. Configure Sonarqube and Gradle

- Go to the folder `~/.gradle` and create a file named `gradle.properties`
- In this file, copy the following code:

```bash
systemProp.sonar.host.url=https://sonarqube.lafourchette.io
systemProp.sonar.login=<token>  
```

- Replace \<token> by the sonarqube token generated in step 10
- Save the file

## 15. Configure Sonarlint in IntelliJ

- Open IntelliJ
- Go to menu IntelliJ -> Preferences -> Tools -> SonarLint
- On the settings tab, click on the + button
- Select Sonarqube
- Enter the server url: <https://sonarqube.lafourchette.io/> and click Next
- Enter the token generated in step number 10 and click next
- Click Finish
- Click Apply

## 16. Configure Checkstyle in IntelliJ

- Open IntelliJ
- Go to menu IntelliJ -> Preferences -> Tools -> Checkstyle
- Select latest checkstyle version (8.34 at the moment of writing)
- In the dropdown Scan Scope, select All Sources (including tests)
- In the section Configuration File, select Google Checks
- Click Apply

## 17. Configure IntelliJ editor to match checkstyle rules

- Open IntelliJ
- Go to menu IntelliJ -> Preferences -> Editor -> Code Style -> Java
- Select Import Scheme -> Checkstyle Configuration (see screenshot) ![Checkstyle Configuration](images/checkstyleConf.png)
- Select the file `~/projects/xxxxxxxx/config/checkstyle/checkstyle.xml`


## Installation guide for Visual Studio Code

## 1. Install Java 11 SDK

```bash
brew tap AdoptOpenJDK/openjdk
brew cask install adoptopenjdk11
```

For latest brew versions, please use 

```bash
brew install --cask adoptopenjdk11
```

Test that java 11 is correctly installed with

```bash
java -version
```

If it was correctly installed you should see something like

 ```bash
openjdk version "11.0.6" 2020-01-14
OpenJDK Runtime Environment AdoptOpenJDK (build 11.0.6+10)
OpenJDK 64-Bit Server VM AdoptOpenJDK (build 11.0.6+10, mixed mode)
```

## 3. Install Gradle

```bash
brew install gradle
```

## 4. Install chromedriver

```bash
brew cask install chromedriver
```

For latest brew versions, please use 

```bash
brew install --cask chromedriver
```

## 5. Clone the project and open it with VSCode

```bash
git clone git@github.com:lafourchette/e2e-web-tests.git
```

## 6. Go to extensions 
![Go to extensions](images/extension.png)

## 7. Search “Java Extension Pack” and install it.
![Search](images/javaExtensionPack.png)

## 8. Search “Checkstyle for Java” and install it
![Search](images/CheckstyleForJava.png)

## 9. Reload VSCode
![Reload](images/reload.png)

## 10. Set the configuration
![Configuration](images/setCheckstyle.png)

* To set the configuration file, Just Right click the .xml file and select Set the Checkstyle Configuration File.


## Change the environment

* Go to .VsCode -> settings.json

![Change](images/environmentPart1.png)

* You can change the value to prod or preprod

![Change](images/environmentPart2.png)


## Run Tests

<https://github.com/lafourchette/e2e-web-tests/wiki/Running-tests>