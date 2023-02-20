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

## Current Deserialization Process

The current process for typed objects is already a two step process:
1. Deserialize the CSV data to a `Dictionary` of type-less objects.
2. Convert the type-less objects into an `IEnumerable` of typed objects.

## Changes Required

Create the type-less objects as in step one, populating the referencing fields with the text from the CSV. 
Then process all fields doing the necessary look up of the referenced data, and simply replace the original look up text with the result of doing the look up.
This could be done as part of the conversion into typed objects, or as an intermediary step.
It probably makes more sense to use an intermediary step, as this will keep the generation of typed and type-less data as similar as possible.

## Proposed Process

1. Deserialize the CSV data to a `Dictionary` of type-less objects.
2. For all fields that look up data from other objects update them with the result of the look up.
3. Convert the type-less objects into an `IEnumerable` of typed objects.

# Configuration

There would need to be configuration to specify for each referenced data type the names of the *Id* and *Name* fields.
This could be defaulted in the initial implementation, and overridden via `Options`.
It would also make sense to use both a *global configuration*, to define the common field names, and *type configuration*, for the exceptions.

Defer this until *Configuration in the CSV data* is supported.