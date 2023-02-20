# Overview

The referenced data needs two specific columns:
- Name, that holds some textual values,
- Id, that holds the Primary Key.

Currently these column names are fixed and cannot be configured to be different.

This allows the *referencing data* to specify the *reference data type* and the *value of the name* in its source data.
Then when the data is constructed it will contain the *value of the Id column* from the corresponding record of the *referenced data*.

# Data Format

`#`\<data-type-name\>`(`\<name-value\>`)`

Example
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

# Details

Circular references are supported, as are self references.
This means that 
- *Data-type A* can reference *Data-type B*, and at the same time *Data-type B* can reference *Data-type A*.
- any data-type can reference itself.

Without breaking the process.

The reason for this is that the deserialization process is multi-step:
1. Construct a set of type-less data objects.
2. Resolve all references.
3. If needed convert the type-less data objects to typed entities.

However, this does mean that the referencing process does rely on string comparison.
So it is a requirement that the value in the data and the value to look up must match exactly.
So looking for `1.0`, where the value in the data is `1` won't match.

# Configuration

To allow more useful functionality for situations where the columns aren't **Id** or **Name** there will need to be some configuration.
This will be supported once the Configuration functionality has been added.
It is intended that this will have defaults (Id and Name), which can be overridden via `Options`; together with both a *global configuration*, to define the common field names, and *type configuration*, for the exceptions.