# Actions

PhRest Framework allows you to define custom actions on your app, to do so there's a global variable named `$ActionsManager`, where you can add and execute actions.

You can override the system actions callbacks at **_/app/Actions.php_** file.

There are several system actions:

* **_AuthorizeRoute_** - to handle authorization;
* **_onUnauthorizedRoute_** - to handle failed authorization;
* **_onRouteNotFound_** - to handle when theres no matching routes on your app.
* **_RegisterHeadersParsers_** - to add custom parsers for specific headers.
* **_RegisterResponseContentTypes_** - to define your app available content-types.

```php

    function MyApp_RegisterHeaders ($headers)
    {
        $h = [
            "Accept-Language" => "\\MyApp\\\Headers\\AcceptLanguageHeader"
        ];

        return array_merge( $headers , $h);
    }
    $ActionsManager->addAction('RegisterHeadersParsers', 'MyApp_ResgisterHeaders');


```

