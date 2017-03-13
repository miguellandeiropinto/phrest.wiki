
# PhRest - A PHP Rest Framework

1. Clone PhRest to your development envoirment;
2. Open command-line prompt in the "bin" directory;
3. Run "**_phrest init_**", this will create the app.yml file on the root of your project with the default configuration;
4. Edit the app.yml file, or use phrest script to change the configuration - Example: _**phrest config set db:user root**_;
6. You can run "**_phrest config setEnv [name] [value]_**" to define a envoriment variable in the htaccess file;
7. You can also use "**_config deleteEnv [name]_**" and "_**config getEnv [name]**_" to manage envoirment variables;
5. run "**_phrest install_**" to apply the changes made;


***

To accelarate the development and management of your project you can use the command "**_phrest create [entity] [name] [values...]_**" to generate a controller class or model class depending on the value of the [entity] parameter (controller/model).


You can add routes to your app in the **_/app/Routes.php_** file. Just follow the examples already created in that file.

Example:

`    $router->get('/apps', 'AppController::index');`

`    $router->post('/apps', 'AppController::create');`

`    $router->get('/apps/{id}', 'AppController::view')->patterns(["id" => "/[a-zA-Z0-9]/"]);`


***

This framework uses _Eloquent ORM_ to create representations of your database table, just use this objects as you would use in a Laravel dev envoirment.

The Eloquent Class has 2 new methods (_Eloquent::encodeJSON(), Eloquent->encodedJson an Eloquent::encodeXML, Eloquent->encodedXML_).



### Feel free to contribute! Create your branche and start working ;) Happy programming!