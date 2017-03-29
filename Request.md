# Request

You can find the Request class at **_/system/http/_** directory.

Bellow are some usefull properties and methods:

* `$request->headers;` - Holds a `HeadersBag` Object allowing you to manage the request headers;
* `$request->params;` - Holds an ASSOC_ARRAY with route parameters;
* `$request->input;->{method_name}->{parameter_name}` - Holds several objects representing request methods parameters;