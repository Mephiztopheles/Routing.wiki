Any class can be used as a controller, so you don't need to implement any interface. You just need to make sure, that the method exists, you want to call from your [route](https://github.com/Mephiztopheles/Routing/wiki/Routes).

every method will get passed a [Request](https://github.com/Mephiztopheles/Routing/wiki/Request), a [Response](https://github.com/Mephiztopheles/Routing/wiki/Response) and the [parameters](https://github.com/Mephiztopheles/Routing/wiki/URL-parameters) from the defined url.

An implementation of a get-method could look like this:
```php
public function get ( Request $request, Response $response, int $id ) {
    // find by id
}
```

The returned value is examined by the [Router](https://github.com/Mephiztopheles/Routing/wiki/Router), if it is a [Response](https://github.com/Mephiztopheles/Routing/wiki/Response) or not. If not, it will treat the returned value automatically as json