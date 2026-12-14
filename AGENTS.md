# CleanArchMediatR.Template — Agent Instructions

## 1. Tech Stack & Overview
- **Runtime**: .NET 10 (`net10.0`), C# with `Nullable` and `ImplicitUsings` enabled across all projects.
- **API & Web**: ASP.NET Core Web API, `Asp.Versioning.Mvc` (v8.1.0, `api-version` header, default `1.0`), `Microsoft.AspNetCore.Mvc.NewtonsoftJson`, `Swashbuckle.AspNetCore` (v10.1.0), `Microsoft.AspNetCore.Authentication.JwtBearer`, `AspNetCore.HealthChecks.UI.Client` (`/health`).
- **CQRS & Validation**: `MediatR` (v12.5.0), `FluentValidation` (v12.0.0) via `ValidationBehavior<TRequest, TResponse>`.
- **Persistence & Mapping**: EF Core 10 (`SqlServer`, `Npgsql.EntityFrameworkCore.PostgreSQL`, `Sqlite`), `AutoMapper` (v14.0.0).
- **Security & Logging**: `BCrypt.Net-Next`, `System.IdentityModel.Tokens.Jwt`, `Serilog` (Console + daily rolling file `logs/log.txt`).
- **Testing**: `xUnit` (v2.9.2), `Moq` (v4.20.72), `coverlet.collector`.

## 2. Project Structure & Dependency Rules
All `src/` projects and `tests/` follow strict unidirectional dependencies:

| Project | Responsibility | Allowed Project References |
| --- | --- | --- |
| `src/CleanArchMediatR.Template.Shared` | Cross-cutting constants and static helpers (`UtilConstant`). | None |
| `src/CleanArchMediatR.Template.Domain` | Core entities (`AggregateRoot<TId>`), `DomainException`s, domain services/facades, repository/service/auth interfaces. | None |
| `src/CleanArchMediatR.Template.Application` | CQRS `Commands/`, `Queries/`, `Handlers/`, `Validators/`, `Behaviors/`, `DTOs/`, `Settings/`, `ResponseHelper`. | `Domain`, `Shared` |
| `src/CleanArchMediatR.Template.Infra` | `ApplicationDbContext`, EF `*Entity` models, `EntityMappingProfile`, repositories, `JwtTokenGenerator`, Serilog, `AddInfraServices()`. | `Domain`, `Shared` |
| `src/CleanArchMediatR.Template.PersistenceFactory` | `DatabaseFactory.RegisterDatabase()` switching `PostgreSQL` / `MSSQL` / `SQLite` via `Database:Provider` + `ConnectionStrings:Default` and EF HealthChecks. | `Infra`, `Shared` |
| `src/CleanArchMediatR.Template.Api` | Composition root (`Program.cs`), thin controllers (`BaseApiController`), `ExceptionHandlingMiddleware`, `MetaFillingMiddleware`. | `Application`, `Domain`, `Infra`, `PersistenceFactory`, `Shared` |
| `tests/CleanArchMediatR.Template.Application.Tests` | Unit tests for MediatR handlers using xUnit + Moq. | `Api`, `Application`, `Domain`, `Infra` |

**Forbidden references**:
- `Domain` and `Shared` must NEVER reference any other project or NuGet persistence/web framework.
- `Application` must NEVER reference `Infra`, `PersistenceFactory`, `Api`, EF Core, or AutoMapper.
- `Infra` must NEVER reference `Application` or `Api`.

## 3. Coding Conventions & Patterns
- **Adding a feature end-to-end**:
  1. **Domain**: Add entity inheriting `AggregateRoot<TId>` in `Entities/`, repository interface in `Interfaces/Repository/`, service interface + implementation in `Interfaces/Services/` and `Services/` (and facade if coordinating multiple services).
  2. **Application**: Add request/response DTOs in `DTOs/Request/<Feature>/` and `DTOs/Response/<Feature>/`, MediatR request (`IRequest<TResponse>`) in `Commands/<Feature>/` or `Queries/<Feature>/`, handler (`IRequestHandler<TReq, TRes>`) in `Handlers/<Feature>/`, and FluentValidation validator (`AbstractValidator<TReq>`) in `Validators/<Feature>/`.
  3. **Infra**: Add EF persistence model (`<Name>Entity` with `[Table("...")]`) in `Entities/`, register `DbSet<TEntity>` in `ApplicationDbContext`, add `CreateMap<TEntity, TDomain>().ReverseMap()` in `EntityMappingProfile`, and implement the repository in `Repositories/` using `ApplicationDbContext` + `IMapper`.
  4. **Api**: Register new repository/service/facade bindings in `Program.cs` (MediatR handlers and FluentValidation validators are auto-scanned from the `Application` assembly). Add a controller inheriting `BaseApiController` (`[Authorize]` by default; use `[AllowAnonymous]` explicitly for public routes).
