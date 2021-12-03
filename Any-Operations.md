## Summary

`Any` queries can be run with `EasyRepository`.

```csharp
public class MyClass
{
    private readonly IRepository repository;
    public MyClass(IRepository repository)
    {
        this.repository = repository;
    }

    public async Task<bool> AnyAsync()
    {
         return await repository.AnyAsync<Author>(a => a.Surname.Contains("t"));
    }
}
```