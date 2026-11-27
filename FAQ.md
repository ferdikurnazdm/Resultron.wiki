# FAQ

### What is the "Result pattern"?

Instead of throwing an exception when something fails, a method **returns an object**. The object says "this worked" or "this failed, and here is why". Error handling becomes visible in your code.

### Is Resultron only for C#?

Yes. It is a .NET library written in C#. It targets **.NET 8** and **.NET 10**.

### Does Resultron replace exceptions completely?

No. Use Resultron for **expected** failures: invalid input, "not found", "already exists". Real unexpected problems (bugs, crashes) can still be thrown. `Try` and `TryAsync` are there when you want to turn an exception into a `Result`.

### What is the difference between `Result` and `Result<T>`?

- `Result`: no return value. Example: delete a record.
- `Result<T>`: returns a value on success. Example: `Result<User>`.

### What is the difference between `Map` and `Bind`?

- `Map`: your step is a **plain function** that cannot fail. Example: number to text.
- `Bind`: your step **already returns a `Result`** and can fail on its own.

See [Chaining with Map and Bind](Chaining-With-Map-And-Bind).

### What is the difference between `Result<T>` and `Maybe<T>`?

`Result<T>` explains **why** there is no value (an `Error`). `Maybe<T>` only says there is no value. Use `Maybe<T>` when "nothing" is normal. See [Maybe](Maybe).

### What is the difference between `Tap` and `OnSuccess`?

There is no difference in behavior. Both run your code on success and return the same result. Use the name you like. `OnFailure` is the failure-side partner. See [Side Effects](Side-Effects-Tap-OnSuccess-OnFailure).

### How do I check a rule inside a pipeline?

Use `Ensure` (or `Where`). See [Validation with Ensure and LINQ](Validation-With-Ensure-And-LINQ).

### What happens if I read `.Value` on a failed `Result<T>`?

You get the **default value** (`null` for classes, `0` for `int`). It does not throw. Check `IsSuccess` first, or use `Match`.

(For `Maybe<T>` it is different: `.Value` **throws** an `InvalidOperationException` when there is no value.)

### Can a `Result` be successful and also have an error?

No. Resultron throws an `ArgumentException` if you try. A result is either successful with `Error.None`, or failed with a real error.

### Why don't I see `Map`, `Bind` or `Match` in IntelliSense?

They are extension methods. Add `using Resultron;` at the top of the file.

### Does Resultron support async/await?

Yes. See [Async Operations](Async-Operations).

### Can a result hold many errors?

No. Since 1.5.1, a result holds a **single** `Error`. The old multi-error APIs and `Combine` were removed. If you need more details, use `Error.Metadata`.

### The package description mentions "error aggregation" and "paged results". Are they available?

No. These words appear in the NuGet description and on the project's web page, but the library does not contain them. This wiki only covers what exists in the code.

### Which NuGet packages does Resultron have?

Two: `Resultron` (the core library) and `Resultron.FluentAssertions` (optional, for tests). See [Packages](Packages).

### How do I test Results with FluentAssertions?

Install `Resultron.FluentAssertions` in your test project and add `using Resultron.FluentAssertions;`. Then write `result.Should().BeSuccessful();`. See [FluentAssertions Integration](FluentAssertions-Integration).

### Do I need to install the analyzer?

No. It is inside the `Resultron` package. See [Analyzers](Analyzers).

### What does warning RES001 mean?

You called a method that returns a `Result` and did not use the result. Check it, assign it to a variable, or discard it with `_ =`. See [Analyzers](Analyzers).

### `BeFailureWithError` fails even though the code and description look the same. Why?

`BeFailureWithError` compares the whole `Error` record, including its `Metadata`. Two separate `Error` objects may not be equal. Reuse the same `Error` object in your test, or use `HaveErrorCode(...)` / `HaveError(...)`.

### Where can I see more examples?

Read [Full Example](Full-Example), or open the `sample/Resultron.Sample` folder in the repository. The `src/Snippets` project also has many small, working examples.

### Is Resultron free to use?

Yes. It uses the **MIT License**. You can use it in commercial projects.

### How do I report a bug or contribute?

Read `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` in the repository. You can open bug reports and feature requests as [GitHub Issues](https://github.com/ferdikurnazdm/Resultron/issues).
