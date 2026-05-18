# Initialize

> [!WARNING]
> You must declare the allowed types on initialize so that the parser knows if the types assembly names it received is correct or not to prevent any hacks such as code injection or data corrupting. Those types should match all the types you passed in the `ClassSerializer`.

There are 2 ways to initialise a `ClassParser`, which is stated below.

## Initialize via types

This is the most straight-forward way. You can pass in all the types you need for the parameter (stored as an array).

### Example

For example, we serialized class `A` and inside class `A` there is a field containing data for struct `B`:

```csharp
public struct B
{
    public int x = 5;
    public int y = 6;
}

public class A
{
    public B structB = new();
}
```

So the required types that we need is (stored inside `allowedTypes` array):

```csharp
Type[] allowedTypes = [
    typeof(A),
    typeof(B)
]
```

It is recommended to hardcode those allowed types in your application.

So when we initialise `ClassParser` we would pass in the array `allowedTypes`:

```csharp
ClassParser parser = new ClassParser(allowedTypes);
```

## Initialize via strings of assembly qualified names

You can also pass in a string array of assembly qualified names of your desired types, although it is preffered to use method [initialize via types](#initialize-via-types) as it provides better readability to your code.

> [!WARNING]
> This method will **not** validate if your passed in strings is a valid assembly qualified name or not.

### Example

For example we have a class `A` and struct `B` and those two objects are serialized:

```csharp
public struct B
{
    public int x = 6;
    public int y = 7;
}

public class A
{
    public B structB;
}
```

So we have an array of strings for those types (stored in `allowedTypesAssemblyNames`):

```csharp
string[] allowedTypesAssemblyNames = [
    "Test.A, Test, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null",
    "Test.B, Test, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null"
]
```

It is recommended to hardcode those allowed types in your application.

So when we initialise `ClassParser` we would pass in the array `allowedTypesAssemblyNames`:

```csharp
ClassParser parser = new ClassParser(allowedTypesAssemblyNames);
```

# Features

## Available methods

`ClassParser` provides the following methods for parsing:

| Method | Description |
| -- | -- |
| `T Parse<T>(Stream stream)` | Parses the data stream `stream` and then creates a new instance of T when done. |
| `object Parse(Stream stream)` | Similar to `T Parse<T>(Stream stream)`, but without the need to specify type `T`.
| `void ParseTo<T>(T obj, Stream stream)` | Parses the data stream `stream` but instead of creating a new instance `T` it modifies the existing `obj` in-place instead.
| `void ParseTo(object obj, Stream stream)` | Similar to `void ParseTo<T>(T obj, Stream stream)`, but without the need to specify type `T`.

> [!TIP]
> Running `ParseTo()` with the data as a struct is equivalent to running `Parse()`.

## `[DoNotOverride]` Attribute

**Namespace:** `ClassSaver.Parser.ParseTo`

> [!NOTE]
> This attribute is only evaluated when using the `ParseTo()` method. It has no effect when parsing a class or struct using `Parse()`.

The `[DoNotOverride]` attribute conditionally prevents a field or property from being overwritten during the parsing process. It targets a validation method within the same class that returns a `bool` to determine whether the incoming value should be applied.

The attribute accepts a single `string` parameter, which must match the **name of the validation method** responsible for the check.

---

### Example

Consider the following implementation for class `A`:

```csharp
using ClassSaver;
using ClassSaver.Parser.ParseTo;

public class A
{
    // Links the field to the validation method via its name
    [DoNotOverride(nameof(CanChangeX))]
    public int x = 5;

    // Validation method: returns true if the new value is allowed to overwrite the current one
    private bool CanChangeX(object newX)
    {
        if (newX is not int intVal) return false;
        return intVal >= 0 && intVal <= 3;
    }
}
```

Based on the `CanChangeX` logic, the incoming parsed value will only overwrite the existing field if it is an integer between `0` and `3` (inclusive). Otherwise, the overwrite is blocked, and the field retains its current value.

#### **Execution Flow**

Assume we have an instance of class `A` (`aInstance`) where `x` is currently set to `1`. We also have a data stream where the parsed value for `x` is `5`.

When `x = 1`: Calling `ParseTo()` attempts to bring in the stream value (`5`). Because `5` fails the `CanChangeX` validation (it is not between `0` and `3`), the overwrite is blocked. `aInstance.x` remains `1`.

When `x = 6`: Calling `ParseTo()` attempts to bring in the stream value (`5`). Because `5` fails validation, the overwrite is blocked. `aInstance.x` remains `6`.


Here is how this behaves in practice:
```csharp
// Assume 'stream' contains data where A.x = 5

// Case 1: Current value is 1. Incoming value 5 is rejected by validation.
aInstance.x = 1;
parser.ParseTo(aInstance, stream); 
// Result: aInstance.x is still 1

// Case 2: Current value is 6. Incoming value 5 is rejected by validation.
aInstance.x = 6;
parser.ParseTo(aInstance, stream); 
// Result: aInstance.x is still 6
```