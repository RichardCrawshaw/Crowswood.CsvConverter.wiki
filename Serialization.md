In its basic form serialization just converts an enumeration of objects into a list of CSV formatted strings and thence into a single string with the individual lines delimited with an End Of Line marker.

However, that doesn't include the other blocks of data that the deserialization supports:
- Blank lines
- Comments
- Global and type configuration data
- Type and value conversions data
- Typed and typeless metadata

# Simple Serialization

Simple serialization just serializes an enumeration of objects into a text string.
There are no blank lines, no comments, no other blocks of data, no metadata.

# Fluent Serialization

Fluent Serialization supports all the elements that are supported by the deserialization process.
- Blank lines
- Comments
- Global and type configuration data
- Type and value conversions data
- Typed and typeless metadata
- Typed and typeless object data

This is achieved by the converter exposing an `ISerialization` interface and providing an instance of that via the `Serialize()` method.
The `ISerialization` interface in turn provides a set of fluent methods for each of the supported data blocks.
The methods are fluent because they return the `ISerialization` interface which allows the method calls to be chained.
Finally the `ISerialization` interface provides a `Serialize()` method which isn't fluent, but instead returns the serialized data as a string.

## Fluent Methods

### Global Configuration

**Method Signature**
: `GlobalConfig(Dictionary<string, string> globalConfiguration)`

Creates a block of global configuration data.
The dictionary only accepts a predefined set of keys.
The keys are defined in `Converter.Keys.GlobalConfig` as a set of constants.

### Type Configuration

**Method Signature**
: `TypeConfig<TObject>(Dictionary<string, string> typeConfiguration)`

With overrides of `TypeConfig(Type type, Dictionary<string, string> typeConfiguration)` and `TypeConfig(string typeName, Dictionary<string, string> typeConfiguration)`.

Creates a block of type configuration for the type of `TObject` or `Type` or `typeName`.

### Blank Lines

**Method Signature**
: `BlankLine(int number = 1)`

Adds one or more blank lines.

### Type Conversion

**Method Signature**
: `TypeConversion(Dictionary<string, string> typeConversion)`

Creates a block of Type Conversion data.

### Value Conversion

**Method Signature**
: `ValueConversion(Dictionary<string, string> valueConversion)`

Creates a block of Value Conversion data.

### Comments

**Method Signature**
: `Comment(string commentPrefix, params string[] comments)`

Adds one or more lines of comments.
If any of the comments contain either a *Carriage Return* or a *New Line* then it is split into multiple comments.
If no comments are supplied (e.g. by `.Comment("#")`) then a blank comment is added with the specified comment prefix; for example the preceding code would produce the following line in the serialized output:
```
# 
```
**NB** the comment would have a trailing space following the prefix.

### Typed Metadata

**Method Signature**
: `TypedMetadata<TObject, TMetadata>(IEnumerable<TMetadata> metadata)`
with overrides of `TypedMetadata<TMetadata>(Type dataType, IEnumerable<TMetadata> metadata)` and `TypedMetadata<TMetadata>(string dataTypeName, IEnumerable<TMetadata> metadata)`.

The method with two type parameters is used for typed object data, while the last, that takes a `string dataTypeName` is for typeless object data.

Creates a block of Typed Metadata.
Typically there would be one for each Typed Object Data block that required metadata; as opposed to putting all the metadata in one block by itself.
There needs to be one call to one of these methods for each data type that has metadata attached to it.

For example, if we have three object data types:
- `DataType_A`
- `DataType_B`
- `DataType_C`

And two metadata types:
- `MetadataType_X`
- `MetadataType_Y`

