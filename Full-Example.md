# Full Example

This page shows a small "user management" app. It is based on the `sample/Resultron.Sample` project in the repository. You can create, get, update and delete users.

The pieces:

1. The model
2. The errors
3. The repository
4. The service (business logic)
5. Using the service

## 1. The model

```csharp
public sealed class User
{
    public Guid Id { get; init; }
    public string Name { get; init; }
    public string Email { get; init; }
    public DateTime CreatedAt { get; init; }

    public User(Guid id, string name, string email, DateTime createdAt)
    {
        Id = id;
        Name = name;
        Email = email;
        CreatedAt = createdAt;
    }
}
```

## 2. The errors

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

Each error has a clear `Code` and a friendly `Description`. See [Errors](Errors).

## 3. The repository

```csharp
public interface IUserRepository
{
    Result<User> GetById(Guid id);
    Result<List<User>> GetAll();
    Result<User> Add(User user);
    Result<User> Update(User user);
    Result Delete(Guid id);
    bool EmailExists(string email);
}
```

Almost every method returns a `Result` or `Result<T>`. Here is how the in-memory version reports "not found":

```csharp
public Result<User> GetById(Guid id)
{
    return _store.TryGetValue(id, out var user)
        ? Result<User>.Success(user)
        : Result<User>.Failure(UserErrors.NotFound(id));
}

public Result Delete(Guid id)
{
    if (!_store.ContainsKey(id))
        return Result.Failure(UserErrors.NotFound(id));

    _store.Remove(id);
    return Result.Success();
}
```

## 4. The service

```csharp
public sealed class UserService
{
    private readonly IUserRepository _repository;

    public UserService(IUserRepository repository) => _repository = repository;

    public Result<User> Create(string name, string email)
    {
        return ValidateName(name)
            .Bind(() => ValidateEmail(email))
            .Bind(() => CheckEmailUniqueness(email))
            .Bind(() => SaveUser(name, email));
    }

    public Result<User> GetById(Guid id) => _repository.GetById(id);

    public Result<List<User>> GetAll() => _repository.GetAll();

    public Result<User> UpdateName(Guid id, string newName)
    {
        return ValidateName(newName)
            .Bind(() => _repository.GetById(id))
            .Map(user => new User(user.Id, newName, user.Email, user.CreatedAt))
            .Bind(_repository.Update);
    }

    public Result Delete(Guid id)
    {
        return _repository.GetById(id)
            .Bind(user => _repository.Delete(user.Id));
    }

    private static Result ValidateName(string name) =>
        name.Length >= 2 ? Result.Success() : Result.Failure(UserErrors.InvalidName);

    private static Result ValidateEmail(string email) =>
        email.Contains('@') ? Result.Success() : Result.Failure(UserErrors.InvalidEmail);

    private Result CheckEmailUniqueness(string email) =>
        _repository.EmailExists(email)
            ? Result.Failure(UserErrors.EmailAlreadyExists(email))
            : Result.Success();

    private Result<User> SaveUser(string name, string email)
    {
        var user = new User(Guid.NewGuid(), name, email, DateTime.UtcNow);
        return _repository.Add(user);
    }
}
```

The sample also has async versions (`CreateAsync`, `UpdateNameAsync`, `GetByIdAsync`) that return `Task<Result<User>>`.

## 5. Using the service

```csharp
var service = new UserService(new InMemoryUserRepository());

// A good user
var created = service.Create("Arda Terekeci", "arda@example.com");
created.Match(
    onSuccess: user => Console.WriteLine($"[OK] User created: {user.Id} - {user.Name}"),
    onFailure: error => Console.WriteLine($"[ERROR] {error.Code}: {error.Description}"));

// A duplicate email
var duplicate = service.Create("Someone Else", "arda@example.com");
duplicate.Match(
    onSuccess: user => Console.WriteLine($"[OK] {user.Name}"),
    onFailure: error => Console.WriteLine($"[ERROR] {error.Code}: {error.Description}"));
// [ERROR] User.EmailAlreadyExists: A user with email 'arda@example.com' already exists.

// A name that is too short
var invalid = service.Create("A", "a@example.com");
invalid.Match(
    onSuccess: user => Console.WriteLine($"[OK] {user.Name}"),
    onFailure: error => Console.WriteLine($"[ERROR] {error.Code}: {error.Description}"));
// [ERROR] User.InvalidName: Name must be at least 2 characters.
```

## Async in the sample

```csharp
var createResult = await service.CreateAsync("Async User", "async@example.com");

// Bind an async step onto the result
var updateResult = await createResult.BindAsync(user =>
    service.UpdateNameAsync(user.Id, "Async Updated"));

// Change the value with an async step
var upperName = await createResult.MapAsync(async user =>
{
    await Task.Delay(50);
    return user.Name.ToUpper();
});
```

If `createResult` had failed, both steps would be skipped and the same error would come out. See [Async Operations](Async-Operations).

## What this example teaches

1. **Small validation steps** (`ValidateName`, `ValidateEmail`) that each return a `Result`.
2. **`Bind`** chains them so `Create` reads top to bottom like a checklist.
3. **`Map`** is used for a step that cannot fail (building the updated `User`).
4. **Clear error codes** (`User.InvalidName`, `User.NotFound`) that you can map to HTTP status codes in a web API.
5. **`Match`** is the one place at the end that decides what to print or what to send back.

Ideas to improve this code with newer features:

- Replace `ValidateName` and `ValidateEmail` with [`Ensure`](Validation-With-Ensure-And-LINQ).
- Add [`Tap` / `OnFailure`](Side-Effects-Tap-OnSuccess-OnFailure) for logging.

Next: [Upgrading to 1.5](Upgrading-To-1.5).
