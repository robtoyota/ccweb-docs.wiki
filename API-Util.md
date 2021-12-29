The `API` utility class is how the website makes calls to the API to retrieve data. It contains methods for making HTTP calls (eg `.get()`), and contains the API response, as well as the metadata about the call, such as the HTTP status returned. The data in the call response is a JSON dict, which needs to be parsed into an [[Entity]], using the entity's [[populate_from_api_response|Populate From API Response]] **class method**.

# Executing API calls
The API util has methods for making different HTTP request types, all of which an identical function signature, described below. These functions are named `post()`, `get()`, `patch()`, `put()`, and `delete()`.

### Target
The first parameter is the name of the API's target resource endpoint. Typically the endpoint is the snake case of the entity class name. For example `OrderItem` has an API endpoint of `order_item`.

### Passing Data
You can use the `args` parameter to pass a dict of data to pass to the API with the request. Often the args passed are the `id` of the entity being requested, or the [[api_repr()|API Repr]] of an entity being posted or patched.

### Logging In
If the API call requires login credentials, set the `send_login` parameter to True, and the API call will automatically send the `login_id` and `login_token` stored in the session, from when the user logged into the website.

# Handling the response
The function that executes the API call (eg get()) will return an instance of `API` populated with the response. The JSON dict response from the API is stored in the `data` property, but if the API encounters an exception, it will also return an `error` property with the exception name, and a `message` string with the description.

### Populating an entity with the response
Entity classes inherit a method named `build_from_api_response()`, where you can pass the response `data` property in order to get a populated instance of an entity.

```python
response = API.get('Item', args={'id': 1})
item = Item.build_from_api_respoonse(response.data)

print(item.name)
```

### Handling errors
TBD. Use the response's http_status, or error/message properties. Also check for an error key in the response data.
