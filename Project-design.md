# Project architecture
This project follows the [Clean Architecture principles](https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures#clean-architecture) and the .NET module is based on this [template solution](https://github.com/jasontaylordev/CleanArchitecture). \
This is the folder structure.
```
kerbero/
├── Kerbero/
│   ├── src/
│   │   ├── Application.csproj/
│   │   ├── Domain.csproj/
│   │   │   └── Entities/
│   │   ├── Infrastructure.csproj/
│   │   └── WebApi.csproj/
│   │       └── Controllers/
│   └── tests/
│       └── UnitTests.csproj/
├── Kerbero.NET.sln
└── README.md
```
## .NET module
The dotnet module contains the web application. Inside the solution there are two folders `src/` and `tests/`, which are pretty exploitative. \
The source code is organized following the Clean Architecture principles:
- Domain is the Core of the application which contains all the business and behavior models. All of them are dependent by anything.
- Application layer contains all the business logic of the application, the services ecc... . This layer defines interfaces that are implemented by outside layers. For example, if the application need to access a notification service, a new interface would be added to application and an implementation would be created within infrastructure
- Infrastructure layer deals with all the external services, like the Database or the API. Here it is logically inserted all the logic for interface with the external clients.
- WebApi is a placeholder name for the client interface to use. 

That list has a dependency order, the domain is independent, the application depends on domain ecc... . \
The layer are divided in distinct dotnet project and contains all the sub-modules required. 

The tests are divided in types (unit tests, integration...).

### Domain
It contains the entities, enums, exceptions, interfaces and types. 

### Application
It contains the interfaces for the external services and the WebApi. There are the interface API clients for the smartlock provider (for example), the interface for DB, authentication, authorization ecc... .

### Infrastructure
Implements all the logic specified in the application. Like all the plugin for each of the API smartlock provider. Manage the DB ecc... .

### WebApi
The web api is a classic dotnet template, with a swagger controller and the authentication logic ecc... .

### Unit tests
The framework which will be used is xUnit.

### Integration tests

# Build, version control and release
The build is divided depending to the component. Locally the build can be executed with the normal commands: \
- `dotnet restore`
- `dotnet build`
The VSC used is Git and GitHub for code sharing and many other stuffs. Documentation, tracking issues and release managing are delegated to GitHub. 
## Branching
Git allows the users to have different version of the code in different branches. This is particularly useful to have, because we can apply different rules to the code flow. Following different types of branch and their responsibility:
- master branch: it is unique and it contains the most stable and valid code;
- features branches: they are useful to develop new features and test their integration with the master branch;
- fix branches: they should be used as branch to support the features branches, they can never be merged into the master.
- crafting branches: they are disposable branches, which will contains never released code or code used to develops little PoC to test feasibility of some features or function.

The name of the branch should be prefixed with their type (ex. `feature-authentication`).
There are several other rules about the branching process.
- Before the merge of a feature branch inside the master branch, the first one must be rebase and merge onto the second one, to avoid every possible conflict.
- Before the merge and after the previous step, it must be performed a Pull Request, described in the next section.
### Pull Request
An important component for the code management is the pull requests. This tool allows to protect the master branch from bad code and errors. Every time a feature branch is ready to be merged inside the master GitHub will perform a build and launch every test contained inside the project. If the code passes the automatic build and tests, it is ready to be reviewed from other component of the team. The review can produce change requests, which must be satisfied immediately, committing the proposal code changes, if there is any, or fixing and reviewing again asynchronously. After the review process the branch can be merged into the master.