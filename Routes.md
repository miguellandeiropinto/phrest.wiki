# Routes
You can define your app routes in **_/app/Routes.php_** file.

In your _Routes.php_ file you can access the `$router` object and set how many routes you need.

It supports 7 request methods:
* GET `$router->get(string $path = "/apps, string $callback = 'AppController::get');`
* POST `$router->post(string $path = "/apps, string $callback = 'AppController::post');`
* PUT `$router->put(string $path = "/apps/{id}, string $callback = 'AppController::put');`
* DELETE `$router->delete(string $path = "/apps/{id}, string $callback = 'AppController::delete');`
* PATCH `$router->patch(string $path = "/apps/{id}, string $callback = 'AppController::delete');`
* HEAD `$router->head(string $path = "/apps/{id}, string $callback = 'AppController::delete');`
* OPTIONS `$router->options(string $path = "/apps/{id}, string $callback = 'AppController::delete');`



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

* _AuthorizeRoute_
* _onUnauthorizedRoute_

`
