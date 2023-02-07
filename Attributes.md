There are a pair of `Attribute`s that can be used to decorate classes and their members rather than using an `Options` object with `OptionsType<T>` and 
`OptionsMember<T>`.
* `CsvConverterClassAttribute` can be used to decorate a class.
* `CsvConverterPropertyAttribute` can be used to decorate the properties of a class.

They are best used in conjunction with `Options.None`; or at least there is no need for the `.ForType` or `.ForMember` methods.

Mixing `OptionsType<T>` and `OptionsMember<T>` with `CsvConverterClassAttribute` and `CsvConverterPropertyAttribute` is not supported, is not recommended, and is not guaranteed to work: use one or the other.

# Example
```
[CsvConverterClass()]
public class Foo
{
    [CsvConverterProperty()]
    public int Id { get; set; }
    
    [CsvConverterProperty()]
    public string? Name { get; set; }
}
```
Or to change the class / property names in the CSV data:
```
[CsvConverterClass("Bas")]
public class Foo
{
    [CsvConverterProperty("Identity")]
    public int Id { get; set; }
    
    [CsvConverterProperty("FullName")]
    public string? Name { get; set; }
}
```