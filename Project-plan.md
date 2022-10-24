# System design

This project follows the [Clean Architecture principles](https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures#clean-architecture) and the .NET module is based on this [template solution](https://github.com/jasontaylordev/CleanArchitecture). \
This is the folder structure.

## Clean Architecture

![Clean Architecture](https://user-images.githubusercontent.com/34419844/191264766-f2428e64-9800-470e-be5d-64f422b55708.png)

As said before, the architecture chosen for this project is the Clean Architecture. .NET provides dependency injection to correctly manage the rules designed for this project. \
Following a list of terms in order to clarify the terminology used for the class name inside the project.

### Domain level topology

#### Entities

They are a set of classes which represents persistent object. They have no methods and only public properties.

#### Interactor

They are pure business logic. Either called use cases, they implement the requirements of the application. They can use only classes define in domain, all the service needed are defined as interfaces and injected later.

#### External Repository

They represent a set of methods useful to manipulate a single remote resource. They can be, for example, a specific property for a remote API. In our case, an example can be a the authentication in the Nuki APIs.

#### Persistent Repository

The same of the external repository, but instantiate for local and persistent resources. They are commonly used to apply actions on the entities, as such to operate on persistent sources.

#### Models

This name is used to mark the folder containing all the DTOs (Data Transfer Objects). They are all the objects that can be used for passing information from a level to another. The folder is divided by Request/Response. It is called Request if the information exits the layer, Response otherwise. The naming of this classes is <Action + ModuleName><ServiceToWhichDataAreSentReceived><Request/Response>. A simple example can be: CreateNukiSmartLockExternalRequest. For simplicity the service name is abbreviated (ExternalRepository -> External).

#### Exceptions

.NET commonly uses the exception to manage the application errors. In order to achieve a correct exceptions handling, the application uses custom exceptions to catch the exact error it can be resolved. All the exception throw by the application (at all the levels) are grouped inside the common level.

### Infrastructure level topology

Here are implemented all the repositories the application need.

#### External and Persistent

In this folders we can found the implementation of the repositories defined as interfaces in the common level.

#### Options

All the options the repositories needs to inject in order to work.

### WebApi Level topology

#### Controllers

They are the endpoint of the entire system, so each of them must be connected to a specific interactor calling its method and handling its exceptions.

#### Programs

It is the executable of the project. From there every service must be configured and injected as it is needed.
With the aim of keep this process as modular as possible each of the layer has its `ConfigureServices.cs`, called at last by the WebApi's `Program.cs`.

### Requests, responses and Dtos

The data type going through the layers are called Data Transfer Object (or DTOs). They are named with the module which it is handling it, i.e. if I'm modelling a request to an External Service it will be called ExternalRequestDto. Each of this Model has a mapper, which provides methods to translate from a type to another.

### Exception and Error Handling

The goal is to manage all the exceptions outside the domain level. The managed exceptions are grouped and translated in errors and the handling stategy decided by the interactors. All the supported errors are contained in the Errors folder in Domain. The errors are sended and received over the system through a special type named Result. All the errors are derived by the type KerberoError, which is the generic error, and they contain a simple message.

### Result

All the DTOs and the objects passing through the layers are wrapped in a Result type. The library used to provide such structure is [FluentResult](https://github.com/altmann/FluentResults). This structure is used to pass both data and errors. That class provides a way to handle errors without using Exception, but everytime a Result is returned, it must be checked if it `IsSuccess` or it `IsFailed`.

## .NET project structure

```tree
kerbero/
├── src/
│   ├── Domain.csproj/
│   │   ├── <Module>/
│   │   │   ├── Errors/
│   │   │   ├── Interactors/
│   │   │   ├── Interfaces/
│   │   │   ├── Mappers/
│   │   │   ├── Repositories/
│   │   │   ├── Models/
│   │   │   └── .../
│   ├── Infrastructure.csproj/
│   │   ├── <Module>/
│   │   │   ├── Context/
│   │   │   ├── Extensions/
│   │   │   ├── Interfaces/
│   │   │   ├── Migrations/
│   │   │   ├── Options/
│   │   │   ├── Configurations/
│   │   │   ├── Repositories/
│   │   │   └── .../
│   └── WebApi.csproj/
│       ├── Repositories/
│       ├── Exceptions/
│       ├── Utils/
│       └── Controllers/
└── tests/
│   ├── Common.Tests.csproj/
│   ├── Infrastructure.Tests.csproj/
│   └── WebApi.Tests.csproj/
├── Kerbero.NET.sln
└── README.md
```

The dotnet module contains the web application. Inside the solution there are two folders `src/` and `tests/`, which are pretty exploitative. \
The source code is organized following the Clean Architecture principles:

- Domain contains both Domain and Application layer. Domain is the Core of the application which contains all the business and behavior models. All of them are dependent by anything. Application contains all the business logic of the application, the services ecc... . This layer defines interfaces that are implemented by outside layers. For example, if the application need to access a notification service, a new interface would be added to application and an implementation will be created inside the infrastructure.
- Infrastructure layer deals with all the external services, like the Database or the API. Here it is logically inserted all the logic for interface with the external clients.
- WebApi is the type of presentation selected for this particular project. It contains the endpoints and their logic.

That list has a dependency order, the domain is independent, the application depends on domain ecc... . \
The layer are divided in distinct dotnet project and contains all the sub-modules required.

The tests are divided in types (unit tests, integration...).

### Domain

It contains the entities, enums, exceptions, interfaces and types.
Moreover the application business logic, as such the interfaces for the external services and the WebApi and so on. There are the API client interfaces for the SmartLock provider (for example), the interface for DB, authentication, authorization ecc... .

### Infrastructure

It implements all the logic specified in the application. Like the plugin/client for each the API SmartLock provider, all the entity framework object to interact with the DB ecc... .

### WebApi

The web api is a classic dotnet template, with a swagger controller and the authentication logic ecc... .

### Unit tests

The framework which will be used is xUnit. The projects structure follows the same of the source code.

### Integration tests

## Versioning

The VSC used is Git and GitHub for code sharing and many other stuffs. Documentation, tracking issues and release managing are delegated to GitHub.

### Branching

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
