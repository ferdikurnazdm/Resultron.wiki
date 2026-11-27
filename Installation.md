# Installation

Resultron is published on NuGet.

## Requirements

- .NET SDK 8 or newer. The library targets `net8.0` and `net10.0`.
- Any C# project: console app, web API, class library, and so on.

## Install with the .NET CLI

```bash
dotnet add package Resultron
```

## Install with Visual Studio

1. Right-click your project in **Solution Explorer**.
2. Choose **Manage NuGet Packages...**
3. Search for **Resultron**.
4. Click **Install**.

## Install with PackageReference

Add this to your `.csproj` file:

```xml
<ItemGroup>
    <PackageReference Include="Resultron" Version="1.7.2" />
</ItemGroup>
```

## Install the test package (optional)

For readable unit tests, add the FluentAssertions integration to your **test project**:

```bash
dotnet add package Resultron.FluentAssertions
```

See [FluentAssertions Integration](FluentAssertions-Integration) and [Packages](Packages).

## The analyzer comes with the package

Since 1.6.1 the `Resultron` package also contains an analyzer. It warns you when a `Result` is ignored (`RES001`). No extra install is needed. See [Analyzers](Analyzers).

## Add the using statement

```csharp
using Resultron;
```

This line is **important**. Methods like `Map`, `Bind`, `Match` and `Ensure` are extension methods. They only appear when you have `using Resultron;`.

## Check that it works

```csharp
using Resultron;

var result = Result.Success();
Console.WriteLine(result.IsSuccess); // True
```

If you see `True`, the installation worked.

Next: [Core Concepts](Core-Concepts).
