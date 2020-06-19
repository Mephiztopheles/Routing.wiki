Every Route has the option to allow and deny objects, which are carried by the [Route](https://github.com/Mephiztopheles/Routing/wiki/Routes) and passed when the AccessProvider checks if the [Route](https://github.com/Mephiztopheles/Routing/wiki/Routes) should be accessed or not. I didn't want to shrink your power down, so you can add every object, you want to. I use it to add the names of my roles, i want the user to have or not to have.

When creating a [Route](https://github.com/Mephiztopheles/Routing/wiki/Routes), you get a `RouteBuilder`, which allows you to define `allow` or `deny` for this [Route](https://github.com/Mephiztopheles/Routing/wiki/Routes).  
For example you have a [Route](https://github.com/Mephiztopheles/Routing/wiki/Routes) like `/users/list`, which only an administrator should have access to.  
So you can add `->allow( "ADMIN" );` to your route-creating and the user needs to have the role with the name `ADMIN`.

The `RouteBuilder` allows varargs in every method, so you can add multiple items in one call:

```php
$router->add( "/projects/save", "ProjectController@save" )->allow( "ADMIN", "CLIENT_MANAGEMENT" )->allowMethod( "post", "put" );
```

If you go further on this page, you will see, how to check if the user has this role, you specified.


You can also add a deny to don't allow a user with a specific right, to access this page. Depending on your logic from the AccessProvider, you can use both ways in one route.


If you don't want any permissions on your api, you can create an "empty" AccessProvider, which should look like this:
```php
class AccessProvider extends AbstractAccessProvider {

    /**
     * @param Route $route
     *
     * @return bool
     */
    public function check ( Route $route ) {
        return true;
    }
}
```



## Example AccessProvider
As i use in some web apps Laravels database-system, this example includes a User, which has a relationship to Role, which has a name, so i can compare the names of the object, which i allowed or denied with any role which is attached to the user

```php
class AccessProvider extends AbstractAccessProvider {

    /**
     * @param Route $route
     *
     * @return bool
     */
    public function check( Route $route ) {

        $denied = $route->getDenied();
        $allowed = $route->getAllowed();

        if ( !count( $allowed ) && !count( $denied ) )
            return true;

        if ( !isset( $_SESSION[ "user_id" ] ) )
            return false;

        $user = User::find( $_SESSION[ "user_id" ] );

        foreach ( $denied as $secure )
            foreach ( $user->roles as $role )
                if ( $secure === $role->name )
                    return false;

        if ( !count( $allowed ) )
            return true;

        foreach ( $allowed as $secure )
            foreach ( $user->roles as $role )
                if ( $secure === $role->name )
                    return true;

        return false;
    }
}
```