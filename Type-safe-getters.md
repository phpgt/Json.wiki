The `JsonObjectBuilder` will always return an instance of `JsonObject`, as long as the JSON string is well formatted.

`JsonObject` is an abstract type that represents any type of data that can be stored in JSON. All sub-types of `JsonObject` implement the `TypeSafeGetter` interface, which expose the following functions:

+ `get(string $name)` - returns a `mixed` value
+ `getString(string $name)` - returns a `string`
+ `getInt(string $name)` - returns an `int`
+ `getFloat(string $name)` - returns a `float`
+ `getBool(string $name)` - returns a `bool`
+ `getDateTime(string $name)` - returns a `DateTimeInterface`

// TODO