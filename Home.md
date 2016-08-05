## About
### Briefly

The BlameInspector is a command line utility for simplifying develoment process in Java projects. The main purpose of BlameInspector is to analyze your tickets/issues in your bugtracker/issuetracker and find developers responsible for issues on your project.

### Technologies

The BlameInspector uses several development tools, such as:

* Version Control Systems;
* Issue Tracker;
* Source Code Hosting;

to make your development easier. The folowing tools are fully or partly compatible with BlameInspector.
![Compatability] (https://github.com/JackSmithJunior/BlameInspector/blob/master/wiki%20images/Compatability.png)

### How it works

For example you hosting your Java project on GitHub and having Issue Tracker in the same place. You using git as version control system. After you install and run this utility with proper arguments, BlameInspector will detect tickets with StackTraces from your Issue Tracker and will give you short report of who might be responsible for these exceptions, based on results of blame commands in git. Also BlameInspector will build StackTrace tree, which is a structure that allows to find duplicate tickets and chain or close them in your Issue Tracker.


