# EatUp API:
Custom API REST to interact with all the services in a standard, unified way.

**Note**: See the [API legend](#api-legend) section for a description of the symbols used in this document.

# V1:

## Product:
### `GET` `/v1/products`
Returns the list of products.

##### `...&category=XXXXXX...`
**Filters** the products by the specified category. Can be used multiple times.

##### `...&allergy=XXXXXX...`
Returns the products that **do not** contain the specified allergy. Can be used multiple times.

## Session:

### `GET` `/v1/sessions`
Returns all the sessions.

#### `...&in_progress=boolean...`
**Filters** the sessions by the specified in_progress value.
The value must be `true` or `false`.

#### `...&table_id=XXXXXX...`
**Filters** the sessions by the specified table id.

### `GET` `/v1/session_id/:simple_id`
Returns the session id of the specified simple id.

### `POST` `/v1/sessions/:table_id`
Creates a new session and returns the session id.

### `PATCH` `/v1/sessions/:session_id/end`
Ends the session of the current in_progress session.

## Orders:

### `GET` `/v1/orders/:session_id`
Obtains all the orders of the specified session and generates the total bill.

### `POST` `/v1/orders/:session_id`
Creates a new order for the specified session.


# API Legend:
There are some symbols used in this document to describe that those places should be filled with the corresponding value. The symbols are:
- `:session_id`: The id of the session.
- `:table_id`: The id of the table.
- `boolean`: A boolean value. It must be `true` or `false`.
- `XXXXXX`, `YYYYYY`, `ZZZZZZ`: Generic-different from each other values.
- `...`: More parameters can be added to the request.