# What is SonarQube and why do we need it?
From **[Wikipedia](https://en.wikipedia.org/wiki/SonarQube)**, **SonarQube** (formerly Sonar) is an open-source platform developed by SonarSource for continuous inspection of code quality to perform automatic reviews with static analysis of code to detect bugs, code smells on 17 programming languages. SonarQube offers reports on duplicated code, coding standards, unit tests, code coverage, code complexity, comments, bugs and security recommendations.
## A little bit of theory
Let's clear up all the necessary terminology:
* **Static program analysis** is the analysis of computer software performed without executing any programs, in contrast with dynamic analysis, which is performed on programs during their execution. In most cases the analysis is performed on some version of a program's source code, and, in other cases, on some form of its object code.
* **Code smell** is any characteristic in the source code of a program that possibly indicates a deeper problem. Determining what is and is not a code smell is subjective, and varies by language, developer, and development methodology. We distinguish three different levels of common code smells: application-level, class-level and method-level.
* **Software bug** is an error, flaw or fault in the design, development, or operation of computer software that causes it to produce an incorrect or unexpected result, or to behave in unintended ways. By the way tools for code analysis help developers by inspecting the program text beyond the compiler's capabilities to spot potential problems. Although in general the problem of finding all programming errors given a specification is not solvable, these tools exploit the fact that human programmers tend to make certain kinds of simple mistakes often when writing software.
* **Code coverage or test coverage** is a percentage measure of the degree to which the source code of a program is executed when a particular test suite is run. A program with high test coverage has more of its source code executed during testing, which suggests it has a lower chance of containing undetected software bugs compared to a program with low test coverage. 
# Local installation
**_Important note: this guide is for Windows users._**  
## Java  
Firstly, check if your machine is compatible [here](https://docs.sonarqube.org/latest/requirements/requirements/). If yes, we need to install [Java](https://jdk.java.net/archive/) (in our case it is an OpenJDK version 11.0.2). After downloading, just unzip the archive and remember it's location on your local disk because that path will be needed in the next steps.   

![JavaInstallation](https://user-images.githubusercontent.com/73534920/172835718-d2daae6e-0921-4cc7-9604-7e68e6eb2039.png)  

## SonarQube (local)
The next thing we need to do is install SonarQube from [this page](https://www.sonarqube.org/downloads/). On the 9-th of June 2022, the latest stable version was 9.4 (released in April 2022). We use free Community Edition, so press the button "Download for free" and wait until the downloading process will be completed.  
 
![Installation](https://user-images.githubusercontent.com/73534920/172835665-3679a733-c073-43ac-b60a-da7aa9200179.jpg)  
Again, unzip the archive and locate it on your drive. If there are multiple versions of Java installed on your server, you may need to explicitly define which version of Java is used.

To change the Java JVM used by SonarQube, edit $SONARQUBE-HOME/conf/wrapper.conf and update the following line:  

`wrapper.java.command=/path/to/my/jdk/bin/java`  

![JavaAdjustment](https://user-images.githubusercontent.com/73534920/172837648-14436285-7548-4070-b13e-d34950535eed.png)

## Starting the local server

The default port is "9000" and the context path is "/". These values can be changed in $SONARQUBE-HOME/conf/sonar.properties:  
`sonar.web.host=192.168.0.1`  
`sonar.web.port=80`  
`sonar.web.context=/sonarqube`  
  
Execute the following script to start the server: `bin/windows-x86-64/StartSonar.bat`  
  
If there aren't any errors, your console output should be like this:  

![SonarConsole](https://user-images.githubusercontent.com/73534920/172838861-62e0f797-3f5f-49cb-83d3-cd5d189fec9c.png)

