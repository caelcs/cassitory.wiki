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
Aming to have something like this. it could be generalise in order to generate less code.

```java
package uk.co.caeldev.cassitory.statements;

import com.datastax.driver.core.Session;
import com.google.common.collect.ImmutableMap;
import com.google.common.collect.Lists;
import uk.co.caeldev.cassitory.pojos.User;
import uk.co.caeldev.cassitory.statements.repositories.BaseRepository;

import java.util.Map;

public class UserBaseStatementRepository extends BaseRepository<User> {


    public UserBaseStatementRepository(Session session) {
        super(session);
    }

    @Override
    protected Map<String, String> getSaveQueries() {
        return null;
    }

    @Override
    protected Map<String, String> getDeleteQueries() {
        return null;
    }

    @Override
    protected Map<String, Object[]> getSaveParameters(User entity) {
        return null;
    }

    @Override
    protected Map<String, Object[]> getDeleteParameters(User entity) {
        return null;
    }


    class UserParametersCreator {

        private final User user;

        public UserParametersCreator(User user) {
            this.user = user;
        }

        private Map<String, Object[]> createDeleteParameters() {
            return ImmutableMap.of("table1", Lists.newArrayList(user.getName()).toArray(),
                    "table2", Lists.newArrayList(user.getName()).toArray());
        }

        private Map<String, Object[]> createSaveParameters() {
            return ImmutableMap.of("table1", Lists.newArrayList(user.getName()).toArray(),
                    "table2", Lists.newArrayList(user.getName()).toArray());
        }
    }

    class UserQueriesCreator {

        public Map<String, String> saveQueries = ImmutableMap.of("table1", "query1", "table2", "query2");

        public Map<String, String> deleteQueries = ImmutableMap.of("table1", "query1", "table2", "query2");

    }
}
```

Also a good thing to have is a validation against cassandra about the PK.


```plantuml
@startuml
Generator -> classAnnotated: Get all Mappings annotations.
classAnnotated --> Generator: List of annotation metadata.
Generator -> classAnnotated: Get all the Mapping annotations.
Generator -> Generator: consolidate both results.
Generator -> Generator: extract all the information grouping by field.
Generator -> Generator: build a list of elements eg. entity.get<field>
Generator -> Generator: add to the map.
Generator -> Generator: generate string and pass to the statement spec.
@enduml
```