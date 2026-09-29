# Maybe

`Maybe<T>` represents a value that may or may not exist. Use it instead of `null`.

`Maybe<T>` is different from `Result<T>`:

- `Result<T>`: "it worked" or "it failed, and here is the **reason**".
- `Maybe<T>`: "there is a value" or "there is **nothing**". No error, no reason.

Use `Maybe<T>` when "no value" is normal. Use `Result<T>` when "no value" is a problem you must explain.

`Maybe<T>` is a `struct`. You need `using Resultron;`.

## Create a Maybe

```csharp
Maybe<string> some = Maybe<string>.Some("John");
Maybe<string> none = Maybe<string>.None();

string? maybeNull = GetNameOrNull();
Maybe<string> fromValue = Maybe<string>.From(maybeNull); // None if null
```

`Some(null)` gives `None`. `From(null)` also gives `None`.

Implicit conversion works too:

```csharp
Maybe<string> a = "John";   // Some
Maybe<string> b = null;     // None
```

## Check it

```csharp
Console.WriteLine(some.HasValue);    // True
Console.WriteLine(none.HasNoValue);  // True
```

## Get the value

| Method / property               | What it does                                             |
|---------------------------------|----------------------------------------------------------|
| `Value`                         | Returns the value. **Throws** `InvalidOperationException` if there is none. |
| `GetValueOrDefault()`           | Returns the value, or `default` (for example `null`).    |
| `GetValueOrDefault(fallback)`   | Returns the value, or your fallback.                     |
| `GetValueOrElse(() => ...)`     | Returns the value, or calls your function to make one.   |

```csharp
string name1 = none.GetValueOrDefault("Unknown");
string name2 = none.GetValueOrElse(() => "Generated value");
```

Only read `Value` after you check `HasValue`.

## Map and Bind

Same idea as on `Result`, but on optional values:

```csharp
Maybe<int> length = Maybe<string>.Some("John").Map(value => value.Length);

Maybe<int> number = Maybe<string>.Some("42").Bind(value =>
    int.TryParse(value, out int parsed)
        ? Maybe<int>.Some(parsed)
        : Maybe<int>.None());
```

- `Map`: the function returns a plain value. If it returns `null`, you get `None`.
- `Bind`: the function returns another `Maybe`.
- If the source is `None`, your function is not called.

## Match, IfSome, IfNone

```csharp
string message = some.Match(
    some: value => $"Hello {value}",
    none: () => "No value");

some.IfSome(value => Console.WriteLine($"Value: {value}"));
none.IfNone(() => Console.WriteLine("No value"));
```

## Example: a lookup that may find nothing

```csharp
public Maybe<User> FindByEmail(string email) =>
    Maybe<User>.From(_users.FirstOrDefault(u => u.Email == email));

string greeting = FindByEmail("arda@example.com").Match(
    some: user => $"Hello {user.Name}",
    none: () => "Guest");
```

Next: [Unit and Conversions](Unit-And-Conversions).
