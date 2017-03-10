#Quick Start - Predict 
The library client is included into your application via `use` and is instantiated with your clarifai **clientid** and **clientsecret**, which are both obtained when your create your project at [Clarifai](https://developer.clarifai.com/pricing/)

Example:
```
use PhpFanatic\clarifAI\ImageClient;
$myclient = new ImageClient([clientid], [clientsecret]);
```
Now that we have a `$myclient` object lets send an image and have clarifai predict whats inside of it.
```
$myclient->AddImage('http://phpfanatic.com/projects/clarifai/cat.png');
$result = $myclient->Predict();
```
`$result` will contain a json response with the prediction results returned by clarifai' API.