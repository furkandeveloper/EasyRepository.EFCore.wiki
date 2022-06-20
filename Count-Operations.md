## Summary

`Count` queries can be run with `EasyRepository`.

### Only Count

```csharp
public class MyClass
{
    private readonly IUnitOfWork _unitOfWork;
    public MyClass(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task<int> CountAsync()
    {
         return await _unitOfWork.Repository.CountAsync<Author>();
    }
}

```

### Count With Classic Where Expression

```csharp
public class MyClass
{
    private readonly IUnitOfWork _unitOfWork;
    public MyClass(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task<int> CountWithClassicWhereAsync()
    {
         return await _unitOfWork.Repository.CountAsync<Author>(a=>a.Surname.Contains("t"));
    }
}

```

### Count With AutoFilterer

```csharp
public class MyClass
{
    private readonly IUnitOfWork _unitOfWork;
    public MyClass(IUnitOfWork unitOfWork)
    {
        _unitOfWork = unitOfWork;
    }

    public async Task<int> CountWithAutoFiltererAsync(AuthorFilterDto dto)
    {
         return await _unitOfWork.Repository.CountAsync<Author, AuthorFilterDto>(dto);
    }
}

```