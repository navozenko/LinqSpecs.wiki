### Introduction

LinqSpec is a framework that will help you to create specifications for LINQ queries. You can read more about the specification pattern [here](http://en.wikipedia.org/wiki/Specification_pattern).

Almost all users of LINQ create specifications in their daily work, but most of them write those specifications scattered all over the code. The idea behind this project is to help the user to write, test and expose specifications as first-class objects. You will learn how to use LinqSpec in this brief document.

_Note: This is a fork of the original project [linqspecs.codeplex.com](https://linqspecs.codeplex.com) by [José F. Romaniello](https://github.com/jfromaniello)_

### Defining simple specifications

In order to define our first specification named "CustomerFromCountrySpec" we need to inherit from LinqSpec.Specification<T>:

    public abstract class Specification<T>
    {
        public abstract Expression<Func<T, bool>> ToExpression();
    }

So this is our implementation:

    using LinqSpecs;

    public class CustomerFromCountrySpec : Specification<Customer>
    {
        public Country { get; set; }
    
        public CustomerFromCountrySpec(Country country)
        {
            Country = country;
        }

        public override Expression<Func<Country, bool>> ToExpression()
        { 
            return c => c.Country == Country;
        }
    }

Simple as is, to use this class, your repository or DAO should implement these kind of methods:

    public class CustomerRepository
    {
        // А queryable source 
        IQueryable<Customer> _customers = ...
 
        public IEnumerable<Customer> Find(Specification<Customer> specification)
        {
            return _customers.Where(specification).ToList();
        }
    
        public int Count(Specification<Customer> specification)
        {
            return _customers.Count(specification);
        }
    }

The usage is very simple:

    var customers = new CustomerRepository();
    var spec = new CustomerFromCountrySpec(Countries.Argentina);
    var customersFromArgentina = customers.Find(spec);

### Specifications and boolean operators

One of the most interesting features of LinqSpecs is that you can operate known specifications with "!", "&&" and "||".
For example:

    var spec1 = new CustomerFromCountrySpec(Countries.Argentina);
    var spec2 = new CustomerPreferredSpec();
    var result = customers.Find(spec1 && !spec2);

This code returns all customers from Argentina that are not preferred. The & operator work as an && (AndAlso) operator. The same for | and ||.

### Comparing specifications

The result of and'ing, or'ing and negating specifications implements equality members. That's said:

    // This returns true
    (spec1 && spec2).Equals(spec1 && spec2);

    // This returns true
    (spec1 && (spec2 || !spec3)).Equals(spec1 && (spec2 || !spec3));

    // This returns false, because AndAlso and OrElse are not commutable operations
    (spec1 && spec2).Equals(spec2 && spec1);

This is an useful feature when you are writing Asserts in your unit tests.

### Alternative way to expose specifications

An alternative way of exposing specifications is with a static class:

    public static CustomerSpecs
    {
        public static Specification<Customer> FromCountry(Country country) 
        { 
            return new CustomerFromCountrySpec(country);
        }

        public static Specification<Customer> EligibleForDiscount(decimal discount)
        {
            return new AdHocSpecification<Customer>(
                c => c.IsPreferred && !c.HasDebt &&
                     c.LastPurchaseDate > DateTime.Today.AddDays(-30));
        }
    }

Usage:

    customers.Find(
        CustomerSpecs.FromCountry(argentina) &&
        CustomerSpecs.EligibleForDiscount(3223));

### TrueSpecification and FalseSpecification

The TrueSpecification is satisfied by any object. The FalseSpecification is not satisfied by any object.

    // This returns all customers
    customers.Find(new TrueSpecification<Customer>());

    // This returns nothing
    customers.Find(new FalseSpecification<Customer>());

These specifications can be useful when you want to retrieve all items from a data source or when you are building a chain of several specifications. For example:

    Specification<Customer> spec = new FalseSpecification<Customer>();
    foreach (var country in countries)
        spec |= new CustomerFromCountrySpec(country);
    return spec;

### AdHocSpecification

The AdHocSpecification is an alternative way to write a specification without writing a class. You should not abuse of them, and try to write those in a single place as explained above. Also AdHocSpecification doesn't implement Equals, so two AdHocSpecifications are equal only if they are the same instance.

    var spec = new AdHocSpecification<Customer>(c => c.IsPreferred && !c.HasDebt);

### Specification serialization

All specifications in the LinqSpecs library support serialization. If you want to make your own specification was serializable, mark it by attribute SerializableAttribute.

    [Serializable]
    public class CustomerSpecification : Specification<Customer>
    {
        ...
    }

Currently the AdHocSpecification class has limited support for serialization and does not allow to serialize an expression tree in some cases. For example, it can not serialize expression that contains calls of private members.

### Why does LinqSpecs use expression trees?

In classic implementation of the specification pattern by Eric Evans and Martin Fowler a Specification class has one method called IsSatisfiedBy that returns a boolean value:

    bool IsSatisfiedBy(T candidate)

This method checks whether the candidate object matches some criteria. Such approach is simple and convenient when a query is executed in memory, but it can't be used in queries to a database.

In LinqSpecs all specifications produce an expression tree:

    Expression<Func<T, bool>> ToExpression()

An expression can be translated to a piece of SQL query, or MongoDb query, or anything. For example, you can pass expression as a filter to IQueryable\<T\> data source from Entity Framework or NHibernate, your filter will be processed on the server side.

### In-memory queries

Although the LinqSpecs is targeted towards IQueryable\<T\> data source, it is possible to use LinqSpecs specifications for filtering IEnumerable\<T\> collections and also for other checks in memory:

    IEnumerable<Customer> customers = ...
    var spec = new CustomerFromCountrySpec(Country.Argentina);
    var allFromArgentina = customers.Where(spec.ToExpression().Compile());

Compiling of expression tree into a delegate is a very slow operation, so it's a good idea to cache the result of a compilation for reuse if it's possible.