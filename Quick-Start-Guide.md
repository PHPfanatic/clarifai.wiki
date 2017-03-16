Welcome to the quick start guide, you are here because you have no patients.  I'm kidding, you are probably hyper intelligent and do not need a walk-through as you will learn what you need by looking at the code.  So lets get to it.

First, the library client is included into your application via `use` and is instantiated with your clarifai **clientid** and **clientsecret**, which are both obtained when your create your project at [Clarifai](https://developer.clarifai.com/pricing/)

# Predict
Predict analyzes your images and tells you what's inside of them.

```
use PhpFanatic\clarifAI\ImageClient;

$myclient = new ImageClient([clientid], [clientsecret]);
$myclient->AddImage('http://phpfanatic.com/projects/clarifai/cat.png');
$result = $myclient->Predict();
```
`$result` will contain a json response with the prediction results returned by clarifai' API.

What we did by line:

1. Included the ImageClient library.

2. Instantiated the ImageClient with our clarifai credentials.

3. Added an image to our ImageClient object to be worked with.

4. Requested that clarifai api analyze the image we added and return a result.

**_Read the [Predict](https://github.com/PHPfanatic/clarifai/wiki/Methods#predict) documentation to learn how to switch to different models, upload multiple image etc. etc._**


***

# Inputs
You start by adding images (inputs) to an app. These get automatically tagged with the 'general' model.
```
$myclient->ClearImages();
$myclient->AddImage('http://phpfanatic.com/projects/clarifai/cat.png');
$myclient->AddImage('http://phpfanatic.com/projects/clarifai/dog.png');
$result = $myclient->InputsAdd();
```

`$result` will contain a json response with the result returned by clarifai' API.

What we did by line:

1. Removed any previous images we were working with in our ImageClient object.

2. Added an image to our ImageClient object to work with.

3. Added a second image to our ImageClient object to work with.

4. Requested that clarifai api add all images we added to our project.

**_Read the [InputsAdd](https://github.com/PHPfanatic/clarifai/wiki/Methods#inputsadd) documentation to learn how to add id's, concepts, metadata and crop points to your images._**

***

# Search
You can use text or visual content to search across your collection of images that we just added.
```
$result = $myclient->Search('dog');
```

`$result` will contain a json response with the results returned by clarifai' API.

**_Read the [Search](https://github.com/PHPfanatic/clarifai/wiki/Methods#search) documentation to learn how to search in great detail or by image relation._**