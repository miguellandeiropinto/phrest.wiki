# Routes
You can define your app routes in **_/app/Routes.php_** file.

In your _Routes.php_ file you can access the `$router` object and set how many routes you need.

It supports 7 request methods:
* GET `$router->get($path = "/apps, $callback = 'AppController::get');`
* POST `$router->post($path = "/apps, $callback = 'AppController::post');`
* PUT `$router->put($path = "/apps/{id}, $callback = 'AppController::put');`
* DELETE `$router->delete($path = "/apps/{id}, $callback = 'AppController::delete');`
* PATCH `$router->patch($path = "/apps/{id}, $callback = 'AppController::patch');`
* HEAD `$router->head($path = "/apps/{id}, $callback = 'AppController::head');`
* OPTIONS `$router->options($path = "/apps/{id}, $callback = 'AppController::options');`



To define a url resource as parameter you should put the name of your variable between brackets

`/apps/{myparam}`

You can define regular expressions and the framework will check if it matches your pattern, like so:

        $router->get("/apps/{id}, 'AppController::view')
               ->patterns(["id" => "/[a-zA-Z0-9]/"])`

You can also require authorization:

        $router->get('/apps/{id}', 'AppController::view')
               ->patterns(["id" => "/[a-zA-Z0-9]/"])
               ->requires(['auth']);

To handle authorization go to the **_/app/Actions.php_** file and add the following actions:

* **_AuthorizeRoute_** - Returns (bool);
* **_onUnauthorizedRoute_** - Send response.

`
