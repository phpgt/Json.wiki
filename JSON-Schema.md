Validating JSON data against a schema ensures that the structure and types of the data match predefined expectations. This helps catch errors early, enforce consistency, and maintain data integrity when handling JSON-based APIs.

The `Validator` class provides schema validation for any `JsonObject`. It checks JSON data against a provided JSON Schema and returns a `ValidationResult` of either an instance of `ValidationSuccess` or `ValidationError`.

## Validating a JSON Object

To validate a `JsonObject`, instantiate a `Validator` with a schema and call `validate()` with the JSON data:

```php
use Gt\Json\JsonObjectBuilder;
use Gt\Json\Schema\Validator;

$builder = new JsonObjectBuilder();
$json = $builder->fromFile("example.json");
$schema = $builder->fromFile("schema.json");

$validator = new Validator($schema);
$result = $validator->validate($json);

if ($result instanceof ValidationSuccess) {
	echo "JSON is valid!";
}
else {
	echo "Validation failed:\n";
	print_r($result->getErrorList());
}
```

## Validation Results

- **`ValidationSuccess`**: Returned when the JSON data conforms to the schema.
- **`ValidationError`**: Contains an error list explaining why the JSON does not match the schema.

### Example Validation Error Output

// TODO: Make code examples of these: 

```php
Validation failed:
Array
(
	[/name] => The property 'name' is required
	[/age] => The property 'age' should be an integer
)
```

## Why Use JSON Schema Validation?
- **Early error detection** – Prevents malformed data from being processed.
- **Automatic enforcement** – Ensures JSON adheres to a predefined structure.
- **Improved maintainability** – Clearly defines expected data formats.

Next: [[Working with JSON Objects]]

