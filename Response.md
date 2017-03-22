# Response

You can find the Response class at **_/system/http_** directory.

Bellow are some usefull methods and properties:

* `$response->setHeaders( [] )` - Set a headers (@param ASSOC_ARRAY, @returns Response);
* `$response->setCode( 200 )` - Set status code (@param int, @returns Response);
* `$response->setData( $data )` - Set response data (@param string, @returns Response);
* `$response->ok( string $data )` - Set a HTTP OK response (@param string, @returns Response);
* `$response->notFound( string $data )` - Set a HTTP NOT FOUND response (@param string, @returns Response);
* `$response->badRequest( string $data )` - Set a HTTP BAD REQUEST response (@param string, @returns Response);
* `$response->unauthorized( string $data )` - Set a HTTP UNAUTHORIZED response (@param string, @returns Response);
* `$response->created( string $data )` - Set a HTTP CREATED response  (@param string, @returns Response);
* `$response->send()` - Send response to client and die().