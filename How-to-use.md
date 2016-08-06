## Installation and tuning up

#### First step

First of all you need to pull latest commit in master or branch or just do clone of this repository.

![Cloning project](https://github.com/JackSmithJunior/BlameInspector/blob/master/wiki%20images/cloning.png)

Also you need to clone folowing repositories for succesfull build:

+ [BlameWhoTest] (https://github.com/JackSmithJunior/BlameWhoTest)
+ [Kotlin] (https://github.com/JetBrains/Kotlin)
+ [Guava] (https://github.com/google/guava)

#### Second step

After you have local copy of this repository you need to create and fill in fields config.properties file in directory. To make at as simple as possible copy [default.properties] (https://github.com/JackSmithJunior/BlameInspector/blob/master/BlameInspector/default.properties) file and rename it to 'config.properties' and fill in your data for acessing local repository, issue tracker.

![Config file properties](https://github.com/JackSmithJunior/BlameInspector/blob/master/wiki%20images/config.png)
 
#### Third step

Once you've done the first two steps you're able to succesfully build blameInspector. Since BlameInspector is developed under maven, to build it you need to type in command line in repo directory:

    mvn package

After you had succesfull build you have .jar file in target repository. To make output of blameInspector more convenient you need to do the following step.

#### Additional step

Copy one-jar.properties to your target directory, in target directory run:

    jar uf BlameInspector-1.0-SNAPSHOT.one-jar.jar one-jar.properties

## Running

First of all before analyzing any of your projects you need to make project in config.properties and fill in all required tags. 

To analyze one of your projects(for example project with name 'ProjectName') you need to run blameInspector as following:

    java -jar BlameInspector.one-jar.jar -p ProjectName -t 12000

This means BlameInspector will analyze project with ProjectName(which must be declared in config.properties)  up to 12 000 ticket number. 

If you need to analyze range of tickets, you may do the following:
 
    java -jar BlameInspector.one-jar.jar -p ProjectName -t 12000

#### Usage examples

Show probable assignee for 24 ticket on MyProject:
     
    java -jar BlameInspector.one-jar.jar -p MyProject -t 24

Set assignee for tickets from 1 to 4 on MyProject:

    java -jar BlameInspector.one-jar.jar -p MyProject -r 1 4 -f -X

Set assignee for tickets from 1 until tickets end on MyProject and show exception stacktrace if occurs:

    java -jar BlameInspector.one-jar.jar -p MyProject -r 1 -f -X

#### Command line keys

There are several command line keys, their description are availalble by     --help command:

     -help                       help key
     -o,--stored                 is using stored data
     -p,--project <project>      project name
     -t,--ticket <number>        ticket number
     -r,--range <range bounds>   tickets range
     -a,--all                    all ticket evaluating
     -f,--fix                    set assignee automatically - enables program to set probable assignee in your issueTracker 
     -i,--interactive            ask user whether set assignee
     -s,--show                   just print assignee, no setting (default)
     -g                          generate html report
     -X                          debug mode - show exception message if BlameInspector fails
     -d                          parse project source files, usefull if project contains exceptions which were optimised by JVM
    

## Servlet mode

There is also servlet mode key:

    --server

Which allows user to run blameInspector once and then it will send to localhost:9090 refreshed report every 20 minutes.

! [Server mode] (https://github.com/JackSmithJunior/BlameInspector/blob/master/wiki%20images/serverMode.png)