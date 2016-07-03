### Logical operators AND, OR, NOT

One of the most interesting features of LinqSpecs is that you can operate known specifications with "!", "&&" and "||".
For example:

    var spec1 = new CustomerFromCountrySpec(Countries.Argentina);
    var spec2 = new CustomerPreferredSpec();
    var result = customerRepository.Find(spec1 && !spec2);

This code returns all customers from Argentina that are not preferred. The & operator work as an && (AndAlso) operator. The same for | and ||.

### Comparing

The result of and'ing, or'ing and negating specifications implements equality members. That's said:

    // This returns true
    (spec1 && spec2).Equals(spec1 && spec2);

    // This returns true
    (spec1 && (spec2 || !spec3)).Equals(spec1 && (spec2 || !spec3));

    // This returns false, because AndAlso and OrElse are not commutable operations
    (spec1 && spec2).Equals(spec2 && spec1);

This is an useful feature when you are writing Asserts in your unit tests.

### Serialization

All specifications in the LinqSpecs library support serialization. If you want to make your own specification was serializable, mark it by attribute SerializableAttribute.

    [Serializable]
    public class CustomerSpecification : Specification<Customer>
    {
        ...
    }

Currently the AdHocSpecification class has limited support for serialization and does not allow to serialize an expression tree in some cases. For example, it can not serialize expression that contains calls of private members.