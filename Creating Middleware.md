The middleware can be considered a middle layer that is responsible for authentication and preprocessing operations.
In this layer, you can send values ​​to the main processor or report an error to the router to redirect the user from the current process to error handler.

# Define A Middleware
to define a middleware you must create a file with `.middleware.php` extension in the route of `/App/MiddleWare`. 

as example below , you can use `Route::middleware` method to create your own middlewares.

the middleware handler's callback accepts 4 arguments. `Request` , `Response` , `Previous Middlewares` and the `Arguments` that has been passed to route's register.

```php
use System\Controller\Route;
use System\Controller\Response;
use System\Controller\Request;
use App\MyExamplePermition;

Route::middleWare("example.authenticate", function (
    Request   $req,
    Response  $res,
    array     $mid,
    array     $args = []
) {

    if( !isset($mid["example.checkToken"]) ){
        return Route::NotValid;
    }

    if( 
        count($args) > 0 &&
        MyExamplePermition::hasAccess(
            $args,
            $mid["example.checkToken"]
        ) 
    ){
        return MyExamplePermition::getUser();
    }

    return Route::NotValid;
});
```

the `Route::NotValid` , tells router that middleware is faild and router must handle it by error function of router.

# Assign Middleware To Router

to use a middleware in a route you can enter its name in `middleware` method of router.

    Note that the arrangement of middlewares are important. They will be evaluated from top to bottom.

```php
use System\Controller\Route;

Route::register("/Auth/Lock")
    ->post([])
    ->onError(Route::MiddleWare , function(
        $type, 
        Request $req, 
        Response $res, 
        array $mid
    ){
        return $res->json("Error");
    })
    ->middleware([
        "example.checkToken",
        ["example.authenticate",
            "admin","editor"
        ]
    ]);
```

in the example above, the middleware `example.checkToken` will call first, then the `example.authenticate` will call.

if each of middlewares returns `Route::NotValid` , the error event of `Route::MiddleWare` will be called.