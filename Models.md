# Models

Your models files are located at **_/app/models_** To create a model class execute the following command.

```
   phrest create model App apps_tbl ['name'] app apps myappns
```

This command will create a _App.php_ file on your models.
This class will be associated to the _apps_tbl_ and only the field [`name`] can be updated, you can add more fields like you'd do in a an array `['name', 'app_id']`. 
`app`is the root element of the model, `apps` is the root element of a collection of models and `myappns` is your XML namespace.

```php
   namespace MyApp\Models;

   use System\Database\Model;

   class App extends Model {
      
      protected $table = "apps";
      protected $fillable = ['name'];
      protected $xmlNamespace = "a";
      protected $xmlRoot = "app";
      protected $collectionXmlRoot = "apps";

   }
```

This class extends the **_Eloquent_** class used in the **_Laravel framework_**.

[Look the laravel docs to learn Eloquent ORM how to use it to manage your database records.](asd)


***


In order to use a model class in any controller file just tell PHP interpreter to call the namespace of your model, like so:

```php
   use MyApp\Models\App;
```

Now you can use the App object to communicate with the database;

```php
   $query = $request->params['id'];
   $app = App::where('id', $query)->orwhere('name', $query)->get();
```
   
If you want to parse the attributes of a model or collection to a XML structure call:

```php
   $model->encodeXML($includeAttributes = null, $excludeAttributes = null)->encodedXML;`
```

If instead you want to parse to a JSON document you can call:

```php
   $model->encodeJSON($includeAttributes = null, $excludeAttributes = null)->encodedJSON;`
```

The methods above generate a standard XML Element like the example bellow:

```xml
   <a:app xmlns:a="http://www.example.org/">
       <a:id>1</a:id>
       <a:name>Rest</a:name>
   </a:app>
```

Let's say you want the element <a:id> to be an attribute of the <a:app> element. To do so you can define how your model attributes will be parsed, in your model class file add the method:

```php            
   function serializeXML($service, $include, $exclude) {

           $service->namespaceMap = [$this->nsUri => $this->xmlNamespace];

           $writer = new \Sabre\Xml\Writer();

           $writer->openMemory();
           $writer->setIndent(true);

           $xmlRoot = $this->nsMark . $this->xmlRoot;
 
           $arrXml = [
               'name' => $xmlRoot,
               'attributes' => [ $this->nsMark .'id' => $this->attributes['id'],
               'value' => [
                   $this->nsMark . 'name' => $this->attributes['name']
               ]
           ];

           $writer->write($arrXml);

           $str = $writer->outputMemory();
           $writer->flush(true);

           return $str;
       }
```

This method will be executed when you call `$model->encodeXML()` and returns a string representation of the XML generated.

Once you got the data you need you just need to build your response.