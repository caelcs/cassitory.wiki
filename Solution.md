The solution consists basically in having a common and generic data structure that will be used to hold all the values and will be able to create an instance of each cassandra pojo. All of these will be driven by annotations.
The general use of the library will require the following steps

## Step 1
Create a Cassandra Pojo's (containing only Cassandra annotations) with a Constructor using all the values as argument. See the eg below.

```java
@Table(keyspace = "ks", name = "users",
       readConsistency = "QUORUM",
       writeConsistency = "QUORUM",
       caseSensitiveKeyspace = false,
       caseSensitiveTable = false)
public class User {
    @PartitionKey
    @Column(name = "user_id")
    private UUID userId;

    @Column(name = "name")
    private String name;

    public User(UUID userId, String name) {
      this.userId = userId;
      this.name = name;
    }
}

@Table(keyspace = "ks", name = "users_by_name",
       readConsistency = "QUORUM",
       writeConsistency = "QUORUM",
       caseSensitiveKeyspace = false,
       caseSensitiveTable = false)
public class UserByName {
    @PartitionKey(0)
    @Column(name = "user_id")
    private UUID userId;

    @PartitionKey(1)
    @Column(name = "full_name")
    private String fullName;

    @Column(name = "creation_date")
    private LocalDate creationDate;

    public User(UUID userId, String fullName, LocalDate creationDate) {
      this.userId = userId;
      this.fullName = fullName;
      this.creationDate = creationDate;
    }
}
```

## Step 2
Create a Dto declaring in it all the map and how each attribute will be map to the Cassandra Pojo. You will have to Use this Dto for every write operation that you want to propagate to all the derived tables. Please see eg below.

```java
@CassitoryEntity(mapTo={UserByName.class, User.class})
class UserDto {
	
	@Map(classes={User.class, UserByName.class}, attribute="userId")
	private String id;

	@Map(classes=UserByName.class, attribute="creationDate")
	private LocalDate creationDate;

	@Map(classes=User.class, attribute="name")
	@Map(classes=UserByName.class, attribute="full_name")
	private String name;

}
```
## Step 3
Define a class that will act like a Repository and will encapsulate all the write operations.
You have to annotate it defining the Dto class as parameter.

```java
@CassitoryRepository(UserDto.class)
public class Repository {
	
}
```

Because the library will use annotation processing it will generate the code necessary to write in a consistent way across all the cassandra tables. Providing a way to rollback in case of failure.

The library will have to generate the following code:
This will generate:

```java
class UserDto {
  
  private String id;
  private LocalDate creationDate;
  private String name;

  private transient Supplier<UserByName> creator1 = () -> UserByName::new(id, name, creationDate);

  private transient Supplier<User> creator2 = () -> User::new(id, name);

  public List<Supplier<?>> creators = ImmutableList.of(creator1, creator2)

  //public UserByName createUserByName(){
  //    return new UserByName(this.id, this.name, this.creationDate);
  //}

  //public User createUser(){
  //    return new User(this.id, this.name);
  //}

}

public class Repository extends BaseRepository<UserDto> {

  private MappingManager manager;

  public Repository(MappingManager manager) {
    this.manager = manager;
  }

  public void save(UserDto userDto) {
     // Get list of suppliers from DTO
     // Have Map using Class as key and mapper as Value 
     // Create Batch Statement
     // Transverse the suppliers and get the correct map based on the class that produce and the map to statement
     // add the the Batch statement and execute
  }

}
```

Pros:

- Allows to differ in the number of fields among the redundant tables and decide how is it going to be map based on the DTO values.
- Allows to transform data type by defining some sort of transformer at the annotation level.
- Allows to remove a table in case of deprecation by just removing the annotation in the DTO.
- It is readable and quite simple to implement and test.
- Compilation error in case of misspelling

Cons:

- Depends on Annotation processing to generate the class and the extra info.
- **the DTO can be become heavy with redundant fields.**
- Cassandra Pojo MUST have a constructor with all the arguments.
- Annotation processing required to generate Repository methods.
- Refactoring DTO field name will require to rename it manually on each Cassandra entity to update the mapping.