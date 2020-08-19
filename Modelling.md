models are connections between code and databases. they will simplify working with data or adding or modifying them.

models are file with extension `.model.php` in `/App/Model` folder.

they contain two classes. a model class and a table schema class.

the model is an object that will be created when one or more data has been retrieved. basically they are database data but in code forms.

## Define Model
to define a model , you just need to create a class and use the `TableStructure` trait inside it.
it can also contains custom functions to be more extensible.
```php
class UsersModel{
    use TableStructure;

    private $id_;
    private $userName_;
    private $passWord_;

    public function hash(){
        return Crypt::hash($this->username . $this->id);
    }
}
```

as you see the model has 3 `private` properties and one `public` method . 

the 3 properties are the columns of the table. they must be private and end with an UnderLine (`_`).

the public method is a custom function to be used later in a controller or middleware. 


## Define Table Schema
table schema is child of `Base` class. it has `table name`, `table prefix name` , `default where query` , `model reference` , `database reference`, `engine name` , `table charset` , `columns definitions` and other `attributes` that wants to add in creating table. this class also can contains multiple functions. like dynamic databases. you can create table schema without `database reference` and then add server and its prefix table later. 

```php
class UsersTable extends Base{
    static protected $tableName  = "Users";
    static protected $instance   = UsersModel::class;
    static protected $engine     = "innoDB";
    // static protected $server     = DB::class;
    // static protected $prefix     = "v1_";
    static protected $charset    = "latin1";
    static protected $attributes = [
        "ROW_FORMAT"=>"COMPRESSED",
        "COLLATE"=>"latin1_general_ci"
    ];
    static protected $columns = [
        "id"=>[
            "attributes"=>[],
            "type"=>"BIGINT unsigned",
            "cast"=>"db.bigint",
            "isNull"=>false,
            "auto"=>true,
            "default"=>null,
            "primary"=>true,
            "unique"=>false
        ],
        "userName"=>[
            "attributes"=>[],
            "type"=>"varchar(20)",
            "cast"=>"db.username",
            "isNull"=>true,
            "auto"=>false,
            "default"=>"",
            "primary"=>false,
            "unique"=>true
        ],
        "passWord"=>[
            "attributes"=>[],
            "type"=>"varchar(70)",
            "cast"=>"db.password",
            "isNull"=>true,
            "auto"=>false,
            "default"=>"",
            "primary"=>false
        ],
    ];

    static protected $server;
    static protected $prefix;

    public static function setHost(
        \System\Database\Gate $db,
        string $prfx
    ){
        static::host($db);
        static::setPreFix($prfx);
    }
}
```

    the 'cast' is the filter name that is created in 'Database Model Filtering' section.

as you see there is a `setHost` function that is a custom function to set database and table prefix later , for example read a database username and password and create a connection dynamicly to connect to a dynamic database.


## Examples
there are some examples to fetch and update data with models.

### Insert Data
to insert a row inside table you have two way. use model or use `insert` function of table.
the diffrence is that creating with model filter data before inserting.

* Create With Model
```php
$user = UsersTable::create();
$user->userName = "David";
if( !$user->exist() ){
    $user->passWord = "12345678";
    $user->save();
}
```
Or
```php
$user = UsersTable::create();
$user->userName = "David";
$user->passWord = "12345678";
$user->saveIgnore();
```

* Create With `insert`
```php
UsersTable::insert([
    "userName"=>"David",
    "passWord"=>"12345678"
]);
```
Or
```php
UsersTable::insertIgnore([
    "userName"=>"David",
    "passWord"=>"12345678"
]);
```


### Select
you can select one row or multiple in model object or raw data in assoc array.

* Select With Model
```php
$user = UsersTable::create();
$user->userName = "David";
if( $user->exist() ){
    // first selected row fetched in model
    // Do Job
}
```

* Select single row (Model)
```php
$row = UsersTable::where([
    "userName"=>"David",
    "OR",
    "id"=>2
])->rowSelect();
```

* Select all rows (Model)
```php
$rows = UsersTable::where([
    "userName"=>"David",
    "OR",
    "id"=>2
])->select();
```


* Select rows by fetch (Model)
```php
$fetch = UsersTable::where([
    ["userName"=>"David"],
    "OR",
    [
        ["id"=>2],
        "OR",
        ["id"=>3]
    ]
])->row();

while($row = $fetch()) {
    // Do Job
    // you can convert model to assoc array by toArray() method
    $aRow = $row->toArray();
}
```


* Select all rows (Raw)
```php
$rows = UsersTable::where([
    "userName"=>"David",
    "OR",
    "id"=>2
])->rawSelectAll();
```


* Select rows by fetch (Raw)
```php
$fetch = UsersTable::where([
    "userName"=>"David",
    "OR",
    "id"=>2
])->rawSelect();
while($row = $fetch()) {
    // Do Job
}
```


* Select rows by fetch (function)
```php
$fetch = UsersTable::where([
    "userName"=>"David",
    "OR",
    "id"=>2
])->rowFunc(function($row){
    $row["rnd"] = mt_rand(100,2000);
    return $row;
});

while($row = $fetch()) {
    // Do Job
}
```


* Select all rows (function)
```php
$rows = UsersTable::where([
    "userName"=>"David",
    "OR",
    "id"=>2
])->selectFunc(function($row){
    $row["rnd"] = mt_rand(100,2000);
    return $row;
});
```

