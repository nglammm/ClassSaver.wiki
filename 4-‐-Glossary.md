## Features

This section contains the features glossary.


### CacheMode

Here is the list of all the available cache modes:

| Mode | Description |
| --- | --- |
| `CacheMode.None` | No Caching applied. |
| `CacheMode.Keyword` | Caches all the repetitive type names and as well as fields/properties names. It first make a map with those strings and then map then with an appropriate value that represents those data strings. |


### ClassSaver's primitive datatype

All the types that ClassSaver considered as *primitive*:

| Type name | Full name |
| --- | :---: |
| `bool` | `System.Boolean` |
| `byte` | `System.Byte` |
| `sbyte` | `System.SByte` |
| `char` | `System.Char` |
| `short` | `System.Int16` |
| `ushort` | `System.UInt16` |
| `int` | `System.Int32` |
| `uint` | `System.UInt32` |
| `float` | `System.Single` |
| `long` | `System.Int64` |
| `ulong` | `System.UInt64` |
| `double` | `System.Double` |
| `decimal` | `System.Decimal` |
| `string` | `System.String` |
| `ISerializable` | `ClassSaver.ISerializable` |


### ClassSaver's supported datatypes

ClassSaver supports serializing those data structures:

| Type name | Full name |
| --- | :---: |
| `bool` | `System.Boolean` |
| `byte` | `System.Byte` |
| `sbyte` | `System.SByte` |
| `char` | `System.Char` |
| `short` | `System.Int16` |
| `ushort` | `System.UInt16` |
| `int` | `System.Int32` |
| `uint` | `System.UInt32` |
| `float` | `System.Single` |
| `long` | `System.Int64` |
| `ulong` | `System.UInt64` |
| `double` | `System.Double` |
| `decimal` | `System.Decimal` |
| `string` | `System.String` |
| `ISerializable` | `ClassSaver.ISerializable` (interface) |

For `ICollection`s, ClassSaver also supports the following interfaces:

| Interface name | Full name |
| --- | :---: |
| `IList` | `System.Collections.IList` |
| `IDictionary` | `System.Collections.IDictionary` |