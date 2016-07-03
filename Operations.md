### Logical operators AND, OR, NOT

One of the most interesting features of LinqSpecs is that you can operate known specifications with "!", "&&" and "||".
For example:

    var spec1 = new CustomerFromCountrySpec(Countries.Argentina);
    var spec2 = new CustomerPreferredSpec();
    var result = customerRepository.Find(spec1 && !spec2);

This code returns all customers from Argentina that are not preferred. The & operator work as an && (AndAlso) operator. The same for | and ||.
