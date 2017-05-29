SObjectRepository.cls is one of the core classes of the Nebula framework. This class is intended to handle
* All DML actions for a given SObject type, like insert, update & delete
* All queries for a given SObject type, with the ability to dynamically generate queries and several predefined queries

The most basic implementation can be done with 5-10 lines of code
```
public with sharing class CaseRepository extends SObjectRepository {
    
    public CaseRepository() {
        super(Schema.Case.SObjectType);
    }

}
```

Your new class, CaseRepository.cls, automatically inherits all of the methods in ISObjectRepository.cls and IDML.cls. It also leverages IQueryBuilder methods to dynamically generate queries.