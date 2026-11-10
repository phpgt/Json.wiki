`JSONObjectBuilder` always returns a `JSONObject`, but the concrete type depends on the JSON value at the root.

## `JSONKvpObject`

If the root value is a JSON object, the result is a `JSONKvpObject`.

```php
$json = $builder->fromJsonString('{"id": 42, "name": "Ada"}');

echo $json->getInt("id"), PHP_EOL;
echo $json->getString("name"), PHP_EOL;
```

`JSONKvpObject` extends the underlying `DataObject`, so it also supports:

- `get()`
- `getString()`
- `getInt()`
- `getFloat()`
- `getBool()`
- `getDateTime()`
- `getArray()`
- `getInstance()`
- `contains()`
- `typeof()`
- `asArray()`
- `asObject()`

Because the object is immutable, methods such as `with()` return a cloned object rather than modifying the current one.

## `JSONPrimitive`

If the root value is not a JSON object, the builder returns one of the primitive subtypes:

- `JSONStringPrimitive`
- `JSONIntPrimitive`
- `JSONFloatPrimitive`
- `JSONBoolPrimitive`
- `JSONNullPrimitive`
- `JSONArrayPrimitive`

Each of these exposes `getPrimitiveValue()`.

```php
$json = $builder->fromJsonString('"hello"');
echo $json->getPrimitiveValue();
```

## Arrays

Arrays appear in two slightly different ways:

- if the root JSON value is an indexed array, the result is `JSONArrayPrimitive`
- if an array sits inside a `JSONKvpObject`, read it with `getArray()`

```php
$json = $builder->fromJsonString('{"tags":["php","json"]}');
print_r($json->getArray("tags", "string"));
```

Root arrays support `count()` and `foreach` directly:

```php
$people = $builder->fromJsonString('[{"name":"Ada"},{"name":"Grace"}]');

echo count($people); // 2
foreach($people as $index => $person) {
	echo $index, ": ", $person->getString("name"), PHP_EOL;
}
```

`JSONArrayPrimitive` implements `Countable` and `IteratorAggregate`. Each loop has its own iterator, so repeated and nested loops are independent. Keys and values are preserved, including `null` and `false`; counting only counts the top-level items.

An empty root `[]` remains a `JSONArrayPrimitive`, has a count of zero and iterates over no items. Iterating does not change the JSON value or its serialisation. `withPrimitiveValue()` returns a new object, leaving existing objects and iterators unchanged.

Passing the optional second argument to `getArray()` lets us enforce a type for every item in the array.

```php
$json = $builder->fromJsonString('{"ids":[10521,21042,999991]}');
$ids = $json->getArray("ids", "int");
```

If an item does not match the requested type, PHP throws a `TypeError`.

## Iterating objects

`JSONKvpObject` implements `Iterator`, so we can loop over its keys and values.

```php
foreach($json as $key => $value) {
	echo $key, ": ", json_encode($value), PHP_EOL;
}
```

## Converting back to JSON

Every `JSONObject` can be:

- cast to a string, which returns JSON text
- passed to `json_encode()`
- converted to arrays with `asArray()`
- converted to `stdClass` style objects with `asObject()`

```php
echo (string)$json;
echo json_encode($json);
```

If you want more background on immutability and the shared getter API, the fuller explanation lives in the [PHP.GT/DataObject documentation](https://www.php.gt/dataobject).

---

Next, read [[JSONDocument]] to see how this package can be used to build JSON output as well as read it.
