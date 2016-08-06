## Main features

The project basicly developed in [OOP] (https://en.wikipedia.org/wiki/Object-oriented_programming) paradigm. Main package of blameInspector contains sub-packages:

+ IssueTracker;
+ ReportPrinters;
+ VCS(stands for Version Control Service);

The content of these packages:

![Packages contents] ()

Each class of these packages interact with corresponding(to their names) part of development system.   

Main package itself constains major classes that controles processes globally and will be explained in details afterwards.

## Execution process

When the program has started with apropriate command line keys, it will overcome following steps:

- Parse command line arguments, read and store info from them;
- Read and store info from config file according to requested project;
- Creating classes according to enviroment tools of project (Version Control System: for example git; IssueTracker: for example GitHub).
- Fetching required range of tickets one by one, parsing them, do annotation in git and adding them to StackTraceStructure;
- Creating reports in console and html output;
- If server mode on, repeat these steps in 20 minutes; 

## Main package

Main package contains mostly classes that do part of processes described in previous paragraph. 

-  

## StackTraceTree structure

## Heavy issues

## Future plans

## Testing process

