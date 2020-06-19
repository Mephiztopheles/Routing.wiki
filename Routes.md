You define routes in your api to response to a specific path.

The `Router` needs as first parameter the root path of your api.
There are different ways to handle this. TO get a deeper look into the ideas of how the .htaccess file should look like, go to [htaccess section](https://github.com/Mephiztopheles/Routing/wiki/.htaccess)

The routes expects to be able to load classes, if you use the autoload-function of the router. So be sure to add autoload function like composer provides. Otherwise you can directly pass `closures` instead of Class name and method.

If you use composer, i added a method to set the namespace of your controllers, which you want to load. Since you can't have multiple namespaces in the router, i would suggest, that you create all your controllers in the same folder. You could add the namespace for every controller to get the power back to have your controllers in different places.

```php
$router->setControllerNamespace( "Mephiztopheles\\app\\Controller" );
```

If you didn't know, you can tell composer to add your own namespaces to the autoloader:
```json
{
  "autoload": {
    "psr-4": {
      "Mephiztopheles\\app\\": "src/"
    }
  }
}
```

# HTML5-mode
```php
$router = new Router( "/api", new AccessProvider() );
$router->get( "/login", "AuthController@login" );
```
For now you can ignore the [AccessProvider](https://github.com/Mephiztopheles/Routing/wiki/AccessProvider). But you need to define it. Otherwise the router does not know if he is allowed to navigate to the route.

This will configure the router to load the class AuthController, construct it and call the method which is provided after the @ sign
Every method is provided as own method of the router, so you can also add put, options and atch, if you want to.  

```php
$router->post( "/user/<#id>", "UserController@save" );
$router->get( "/user/<#id>", "UserController@get" ); // Exception

$router->delete( "/logout", "AuthController@logout" )->allowMethod( "post" )->denyMethod( "post" );
```
Since every method returns a RouteBuilder, you can change settings on each route after registering.  

As you can see, i added a specific url twice. The router won't allow that. so be sure to have just one route per url.  
You should also have noticed, that i added a variable to the route. You can identify that by the angle brackets and the text between.
Which variables you can add, you can check [here](https://github.com/Mephiztopheles/Routing/wiki/URL-parameters)  
The variables are added to the call like they are defined in the route. Example: `/user/<#userId>/role/<#roleId>`

## Hash-mode
To be fair, the only thing, that you have to change is the root url:

```php
$router = new Router( "", new AccessProvider() );
```