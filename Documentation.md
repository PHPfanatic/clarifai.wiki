Welcome to the PHPfanatic Clarifai library documentation.  This documentation will cover the composer installation of this library and how to use the library.  I am not rewriting Clarifai's documentation, they have a wonderful online guide to their API which I highly recommend that you [read](https://developer.clarifai.com/docs/).  This library simply implements their API via PHP in a simplistic fashion.

#Library Installation
The phpfanatic/clarifai library is hosted with [Packagist](https://packagist.org/packages/phpfanatic/clarifai) and can be added to your project with composer.
```
composer require phpfanatic/clarifai
```

#Requirements

###PHP
The library has been tested with PHP 5.6, 7.0 and stable releases will continue to be tested using these versions.  It is possible that the library will work with PHP 5.3>, however at this time it is untested and considered use at your own risk outside of the stable tested versions.

###cURL
cURL is utilized to make the API calls between the library and the clarifai API.  OAUTH2 bearer tokens are used for authorization and are automatically generated and regenerated as needed.  As a side note I am looking into making cURL optional and utilizing [PSR-7](http://www.php-fig.org/psr/psr-7/) HTTP message interfaces as a default for messaging, however this has not been solidified yet.

###PHPUnit - Optional
PHPUnit is an optional installation that is recommended if you are planning on extending the library.  I totally support extending and/or recommending changes to this library.

***

###**Enough with the babble lets get to it...**
* [Full step by step documentation](http://page.com)
* [Quick start, down and dirty](http://page.com)
***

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