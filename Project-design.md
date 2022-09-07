# Project architecture
This project follows the [Clean Architecture principles](https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures#clean-architecture) and the .NET module is based on this [template solution](https://github.com/jasontaylordev/CleanArchitecture). \
This is the folder structure.
```
kerbero/
├── Kerbero.NET/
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