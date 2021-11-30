## Summary

`EasyRepository` contains two different methods for insert operations.

* Classes that inherit from the `EasyBaseEntity` type
* Custom types

CreationDate field is automatically set in insert operations in classes derived from `EasyBaseEntity` type.

```csharp
public class MyClass
{
    private readonly IRepository repository;
    public MyClass(IRepository repository)
    {
        this.repository = repository;
    }
    public async Task<Author> AddAuthorAsync()
    {
        var entity = await repository.AddAsync<Author, Guid>(new Author
        {
            Name = "John",
            Surname = "Doe"
        }, cancellationToken: default);
        return entity
    }
}
```

or

```csharp
public class MyClass
{
    private readonly IRepository repository;
    public MyClass(IRepository repository)
    {
        this.repository = repository;
    }
    public async Task<Author> AddAuthorAsync()
    {
        var car = new Car
        {
            Model = "3.15",
            Brand = "BMW"
        }
        var entity = await repositor.AddAsync(car);
        return entity
    }
}
```