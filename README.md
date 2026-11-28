# ToDo.MVC

ToDo.MVC is a small ASP.NET Core MVC application for maintaining a list of tasks. Users can create, view, edit, mark complete, and delete task records.

## Features

- Task list with task name and completion status.
- Create, edit, and delete actions.
- Seeded example tasks for development.
- Entity Framework Core InMemory database.

Task data is held in memory and is cleared when the application stops; it is not stored in a persistent database.

## Technology and prerequisites

- .NET 7 SDK
- Git

The project uses ASP.NET Core MVC and Entity Framework Core 7 with the InMemory provider.

## Run the application

From the repository root:

```bash
dotnet restore ToDo.MVC.sln
dotnet run --project ToDo.MVC/ToDo.MVC.csproj
```

Open the local address printed by the application.

## Project structure

- `ToDo.MVC/Controllers/TodoController.cs` — task list and CRUD actions
- `ToDo.MVC/Models/ToDo.cs` — task name and completion state
- `ToDo.MVC/Models/TodoDbContext.cs` — InMemory database context
- `ToDo.MVC/Models/TodoDbSeeder.cs` — sample task data
- `ToDo.MVC/Views/Todo` — task list and forms

## Testing

No automated test project is included in the repository. Project commands and tests were not run during this README review.

## License

No license file is present in the repository, so usage and redistribution terms are not specified.
