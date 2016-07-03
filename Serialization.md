### Serialization

All specifications in the LinqSpecs library support serialization. If you want to make your own specification was serializable, mark it by attribute SerializableAttribute.

    [Serializable]
    public class CustomerSpecification : Specification<Customer>
    {
        ...
    }

Currently the AdHocSpecification class has limited support for serialization and does not allow to serialize an expression tree in some cases. For example, it can not serialize expression that contains calls of private members.
