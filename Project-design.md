# Project architecture
This project follows the [Clean Architecture principles](https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures#clean-architecture) and the .NET module is based on this [template solution](https://github.com/jasontaylordev/CleanArchitecture). \
This is the folder structure.
```
kerbero/
├── src/
│   ├── Common.csproj/
│   │   ├── Entities/
│   │   ├── Exceptions/
│   │   ├── Interactors/
│   │   └── Interfaces/
│   ├── Infrastructure.csproj/
│   │   ├── Clients/
│   │   └── Options/
│   └── WebApi.csproj/
│       └── Controllers/
└── tests/
│   ├── Common.Tests.csproj/
│   ├── Infrastructure.Tests.csproj/
│   └── WebApi.Tests.csproj/
├── Kerbero.NET.sln
└── README.md
```
## .NET module
The dotnet module contains the web application. Inside the solution there are two folders `src/` and `tests/`, which are pretty exploitative. \
The source code is organized following the Clean Architecture principles:
- Common contains Domain and Application layer. Domain is the Core of the application which contains all the business and behavior models. All of them are dependent by anything. Application contains all the business logic of the application, the services ecc... . This layer defines interfaces that are implemented by outside layers. For example, if the application need to access a notification service, a new interface would be added to application and an implementation will be created inside the infrastructure.
- Infrastructure layer deals with all the external services, like the Database or the API. Here it is logically inserted all the logic for interface with the external clients.
- WebApi is the type of presentation selected for this particular project. It contains the endpoints and their logic. 

That list has a dependency order, the domain is independent, the application depends on domain ecc... . \
The layer are divided in distinct dotnet project and contains all the sub-modules required. 

The tests are divided in types (unit tests, integration...).

### Common
It contains the entities, enums, exceptions, interfaces and types. 
Moreover the application business logic, as such the interfaces for the external services and the WebApi and so on. There are the API client interfaces for the SmartLock provider (for example), the interface for DB, authentication, authorization ecc... .

### Infrastructure
It implements all the logic specified in the application. Like the plugin/client for each the API SmartLock provider, all the entity framework object to interact with the DB ecc... .

### WebApi
The web api is a classic dotnet template, with a swagger controller and the authentication logic ecc... .

### Unit tests
The framework which will be used is xUnit. The projects structure follows the same of the source code. 

### Integration tests

# Build and version control
Locally the build can be executed with the normal commands: 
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
An important component for the code management is the pull request. This tool allows to protect the master branch from bad code and errors. Every time a feature branch is ready to be merged into the master, GitHub performs a build and launches every test contained inside the project. If the code passes the automatic build and tests, it is ready to be reviewed from teammates. The review can produce change requests, which must be satisfied, committing the proposal code changes, if there is any, or fixing and reviewing again asynchronously. After the review process the branch can be merged into the master.
### Commit structure
The commit formatting follows the rules described in this site [https://www.conventionalcommits.org/en/v1.0.0/](https://www.conventionalcommits.org/en/v1.0.0/). As such the commit code must be as relevant as possible to the commit title. The feature branch must contain a single commit with the `feat` label before the pull request on master. For that reason, there must be performed a commit squash before each merge into master.

## Clean Architecture
![Clean Architecture](https://user-images.githubusercontent.com/34419844/191061486-3856e526-10ff-4992-9674-8a598de22dc4.png)
As said before, the architecture chosen for this project is the Clean Architecture. .NET provides dependency injection to correctly manage the rules designed for this project. \
Following a list of terms in order to clarify the terminology used for the class name inside the project. 
### Entities

### Interactor

### Repository

#### External Repository

#### Persistent Repository

