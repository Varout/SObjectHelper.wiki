## Inititalise

```Java
SObjectUtil accountUtil = new SObjectUtil('Account');
```

```Java
SObjectUtil customObjectUtil = new SObjectUtil('MyCustomObject__c');
```


## Field String

For the main SObject that the util has been initiated with, this will return all fields for only that object:

```Java
String accountFields = accountUtil.selectAllString;
```

To get fields for all or specific objects that have Lookups or Master-Detail Lookups on this SObject:

```Java
String contactFieldsOnAccount = accountUtil.createQueryStringForRelatedSObject('ContactId');
```

```Java
String customObjectFieldsOnAccount = accountUtil.createQueryStringForRelatedSObject('CustomObject__c');
```

You can group multiple objects at time in a Set or List

```Java
List<String> sobjs = new List<String>{'ContactId', 'CustomObject__c'};
```

```Java
String queryString = accountUtil.createQueryStringForRelatedObjects(sobjs);
```

_Example_

```Java
SObjectUtil contractUtil = new SObjectUtil('Contract');
Set<String> testSet = new Set<String>{'AccountId', 'CustoObj__c'};

String queryString = '';
queryString += 'SELECT ' + contractUtil.selectAllString + ',\n';
queryString += contractUtil.createQueryStringForRelatedSObjects(testSet) + '\n';
queryString += ' FROM Contract';

List<SObject> theResults = Database.query(queryString);
```