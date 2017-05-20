Although the LinqSpecs is targeted towards `IQueryable<T>` data source, it is possible to use LinqSpecs specifications for filtering `IEnumerable<T>` collections and also for other checks in memory:

```csharp
IEnumerable<Customer> customers = ...;
var spec = new CustomerFromCountrySpec(Country.Argentina);
var result = customerRepository.Where(spec.ToExpression().Compile());
```

Compiling of expression tree into a delegate is a very slow operation, so it's a good idea to cache the result of a compilation for reuse if it's possible.