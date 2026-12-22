# Good Bad Habits Tracker · API

An ASP.NET Core 8 API for tracking habits people want to build or break. Users can organize habits into groups, record daily results and add comments. The [React client](https://github.com/Kelladdz/GoodBadHabitsTracker.Frontend) provides the calendar, timer and stopwatch.

## Follow a daily update

1. The [controller](GoodBadHabitsTracker.WebApi/Controllers/DayResultsController.cs) receives `PUT /api/habits/{habitId}/day-results/{id}` and passes a command to MediatR.
2. The [command handler](GoodBadHabitsTracker.Application/Commands/DayResults/Update/UpdateDayResultCommandHandler.cs) checks the user, habit and daily result before applying the update.
3. The [handler tests](GoodBadHabitsTracker.Application.Tests/Commands/DayResults/Update/UpdateDayResultCommandHandlerTests.cs) show how the API distinguishes a missing user from a missing habit or daily result.

## Architecture

The application separates commands from queries (CQRS) and uses result objects for expected outcomes. The [Core](GoodBadHabitsTracker.Core/) project holds the domain model. [Infrastructure](GoodBadHabitsTracker.Infrastructure/) integrates Entity Framework Core with SQL Server. The [API host](GoodBadHabitsTracker.WebApi/Program.cs) configures authentication, middleware and dependency injection.

## Build and test

Run these commands from the repository root with the .NET 8 SDK.

```sh
dotnet build GoodBadHabitsTracker.WebApi
dotnet test GoodBadHabitsTracker.Application.Tests
dotnet test GoodBadHabitsTracker.Core.Tests
```

The test projects use xUnit, FluentAssertions and Moq. To run the API locally, configure SQL Server and the authentication settings for your development environment before starting the host with `dotnet run --project GoodBadHabitsTracker.WebApi`. Keep credentials outside version control.

## License

MIT
