For reading operations the option that I have found is the following:

```java
package uk.co.caeldev.cassitory.statements;

import com.datastax.driver.core.Session;
import uk.co.caeldev.cassitory.pojos.UserDtoStatement;
import uk.co.caeldev.cassitory.statements.repositories.BaseRepository;

import java.util.Map;

public class UserDtoStatementBaseStatementRepository extends BaseRepository<UserDtoStatement> {

    public UserDtoStatementBaseStatementRepository(Session session) {
        super(session);
    }

    @Override
    protected Map<String, String> getSaveQueries() {
        return UserDtoStatementQueriesCreator.saveQueries;
    }

    @Override
    protected Map<String, String> getDeleteQueries() {
        return UserDtoStatementQueriesCreator.deleteQueries;
    }

    @Override
    protected Map<String, String> getSelectQueries() {
        return UserDtoStatementQueriesCreator.selectQueries;
    }
    
    @Override
    protected Map<String, Object[]> getSaveParameters(UserDtoStatement entity) {
        UserDtoStatementParametersCreator userDtoStatementParametersCreator = new UserDtoStatementParametersCreator(entity);
        return userDtoStatementParametersCreator.createSaveParameters();
    }

    @Override
    protected Map<String, Object[]> getDeleteParameters(UserDtoStatement entity) {
        UserDtoStatementParametersCreator userDtoStatementParametersCreator = new UserDtoStatementParametersCreator(entity);
        return userDtoStatementParametersCreator.createDeleteParameters();
    }

    @Override
    protected Map<String, Object[]> getSelectParameters(UserDtoStatement entity) {
        UserDtoStatementParametersCreator userDtoStatementParametersCreator = new UserDtoStatementParametersCreator(entity);
        return userDtoStatementParametersCreator.createSelectParameters();
    }

    public List<UserDto> get(QUERIES queryName) {
      // Execute the query binding the parameters and get the resultset.
      // Map from resultset to an entity from String or have the capability to infer the type
    }
}

enum QUERIES {
  GETALLUSERS("getAllUsers"), GETALLUSERSBYNAME("getAllUsersByName")
}

@CassitoryEntity(tables = {"users", "users_by_name"})
@Query(name = "getAllUsers", query = "select * from users;")
@Query(name = "getAllUsersByName", "select * from usersByName;")
public class UserDto {

    @Mapping(table = "users", field = "name",pk = true)
    @Mapping(table = "users_by_name", field = "fullName", pk = true)
    private String fullName;

    public String getFullName() {
        return fullName;
    }
}
```

One of the first things that you can noticed right away in the entity is a new annotation Query that holds all the queries supported by the repository.

it will drive the generation of the enum QUERIES and also add a few methods in Repository class generated.

the method

```public List<UserDto> get(QUERIES queryName, Object... params)``` 

is going to be moved to the base repository and exposed as public.
