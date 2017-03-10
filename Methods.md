##Constructor

Instantiate your image client object.

**Parameters**
* clientid - (string) client id supplied by clarifai
* clientsecret - (string) client secret supplied by clarifai

```
$myclient = new ImageClient([clientid], [clientsecret]);
```

##ModelAdd

Add a custom model to your application.

**Parameters**
* model - (string) name for your model
* model_id - (string) id for your model

```
$response = $myclient->ModelAdd('model_name', 'modelid123');
```

##ModelUpdate

Update a model with a concept you have added.

**Parameters**
* id - (string) id of the model you want to update
* concept - (string) name of the concept to add/remove
* action - (string) merge|remove merge or remove the concept, **merge **is the default

```
// Merge example
$response = $myclient->ModelUpdate('modelid123', 'pet')

// Remove example
$response = $myclient->ModelUpdate('modelid123', 'pet', 'remove');
```