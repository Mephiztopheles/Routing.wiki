The response allows you to control the answer from your api.  
it contains several methods which are used as shortcuts to set a specific status in the header:

* ok
* created
* unauthorized
* notFound

With the method `status`, you can set your own code and the message, as you want.  
The response provides also some basic methods to handle the payload from your answer.  
You can add any parsable object as json with calling the method `json( $content = null )`. You can also use this method, to define the response as json in UTF-8.  
You can add any text/hhtml with calling the method `text( $content = null )`. Same here, you can use this method to define the Content-Type to be text/html in UTF-8
If you want to provide a file as download, you can do so, by calling the method `download( $content, $fileName = "" )`

As the response is handled by the [Router](https://github.com/Mephiztopheles/Routing/wiki/Router), you should never call the method `send` since you would create duplicate output!