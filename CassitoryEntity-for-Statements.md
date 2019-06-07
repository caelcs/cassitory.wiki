Model of potential use of the annotations. Lets start with Cassitory Entity

# CassitoryEntity
First thing is that keyspace should not be included just because you might have different keyspace name for different environments.

```java
@CassitoryEntity(tables={"users", "users_by_name"})
class User {

    @Mapping(table="users", field="name")
    @Mapping(table="users_by_name", field="name")
    private String name;
    
}
```
One single annotation for all tables cannot be done as part of this because the PK will be different among the tables.

Also at the mapping level it will be necessary to tell which fields are PK so Cassitory can infer the which field should be used in the WHERE clause for the delete operation.

```java
@Mapping(table="users", field="name", pk=true)
private String name;
```
Aming to have something like this. it could be generalise better in order to generate less coding.

```java

package uk.co.caeldev.cassitory.statements;

import com.datastax.driver.core.*;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.Lists;
import uk.co.caeldev.cassitory.base.Repository;
import uk.co.caeldev.cassitory.pojos.User;

import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

public class UserBaseStatementRepository implements Repository<User> {

    private final Session session;
    private final Map<Operation, List<PreparedStatement>> statements;

    public UserBaseStatementRepository(Session session) {
        this.session = session;
        this.statements = ImmutableMap.of(Operation.SAVE, initSaveStatements(),
                Operation.DELETE, initDeleteStatements());
    }

    private List<PreparedStatement> initSaveStatements() {
        return new UserQueriesCreator().saveQueries.stream()
                .map(it -> session.prepare(it))
                .collect(Collectors.toList());
    }

    private List<PreparedStatement> initDeleteStatements() {
        return new UserQueriesCreator().deleteQueries.stream()
                .map(it -> session.prepare(it))
                .collect(Collectors.toList());
    }

    @Override
    public ResultSet save(User dtoEntity) {
        UserParametersCreator userParametersCreator = new UserParametersCreator(dtoEntity);

        BatchStatement batchStatement = new BatchStatement();

        List<BoundStatement> boundStatements = statements.get(Operation.SAVE).stream().map(it ->
                it.bind(userParametersCreator.saveParameters)).collect(Collectors.toList());

        batchStatement.addAll(boundStatements);

        return session.execute(batchStatement);
    }

    @Override
    public ResultSet delete(User dtoEntity) {
        return null;
    }

    @Override
    public ResultSetFuture saveAsync(User dtoEntity) {
        return null;
    }

    @Override
    public ResultSetFuture deleteAsync(User dtoEntity) {
        return null;
    }

    enum Operation {
        SAVE, DELETE;
    }

    class UserParametersCreator {

        private final User user;

        public Object[] saveParameters = createSaveParameters();

        public Object[] deleteParameters = createDeleteParameters();

        public UserParametersCreator(User user) {
            this.user = user;
        }

        private Object[] createDeleteParameters() {
            return Lists.newArrayList(user.getName()).toArray();
        }

        private Object[] createSaveParameters() {
            return Lists.newArrayList(user.getName()).toArray();
        }
    }

    class UserQueriesCreator {

        public List<String> saveQueries = Lists.newArrayList("query1", "query2");

        public List<String> deleteQueries = Lists.newArrayList("query3", "query4");

    }
}

```