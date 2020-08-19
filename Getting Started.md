Naive is a free open source framework that written in PHP and follow the MVC architecture.

it has two main folder , `App` and `System`. the `App` is the root of your project that must contains `app.php` ; it is the main file that will evaluated at the begining.

in `App` folder , there are some base folders like:

* `Model` : contains model files that represents the database tables , the model file extension is `.model.php`
* `View` : contains the view files of each controller. each controller in each subfolder connects to its view file in the same path in `View` folder. the view files extension is `.river.php`
* `Controller` : contains the controller php files. the controller files extension is `.controller.php` and can be nested in subfolders.
* `DataBase` : contains an object of database connection. each model will connect to these refrences. the extension of files is `.db.php`.
* `Filter` : it contains functions that filter data of requests or columns . its extension is `.filter.php`.
* `Group` : contains definition of routing groups . it accepts general middlewares , parameters and other options that will apply to all its child routes. its extension is `.group.php`.
* `MiddleWare` : middlewares are call before sending request to route processor. each route(controller) or group can accept multiple midlewares. its extension is `.middleware.php`.
* `Language` : naive basically is multi language. this folder contains json files of languages. the file name format is `[Language symbol like 'en'].json` . the file structure has 5 main keyword. the name of language (`name`) , the default font name of this language (`font`) , the representation image file name of language (`icon`) , the direction of html text (`direction`) and the dictionary of words that contains the words wants to translate in each language (`keywords`) . `keyword` can be hirachical and in accessing it , you can use `. (dot)`.
* `Others` : this folder can contains every functions that want to create yourself for your project. this files must be included inside your `app.php` file.


# First Step
first of all clone the project inside your server or local server (PHP +7.2)
```bash
git clone https://github.com/poryagrand/naive.git
```
in `app.php` there are multiple settings that your can change them or add somthing new.
inside of each folder there is a sample file.  

this framework can be run on `XAMPP` , `WAMP` or `LAMP` for local uses. 

now open up your url and change route to `/Dashbaord` to see the sample.



