# Actions

PhRest Framework allows you to define custom actions on your app, to do so there's a global variable named `$ActionsManager`, where you can add and execute actions.

You can override the system actions callbacks at **_/app/Actions.php_** file.

There are 3 system actions:

* **_AuthorizeRoute_** - to handle authorization;
* **_onUnauthorizedRoute_** - to handle failed authorization;
* **_onRouteNotFound_** - to handle when theres no matching routes on your app.
