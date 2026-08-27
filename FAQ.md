# FAQ (Frequently Asked Questions)

### What is the "Result pattern"?

It's a simple design idea: instead of throwing an exception when something fails, a method **returns an object** that says "this succeeded" or "this failed, and here is why." This makes error handling explicit and visible in your code, instead of hidden inside exceptions.

### Is Resultron only for C#?

Yes. Resultron is a .NET library written in C#, and it targets **.NET 10**.

### Does Resultron replace exceptions completely?

No. Resultron is best for **expected** failures — things like "invalid input," "not found," or "already exists," which are a normal part of your business logic. Real, unexpected exceptions (like a bug, or a server crashing) can still be thrown and caught normally. Resultron's `Try`/`TryAsync` methods simply give you an easy way to convert an exception into a `Result` when you want to.

### What is the difference between `Result` and `Result<T>`?

- `Result`: for operations with **no return value** (success or failure only). Example: deleting a record.
- `Result<T>`: for operations that **return a value** on success. Example: fetching a user (`Result<User>`).

### What is the difference between `Map` and `Bind`?

- `Map`: use it for a step that is a **plain function** and cannot fail on its own (like turning a number into text).
- `Bind`: use it for a step that **already returns a `Result`/`Result<T>`** (a step that can succeed or fail by itself).

See [Chaining with Map and Bind](Chaining-With-Map-And-Bind) for more details and examples.

### What happens if I read `.Value` on a failed `Result<T>`?

You will get the **default value** for that type (for example `null` for a class, `0` for an `int`), not an exception. This is why you should always check `IsSuccess` (or use `Match`) before reading `.Value`, so you don't accidentally use a meaningless default value.

### Can I create a `Result` that is successful AND has an error?

No. Resultron checks this internally and will throw an `ArgumentException` if you try. A result must either be:

- Successful, with `Error.None`, or
- Failed, with a real `Error`.

This keeps every `Result` object trustworthy and consistent.

### Does Resultron support async/await?

Yes, through `Result.TryAsync` and `Result<T>.TryAsync`. See [Async Operations](Async-Operations).

### What does the "error aggregation" and "paged results" mentioned in the project description mean?

These are features mentioned in the project's short description as part of its vision, but they are **not yet available** in the current version of the source code. This wiki documents the features that exist today: `Result`, `Result<T>`, `Error`, `Try`/`TryAsync`, `Map`, `Bind`, and `Match`. Check the project's [CHANGELOG](https://github.com/ferdikurnazdm/Resultron/blob/main/CHANGELOG.md) for the latest updates.

### Where can I see more examples?

Check the [Full Example](Full-Example) page, or look at the `sample/Resultron.Sample` folder in the repository.

### Is Resultron free to use?

Yes. It is released under the **MIT License**, which allows free use, modification, and distribution, including in commercial projects.

### How do I report a bug or contribute?

See the project's `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` files in the repository. Bug reports and feature requests can be opened as [GitHub Issues](https://github.com/ferdikurnazdm/Resultron/issues).
