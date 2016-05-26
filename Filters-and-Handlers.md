Phancy provides filters and handlers for easily managing the request lifecyles and sharing common code across multiple resources.

## Filters
Phancy provides two filters: *before* and *after*.

### Before Filter
The before filter runs before a resource is called. The before filter should be a `callable` and will be passed the Phancy Request and Response object.

If the before filter returns a Response object, this will be sent immediately. Otherwise, the next before filter is called.

### After Filter
The after filter runs after the endpoint has been called, but before the response is sent. The after filter should be a `callable` and will be passed the Phancy Request and Response object.

## Error Handler
Phancy also allows you to register an error handler. If used, any exception throw while processing the filters or endpoint will be caught and passed to your custom error handler. The error handler should be a `callable` and will be passed the exception.
