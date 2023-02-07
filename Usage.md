Simply create an instance of `Crowswood.CsvConverter.Converter` supplying the 
required `Options` then call either `Deserialize(text)` or 
`Deserialize(stream)`, or `Serialize(values)`.
* `text` is a `string` that contains the serialized data.
* `stream` is a `Stream` that contains the serialized data.
* `values` is an `IEnumerable<T>` of the data that is to be serialized.

Example
```
    var options = Options.None;
    var converter = new Converter(options);
    var values = converter.Deserialize<Foo>(text);
    
    var serializedText = converter.Serialize<Foo>(values);
```