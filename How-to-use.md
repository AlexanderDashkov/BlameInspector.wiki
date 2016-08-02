## Installation and tuning up

#### First step

First of all you need to pull latest commit in master or branch or just do clone of this repository.

--- image here of cloning 

Also you need to clone folowing repositories for succesfull build:

+ [BlameWhoTest] (https://github.com/JackSmithJunior/BlameWhoTest)
+ [Kotlin] (https://github.com/JetBrains/Kotlin)
+ [Guava] (https://github.com/google/guava)

#### Second step

After you have local copy of this repository you need to create and fill in fields config.properties file in directory. To make at as simple as possible copy [default.properties] (https://github.com/JackSmithJunior/BlameInspector/blob/master/BlameInspector/default.properties) file and rename it to 'config.properties' and fill in your data for acessing local repository, issue tracker.

-- config properties image
 
#### Third step

Once you've done the first two steps you're able to succesfully build blameInspector. Since BlameInspector is developed under maven, to build it you need to type in command line in repo directory:

    mvn package

to simply test:

    mvn test

## Running
## Servlet mode