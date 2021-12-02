## Summary

You can run your select expressions with `EasyRepository`.

### Only Select

```csharp
public async Task<object> GetSelectableMultipleAsync()
{
    var entities = await repository.GetMultipleAsync<Author, object>(asNoTracking: false, projectExpression: select => new
    {
        SelectName = select.Name,
        SelectDate = select.CreationDate
    });
    return entities;
}
```

### Include, Select and Where

```csharp
public async Task<object> GetFilterableMultipleAsync()
{
    Func<IQueryable<Author>, IIncludableQueryable<Author, object>> include = a => a.Include(i => i.Books);
    var entities = await repository.GetMultipleAsync<Author, object>(asNoTracking: false, whereExpression: a=>a.IsDeleted == false, includeExpression: include, projectExpression: select => new
    {
        SelectName = select.Name,
        SelectDate = select.CreationDate
    });
    return entities;
}
```