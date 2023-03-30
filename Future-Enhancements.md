There are some areas of additional functionality that are desired. Some have already been implemented; these are marked ~~with strikeout~~. Many have been included in previous versions of this code, where they have been shown to be useful.

# Waiting to be Implemented

The following future enhancements are either currently being actively considered or are under development:

## Improvements to Deserialization support

Fluent Deserialization, similar to the approach for *Fluent Serialization*.
The advantage with this approach will be the ability to deserialize data objects that do not share a common base class.
Example:
```
converter
    .InitDeserialization(text)
    .Deserialize<Foo>(out var fooData) // no metadata
    .Deserialize<Bar>(out var barData, out var barMetadata); // with metadata
```

The `InitDeserialization(string)` method will read all the control blocks: Global and Typed Config, Type and Value Conversions, and handle all comments and blank lines.
Each `Deserialize<T>(out IEnumerable<T>)` or `Deserialize<T>(out IEnumerable<T>, out IEnumerable<object>)` method will use the data from the control blocks to deserialize that particular data type, along with its metadata.
Metadata that derives from `Attribute` will be attached to the type, while other metadata will be returned via the `out IEnumerable<object>` parameter, if supplied.
Typeless metadata will be available via the `Metadata` property.
    
# Completed

## ~~Adding Meta-Data to data-types~~

~~Will allow control over how, and if, particular data-types are to be processed. One data-set will be able to be used with multiple T4 templates for Code generation. It will also enable the T4 templates to be simplified by using a common code module that is controlled by setting properties for each usage.~~

## ~~Automatic increments~~

~~This is intended to assist with generating seed data for database entity objects. Have a character combination that is the same on each line, so the human maintainer doesn't have to worry about ensuring unique IDs for each data row.~~

## ~~Adding support for dynamic types~~
    
~~This will be useful for data transformation such as when processing through a T4 template where the data is simply written out as text without any need for entity types. It would remove the need to have classes defined for each data-type.~~

## ~~Referencing records of other data~~

~~For those entity objects that form a data hierarchy as generally seen in relational databases by linking to the Primary Key column of the reference data. A textual value would be supplied, which would then be looked up in the values of the reference data and the Primary Key of that record would be used instead. Configuration of which property to look up and which to return would be needed.~~

## ~~Configuration information in the CSV data~~

~~Add support for configuration data in the CSV data itself. This gives the data maintainer direct control over how the data is handled. Such as being able to specify the initial value of Automatic Increment values, or which fields are used when referencing other data.~~

## ~~Adding conversions of data-type names~~

~~This will be useful for T4 templates where a single data source is used to generate multiple different outputs and each output requires subtly different values from the same inputs, such as generating Entity Framework seed data vs T-SQL script where the table names are pluralised but the entity classes are singular.~~

~~For example a `User` entity class, but a `Users` database table.~~

~~Just appending 's' on the end is **not** sufficient: a `Matrix` entity and a `Matrices` table, or `Child` entity and `Children` table, etc.~~

## ~~Adding conversions of values~~

~~This will enable one set of values to be specified in the CSV data, but a different set to be part of the deserialized data. This could be useful when generating output for T-SQL scripts where Enum values need to be included in the CSV data, but strings without the Enum type prefix included in the T-SQL script. This will need to be switchable from code depending on usage.~~

## ~~Fluent Serialization~~

~~A method that returns an object that provides fluent methods which take blocks of data and appropriate other parameters. Together with a method that causes the previously provided data to be serialized and returns the result as a string.~~

## ~~Serialization via Options~~

~~Controlling the serialization via Options. This is very similar to the *Fluent Serialization*, except that it does not produce a serialized output; this is done by calling the `Serialize(data)` method.~~