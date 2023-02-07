Metadata can be defined in the CSV data on a per-data-type basis. This is then applied to the appropriate data-type. The format of the metadata in the CSV is very similar to that of the other lines: a prefix, the data-type, followed by a list of values.

# Example
```
SomeMetadata,Bas,Field1,Field2
Properties,Bas,Identity,FullName
Values,Bas,1,"Fred"
Values,Bas,2,"Bert"
```
# Types of Metadata

Multiple sets of metadata can be applied to a data-type; including multiple sets of the same type of metadata.

There are three types of metadata object:
1. A dictionary of string values keyed by string

    There are two flavours, one where the value *cannot* be null, and one where it can be null. The practical difference between the two is how empty values are handled, those where there is nothing (other than maybe white space) between the comma separators. If the value cannot be null then both no value `...,,...` and an empty string `...,"",...` both generate a value of empty string. If the value can be null then no value will produce null.

2. An object with properties

    These can be accessed via the `Metadata` property on the `converter`. The `Metadata` property is a dictionary that is keyed by `Type`. The key is the Type of the data-type. The value is a `List` of `object`, and each item in the list is the instance of the metadata for that data-type.
    
3. An attribute on the type

    These can be accessed by the static `TypeDescriptor` class.
    
    Example
    ```
    var attributes = TypeDescriptor.GetAttributes(typeof(Foo));
    ```
    Appending a call to `.OfType<AttributeType>()` will filter the returned attributes to just those of that type as an `IEnumerable<AttributeType>`.
    
    If the specified type for the metadata is derived from `Attribute` then this type of metadata is automatically generated.
    In all other respects they are the same as the metadata accessed through the `Metadata` property on the `converter`.
    
    **Note**: these attributes *cannot* be accessed through reflection and the 
    `GetCustomAttribute` family of methods.

All three forms are defined in the data in the same way. It is the code that controls which form is used.

# Useage

Metadata is enabled through `Options`.

Each separate metadata type must be registered. This includes the prefix used to identify that the line is a particular metadata type and the names of the properties that are to be populated in the same order that the values are specified in the CSV data.

Example:
```
var options =
    new Options()
        .ForMetadata<T>(prefix, Field1, Field2, ... Fieldn)
```
Where `T` is the type of the metadata, `prefix` is a string containing the prefix, `Field1`, `Field2` through `Fieldn` are strings containing the field names. The field names are case sensitive.

When using dictionary metadata use this
```
var options =
    new Options()
        .ForMetadata(prefix, allowNulls, Field1, Field2, ... Fieldn)
```
The absence of the generic parameter and the presence of the `allowNulls` parameter automatically indicates that the metadata is to be held in a dictionary and its value controls whether the dictionary allows null values or not.

# Restrictions and Limitations

When registering the metadata through `Options` the prefixes must be unique for each Type of metadata, and they cannot use the same prefixes as the Properties or Values.

If using an Attribute metadata type then it must be valid for use on `class`.

# Uses for Metadata

Metadata can be used to control how the data once loaded is handled. For example, when managing static entity data it can be used to target either the ORM for code-first managed data, or to create T-SQL scripts that are run against the database.

The converter does nothing directly with the metadata; it just loads the metadata and makes it available to the application.