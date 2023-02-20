This is a brain-dump of what is needed to implement the referencing of records of other data.

# Overview

To be useful there needs to be two columns in the referenced data
- Name, that holds some textual values,
- Id, that holds the Primary Key.

Then the *referencing data* can specify the *reference data type* and the *value of the name* in its source data.
But when the data is constructed it has the value of the corresponding Id applied to it.

# Data Format

```
Properties,ReferenceData,Id,Name
Values,ReferenceData,#,"Fred"
Values,ReferenceData,#,"Bert"

Properties,OtherData,Id,ReferenceDataId,Field
Values,OtherData,#,#ReferenceData("Bert"),"Alpha"
Values,OtherData,#,#ReferenceData("Fred"),"Beta"
```

The `ReferenceData` entities will have an Id of 1 for the 'Fred' instance, and 2 for the 'Bert' instance.
So the `OtherData` entities will have an Id of 1, ReferenceDataId of 2 for the 'Alpha' instance and Id 2, ReferenceId 1 for the 'Beta' instance.

# Challenges

The deserialized data will need to be *virtualised* before the actual data is generated.
There will need to be fields that hold the *source name value including the source data type* in the data before the final data is generated.

The reason for this is that there is nothing stopping circular references: **Table-A** references **Table-B** which in turn references **Table-A**.
Furthermore the circular reference could be as large as the total number of data-types in the CSV data.

Detecting circular references can be tricky; then what to do when they have been detected? Tell the user *tough luck*?
Far better to handle the situation.