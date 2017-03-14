# Models

Your models files are located at **_/app/models_** To create a model class execute the following command.

`phrest create model App apps_tbl ['name'] myappns apps`

This command will create a _App.php_ file on your models. This class will be associated to the _apps_tbl_ and only the field [`name`] can be updated, you can add more fields like you'd do in a an array `['name', 'app_id']`, `myappns` is your XML namespace and `apps` is the name of the root element of XML structure that eventually will be generated. 

This class extends the **_Eloquent_** class used in the **_Laravel framework_**.

[Look the laravel docs to learn Eloquent ORM how to use it to manage your database records.](asd)


***


In order to use a model class in any controller file just tell PHP interpreter to call the namespace of your model, like so:

`use MyApp\Models\App;`

Now you can use tha App object to communicate with the database;

      $query = $request->params['id'];
      $app = App::where('id', $query)->orwhere('name', $query)->get();
      $json = $app->encodeJSON()->encodedJSON;
      
The `$app->encodeJSON()`method parses your results to JSON, and stores in the `->encodedJSON` property.

Once you got the data you need you just need to build your response.