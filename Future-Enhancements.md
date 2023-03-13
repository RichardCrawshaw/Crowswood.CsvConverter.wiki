There are some areas of additional functionality that are desired. Some have already been implemented; these are marked ~~with strikeout~~. Many have been included in previous versions of this code, where they have been shown to be useful.

# Waiting to be Implemented

The following future enhancements are either currently being actively considered or are under development:

## Improvements to Serialization support

Currently it isn't possible to serialize Configuration or Conversion data.
Largely this is because I haven't decided on how to support that functionality.
After some thought I'm considering a combined approach:
1. An `OptionSerialization` object that provides a range methods that accept the data that is to be serialized and persisted.
2. Additional Serialization methods that accept an `OptionSerialization` object that indicates the type of object and an object that contains the data that is to be serialized.

    This mechanism can be extended to become fully fluent: a first method accepts no parameters, but returns an `ISerialization` instance, which in turn provides a range or methods that allow each of the data objects to be specified; then the final method completes the process and returns the serialization result as text.
    This approach would also allow comments to be included, and for the user to control the order of the serialized data within the CSV file; including breaking up the objects of a single type into separate groups.
    It would also allow future enhancements to be fully supported by the serialization process.
```
var text =
    converter // A Converter instance.
        .Serialize() // Returns an ISerialization object.
            // The following methods also return an ISerialization object.
        .SerializeConfiguration(globalConfiguration) // Dictionary<string, string>
        .SerializeConfiguration<Foo>(fooConfiguration) // Dictionary<string, string>
        .SerializeBlank() // Just adds a blank line, could take an int to define the number of blank lines.
        .SerializeTypeConversion(typeConversion) // Dictionary<string, string>
        .SerializeValueConversion(valueConversion) // Dictionary<string, string>
        .SerializeBlank()
        .SerializeComment(commentPrefix, "Comment text about Foo.") // commentPrefix is any of the supported prefixes
        .SerializeMetadata<Foo>(fooMetadata)
        .SerializeData<Foo>(fooData)
            // The end of the methods that return an Iserialization object.
        .Serialize(); // Returns a string containing the serialized text.
```

The `ISerialization` object will build a list of the data to be serialized, then process that list when its `Serialize()` method is called.

The `ISerialization` methods don't have to be called using the fluent style:
```
var serialization = converter.Serialize();
serialization.SerializeConfiguration(globalConfiguration);
serialization.SerializeConfiguration<Foo>(fooConfiguration);
serialization.SerializeBlank();
serialization.SerializeTypeConversion(typeConversion);
serialization.SerializeValueConversion(valueConversion);
serialization.SerializeBlank();
serialization.SerializeComment(commentPrefix, "Comment text about Foo.");
serialization.SerializeMetadata<Foo>(fooMetadata);
serialization.SerializeData<Foo>(fooData);

var text = serialization.Serialize();
```
    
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
