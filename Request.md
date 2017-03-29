# Request

You can find the Request class at **_/system/http/_** directory.

Bellow are some usefull properties and methods:

* `$request->headers;` - Returns ASSOC_ARRAY;
* `$request->params;` - Holds an ASSOC_ARRAY with route parameters;
* `$request->input;->{method_name}->{parameter_name}` - Holds several objects representing request methods parameters;