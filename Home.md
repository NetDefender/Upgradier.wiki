## Welcome

Upgradier is a library that makes updating databases easier

Actually databases supported include:

- Microsoft Sql Server
- MySql/MariaDb
- PostreSql

### Getting Started

If you need a fast onboarding, and you dont have time to read it all, go here. It is described what packages you have to install, how to write the code to initialize the engine in a basic way, how to launch the updates, and how to obtain the results.

> [Read more...](GettingStarted.md) <br/>

### Internals !

Some of the internals like updating multiple databases concurrently with the help of Task<>, how to the locks in the databases are created, and how encryption is managed.

> [More on this...](Internals.md) <br/>

### Tests
 Tests are executed mainly with containers, with the magnifient library [testcontainers](https://dotnet.testcontainers.org). Here is more information about the different containers used included nginx to create a static web server to serve the batches that are executed against the databases.

> [Read more...](Test.md) <br/>

### Scenarios

Here are described common examples and scenarios. Scenarios like Aws, Azure and On-Premise.

> [Read more...](Scenarios.md)<br/>

Useful links:

- [Releases](https://github.com/NetDefender/Upgradier/releases)
- [Issues](https://github.com/NetDefender/Upgradier/issues)
- [Enhancements](https://github.com/NetDefender/Upgradier/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement)