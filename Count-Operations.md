## Summary

`Count` queries can be run with `EasyRepository`.

### Only Count

```csharp
public class MyClass
{
    private readonly IRepository repository;
    public MyClass(IRepository repository)
    {
        this.repository = repository;
    }

    public async Task<int> CountAsync()
    {
         return await repository.CountAsync<Author>();
    }
}

```

### Count With Classic Where Expression

```csharp
public class MyClass
{
    private readonly IRepository repository;
    public MyClass(IRepository repository)
    {
        this.repository = repository;
    }

    public async Task<int> CountWithClassicWhereAsync()
    {
         return await repository.CountAsync<Author>(a=>a.Surname.Contains("t"));
    }
}

```

### Count With AutoFilterer

```csharp
public class MyClass
{
    private readonly IRepository repository;
    public MyClass(IRepository repository)
    {
        this.repository = repository;
    }

    public async Task<int> CountWithAutoFiltererAsync(AuthorFilterDto dto)
    {
         return await repository.CountAsync<Author, AuthorFilterDto>(dto);
    }
}

```