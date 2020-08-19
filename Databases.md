database classes are instances that connect models to databases. 

defining of them are so simple. just create a file in `/App/DataBase` with extension `.db.php` and extend a Database type class.

create a data refrence of mysql:
```php
namespace System\Database;

class DB extends MySQL
{
    function __construct()
    {
        parent::__construct(
            "localhost",
            "root",
            "",
            "mydb"
        );
    }
}
```

this will be used in models to tell it that where to create tables.

    this data source classes are defined in `/System/Database/` . for example `MySqlDataBase.class.php` and `Model` are used together. the oracle connector is under developing. if you want to create your own, follow the structure in these file ad folder.

## Developing Note
the file `MySqlDataBase.class.php` is the class that connects to database and contains base functions to query in that database, these functions also will used in the model classes definitions.

in folder `Model` there are 4 files:
* __Base.class.php__
* __Column.class.php__
* __QueryExec.class.php__
* __TableStructure.class.php__


### Base Class

the file `Base.class.php` is the class that will connect table schema to its model and its query manager and also can handle it migration.
basically it handle every query functions before fetching models like `select` , `delete` , `update` and ...

the magic function [__callStatic](https://github.com/poryagrand/naive/blob/975b39ec3f78bc801652ede4a26388a62f46eba6/System/Database/Model/Base.class.php#L318) will handle the queries.


### Table Columns

in definition of table that is an instance of `Base` , there is a section to define columns with their details. these defines will be converted to the instance of `Column` class. it will handle the data set, get or update filters , the modification state and ...

in this object , if the column has changed , the parent (model) will be also called to change its modification state.

### Query Management

this file contains multiple classes. the main class is [QueryExec](https://github.com/poryagrand/naive/blob/975b39ec3f78bc801652ede4a26388a62f46eba6/System/Database/Model/QueryExec.class.php#L105) that handles other functionality it self like pip queries , FullText searches, joins and ... 

### Table Structure (Model)

this class is a [trait](https://www.php.net/manual/en/language.oop5.traits.php). it is the handller of the model. in creating your model you must use this in your model to have access to model functionality like `delete` ,`set values` , `save` and ...