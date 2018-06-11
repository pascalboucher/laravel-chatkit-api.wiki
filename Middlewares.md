## Add custom Middlewares

> This is an optional feature

You can add an array of middlewares to the Guzzle Handler Stack. Here is an example for logging a request:

```
Chatkit::setMiddlewares([
    \GuzzleHttp\Middleware::log(
        Log::getMonolog(),
        new \GuzzleHttp\MessageFormatter('{method} {uri} HTTP/{version} {req_body}')
    )
]);
```