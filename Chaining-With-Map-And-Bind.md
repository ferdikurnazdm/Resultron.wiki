# Chaining with Map and Bind

You can connect many steps into one pipeline. If one step fails, the rest are **skipped**, and the error moves to the end. You do not need an `if` after every line.

## Map or Bind?

| Method | Your next step is...                                        | Can it fail on its own? |
|--------|-------------------------------------------------------------|-------------------------|
| `Map`  | a **plain function** that returns a normal value            | No                      |
| `Bind` | a function that **returns a `Result` or `Result<T>`**       | Yes                     |

If you use `Map` where you need `Bind`, you get `Result<Result<T>>`. That is confusing. `Bind` "flattens" it.

## Map examples

`Result<T>` to `Result<TOut>`:

```csharp
Result<string> text = Result<int>
    .Success(42)
    .Map(value => value * 2)
    .Map(value => $"Value: {value}");

Console.WriteLine(text.Value); // Value: 84
```

`Result` (no value) to `Result<TOut>`:

```csharp
Result<int> number = Result.Success().Map(() => 42);
```

If the source result is a failure, `Map` does **not** run your function. The same error moves on.

## Bind examples

There are four shapes:

```csharp
// Result -> Result
Result a = Result.Success().Bind(() => Result.Success());

// Result -> Result<T>
Result<int> b = Result.Success().Bind(() => Result<int>.Success(42));

// Result<T> -> Result
Result c = Result<int>.Success(42).Bind(value =>
    value > 0
        ? Result.Success()
        : Result.Failure(new Error("value.invalid", "Value must be greater than zero.")));

// Result<T> -> Result<TOut>
Result<string> d = Result<int>.Success(42).Bind(value =>
    Result<string>.Success(value.ToString()));
```

## A simple chain

```csharp
string message = Result.Success()
    .Bind(ValidateName)
    .Bind(ValidateEmail)
    .Bind(SaveUser)
    .Match(
        onSuccess: () => "User created successfully.",
        onFailure: error => $"Failed: {error.Description}");
```

Step by step:

1. `Result.Success()` starts the chain.
2. `Bind(ValidateName)` runs. If it fails, the chain stops.
3. `Bind(ValidateEmail)` only runs if step 2 worked.
4. `Bind(SaveUser)` only runs if step 3 worked.
5. `Match` turns the final result into a string.

(In this example each step is a method that returns a plain `Result`.)

## A real example: create a user

From the sample app:

```csharp
public Result<User> Create(string name, string email)
{
    return ValidateName(name)
        .Bind(() => ValidateEmail(email))
        .Bind(() => CheckEmailUniqueness(email))
        .Bind(() => SaveUser(name, email));
}
```

If the name is too short, the other three steps never run. The caller gets a failed `Result<User>` with the code `User.InvalidName`.

## Map and Bind together

```csharp
public Result<User> UpdateName(Guid id, string newName)
{
    return ValidateName(newName)
        .Bind(() => _repository.GetById(id))   // Result -> Result<User>   (can fail)
        .Map(user => new User(user.Id, newName, user.Email, user.CreatedAt)) // cannot fail
        .Bind(_repository.Update);             // Result<User> -> Result<User> (can fail)
}
```

## Without chaining

The same logic without a pipeline is longer:

```csharp
var nameCheck = ValidateName(newName);
if (nameCheck.IsFailure)
    return Result<User>.Failure(nameCheck.Error);

var userResult = _repository.GetById(id);
if (userResult.IsFailure)
    return Result<User>.Failure(userResult.Error);

var updated = new User(userResult.Value.Id, newName, userResult.Value.Email, userResult.Value.CreatedAt);

return _repository.Update(updated);
```

Next: [Validation with Ensure and LINQ](Validation-With-Ensure-And-LINQ).