Then to apply all metadata types to all object data types required the following method calls:
```
    .TypedMetadata<DataType_A, MetadataType_X>(metadataXForObjectDataA)
    .TypedMetadata<DataType_A, MetadataType_Y>(metadataYForObjectDataA)
    .TypedMetadata<DataType_B, MetadataType_X>(metadataXForObjectDataB)
    .TypedMetadata<DataType_B, MetadataType_Y>(metadataYForObjectDataB)
    .TypedMetadata<DataType_C, MetadataType_X>(metadataXForObjectDataC)
    .TypedMetadata<DataType_C, MetadataType_Y>(metadataYForObjectDataC)
```

### Typeless Metadata

**Method Signature**
: `TypelessMetadata<TObject>(string metadataPrefix, Dictionary<string, string> metadata)`

With overrides of `TypelessMetadata(Type type, string metadataPrefix, Dictionary<string, string> metadata)` and `TypelessMetadata(string dataTypeName, string metadataPrefix, Dictionary<string, string> metadata)`

The method with one type parameter is used for typed object data, while the last, that takes a `string dataTypeName` is for typeless object data.

Similarly to the typed metadata there needs to be multiple calls to these methods.
However, because of the nature of typeless metadata, there must be a single call per item of metadata, even if there are two items of the same type of metadata applied to one object data type; though it is expected that it will be a rare situation where multiple items of metadata of the same type need to be applied to an object data type.

### Typed Object Data

**Method Signature**
: `TypedData<Tobject>(IEnumerable<Tobject> data)`

Adds a block of typed data.

### Typeless Object Data

**Method Signature**
: `TypelessData(string typeName, string[] names, IEnumerable<string[]> values)`

Adds a block of typeless data.

### Serialization

**Method Signature**
: `Serialize()`

Serializes the previously defined data and returns a string containing the result.

## Serialization Controlled Through Options

This is very similar to *Fluent Serialization* with the exception that it is configured through the `Options` object and that the final serialization is not done along with the configuration.

Example:
```
var options =
    new Options()
        .ForMetadata<SomeMetadata>(metadataPrefix, propertyNames1, propertyNames2)
        .ForType<Foo>()
        .Serialize(serialize =>
            serialize
                .Comment("#", openingComment)
                .BlankLine()
                .Comment("#", globalConfigComment)
                .GlobalConfig(globalConfiguration)
                .BlankLine()
                .Comment("#", typeConfigComment)
                .TypeConfig<Foo>(fooTypeConfiguration)
                .BlankLine()
                .Comment("#", typeConversionComment)
                .TypeConversion(typeConversion)
                .BlankLine()
                .Comment("#", valueConversionComment)
                .ValueConversion(valueConversion)
                .BlankLine()
                .Comment("#", fooDataComment)
                .TypedMetadata<SomeMetadata, Foo>(fooMetadata));

var text = converter.Serialize<Foo>(fooData);
```
This will generate a serialized result similar to this, depending on the exact data:
```
# This is the Full Typed Test.

# Here is the global configuration.
GlobalConfig,ConversionTypePrefix,AAA
GlobalConfig,ConversionValuePrefix,BBB
GlobalConfig,PropertyPrefix,CCC
GlobalConfig,ReferenceIdColumnName,DDD
GlobalConfig,ReferenceNameColumnName,EEE
GlobalConfig,ValuesPrefix,FFF

# Here is the type configuration.
TypedConfig,Foo,ConversionTypePrefix,aaa
TypedConfig,Foo,ConversionValuePrefix,bbb
TypedConfig,Foo,PropertyPrefix,ccc
TypedConfig,Foo,ReferenceIdColumnName,ddd
TypedConfig,Foo,ReferenceNameColumnName,eee
TypedConfig,Foo,ValuesPrefix,fff

# Here are some type conversions.
ConversionTypePrefix,"Foo","Bar"

# Here are some value conversions.
ConversionValuePrefix,"Foo","Bar"

# Here is the Foo data preceeded by some metadata.
Metadata,Foo,"ABC",1
Metadata,Foo,"XYZ",99
Properties,Foo,Id,Name,Value
Values,Foo,1,"Fred","East"
Values,Foo,2,"Bert","West"
```