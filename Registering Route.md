controllers are important parts of the project. the route and its proccessor is in it. on each request system will match your request url and method with these routes, if one is mached then the request will send to the route, sent parameters will be filtered by definitions and then will send to route middlewares. middlewares can also authorize the request and if it is not, can shows forbidden to users.
controllers can also accept additional options via `attach` method.
attaches are data can be accessible from middlewares, proccessor, its view and also in the root of application.

# Register Route
a route is a path that represents the access url path. this path accepts some arguments pattern as `GET` parameters.

this example is a simple route with no parameter argument:
```
/dashboard/users/add
```

this route can be accessable within `GET` and/or `POST`.

now to create dynamic path in `GET` method , we can use parameters argument pattern in route:
```
/dashboard/users/{example.number | id}/edit
```

in above example, `{example.number | id}` is a parameter argument , the pattern is `{[filter name] | [parameter name]}`. `filter name` is the name of filter function that is created in `Filter` folder and the `parameter name` is a name to access this data inside route proccessor that is splited by `|` .

now to register a route we use `Register` method inside namespace `System\Controller\Route` :

```php
use System\Controller\Route;

Route::register("/dashboard/users/{example.number | id}/edit");
```

# Route Methods
the route in first of registration has no method , so it is not accessable from outside. to do that , there are methods under registered route like `post()` , `get()` , `put()` , `delete()` , `patch()` , `copy()` , `options()` , `link()` , `unlink()` , `purge()` , `lock()` , `unlock()` , `propfind()` and `view()`, to make the route available in thease methods.

for example, creating `PUT` route to register new user:
```php
use System\Controller\Route;

Route::register("/dashboard/users/add")
    ->put([
        "name"=>"example.string",
        "email"=>"example.email"
    ]);
```

In addition to the above methods, there is other method that handle file uploading in `POST` method.

```php
use System\Controller\Route;

Route::register("/dashboard/users/upload")
    ->post([])
    ->file([
        "image"=>"example.file"
    ])
```

All these functions of methods accepts array that contains keys as parameter name and a value as parameter filter.

> for more information about creating filter , go to [`Creating Filter`](creating-filter) page

# Route Middlewares
middlewares are functions that are called between receiving request and processing request. they can authenticate request or do some preprocessing on data and etc.

middlewares accept arguments too. but it is not as usual. 

this example is the simple middleware without arguments that authenticate the logged in users to have required permissions :
```php
use System\Controller\Route;

Route::register("/dashboard/users/{example.number | id}/edit")
    ->get([])
    ->middleware([
        "example.authenticate"
    ]);
```

but they can have arguments, for example the example below is to authenticate users that has role `admin` or `editor`. so the first element will be the name of middlewares and the rest is for its arguments :
```php
use System\Controller\Route;

Route::register("/dashboard/users/{example.number | id}/edit")
    ->get([])
    ->middleware([
        ["example.authenticate",
            "admin","editor"
        ]
    ]);
```
> for more information about creating middleware , go to [`Creating Middleware`](creating-middleware) page

# Route Attaches
the attaches are used in situations that wants to define every route custom value to use in other section like views or whole application.

attaches are also accessable from middlewares .

the `api` and `noconsole` are default attaches. both of them will disable the console log output. 

```php
use System\Controller\Route;

Route::register("/dashboard/users/{example.number | id}/edit")
    ->get([])
    ->attach("permition",["admin","editor"])
    ->middleware([
        "example.authenticate"
    ]);
```

in the above example, the authentication middleware can use the `permition` to check the user permitions.

# Route Error Handling
there are multiple types of errors in routing. `UrlParams` , `MethodParams` , `MiddleWare` , `Method` and `Others`. 
* UrParams : error in parameters filter that mentioned in route path
* MethodParams : error in parameters filter that mentioned in method functions like `post()` , `get()`  and etc
* MiddleWare : error in one of middlewares of route
* Method : if route doesnt have the request method
* Others : the other errors that occurs in root processes

```php
use System\Controller\Route;
use System\Controller\Request;
use System\Controller\Response;

Route::register("/dashboard/users/add")
    ->put([
        "name"=>"example.string",
        "email"=>"example.email"
    ])
    ->onError(Route::UrlParams , function($type){
        echo "Url Params Error";
    })
    ->onError(Route::MethodParams , function($type , $method , $key , $val){
        if( $key == "email" ){
            echo "the email ($val) is not valid";
        }
        else{
            echo "name is not correct";
        }
    })
    ->onError(Route::Method , function($type){
        echo "Method Not Exist";
    })
    ->onError(Route::MiddleWare , function(
        $type, 
        Request $req, 
        Response $res, 
        array $mid
    ){
        return $res->json("Error");
    })
    ->onError(Route::Others , function(
        $type, 
        Request $req, 
        Response $res, 
        \Throwable $er
    ){
        return $res->json("Error");
    });
```

or can use multiple error types together

```php
use System\Controller\Route;
use System\Controller\Request;
use System\Controller\Response;

Route::register("/dashboard/users/add")
    ->put([
        "name"=>"example.string",
        "email"=>"example.email"
    ])
    ->onError(Route::MiddleWare | Route::Others , function(
        $type, 
        Request $req, 
        Response $res, 
        $errOrMid
    ){
        if( $type === Route::MiddleWare ){
            $res->json("Middleware Error");
        }
        else{
            $res->json( $errOrMid->getMessage() );
        }
    });
```

> if no error handler inserted, then the function will redirect to `403 Forbiden` page

# Route Body
this is the main section of the route. this function will handle the request proccessing and shows users a data.

for do this, use function `handle()` that accepts a callback function. the function arguments are the `Request`, `Response` and the middleware's resaults.

```php
use System\Controller\Route;
use System\Controller\Request;
use System\Controller\Response;

Route::register("/dashboard/users/add")
    ->put([
        "name"=>"example.string",
        "email"=>"example.email"
    ])
    ->middleware([
        "example.auth",
        ["checkip.forbid",
            "xcountry"
        ]
    ])
    ->onError(Route::MiddleWare | Route::Others , function(
        $type, 
        Request $req, 
        Response $res, 
        $errOrMid
    ){
        if( $type === Route::MiddleWare ){
            $res->json("Middleware Error");
        }
        else{
            $res->json( $errOrMid->getMessage() );
        }
    })
    ->handle(function(
        Request $req, 
        Response $res, 
        array $mid
    ){
        if( !$mid["example.auth"] ){
            return $res->raw("<h4>you are guest. please login first</h4>");
        }
        else{
            return $res->view();
        }
    });
```