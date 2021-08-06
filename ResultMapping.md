# Mapping Results

## Introduction

While it's certainly possible to handle results from a search or aggregation request by interacting directly with the `SearchResult` or `AggregateResult` types, it's also possible to take advantage of some result mapping logic that should make dealing with results a bit easier. 

## Defining a Map

The best way to handle mapping results is to define your type maps ahead of time. It is a best practice to define these type maps during application startup. 

Once the mapping is defined, it does not have to be redefined. 

Let's use the following class as an example result type...

```csharp
public class Demo
{
    public bool BoolProperty { get; set; }
    
    public string[] StringArray { get; set; }
    
    public string[] AnotherStringArray { get; set; }
    
    public int IntegerProperty { get; set; }
}
```

For the result type (it doesn't matter if it's a `SearchResult` or an `AggregateResult`, but more on that later) we'll assume there are fields in the result that are labeled like so...

`BoolProperty`: It is assumed that this property contains a value that StackExchange.Redis can automatically convert to a boolean.

`StringArrayProperty`: It is assumed that this is a string value containing a delimiter between array values.

`StringThatIsArray`: Just like "StringArrayProperty", it is assumed that this is a string property containing a delimiter between array values.

`IntegerProperty`: It is assumed that this is a value that can be converted to an integer by StackExchange.Redis.

When defining a type map, we have four different overloads of the `ForMember` method that should give us just enough flexibility to handle most mapping scenarios. For example, the following snippet would map a results with the above four fields to the `Demo` class.

```csharp
ResultMapper<Demo>.CreateMap()
    .ForMember(x => x.BoolProperty)
    .ForMember(x => x.StringArrayProperty, r => ((string) r).Split(","))
    .ForMember("StringThatIsArray", d => d.AnotherStringArray, r => ((string) r).Split(","))
    .ForMember("IntegerProperty", p => p.IntProperty);
```

Let's break down the above code snippet piece by piece:

```csharp
ResultMapper<Demo>.CreateMap()
```

The above code calls into the static generic class `ResultMapper` using the custom type that we defined `Demo` as the type parameter followed by an invocation of the `CreateMap()` method. This is essentially a static factory class that initialized an instance of the `ResultMapper<T>.MapperBuilder` class that is used to build the type map.

Next we're invoking the `ForMember` method by passing in an expression that will automatically define the source field name, destination property, and how to convert the result to the destination type...

```csharp
.ForMember(x => x.BoolProperty)
```

In order for the automatic type mapping to succeed the destination type must be one of the following:

* `bool`
* `byte[]`
* `double`
* `int`
* `long`
* `ulong`
* `bool?`
* `double?`
* `int?`
* `long?`
* `ulong?`
* `string`

If the destination type is not indicated on the above listing then you'd define the field mapping like so:

```csharp
.ForMember(x => x.StringArrayProperty, r => ((string) r).Split(","))
```
The above code assumes that the source field's name is "StringArrayProperty" and that it will be mapped to a property on the `Demo` class called `StringArrayProperty`, however when the RedisValue is converted, the provided delegate will be invoked. In this example, the `RedisValue` will be converted into a `string`, split by ",", and then assigned to the `StringArrayProperty`.

In the event that the source field and destination property have different names AND the destination type is not covered by default, we're able to specify the name of the source field, select the destination property, and provide a conversion delegate:

```csharp
.ForMember("StringThatIsArray", d => d.AnotherStringArray, r => ((string) r).Split(","))
```

Finally, there is the case where the destination type IS covered by default and all we need to be concerned with is properly handling the naming of the source field to the destination property:

```csharp
.ForMember("IntegerProperty", p => p.IntProperty);
```

## Inline Definitions

If a type mapping is not done ahead of time the RediSearchClient will attempt to "synthesize" a map by evaluating the public members of the destination type. If there are any unsupported types in the destination class then a runtime exception will be thrown. 
