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
- Domain is the Core of the application which contains all the business and behavior models. All of them are not dependent by anything.
- Infrastructure layer deals with all the external services, like the Database and the API. Here it is logically inserted all the logic for interface with the external clients.
- Application layer contains all the business logic of the application, the services ecc...
- WebApi is a placeholder name for the client interface to use. 

The tests are divided in types (unit tests, integration...).
The framework used is xUnit.