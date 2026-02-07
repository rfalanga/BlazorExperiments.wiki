# Welcome to the BlazorExperiments wiki!

## The QuickGridExample page

To be able to use the QuickGrid in a Blazor page, it is necessary to include the NuGet package `Microsoft.AspNetCore.Components.QuickGrid`. Then in the razor page(s) that use it, you need to add it: `@using Microsoft.AspNetCore.Components.QuickGrid`

I also have to make the collection an IQueryable:

```csharp
    private IQueryable<Person> Family { get; set; } = new List<Person>
    {
        new Person { Id = 1, FirstName = "John", LastName = "Doe", Age = 40 },
        new Person { Id = 2, FirstName = "Jane", LastName = "Doe", Age = 39 },
        new Person { Id = 3, FirstName = "Sam", LastName = "Doe", Age = 10 },
        new Person { Id = 4, FirstName = "Emily", LastName = "Doe", Age = 8 }
    }.AsQueryable();
```

Also, the QuickGridExample.razor had to have a rendermode applied to it. I added `@rendermode InteractiveWebAssembly`, although I suspect I could have used InteractiveAuto.

Also, Claude suggested adding a "@" before the name of the IQueryable Family collection, although it also thought that just using "Family" would also work. But I thought I'd add "@", just in case.
