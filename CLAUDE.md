# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ASP.NET Core Web API project (**.NET 10.0**) for a course exercise. Started from the default Web API template with a WeatherForecast controller. The goal is to build it out into a full CRUD API with the requirements listed in `uppgift.MD`.

## Build & Run Commands

```bash
dotnet build                  # Build the project
dotnet run                    # Run the API (http://localhost:5161)
dotnet run --launch-profile https  # Run with HTTPS (https://localhost:7105)
```

Solution file: `Week1Exercise.slnx` (XML-based solution format).

## Exercise Requirements (from uppgift.MD)

The project must evolve to include:
- **3+ models with relationships** and full CRUD operations
- **DTOs + AutoMapper** for request/response mapping
- **Entity Framework** database integration
- **Bogus** for generating test/seed data
- **FluentValidation** for input validation
- **Service layer per model** with interface-based dependency injection
- **Error handling** with try-catch and custom exceptions
- Postman collection and UML diagram with relations

## Architecture

Currently a minimal Web API scaffolded project:
- `Program.cs` — App entry point, configures services (controllers, OpenAPI) and middleware pipeline
- `Controllers/` — API controllers using `[ApiController]` attribute with route `[Route("[controller]")]`
- Root-level model files (e.g., `WeatherForecast.cs`)

As the project grows per the exercise requirements, expect:
- `Models/` — Entity classes with EF relationships
- `DTOs/` — Data transfer objects
- `Services/` — Service classes + interfaces (one per model)
- `Validators/` — FluentValidation validators
- `Data/` — DbContext and seed data (Bogus)

## API Testing

HTTP file (`Week1Exercise.http`) is included for testing endpoints directly from the IDE. OpenAPI is available at `/openapi/v1.json` in development mode.
