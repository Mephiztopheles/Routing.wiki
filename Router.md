The Router is the main class, which is considered to be a singleton in your app. Nevertheless several ways exist to have multiple routers with different namespaces in the same api.   
It takes as parameters a string which represents the base url of your backend / api and an [AccessProvider](https://github.com/Mephiztopheles/Routing/wiki/AccessProvider).  

The Router provides methods for every http-method, so you can easily add named methods for every route:
```php
$router->get(...$args);
$router->post(...$args);
```

To give you the full control, all of the methods will call a method called `add`, which is also public, so if any http-method is missing, you can use the `add`-function. Don't forget to allow a method, if you use the `add`-function.  


If you are using Autoloading (which you can see, if you passes a String as second parameter when adding a route, to specify the [Controller](https://github.com/Mephiztopheles/Routing/wiki/Controller) and the method), you should also have a look on the method `setControllerNamespace`, which allows you to define a namespace which will be treated as prefix for every Controller.

If you don't want to use a [Controller](https://github.com/Mephiztopheles/Routing/wiki/Controller)-system, you can pass simple closures to the route-creation, which will be called instead of loading a [Controller](https://github.com/Mephiztopheles/Routing/wiki/Controller). Of course, those closures will get the same parameters as the [Controller](https://github.com/Mephiztopheles/Routing/wiki/Controller)-methods.

The Router will start resolving the called route when the Router gets destructed, so it will be the last thing, your php script will do. So you are able to define all the things you need, before any route gets called.