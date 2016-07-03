The TrueSpecification is satisfied by any object. The FalseSpecification is not satisfied by any object.

    // This returns all customers
    customerRepository.Find(new TrueSpecification<Customer>());

    // This returns nothing
    customerRepository.Find(new FalseSpecification<Customer>());

These specifications can be useful when you want to retrieve all items from a data source or when you are building a chain of several specifications. For example:

    Specification<Customer> spec = new FalseSpecification<Customer>();
    foreach (var country in countries)
        spec |= new CustomerFromCountrySpec(country);
    return spec;

