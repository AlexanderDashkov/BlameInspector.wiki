## Main features

The project basicly developed in [OOP] (https://en.wikipedia.org/wiki/Object-oriented_programming) paradigm. Main package of blameInspector contains sub-packages:

+ IssueTracker;
+ ReportPrinters;
+ VCS(stands for Version Control Service);

The content of these packages:

![Packages contents] (https://github.com/JackSmithJunior/BlameInspector/blob/master/wiki%20images/IssueTrackerService.png)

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

-  Main - main execution point, command line processing, server mode;
-  Manager - server interaction, paralleling processes, proccessing tickets, BlameInspector results storage;
-  BlameInspector - each ticket handling suboperations;
-  PropertyService  - config file parsing, info storage;
-  ServicesFactory - [factory] (https://en.wikipedia.org/wiki/Factory_method_pattern) for all services;
-  StackTraceTree - tree structure to define duplicates;
-  TicketInfo - ticket info storage (one object for one ticket);
-  TraceInfo - [trace(stackTrace)] (https://en.wikibooks.org/wiki/Java_Programming/Stack_trace) info storage;

All the classes that left are classes defining exceptions. 

## StackTraceTree structure

StackTraceTree stucture is a tree structure that allows to find duplicate tickets using their stacktraces. StackTraceTree class has two major methods:

    ArrayList<Integer> addTicket(ArrayList<TraceInfo> stackTrace, int ticketNumber);
    ArrayList<ArrayList<Integer>> getDuplicates();

Their work very simple, but still important. StackTrace tree is simply a tree, which is storing in every node [stackTraceElement(frame)] (https://docs.oracle.com/javase/7/docs/api/java/lang/StackTraceElement.html). If this is last frame in StackTrace, this node shall be called leaf and has no descendants. So, for example, we having root with nothing in it as starting point, when we call addTicket method, we will create a new branch in our tree. 

![Ticket appending] (https://github.com/JackSmithJunior/BlameInspector/blob/master/wiki%20images/Root.png)

If next ticket will be different in each frame, next ticket will build its own branch. But if its frames starting from the top matching to those, which already exist, no brunch will be created untill the new frame will come up.

![Creating subbranch] (https://github.com/JackSmithJunior/BlameInspector/blob/master/wiki%20images/Subbranch.png)

If there will be no new frames, that will mean that we came across duplicate ticket. So we will reach leaf, which is already exists. 

![Finding duplicate] (https://github.com/JackSmithJunior/BlameInspector/blob/master/wiki%20images/Duplicate.png) 

The leaf is different from ordinary node. He stores not only frame, it also contains ArrayList<Integer> with numbers of tickets which have final frame in this leaf. Reference to this ArrayList also is on return from addTicket.

## Heavy issues

There are several problems that I'm looking forward to solve:

- [Bottleneck in blameResult] (https://github.com/JackSmithJunior/BlameInspector/issues/54)
- [Bug in creating report] (https://github.com/JackSmithJunior/BlameInspector/issues/59)
- [Complete SVN compatability] (https://github.com/JackSmithJunior/BlameInspector/issues/25) 
- [Modify test architecture] (https://github.com/JackSmithJunior/BlameInspector/issues/61)

## Future plans

There are some ideas to be explored and expanded:

- Let the user delete themselves, because they are innocent;
- [Code review part;] (https://github.com/JackSmithJunior/BlameInspector/issues/56)

## Testing process

There are two packages of testing:

+ autotest : contains tests using full interaction with all systems, using real projects;
+ unittest : containts unit tests, testing separately some parts of BlameInspector;