### Update Data
updating one or more rows with `update` function or also with model.

* Update with function
```php
use System\Database\Gate;
use System\Security\Crypt;

UsersTable::where([
    Gate::op("userName","like","%vi%")
])->update([
    "passWord"=>Crypt::password("123498")
]);
```

* Update with model
```php
use System\Database\Gate;

$user = UsersTable::where([
    Gate::op("userName","like","%vi%")
])->rowSelect();

if( $user ){
    $user->passWord = "123498";
    $user->save();
}
```

### Delete Data
deleting one or more rows with `delete` function or also with model.

* delete with function
```php
use System\Database\Gate;

UsersTable::where([
    Gate::op("userName","like","%vi%")
])->delete();
```

* delete with model
```php
use System\Database\Gate;

$user = UsersTable::where([
    Gate::op("userName","like","%vi%")
])->rowSelect();

if( $user ){
    $user->delete();
}
```

### Count Rows
```php
use System\Database\Gate;

$count = UsersTable::where([
    Gate::op("userName","like","%vi%")
])->count();
```

### As method
this method will set a name for table name.

```php
UsersTable::where([...])->as("utb");
```

### Having method

```php
UsersTable::where([...])->having([
    "count(id) >= 10"
]);
```

### Group method
(group by)
```php
UsersTable::where([...])->group("id","userName");
```


### Order method
it defines the order of result

```php
UsersTable::where([...])->order("id","desc");
```

### Limit method
this can limit the output data or to paging data

```php
// from #20 and the count of data is 100 , 
UsersTable::where([...])->limit(20,100);

// limit count of data to 50
UsersTable::where([...])->limit(50);
```

### Cols method
this method define out columns in select query

```php
UsersTable::where([...])->cols("id","userName");
```

### And-Or method
these methods used in separated `where` conditions.

```php
$usr = UsersTable::where([]);

$usr->where(["id"=>1])->or()->where(["id"=>2]);
$usr->and()->where([ ["userName like '%vi%'"] ]);
```


### fullText method
if you want to have fulltext search in your query you can use this method.

    note that to have ability for fulltext search , you must define the column name as fulltext index in table schema attribute.

```php
$usr = UsersTable::where([
    "id"=>2
]);

// type , searchText , ...listOfCColumns
$usr->or()->fullText("nl","vid","userName")
```

Or

```php
use System\Database\Model\Match;

$usr = UsersTable::where([
    "id"=>2,
    "OR",
    Match::cols("userName")->inNL()->against("vid")
]);

```

* types
    * nl : **inNL** method (NATURAL LANGUAGE)
    * nlqe : **inNLQE** method (ATURAL LANGUAGE MODE WITH QUERY EXPANSION)
    * bool : **inBOOL** method (BOOLEAN MODE)
    * qe : **inQE** method (QUERY EXPANSION)


### Get Schema of table
retrive schema of table from database
```php
UsersTable::schema();
```


### Alter Table
alter current table 
```php
// ALTER TABLE Users DROP id
UsersTable::alter("DROP id");
```


### All Method
is equal to `where([])`
```php
UsersTable::all()->select();
```


### Query Method
eval every query want in current table
```php
// <TABLE> is equal to current table name
UsersTable::query("SELECT * from <TABLE> where id=?",[1]);
```


### Seed Method
if you want to initial the table with test data you can use `seed` method.
```php
use System\Security\Crypt;

$i = 1;
UsersTable::seed(10,function() use(&$i){
    return [
        $i,
        "david".$i,
        Crypt::password($i."david")
    ];
});
```

## Piping Query
the pip is equal to create a transaction to do mutiple query in one transaction.

it has methods as top like `insert`, `insertIgnore` , `update` , `delete`.

```php
$pip = UsersTable::pip();

if( $pip->can() ){
    foreach( $abstractData as $val ){

        $pip->insertIgnore([
            "userName"=>$val['user'],
            "passWord"=>$val["pass"]
        ]);

        $pip->update([
            "userName"=>$val['user']
        ],["id"=>[5,6,9]]);


        $pip->delete([Gate::op("id","<=",4)]);

    }

    $pip->exec();
}
```


## Tables Joins
table joins are common queries in sql commands. they will help us to gather data from multiple table in one.

so we have also them like `innerJoin` , `leftJoin` ,`rightJoin` and `join` here;

### Inner Join

```php
$prf = UsersProfileTable::where(["upf.active"=>1])->as("upf");
$prf->innerJoin(
    UsersTable::class,
    [
        "usr.id=upf.uid"
    ],
    "usr"
);
```
### Left Join

```php
$prf = UsersProfileTable::where(["upf.active"=>1])->as("upf");
$prf->leftJoin(
    UsersTable::class,
    [
        "usr.id=upf.uid"
    ],
    "usr"
);
```

### Right Join

```php
$prf = UsersProfileTable::where(["upf.active"=>1])->as("upf");
$prf->rightJoin(
    UsersTable::class,
    [
        "usr.id=upf.uid"
    ],
    "usr"
);
```


### Join
this method is a bit diffrent. it has also a type as first argument that can be `inner join` and ...

```php
$prf = UsersProfileTable::where(["upf.active"=>1])->as("upf");
$prf->join(
    "full outer join",
    UsersTable::class,
    [
        "usr.id=upf.uid"
    ],
    "usr"
);
```