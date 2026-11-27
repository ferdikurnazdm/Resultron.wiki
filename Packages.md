# Packages

Resultron is split into **two NuGet packages**. This page helps you choose.

| Package | Where to install | Purpose |
|---------|------------------|---------|
| [Resultron](https://www.nuget.org/packages/Resultron) | Your application | The core library: `Result`, `Result<T>`, `Error`, `Maybe<T>`, `Unit` and all pipeline methods. Also ships the [analyzer](Analyzers). |
| [Resultron.FluentAssertions](https://www.nuget.org/packages/Resultron.FluentAssertions) | Your **test** project | Readable [FluentAssertions](FluentAssertions-Integration) checks for `Result` and `Result<T>`. |

## Resultron (core)

```bash
dotnet add package Resultron
```

- Targets `net8.0` and `net10.0`.
- Contains everything described in the **Start here**, **Everyday use** and **More types** pages of this wiki.
- Includes the **Resultron.Analyzers** assembly inside the same package. You do **not** install it separately. It adds the `RES001` warning that tells you when a `Result` is ignored. See [Analyzers](Analyzers).

## Resultron.FluentAssertions

```bash
dotnet add package Resultron.FluentAssertions
```

- Targets `net8.0` and `net10.0`.
- An **optional** companion package for unit tests. Your production code does not need it.
- Adds `.Should()` for `Result` and `Result<T>` with methods like `BeSuccessful()`, `BeFailureWithError(...)` and `HaveValue(...)`.
- It depends on the core `Resultron` package.

See [FluentAssertions Integration](FluentAssertions-Integration) for a guide and [FluentAssertions API Reference](FluentAssertions-API-Reference) for every assertion.

## Which packages do I need?

| I want to... | Install |
|--------------|---------|
| Use Results in my app | `Resultron` |
| Test code that returns Results with FluentAssertions | `Resultron.FluentAssertions` in the test project |
| Get a warning when I forget to check a Result | Nothing extra. The analyzer comes with `Resultron`. |

## Versions

The two packages have **separate version numbers** and are released separately.

| Package | Current version | Release tags |
|---------|-----------------|--------------|
| Resultron | 1.7.2 | `v1.7.2` |
| Resultron.FluentAssertions | 1.0.1 | `fa-v1.0.1` |

See the [CHANGELOG](https://github.com/ferdikurnazdm/Resultron/blob/main/CHANGELOG.md) for the full history.

Next: [FluentAssertions Integration](FluentAssertions-Integration).
