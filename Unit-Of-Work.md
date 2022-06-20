It supports the `EasyRepository.EFCore` unit of work pattern. 
Also, this feature is used by default.

## What?

The Unit of Work pattern aims to execute all transactions to be made with the database through a single channel and to keep it in memory in one place.

## Why?

- Decouple Business code from data Access. As a result, the persistence Framework can be changed without a great effort
- Separation of Concerns
- Minimize duplicate query logic
- Testability

## How?

```csharp
// Firstly get IUnitOfWork interface from dependency container

private readonly IUnitOfWork _unitOfWork;

public MyClass(IUnitOfWork unitOfWork)
{
    _unitOfWork = unitOfWork;
}


var entity = await _unitOfWork.Repository.AddAsync<Author, Guid>(new Author
{
    Name = dto.Name,
    Surname = dto.Surname
});

 var book = await _unitOfWork.Repository.AddAsync<Book, Guid>(new Book
 {
     Title = "Book 123",
     TotalPage = 124,
     AuthorId = entity.Id
 });
 
await _unitOfWork.Repository.CompleteAsync();
```