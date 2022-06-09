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
Firstly, check if your machine is compatible [here](https://docs.sonarqube.org/latest/requirements/requirements/). If yes, we need to install [Java](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html) (in our case it is an Java version 11.0.15). After downloading, just open the .exe file and follow the installation steps. Remember it's location on your local disk because that path will be needed to set JAVA_HOME environment variable and not only.   
  
![JavaInstallation](https://user-images.githubusercontent.com/73534920/172863086-02483b08-6c91-40a0-9b6a-d499f8bfc82f.png)  


## SonarQube
The next thing we need to do is install SonarQube from [this page](https://www.sonarqube.org/downloads/). On the 9th of June 2022, the latest stable version was 9.4 (released in April 2022). We will use free Community Edition, so press the button "Download for free" and wait until the downloading process will be completed.  
 
![Installation](https://user-images.githubusercontent.com/73534920/172835665-3679a733-c073-43ac-b60a-da7aa9200179.jpg)  
Unzip the archive and locate it on your drive. If there are multiple versions of Java installed on your server, you may need to explicitly define which version of Java is used.

To change the Java JVM used by SonarQube, edit $SONARQUBE-HOME/conf/wrapper.conf and update the following line:  

`wrapper.java.command=/path/to/my/jdk/bin/java`  

## Starting the local server

The default port is "9000" and the context path is "/". These values can be changed in $SONARQUBE-HOME/conf/sonar.properties:  
`sonar.web.host=192.168.0.1`  
`sonar.web.port=80`  
`sonar.web.context=/sonarqube`  
  
Execute the following script to start the server: `bin/windows-x86-64/StartSonar.bat`  
  
If there aren't any errors, your console output should look like this:  

![SonarConsole](https://user-images.githubusercontent.com/73534920/172838861-62e0f797-3f5f-49cb-83d3-cd5d189fec9c.png)

Now, you can now browse SonarQube at http://localhost:9000/ (the default System administrator credentials are admin/admin). The system suggests you to change the password, so after setting everything up you must log in:  

![LoginPage](https://user-images.githubusercontent.com/73534920/172845603-81ebc4d7-df2c-4030-a502-449eba8aa50e.png)  
  
Finally, you should see your projects page:  
  
![ProjectsPage](https://user-images.githubusercontent.com/73534920/172846095-497210cd-2aeb-40f9-ac5f-6342d15b6bfd.png)  
  
Of course for the first time, the list will be empty, so in order to create a new project you click "Create project - More":   

![ProjectNew](https://user-images.githubusercontent.com/73534920/172847134-b3fcba41-12f6-407e-b735-c2674b54f458.png)

Currently, we want to test our local project, so here choose "Manually":  

![ProjectCreation](https://user-images.githubusercontent.com/73534920/172847434-a5b46ead-2775-4b9e-8ea7-23a089c9fcc2.png)  
  
Next, name your project following the rules that described below:  
  
![ProjectName](https://user-images.githubusercontent.com/73534920/172847708-96873797-2fa7-450e-8697-579bd8a19023.png)

Again, we want to test our local project, so here you press "Locally":  
  
![RepositotyAnalysis](https://user-images.githubusercontent.com/73534920/172848198-080eefd0-55d7-44e4-abb5-ac3ad167b3f3.png)  

The next thing is to create a new token. It is used to identify you when an analysis is performed:  

![Token](https://user-images.githubusercontent.com/73534920/172849066-7a65d3c4-3a79-446e-817b-86c22baeef6c.png)   

After that you should choose on what kind of project you are working, in this example it's ASP.NET Core:  
   
![ProjectBuild](https://user-images.githubusercontent.com/73534920/172849542-1a7a98d7-e925-4dca-b5d7-1665523b960e.png)
   
As a prerequisite you need to have the sonarscanner tool installed globally using the following command: `dotnet tool install --global dotnet-sonarscanner`  
  

Running a SonarQube analysis is straighforward. You just need to execute the following commands at the root of your solution.
  
`dotnet sonarscanner begin /k:"demo-project" /d:sonar.host.url="http://localhost:9000"  /d:sonar.login="here_is_your_token"`  
`dotnet build`  
`dotnet sonarscanner end /d:sonar.login="here_is_your_token"`  
  
If everything passed smoothly, the previous page should be reloaded and you should see something like this:   

![SuccessfulBuild](https://user-images.githubusercontent.com/73534920/172855184-a691ac8e-5a0b-49f8-8151-86dc23eef66b.png)
   
Congratulations, you've just analyzed your project successfuly :)
