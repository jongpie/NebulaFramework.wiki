SObjectRepository.cls is one of the core classes of the Nebula framework. This class is intended to handle
* All DML actions for a given SObject type, like insert, update & delete
* All queries for a given SObject type, with the ability to dynamically generate queries and several predefined queries

## Only SObject Type Provided
The most basic implementation can be done with 5-10 lines of code
```
public with sharing class CaseRepository extends SObjectRepository {
    
    public CaseRepository() {
        // When only an SObject type is provided, all fields for the SObject are included in your queries
        super(Schema.Case.SObjectType);
    }

}
```

Your new class, CaseRepository.cls, automatically inherits all of the methods in ISObjectRepository.cls and IDML.cls. It also leverages IQueryBuilder methods to dynamically generate queries. Using the super constructor shown above, the framework will automatically include all case fields in every query. If you want to specify the desired fields, you can use either a field set or list of SObject fields.

## SObject Type & Field Set Provided
```
public with sharing class CaseRepository extends SObjectRepository {

    public CaseRepository(Schema.FieldSet myFieldSet) {
         // When a field set is provided, only the fields in the field set are included in your queries
         super(Schema.Case.SObjectType, myFieldSet));
    }

}
```

## SObject Type & List of SObject Fields Provided
```
public with sharing class CaseRepository extends SObjectRepository {

    public CaseRepository(List<Schema.FieldSet> mySObjectFields) {
        // When a list of SObject fields is provided, only the fields in the field set are included in your queries
        super(Schema.Case.SObjectType, mySObjectFields));
    }

}
```