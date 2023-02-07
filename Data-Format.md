Essentially it is tabulated data separated by commas. Each line represents a separate instance, each comma separated item within the line is the value of one property of that instance.

The property names are specified on a separate line; this allows them to be defined once and all instances use them, rather than specifying them as part of each set of values. Because multiple data-types are supported within a single file there must be some way of defining which data-type each set of values or property names are.

String values are contained in "double-quotes". Double-quoted string can contain commas.

It also supports meta-data. This is applied on a per-data-type basis. See [Metadata](https://github.com/RichardCrawshaw/Crowswood.CsvConverter#metadata) below.

# Example Data
```
Properties,Foo,Id,Name
Values,Foo,1,"Fred"
Values,Foo,2,"Bert"
```
For a Foo object defined with an integer Id and a string Name properties:
```
public class Foo
{
    public int Id { get; set; }
    public string? Name { get; set; }
}
```
The "Foo" in each of the lines of data is the name of the class that will be created. The property names in the Properties line are the names of the properties of `Foo`. These can be redefined: see the Options and Attributes.

# Comments

All the common single-line comment characters are supported:

* **!** Exclamation mark, point, bang
* **#** Hash
* **;** Semi-colon
* **//** Double forward-slashes
* **--** Double dashes

If different comment prefixes are required they can be specified by writing a string[] containing the desired prefixes to the `CommentPrefixes` property of the options object.

There is no support for block comments such as `/* This is a comment */` that can be used with C, C#, T-SQL, etc.

Comments are ignored when reading the data; they are not included if the data is written; this is a possible future enhancement.

Blank lines are also ignored; as are any lines that cannot be interpreted as valid data.

# Automatic Increment

This is a feature to support the creation of Primary Key values for database entities. These generally start from 1, so this is the default. It is only supported on numeric types. A future enhancement will be to allow this to be configured on a per data-type basis.

To use the Automatic Increment feature simply supply a single # character as the data, no quotes.
```
Properties,Foo,Id,Name
Values,Foo,#,"Fred"
Values,Foo,#,"Bert"
Values,Foo,#,"Harry"
```
When the above CSV data is deserialized the Fred instance will have an Id of 1, the Bert instance an Id of 2, and Harry 3.

This makes the management of the data generally easier; just copy and paste, move lines around, etc., and the Id fields will be updated accordingly.

If multiple uses are made per line of CSV data then the value will be incremented that number of times per entity.
```
Properties,Foo,Id,Value,Number
Values,Foo,#,#,#
```
Would result in an entity with
```
    Id = 1,
    Value = 2,
    Number = 3,
```
Also skipping a line, will not increment the value for that entity:
```
Properties,Foo,Id,Name
Values,Foo,#,"Fred"
Values,Foo,99,"Bert"
Values,Foo,#,"Harry"
```
Results in
```
    Fred: Id = 1,
    Bert: Id = 99,
    Harry: Id = 2,
```
# Serializing data

When serializing data to text there is no support for automatic increment of values. The actual value of the entity will be included. This prevents the situation where there is a data-set with values from 1-n, which serializes using the automatic increment feature, then when one of those entities is removed that almost exactly identical data cannot serialize with automatic increment. This type of change in bahaviour is only going to cause confusion; it is better that it does not exist in the first place.