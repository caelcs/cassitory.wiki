Model of potential use of the annotations. Lets start with Cassitory Entity

# CassitoryEntity
First thing is that keyspace should not be included just because you might have different keyspace name for different environments.

```java
@CassitoryEntity(tables={"users", "users_by_name"})
class User {

    @Mapping(tables={"users", "users_by_name"}, field="name")
    private String name;
    
}
```

This will NOT generate a Creator but only a Repository with all the queries already injected into the statements and ready to be precompiled.
The repository needs to provides a keyspace parameter as part of the constructor.
Needs to provide a way to precompile all the statements.

Tentative Repo

```java
class BaseStatementRepository implements Repository<User> {

     private final Session;
     private final Map<Operation, List<PreparedStatement>> statements;
     private final String keyspace;

     public BaseStatementRepository(Session session, String keyspace) {
        this.session = session;
        this.keyspace = keyspace;
        this.statements = ImmutableMap.of(Operation.SAVE, initSaveStatements(), 
          Operation.DELETE, initDeleteStatements());
     }

     private List<PreparedStatement> initSaveStatements() {
        return Lists.newArrayList(
            session.prepareStatement("insert 1"),
            session.prepareStatement("insert 2")
        );
     }

     private List<PreparedStatement> initDeleteStatements() {
        return Lists.newArrayList(
            session.prepareStatement("delete 1"),
            session.prepareStatement("delete 2")
        );
     }
     
     @Override
     public ResultSet save(User entity) {
        statements.get(Operation.SAVE);
     }
     
     @Override
     public ResultSet delete(User entity) {
        BatchStatement batchStatement = new BatchStatement();
        List<PreparedStatement> deleteStatements = statements.get(Operation.DELETE);
        deleteStatements.stream()
          .map(it -> it.bind(entity.getName()))
          .forEach(it -> batchStatement.add(it));
        return session.execute(batchStatement);  
     }

     @Override
     public ResultSetFuture saveAsync(User entity) {
        statements.get(Operation.SAVE);
     }

     @Override
     public ResultSetFuture deleteAsync(User entity) {
        statements.get(Operation.DELETE);
     }        

     enum Operation {
        SAVE, DELETE;
     } 

     
}
```

whoever there is a mapping problem at binding level. how to tell the parameters that needs to be pass per query.

