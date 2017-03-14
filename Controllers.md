# Controllers

Your app Controllers are located at /app/controllers.

You can create a controller with the phrest script, this PHP script allows you to manage you project. [See PhRest CLI.](https://github.com/miguellandeiropinto/phrest/wiki/PhRest-CLI)

Open a command prompt window in the root of your project and enter the _/bin_ directory.

To create a controller execute the **_create_** command

`phrest create controller AppsController`

This command will create a AppsController.php in your controllers directory. This file contains a class AppsController wich extends a base Controller class, there you can define the methods you need to match your routes.

             public function index ( Request Request, Response Response ){
                  # code
             }

             public function view ( Request $request, Response $response ){
                  # code
                  $query = $request->params['id'];
                  $json = Test::where('id', $query)->orwhere('name', $query)->get()->encodeJSON()->encodedJSON;
                  $response->setData( $json );
                  $response->send();
             }

In the next page will look more into Models.

