# JSON Schema Validators Demo

A simple HTML demo that validates JSON documents against a schema-like set of rules.

## Features

- Validates required fields: `name`, `age`, `email`
- Enforces numeric bounds: `age` must be an integer between `0` and `120`
- Checks data types for fields
- Verifies email format with a regex pattern
- Includes manual validation and automated invalid-document tests

## Files

- `index.html` — the demo page containing the schema, validation logic, and test runner

## Usage

1. Open `index.html` in your browser.
2. Enter JSON in the text area.
3. Click **Validate** to check the document.
4. Click **Run All Tests** to run built-in invalid-document test cases.

## Example JSON

```json
{
  "name": "John Doe",
  "age": 30,
  "email": "john@example.com"
}
```

## Notes

- This demo uses custom JavaScript validation logic instead of an external schema library.
- Invalid documents will show specific error messages for missing fields, wrong types, or bad values.