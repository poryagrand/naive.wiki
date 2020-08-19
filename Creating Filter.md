filters are middle functions that do pre checks and filtering of input data in routes and also in model columns.

as mentioned , filters are two categories. the route method inputs filters and the model columns data in/out filtering.

to learn more about modeling in `naive` , read [Modeling](modeling).

## Filter Files Structure
all filters , route or models , must be stored in `\App\Filter`; with the extension `.filter.php`
they will be loaded automatically.

# Route Filtering
in routing , you can define methods for your router. like `URL params` , `GET` , `POST` and etc.
each of them can accept some parameters as argument inputs. 
filters are checking the inputs and also change them when needed to protect data proccessing , without being worry about the input data for security reasons.

to define a filter for routers , you can use `Route::filter` that has two arguments. first one is the name of filter and the second one is the filter handller.
```php
use System\Controller\Route;

Route::filter("example.email",function($value){
    if( filter_var($value, FILTER_VALIDATE_EMAIL) ){
        return $value;
    }
    return null;
});

```

filters also can tell the router to not continue the proccess because of some errors in input that force router to run error handller of the router.

to do this you need just return the `Route::NotValid`.
```php
use System\Controller\Route;

Route::filter("example.user",function($id){
    if( myExampleUserCheck($id) ){
        return myExampleGetUserData($id);
    }
    return Route::NotValid;
});

```


# Database Model Filtering
the model filters are somehow like route filters. but has some differences too.
these filters just can be used inside a model difinition, in column `cast`.
afcourse the `cast` also can accepts `int`,`integer`,`bool` or `boolean`,`float`,`double`,`real`,`string`,`binary`,`array`,`object`.

these filters and types can be used in both write data and read data .

    ⚠️ using internal types except number types and string are not recommended. it's better to use custom filters.

to define a model filter you can use the function `Base::filter` that accepts two arguments. the first is filter name and the second one is the filter handller.

the handller also accepts 6 arguments. in order:
- value (mix)
- is function called to update the field in db? (bool)
- is function called to retrive the value from column? (bool)
- is function called to set new value in column? (bool)
- is column already modified? (bool)
- is this function call the initial call to set first value from db? (bool)

these boolean values are exist to make the data filtering more reliable.

```php
use System\Database\Model\Base;
use System\Security\Crypt;

Base::filter("example.password",function(
         $value,
    bool $isUpdate,
    bool $isGet,
    bool $isSet,
    bool $isModified,
    bool $isInit
){

    if( !is_string($value) ){
        return Base::NoChange;
    }

    if( $isSet && !$isInit ){
        if(!is_string($value)){
            return Base::NoChange;
        }
        elseif (strlen($value) < 8) {
            return Base::NoChange;
        }
        elseif(!preg_match("/[0-9]+/",$value)) {
            return Base::NoChange;
        }
        elseif(!preg_match("/[A-Z]+/",$value)) {
            return Base::NoChange;
        }
        elseif(!preg_match("/[a-z]+/",$value)) {
            return Base::NoChange;
        }
        return Crypt::password($value);
    }
    
    return $value;
});
```
in the above example, you can see that a password filter is created. it checks the password strength in just setting value that is not for initial load data from database. 

    ℹ️ the `Base::NoChange` tells the model to not change the value and keep the previous value;
    also  not to trigger the `modified` flag.