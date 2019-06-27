Normally Cassitory would produce a repository like this:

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
    protected Map<String, Object[]> getSaveParameters(UserDtoStatement entity) {
        UserDtoStatementParametersCreator userDtoStatementParametersCreator = new UserDtoStatementParametersCreator(entity);
        return userDtoStatementParametersCreator.createSaveParameters();
    }

    @Override
    protected Map<String, Object[]> getDeleteParameters(UserDtoStatement entity) {
        UserDtoStatementParametersCreator userDtoStatementParametersCreator = new UserDtoStatementParametersCreator(entity);
        return userDtoStatementParametersCreator.createDeleteParameters();
    }

}
```

So the goal here is provide a way to extend this by just saying I want to execute a given query and map back the DTO so I can be use in other layers.