- **Request/Response Envelope**:
  - Mutating endpoints accept `BaseRequest<TDto>` (`Payload` + `Meta`) and call `InjectMetaIfMissing(requestModel)` (populated by `MetaFillingMiddleware`).
  - Controllers return `Ok(ResponseHelper.Success(data))` producing `BaseResponse<T>` (`code`, `Data`, `Error`, `Details`).
- **Validation & Error Handling**:
  - `ValidationBehavior<TRequest, TResponse>` runs all `IValidator<TRequest>` instances and throws `DomainException` (HTTP 400) on failure.
  - Throw `DomainException` (or subclasses like `InvalidUserInputException`, `TokenInvalidException`) for business/validation errors; `ExceptionHandlingMiddleware` translates `DomainException` into `BaseResponse<object>` with `ex.ErrorCode` and returns HTTP 500 for unhandled exceptions.
- **Persistence & Migrations**:
  - Domain entities are decoupled from EF Core; always map Domain <-> `*Entity` in `Infra/Repositories/` via `EntityMappingProfile`.
  - `Program.cs` executes `await dbContext.Database.MigrateAsync()` on startup.
- **Testing**:
  - Place handler unit tests in `tests/CleanArchMediatR.Template.Application.Tests/Handlers/<Feature>/<HandlerName>Tests.cs` using xUnit `[Fact]` and `Moq` mocks for domain services/dependencies.

## 4. Commands
Run all commands from the repository root:

```bash
# Restore & Build
dotnet restore CleanArchMediatR.Template.sln
dotnet build CleanArchMediatR.Template.sln --no-restore

# Run Unit Tests
dotnet test tests/CleanArchMediatR.Template.Application.Tests/CleanArchMediatR.Template.Application.Tests.csproj

# EF Core Migrations (requires dotnet-ef tool)
dotnet ef migrations add <MigrationName> --project src/CleanArchMediatR.Template.Infra --startup-project src/CleanArchMediatR.Template.Api --output-dir Data/Migrations
dotnet ef database update --project src/CleanArchMediatR.Template.Infra --startup-project src/CleanArchMediatR.Template.Api
```

## 5. Hard Guardrails
- **Do NOT** put EF Core attributes, `DbContext`, or AutoMapper dependencies in `Domain` or `Application`.
- **Do NOT** inject `ApplicationDbContext` or repositories directly into Controllers; always dispatch through `IMediator` -> Handler -> Domain Service (`I*Service`) -> Repository (`I*Repository`).
- **Do NOT** bypass `BaseApiController` / `ResponseHelper` when returning API responses or swallow `DomainException` in controllers.
- **Do NOT** hardcode database provider setup in `Program.cs` or `Infra`; configure providers exclusively in `PersistenceFactory/Factory/DatabaseFactory.cs` using `Database:Provider` and `ConnectionStrings:Default`.
- **Do NOT** commit real secrets (`Jwt:AccessKey`, `Jwt:RefreshKey`, production connection strings) into `appsettings.json`; use user secrets or environment variables.
- **Do** use `ILogger<T>` (backed by Serilog via `AddInfraServices()`) and register every new repository/service in `Program.cs` (and `EntityMappingProfile` for new entities).
- **Do** keep `CleanArchMediatR.Template` naming consistent across projects and namespaces so template scaffolding renames all references cleanly.

## 6. Domain Context (Placeholder)
<!-- TODO: Populate after scaffolding a new service -->
- **Service Purpose**: <!-- Brief description of this microservice's bounded context -->
- **Core Aggregates & Entities**: <!-- List primary aggregates and invariants -->
- **Business Rules**: <!-- Domain-specific constraints, workflows, and policies -->
- **External Integrations**: <!-- External APIs, message brokers, caches, or storage services -->
