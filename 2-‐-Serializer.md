## Initialising

The serializer can be accessed by first using the `ClassSaver`'s namespace and then create a new instance of class `ClassSerializer`. You can use the `new()` keyword for creating the new instance.

### Example

In this code snippet below, we initialize `ClassSerializer` upon initializing example class `DemoClass`:

```csharp
using ClassSaver;

public class DemoClass
{
    private ClassSerializer _serializerInstance;

    public DemoClass()
    {
        _serializerInstance = new ClassSerializer();
    }
}
```

## Available methods

`ClassSerializer` provides the following methods for serializing:

| Method | Description |
| -- | -- |
| `void Serialize<T>(T desiredObj, Stream dataStream, CacheMode cacheMode = CacheMode.None)` |  This will serialize the object `desiredObj` with the declared type `T` to the stream `dataStream`, with the serializing cache mode `cacheMode`. |
| `void Serialize(object desiredObj, Stream dataStream, CacheMode cacheMode = CacheMode.None)`  | Similar to the above method, but without the need of specifying the type `T`.     |

For a list of available cache modes, click [here](https://github.com/nglammm/ClassSaver/wiki/5-%E2%80%90-Glossary#cachemode).

## Serialize

> [!WARNING]
> If a field/property has an unsupported data type ([supported datatype list](https://github.com/nglammm/ClassSaver/wiki/4-%E2%80%90-Glossary#classsavers-supported-datatypes)) (excluding classes/structs definitions), the serializer would throw an error.

In a class/struct, the serializer will serialize:
- public fields/properties,
- all fields/properties with attribute `[ForceSerialize]`.

If you **don't want a field/property from being serialized** by the serializer, use the `[DoNotSerialize]` attribute.

The serializer also **does not serialize fields/properties** that has a `null` value, **even with the `[ForceSerialize]` attribute**.

### Example

Given example code snippet for class `A`:

```csharp
using ClassSaver;

public class A
{
    [ForceSerialize]
    private string serializedField = "serialized";

    [DoNotSerialize]
    public string discardedField = "not serialized";

    [ForceSerialize]
    public object? nullField = null;
}
```

When you serialize an instance of this class `A`, the private field `serializedField` will be serialized and the public field `discardedField` and as well as `nullField` is discarded and not serialized by the serializer.

