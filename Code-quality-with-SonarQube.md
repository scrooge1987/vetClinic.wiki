# What is SonarQube and why do we need it?

![DevCycle](https://docs.sonarqube.org/latest/images/dev-cycle.png)

From [Wikipedia](https://en.wikipedia.org/wiki/SonarQube), **SonarQube** (formerly Sonar) is an open-source platform developed by SonarSource for continuous inspection of code quality to perform automatic reviews with static analysis of code to detect bugs, code smells on 17 programming languages. SonarQube offers reports on duplicated code, coding standards, unit tests, code coverage, code complexity, comments, bugs and security recommendations.

## A little bit of theory
Let's clear up all the necessary terminology:

* **Static program analysis** is the analysis of computer software performed without executing any programs, in contrast with dynamic analysis, which is performed on programs during their execution. In most cases the analysis is performed on some version of a program's source code, and, in other cases, on some form of its object code.

* **Code smell** is any characteristic in the source code of a program that possibly indicates a deeper problem. Determining what is and is not a code smell is subjective, and varies by language, developer, and development methodology. We distinguish three different levels of common code smells: application-level, class-level and method-level.

* **Software bug** is an error, flaw or fault in the design, development, or operation of computer software that causes it to produce an incorrect or unexpected result, or to behave in unintended ways. By the way tools for code analysis help developers by inspecting the program text beyond the compiler's capabilities to spot potential problems. Although in general the problem of finding all programming errors given a specification is not solvable, these tools exploit the fact that human programmers tend to make certain kinds of simple mistakes often when writing software.

* **Code coverage or test coverage** is a percentage measure of the degree to which the source code of a program is executed when a particular test suite is run. A program with high test coverage has more of its source code executed during testing, which suggests it has a lower chance of containing undetected software bugs compared to a program with low test coverage. 

# Local installation
> **_Important note: this guide is for Windows users (in my case - Windows 10 21H2)_**  
> **_Advice: press Ctrl + LMB (left mouse button) click to open available linkes in a new browser tab_**

## Java  
Firstly, check if your machine is compatible [here](https://docs.sonarqube.org/latest/requirements/requirements/). If yes, we need to install [Java](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html) (the latest SonarQube version requires Java 11). After downloading, just open the .exe file and follow the installation guide. Remember it's location on your local disk because that path will be needed to set JAVA_HOME environment variable if it wasn't set up automatically. To set this variable go to **Control Panel -> System and Security -> System -> Advanced system settings -> Environment Variables -> User variables:**    
  
![JavaInstallation](https://user-images.githubusercontent.com/73534920/172933445-73a96493-b6f8-4c5d-af5b-349feae8cbe7.png)
![JavaVariable](https://user-images.githubusercontent.com/73534920/173029053-667d5187-1702-4caa-8584-a913d9f4cf37.png)

## SonarQube
The next thing is to install SonarQube from [this page](https://www.sonarqube.org/downloads/). On the 10th of June 2022, the latest stable version was 9.4 (released in April 2022). We will use free Community Edition, so press the button "Download for free" and wait until the downloading process will be completed:  
 
![Installation](https://user-images.githubusercontent.com/73534920/172933624-484344f4-8aa5-4a7f-a258-f3d40845e2f5.jpg)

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
  
![SonarConsole](https://user-images.githubusercontent.com/73534920/173025755-441e812f-a8b5-4542-84c3-39d95944d5fb.jpg)

Now, you can now browse SonarQube at http://localhost:9000/ (the default System administrator credentials are admin/admin). The system suggests you to change the password, so after setting everything up you must log in:  

![LoginPage](https://user-images.githubusercontent.com/73534920/173026116-1a39ef75-68f5-4abb-a072-5d454efa4beb.png)
  
Finally, you should see your projects page:  
  
![ProjectsPage](https://user-images.githubusercontent.com/73534920/173026593-904c8ba9-80fe-47b9-b062-ba2cca6cf6b1.png)
  
Of course for the first time, the list will be empty, so in order to create a new project you click "Create project - More":   

![ProjectNew](https://user-images.githubusercontent.com/73534920/173026778-10f624df-4eae-4108-9eba-c5d5217e7628.png)

Currently, we want to test our local project, so here choose "Manually":  
 
![ProjectCreation](https://user-images.githubusercontent.com/73534920/173027017-6a4d2a52-e9f8-4f29-b0ae-9317560ec066.png)
 
Next, name your project following the rules that described below:  
  
![ProjectName](https://user-images.githubusercontent.com/73534920/173027183-06ea95a2-807c-4fea-ae12-50b8daee8d39.png)

Again, we want to test our local project, so here you press "Locally":  
  
![RepositotyAnalysis](https://user-images.githubusercontent.com/73534920/173027387-483db611-b9b6-41b5-9a5a-eb4cfc3332cf.png)

The next thing is to create a new token. It is used to identify you when an analysis is performed:  
  
![Token](https://user-images.githubusercontent.com/73534920/173027584-efecaed6-e1a7-43b4-963f-e76a5e65348b.png)

After that you should choose on what kind of project you are working, in this example it's ASP.NET Core:  
   
![ProjectBuild](https://user-images.githubusercontent.com/73534920/173027858-32594b66-74ca-4958-b365-c7f59e8dcb96.png)
   
As a prerequisite you need to have the sonarscanner tool installed globally using the following command:  
``` PowerShell 
dotnet tool install --global dotnet-sonarscanner 
```
Running a SonarQube analysis is straighforward. You just need to execute the following commands at the root of your solution.
``` PowerShell   
dotnet sonarscanner begin /k:"demo-project" /d:sonar.host.url="http://localhost:9000" /d:sonar.login="here_is_your_token"  
dotnet build 
dotnet sonarscanner end /d:sonar.login="here_is_your_token"
```
  
If everything passed smoothly, the previous page should be reloaded and you should see something like this:   

![SuccessfulBuild](https://user-images.githubusercontent.com/73534920/173028214-38fc763f-56f4-4791-8d30-d8d8c65cf8fe.png)
   
Congratulations, you've just analyzed your project successfuly :)

# SonarLint  

From the official website [SonarLint](https://www.sonarlint.org/) is a free and open Source IDE extension that identifies and helps you fix quality and security issues as you code. Like a spell checker, SonarLint squiggles flaws and provides real-time feedback and clear remediation guidance to deliver clean code from the get-go. It is supported in most of IDEs (Visual Studio, JetBrains products, Eclipse, Visual Studio Code). Installation has never been easier: just add SonarLint extension and you're free to go.

# SonarCloud

SonarCloud is another SonarSource product, which offers free analysis of open source projects. Consequently, it allows to analyze your public repositories that are, for example, hosted on GitHub. Now, let's configure our previous demo project for being "tracked" with SonarCloud.

## Setup for a GitHub repository

Firstly, we need to register on SonarCloud, you can do this with your GitHub, GitLab or BitBucket account, I will use my personal GitHub account. When you finish, the page will look like that:  

![StartPage](https://user-images.githubusercontent.com/73534920/173041084-f10f8d7a-3520-416b-8b51-2cac35401255.png)

It looks very similar to our previous SonarQube page. Now, in order to add new project follow the next steps:  

![AddNewProject](https://user-images.githubusercontent.com/73534920/173035229-f4a75cdc-4a7b-40f2-84b7-38d12d08ae7c.png)

During this step, you may be informed about creating new organization, so you need to add the existing GitHub organization (where you have permissions to read and write) or, it can be your personal account as in my case. So, after that you should add your repository from an organization:  
 
![AddNewRepository](https://user-images.githubusercontent.com/73534920/173035429-ee07d242-129c-400c-8156-b4415fd5ea2a.png)

The next thing is an analysis method, here we choose GitHub actions (it's also a recommended one):  

![AnalysisMethod](https://user-images.githubusercontent.com/73534920/173035569-acf2b982-ce6e-42c9-9986-b4b112b4f60c.png)
  
After that, we must create a GitHub Secret, just follow this instruction:  
   
![RepositoryToken](https://user-images.githubusercontent.com/73534920/173035766-5f7158af-66dc-47cc-9a3e-0418767d8a89.png)

![RepositorySecret](https://user-images.githubusercontent.com/73534920/173035911-72f76bfb-4cef-49a8-bcb4-8411bea3246d.png)
  
The next step is an GitHub Action setup:  
   
![GithubAction](https://user-images.githubusercontent.com/73534920/173036067-3d548f9a-47ad-43ff-a330-cfc722ca6cd1.png)

![BuildYML](https://user-images.githubusercontent.com/73534920/173036188-3e3793d5-f773-436b-8653-8642c59dc955.png)
 
Just copy the build.yml generated file from SonarCloud and replace <insert_your_build_command> by the actual one (`dotnet build`):  
  
![BuildCommand](https://user-images.githubusercontent.com/73534920/173041300-cb8cc729-71af-4ecb-9e75-7e2cd68a52cd.png)

Commit this change directly to master branch and wait for the end of build process:  
  
![JustWait](https://user-images.githubusercontent.com/73534920/173036493-0817540f-81db-48e9-99ac-300e4e7377e5.png)
 
When this build ends, your SonarCloud page will reload and you get something like that:  

![FinalResult](https://user-images.githubusercontent.com/73534920/173036658-4cfcf4c2-a463-4b34-9b5d-cf5e69e1f193.png)
  
Hooray! You set everything up!🎉

## Test Coverage Setup

Test coverage reports and test execution reports are important metrics in assessing the quality of your code. Test coverage reports tell you what percentage of your code is covered by your test cases. Test execution reports tell you which tests have been run and their results.

> **_SonarCloud itself does not calculate coverage. To include coverage results in your analysis, you must set up a third-party coverage tool and configure SonarCloud to import the results produced by that tool (see below). This feature is only available for [CI-based analysis](https://docs.sonarcloud.io/advanced-setup/ci-based-analysis/overview/). It is not available for automatic analysis._**

In this part of our tutorial we're going to setup the test coverage of our project with [dotnet-coverage](https://docs.microsoft.com/en-us/dotnet/core/additional-tools/dotnet-coverage). This is a modern alternative to the Visual Studio Code Coverage provided by Microsoft (see above) that outputs results in the same format, is cross-platform and not dependent on having Visual Studio installed. It requires .NET Core 3.1 or later.

So, in our previously created buildSonarQube.yml, you need to add the following "step":

``` YAML
steps:
  - name: Install dotnet-coverage
    run: |
      dotnet tool install --global dotnet-coverage
  # other steps: JDK setup, etc.
```

Here we install dotnet-coverage as a global dotnet tool. The next thing is to edit the "run" part of our *.yml:

``` YAML
run: |
  .\.sonar\scanner\dotnet-sonarscanner begin /k:"YuraRov_vetClinic" /o:"softserve-if-146-net" /d:sonar.login="${{ secrets.SONAR_TOKEN }}" /d:sonar.host.url="https://sonarcloud.io" /d:sonar.cs.vscoveragexml.reportsPaths=coverage.xml
  dotnet build --no-incremental
  dotnet-coverage collect 'dotnet test' -f xml  -o 'coverage.xml'
  .\.sonar\scanner\dotnet-sonarscanner end /d:sonar.login="${{ secrets.SONAR_TOKEN }}"
```

In that case, we specify the path to the reports using `sonar.cs.vscoveragexml.reportsPaths`. And the setup is done, you need only to commit your changes directly to your main branch. In order to see your code coverage, go to your SonarCloud and check the last analysis, which should have been started after your commit with changes in *.yml file.

Have a nice day and don't forget to ask questions if you have some :)

# Additional links
## Getting started with Sonar
* [SonarQube official documentation](https://docs.sonarqube.org/latest/)
* [SonarCloud official documentation](https://docs.sonarcloud.io/)
* [Getting Started with SonarCloud](https://docs.sonarcloud.io/getting-started/overview/)
## Improving your code 
* [Clean as you code principle](https://docs.sonarcloud.io/improving/clean-as-you-code/)
* [SonarCloud Quality Gates](https://docs.sonarcloud.io/improving/clean-as-you-code/)
* [SonarCloud New Code Definition](https://docs.sonarcloud.io/improving/new-code-definition/)
## Test coverage
* [Overview](https://docs.sonarcloud.io/enriching/test-coverage/overview/)
* [.NET Test Coverage](https://docs.sonarcloud.io/enriching/test-coverage/dotnet-test-coverage/)