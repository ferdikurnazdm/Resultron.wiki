# Analyzers

Resultron includes a Roslyn analyzer called **Resultron.Analyzers**. It is inside the main `Resultron` NuGet package (since 1.6.1). You do not install anything extra. When you add `Resultron`, the analyzer starts working in Visual Studio, Rider and `dotnet build`.

## RES001 - Result Ignored

| Field | Value |
|-------|-------|
| ID | `RES001` |
| Title | Result Ignored |
| Category | Usage |
| Default severity | Warning |
| Message | The Result returned from method '*name*' must be checked or assigned to a variable |

### Why it exists

A `Result` carries an error. If you call a method and throw the result away, you may miss a failure and never know it.

```csharp
userService.DeleteUser(5);   // RES001: the Result is ignored
```

### When it appears

`RES001` appears when you call a method as a **stand-alone statement** and the method's return type name contains `Result` (for example `Result` or `Result<T>`).

The `Tap`, `OnSuccess` and `OnFailure` methods also return the same `Result`. A stand-alone call to them gives the warning too:

```csharp
result.OnFailure(error => logger.LogError(error.Description));   // RES001
```

### How to fix it

Check the result, or keep it in a variable:

```csharp
Result deleted = userService.DeleteUser(5);

if (deleted.IsFailure)
{
    Console.WriteLine(deleted.Error.Description);
}
```

Or read it with [Match](Reading-Results-With-Match):

```csharp
userService.DeleteUser(5).Match(
    onSuccess: () => Console.WriteLine("Deleted"),
    onFailure: error => Console.WriteLine(error.Description));
```

If you really want to ignore the result, say it clearly with a discard:

```csharp
_ = userService.DeleteUser(5);
```

## Change the severity

Use an `.editorconfig` file:

```ini
[*.cs]
# make it a build error
dotnet_diagnostic.RES001.severity = error

# or turn it off
# dotnet_diagnostic.RES001.severity = none
```

Suppress one place in code:

```csharp
#pragma warning disable RES001
legacyCode.Run();
#pragma warning restore RES001
```

> **Note:** If your project uses `TreatWarningsAsErrors`, `RES001` will fail the build until you handle the result.

## Notes

- Generated code is not analyzed.
- The analyzer targets `netstandard2.0`, so it works with any SDK-style C# project.
- You can check the analyzer in your project: **Dependencies > Analyzers > Resultron.Analyzers** in Visual Studio.

Back to [Packages](Packages).
