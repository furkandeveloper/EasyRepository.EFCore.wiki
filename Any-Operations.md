## Summary

`Any` queries can be run with `EasyRepository`.

```csharp
public class MyClass
{
    private readonly IUnitOfWork _unitOfWork;
    public MyClass(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task<bool> AnyAsync()
    {
         return await _unitOfWork.Repository.AnyAsync<Author>(a => a.Surname.Contains("t"));
    }
}
```