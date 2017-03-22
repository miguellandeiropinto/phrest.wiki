# Routes
You can define your app routes in **_/app/Routes.php_** file.

In your _Routes.php_ file you can access the `$router` object and set how many routes you need.

It supports 7 request methods:
* **_GET_** `$router->get($path = "/apps, $callback = 'AppController::get');`
* **_POST_** `$router->post($path = "/apps, $callback = 'AppController::post');`
* **_PUT_** `$router->put($path = "/apps/{id}, $callback = 'AppController::put');`
* **_DELETE_** `$router->delete($path = "/apps/{id}, $callback = 'AppController::delete');`
* **_PATCH_** `$router->patch($path = "/apps/{id}, $callback = 'AppController::patch');`
* **_HEAD_** `$router->head($path = "/apps/{id}, $callback = 'AppController::head');`
* **_OPTIONS_** `$router->options($path = "/apps/{id}, $callback = 'AppController::options');`



To define a url resource as parameter you should put the name of your variable between brackets

`/apps/{myparam}`

You can define regular expressions and the framework will check if it matches your pattern, like so:

```php
        $router->get("/apps/{id}, 'AppController::view')
               ->patterns(["id" => "/[a-zA-Z0-9]/"]);
```

You can also require authorization:

```php
        $router->get('/apps/{id}', 'AppController::view')
               ->patterns(["id" => "/[a-zA-Z0-9]/"])
               ->requires(['auth']);
```

To handle authorization go to the **_/app/Actions.php_** file and add the following actions:

* **_AuthorizeRoute_** - Returns (bool);
* **_onUnauthorizedRoute_** - Send response.

`
