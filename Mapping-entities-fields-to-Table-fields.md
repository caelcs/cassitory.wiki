# Mapping

The library can be built on the assumption that all the derived tables will have the same fields and types than master table. Or support different version of the derived tables.

## Option 1:

In order to use the library there is at the moment only one assumption which tables already exists.
For the mapping I could used mappers annotation provided by cassandra driver mapping lib:

For the master table will have this:

```java
@Table(table = "User")	
public class User {
	
   @PartitionKey
   @Column("user_id")
   private Long userId;

   @Column("name")
   private String name;

   @Column("creation_date")
   private LocalDate creationDate;
}
```
Now assuming that the user creates a derived table to query by creationTime then he will have to code another entity like this:

```java
@Table(table = "UserByNameAndCreationDate")	
public class UserByCreationDate {
	
   @Column("user_id")
   private Long userId;

   @PartitionKey(0)
   @Column("name")
   private String name;

   @PartitionKey(1)
   @Column("creation_date")
   private LocalDate creationDate;
}
```
The @CassandraRepository will have to provides a method with an Object and a class type as argument so it can be found the mapper that correspond to. or pass the object and find by .class the corresponding mapper.
the mapper will create an statement and then create a batch to execute it.
The code will look like this:
```java
MappingManager mappingManager = new MappingManager(session);
Mapper<Pojo> mapper = mappingManager.mapper(Pojo.class);
Pojo pojo = new Pojo();
Statement statement = mapper.saveQuery(pojo);

BatchStatement batchStatement = new BatchStatement();
batchStatement.add(statement);
        
session.execute(batchStatement);
```
pros:
- use of cassandra annotations makes more easy to support latest changes from it.
- use of mappers from cassandra makes the implementation really simple.
- Solution can scale up in the scenario of different amount of fields among derived tables.
- Batch is possible and rollback in case that some statement fails.
- No need to worry about how to map object to table.

cons: 
- No way to have prepared statements for this operations.

## Option 2
No use of Cassandra annotations. Single Pojo and have a mapping between fields and column names.

```java
	public class User
	{
	
	private Long userId;

	private String name;

	private LocalDate creationDate;
}
```

Pros:
- have prepared statements.
- single pojo for all the tables.
- you can define how you want to run the operations, by prepared statements normal queries, etc.
- you can use batch and revert all when one operation fails.

Cons:
- Have to maintain a mapping that only works with the library.
- use of config or custom annotation to define how the fields are going to be mapped to column names.
- even having the convenience of one pojo to rule them all. it does not scale up. For an eventual support of different fields per tables then the solution does not grow in a nice way. Forcing the user to to have a single entity with fields that might by null for same tables.
