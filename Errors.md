# Errors

Every failed result has an `Error`. This page explains what an `Error` contains and how to use it well.

## The Error type

```csharp
public record Error(string Code, string Description, Exception? Exception = null)
```

| Part          | Meaning                                                                 |
|---------------|-------------------------------------------------------------------------|
| `Code`        | A short, machine-readable id. Example: `"User.NotFound"`.               |
| `Description` | A human-readable message. Good for logs and screens.                    |
| `Exception`   | The original exception, if there was one. Optional.                     |
| `Metadata`    | Extra facts about the error (a read-only dictionary).                   |
| `Error.None`  | A special value that means "no error". Successful results use it.       |

## Create an error

```csharp
var error = new Error(
    "user.not_found",
    "The requested user was not found.");

Console.WriteLine(error.Code);
Console.WriteLine(error.Description);
```

## Add metadata

`WithMetadata` adds one key and value. It returns a **new** `Error`. The old one does not change. Keys are not case-sensitive.

```csharp
var error = new Error("user.not_found", "The requested user was not found.")
    .WithMetadata("UserId", 42)
    .WithMetadata("Source", "Database");

Console.WriteLine(error.Metadata["UserId"]);  // 42
Console.WriteLine(error.Metadata["Source"]);  // Database
```

`WithMetadata` throws an `ArgumentException` if the key is null or empty.

Read metadata safely from a result:

```csharp
if (result.Error.Metadata.TryGetValue("Operation", out var operation))
{
    Console.WriteLine(operation);
}
```

## Attach an exception

Use `CausedBy` to keep the original exception inside the error. It also returns a **new** `Error`.

```csharp
var error = new Error("database.error", "An error occurred while accessing the database.")
    .WithMetadata("Operation", "GetUser")
    .CausedBy(exception);

Console.WriteLine(error.Exception?.Message);
```

`CausedBy` throws an `ArgumentNullException` if the exception is null.

You can also pass the exception as the third constructor argument:

```csharp
var error = new Error(
    "database.connection_failed",
    "Unable to connect to the database.",
    exception);
```

## Good practice: keep errors in one place

Create a static class for each area of your app:

```csharp
public static class UserErrors
{
    public static Error NotFound(Guid id) =>
        new("User.NotFound", $"User with id '{id}' was not found.");

    public static Error EmailAlreadyExists(string email) =>
        new("User.EmailAlreadyExists", $"A user with email '{email}' already exists.");

    public static Error InvalidName =>
        new("User.InvalidName", "Name must be at least 2 characters.");

    public static Error InvalidEmail =>
        new("User.InvalidEmail", "Email must contain '@'.");
}
```

Benefits:

- Messages stay the same everywhere.
- You can check `error.Code` in code.
- In a web API you can map codes to HTTP status codes (`NotFound` to 404, `Invalid...` to 400).

Next: [Handling Exceptions with Try](Handling-Exceptions-With-Try).
