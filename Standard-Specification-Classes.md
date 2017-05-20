### AdHocSpecification

The `AdHocSpecification` is an alternative way to write a specification without writing a class. You should not abuse of them, and try to write those in a single place as explained above. Also `AdHocSpecification` doesn't implement `Equals`, so two `AdHocSpecifications` are equal only if they are the same instance.

```csharp
var spec = new AdHocSpecification<Customer>(c => c.IsPreferred && !c.HasDebt);
```

### TrueSpecification, FalseSpecification

The `TrueSpecification` is satisfied by any object. The `FalseSpecification` is not satisfied by any object.

```csharp
// This returns all customers
customerRepository.Find(new TrueSpecification<Customer>());

// This returns nothing
customerRepository.Find(new FalseSpecification<Customer>());
```

These specifications can be useful when you want to retrieve all items from a data source or when you are building a chain of several specifications. For example:

```csharp
Specification<Customer> spec = new FalseSpecification<Customer>();
foreach (var country in countries)
    spec |= new CustomerFromCountrySpec(country);

return spec;
```