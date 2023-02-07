Simply create an instance of `Crowswood.CsvConverter.Converter` supplying the 
required `Options` then call either `Deserialize(text)` or 
`Deserialize(stream)`, or `Serialize(values)`.
* `text` is a `string` that contains the serialized data.
* `stream` is a `Stream` that contains the serialized data.
* `values` is an `IEnumerable<T>` of the data that is to be serialized.

# Options

Control the behaviour of the converter. If in doubt simply use `Options.None`, 
this provides a useful default.

Options allow control over Properties and Values prefixes and the set of Comment
prefixes. They also allow the definition of the data types that are to be 
converted, this includes changing the name of the data-type, and or the name of 
any property.

## Example

If there is a `Foo` class:
```
public class Foo
{
    public int Id { get; set; }
    public string? Name { get; set; }
}
```
Then the following CSV data
```
Properties,Bas,Identity,FullName
Values,Bas,1,"Fred"
Values,Bas,2,"Bert"
```
can be used to create instances of `Foo` object as above when using these `Options`:
```
var options =
    new Options()
        .ForType<Foo>("Bas") // Specifies to create a Foo when the 'Bas' prefix is found.
        .ForMember<Foo>(foo => foo.Id, "Identity") // Specifies to populate the Id property of the foo with the value of the 'Identity' field.
        .ForMember<Foo>(foo => foo.Name, "FullName"); // Specifies to populate the Name property with the value of the 'FullName' field.

var converter = new Converter(options);
var data = converter.Deserialize<Foo>(text);
```