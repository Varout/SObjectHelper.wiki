## Inititalise

```Java
SObjectHelper accountHelper = new SObjectHelper('Account');
```

```Java
SObjectHelper customObjectHelper = new SObjectHelper('MyCustomObject__c');
```


## Field String

For the main SObject that the helper has been initiated with, this will return all fields for only that object:

```Java
String accountFields = accountHelper.selectAllString;
```

To get fields for all or specific objects that have Lookups or Master-Detail Lookups on this SObject:

```Java
String contactFieldsOnAccount = accountHelper.createQueryStringForRelatedSObject('ContactId');
```

```Java
String customObjectFieldsOnAccount = accountHelper.createQueryStringForRelatedSObject('CustomObject__c');
```

You can group multiple objects at time in a Set or List

```Java
List<String> sobjs = new List<String>{'ContactId', 'CustomObject__c'};
```

```Java
String queryString = accountHelper.createQueryStringForRelatedObjects(sobjs);
```

_Example_

```Java
SObjectHelper contractHelper = new SObjectHelper('Contract');
Set<String> testSet = new Set<String>{'AccountId', 'CustoObj__c'};

String queryString = '';
queryString += 'SELECT ' + contractHelper.selectAllString + ',\n';
queryString += contractHelper.createQueryStringForRelatedSObjects(testSet) + '\n';
queryString += ' FROM Contract';

List<SObject> theResults = Database.query(queryString);
```