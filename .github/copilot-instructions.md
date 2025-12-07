<!-- Copilot instructions for contributors/agents working on LoginFullStack -->
# Project snapshot

- **Type:** ASP.NET Core minimal Web API (top-level statements).
- **Project root:** `AuthAPI/` (project file: `AuthAPI/AuthAPI.csproj`, solution: `FullStackAuth.sln`).
- **Target framework:** `net9.0` (nullable enabled, implicit usings on).
- **Key libraries:** `BCrypt.Net-Next` (password hashing), `Microsoft.AspNetCore.OpenApi`, `Microsoft.EntityFrameworkCore.Tools`.

# Big-picture architecture

- The API is a small minimal-hosting Web API defined in `AuthAPI/Program.cs` using `builder`/`app` patterns. Endpoints are declared with `app.MapGet`/`MapPost` style.
- Domain models live under `AuthAPI/Models/` (example: `User.cs`). The `User` model stores `PasswordHash` (do not add plain `Password`).
- Configuration lives in `AuthAPI/appsettings.json` and `appsettings.Development.json` (use `IConfiguration`/environment when needed).

# Agent guidance (concise, action-oriented)

- Read `AuthAPI/Program.cs` before changing routing or middleware — the app uses minimal API patterns and OpenAPI helper methods (`AddOpenApi`, `MapOpenApi`).
- When adding endpoints follow the existing style: `app.MapGet(...)` / `app.MapPost(...)` and attach `.WithName("Name")` where appropriate.
- For user authentication/data model changes, update `AuthAPI/Models/User.cs` and preserve the `PasswordHash` field (the codebase uses hashing libraries rather than storing plaintext passwords).
- Use `BCrypt.Net-Next` for password hashing — search the repo for `BCrypt` for existing usage. Keep salt/work factor defaults unless a security owner requests otherwise.
- Project-level changes (packages, target framework) belong in `AuthAPI/AuthAPI.csproj` and should be kept minimal; the solution file is `FullStackAuth.sln`.

# Build / run / debug

- Build the solution: `dotnet build FullStackAuth.sln`.
- Run the API from the project folder: 

```
cd AuthAPI
dotnet run
```

- For iterative development use: `dotnet watch run` (install `dotnet-watch` if not present).
- Debug in Visual Studio by opening `FullStackAuth.sln` and using the default launch profile; or attach to the `dotnet run` process from the IDE.

# Project-specific conventions & patterns

- Minimal API style: prefer top-level, single-file `Program.cs` entrypoint for HTTP routes and middleware.
- Use records for small DTOs (see `WeatherForecast` record pattern in `Program.cs`).
- Models: fields use auto-properties and non-null defaults (e.g., `string Email { get; set; } = string.Empty;`).
- Nullable reference types are enabled; avoid introducing nullable-related warnings.

# Integration points & dependencies

- OpenAPI: project registers OpenAPI with `AddOpenApi()` / `MapOpenApi()` in `Program.cs`.
- EF Core: tools package is present — if you add a `DbContext` place it under `AuthAPI/` or a new `Data/` folder and register it in `Program.cs` via `builder.Services.AddDbContext<...>()`.
- No database connection string is present in `appsettings.json`; check for environment-specific config or add a `ConnectionStrings` section if you introduce persistence.

# Safety and style rules for AI edits

- Do not remove or rename public-facing routes without a corresponding migration plan or changelog entry.
- Keep changes small and focused: unit-sized PRs that modify one logical area (routing, model, service) are preferred.
- Preserve `ImplicitUsings` and `Nullable` settings unless updating the whole project consistently.
- Run `dotnet build` after edits; if you add EF migrations, run `dotnet ef` commands from the `AuthAPI` folder.

# Useful file references

- `AuthAPI/Program.cs` — app entrypoint and routing examples.
- `AuthAPI/Models/User.cs` — canonical user model (PasswordHash usage).
- `AuthAPI/AuthAPI.csproj` — project dependencies and framework settings.
- `AuthAPI/appsettings.json` and `appsettings.Development.json` — configuration buckets.
- `FullStackAuth.sln` — solution for IDEs and builds.

# When in doubt

- If a change touches authentication, persistence, or public APIs, request a quick design review. Ask the repository owner for desired DB and secret management practices.

---
If you'd like, I can: (A) run `dotnet build` and report errors, (B) add a basic README section under `AuthAPI/` describing run steps, or (C) iterate this file with any specifics you'd like included. Which should I do next?
