Phancy provides a Response object. This object is passed to endpoint callbacks and filters.

## Methods
The Phancy Response provides a handful of methods with a fluent interface.

`setHeader(string $key, string|array $value)`
Set the response header named `$key` with `$value`.

`setHeaders(array $headers)`
Set multiple response headers. `$headers` must be an array of key/value pairs.

`setData(mixed $data)`
Set the response data with `$data`.

`setStatusCode(int $code)`
Set the response HTTP status code with `$code`.

`send(Serializer $serializer)`
Set the response headers and data, with data serialized by `$serializer`.

## Example

    $response->setHeader('Content-Type', 'application/json')
             ->setHeaders([
                  'X-Api' => 'phancy'
                  'X-Api-Version' => '1.0.0'
               ])
             ->setData([
                  'response' => 'data'
               ])
             ->setStatusCode(200)
             ->send();
