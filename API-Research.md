## API (Application Programming Interface)
The textbook definition for API : An application programming interface (API) is a set of routines, protocols, and tools for building software applications. An API expresses a software component in terms of its operations, inputs, outputs, and underlying types.

APIs often come in the form of a library that includes specifications for routines, data structures, object classes, and variables. An API is the messenger that runs and delivers your request to the provider you're requesting it from, and then delivers the response back to you.

As an example, let's think about an application with and without API

**Without API:** An app finds current weather in London by opening "http://www.weather.com/" and reading the webpage like a human does, interpreting the content. That process is waste of time and not stable. 

**With API:** An app finds the current weather in London by sending a message to the "weather.com" API (in a structured format like JSON). The "weather.com" API then replies with a structured response (generally in XML or JSON format).

In this research, we will specifically look at `Microsoft Computer Vision API`.

***
## Microsoft Computer Vision API

Let's look at some capabilities that Microsoft Computer Vision API has.

* Tag images based on content.
* Categorize images.
* Identify the type and quality of images.
* Detect human faces and return their coordinates.
* Recognize domain-specific content.
* Generate descriptions of the content.
* Use optical character recognition to identify text found in images.
* Distinguish color schemes.
* Flag adult content.
* Crop photos to be used as thumbnails.

Mainly, the API has 7 main functions which are : <br>
1. Analyze Image <br>
2. Describe Image <br>
3. Get Thumbnail <br>
4. List Domain Specific Models <br>
5. OCR <br>
6. Recognize Domain Specific Content <br>
7. Tag Image <br>

Now, we will dive into these functions in detail.

### 1. Analyze Image 

Humans and computers look at images in different point of view than each other. According to computers, images contains just 0s and 1s but humans can classify an image with so many adjectives and nouns. It would be great if computers can also classify an image in such a way that humans do. Now, it’s possible with Microsoft Computer Vision API.

One of the most important features of Microsoft Computer Vision API is analyzing an image like humans do. 

Let’s look at how to analyze an image with the help of this API.

The API works like a web-service. It accepts some HTTP POST methods, and some HTTP GET methods. Thanks to this logic, all of its capabilities can be used in any platform that supports HTTP protocol.(Android,iOS,.NET and so on).

There are two input methods supported by the API:
1. Uploading an image
2. Specifying an image URL.

Other than image, some optional parameters can be used in request in order to do some specific analysis on the image.

These optional features are :

`visualFeatures (optional)`
`string`
A string indicating what visual feature types to return. Multiple values should be comma-separated. 
Valid visual feature types include: 
**Categories** - categorizes image content according to a taxonomy defined in documentation.
**Tags** - tags the image with a detailed list of words related to the image content.
**Description** - describes the image content with a complete English sentence.
**Faces** - detects if faces are present. If present, generate coordinates, gender and age.
**ImageType** - detects if image is clipart or a line drawing.
**Color** - determines the accent color, dominant color, and whether an image is black&white.
**Adult** - detects if the image is pornographic in nature (depicts nudity or a sex act). Sexually suggestive content is also detected.

`details (optional)`
`string`
A string indicating which domain-specific details to return. Multiple values should be comma-separated. 
Valid visual feature types include: 
**Celebrities** - identifies celebrities if detected in the image.

`language (optional)`
`string`
A string indicating which language to return. The service will return recognition results in specified language. If this parameter is not specified, the default value is "en".
Supported languages:
en - English, Default.
zh - Simplified Chinese.

Let’s say we just upload an image to see what kind of information will be given. 

Our demo picture is :

![](http://sportistan.com/uplimages/n_2599_forvet.jpg)

A successful response will be returned in JSON. If the request failed, the HTTP response will contain an error code and a message.

And the response JSON object is : 

Description	`{ "type": 0, "captions": [ { "text": "a group of men on a field playing football", "confidence": 0.512634270090305 } ] }`

Tags	`[ { "name": "grass", "confidence": 0.9999828338623047 }, { "name": "soccer", "confidence": 0.99933260679245, "hint": "sport" }, { "name": "person", "confidence": 0.9882494211196899 }, { "name": "ball", "confidence": 0.9792303442955017 }, { "name": "field", "confidence": 0.9737612009048462 }, { "name": "playing", "confidence": 0.9512373208999634 }, { "name": "game", "confidence": 0.895845353603363 }, { "name": "player", "confidence": 0.8953617811203003 }, { "name": "match", "confidence": 0.43034347891807556 }, { "name": "stadium", "confidence": 0.3435053527355194 } ]`

Image Format	`Jpeg`

Image Dimensions	`560 x 315`

Clip Art Type	`0 Non-clipart`

Line Drawing Type	`0 Non-LineDrawing`

Black & White Image	`False`

Is Adult Content	`False`

Adult Score	`0.02240837551653385`

Accent Color   ` #8A8E3D`

### 2. Describe Image
This operation generates a description of an image in human readable language with complete sentences. The description is based on a collection of content tags, which are also returned by the operation. More than one description can be generated for each image. 
Example: We test the image.

![](http://www.w3schools.com/css/img_fjords.jpg)

And successful response returned in JSON is the following:

Pragma no-cache
apim-request-id 12b73710-cd9c-4b2d-a460-cbe655587426
Strict-Transport-Security max-age=31536000; includeSubDomains; preload
Cache-Control no-cache
Date Mon, 13 Feb 2017 130053 GMT
X-AspNet-Version 4.0.30319
X-Powered-By ASP.NET
Content-Length 430
Content-Type applicationjson; charset=utf-8
Expires -1

{
  description {
    tags [
      **mountain,**
      **outdoor,**
      **nature,**
      **water,**
      **view,**
      **large,**
      **background,**
      **seen,**
      **top,**
      **floating,**
      **rocky,**
      **bird,**
      **lake,**
      **plane,**
      **snow,**
      **traveling,**
      **hill,**
      **boat,**
      **man,**
      **river,**
      **airplane,**
      **sunset,**
      **flying,**
      **ocean**
    ],
    captions [
      {
        text a view of a mountain range in the water,
        confidence 0.380320236986679
      }
    ]
  },
  requestId 12b73710-cd9c-4b2d-a460-cbe655587426,
  metadata {
    width 600,
    height 400,
    format Jpeg
  }
}




### 3. Get Thumbnail

This operation provides a thumbnail image. User specifies the width and the height. By default, the service determines 
smart cropping for the image. The request method is HTTP POST. On the other hand, if the request is successful , the response has the thumbnail image binary. Otherwise, the reponse has the error code and an error message. <br />
The error code could be : <br />
* InvalidImageUrl
* InvalidImageFormat
* InvalidImageSize
* InvalidThumbnailSize
* NotSupportedImage
* FailToProcess
* TimeOut
* InternalServerError   <br />

**Request parameters** <br />

**width number** <br />
Width of the thumbnail. It must be between 1 and 1024. <br />

**height number** <br />
Height of the thumbnail. It must be between 1 and 1024.  <br />

**smartCropping (optional)**  <br />
Boolean flag for enabling smart cropping. <br />

### 4.List Domain Specific Models 

Domain specific languages are special-purpose languages designed to solve a particular
range of problems. HTML and SQL are common examples of these languages.
The most important effect of these languages is that it makes a large problem smaller 
because DSL's allow you to design and develop software-intensive systems visually,
incorporating the concepts and constraints of the target domain.

Domain specific modeling makes modeling more efficient, and visual models more comprehensible. It raises the level of abstraction beyond programming by specifying the solution directly using domain concepts. The final products are generated from these high-level specifications.
DSM's also allow you to create powerful model transformations, putting full code generation from visual models within reach. In this way, DSM helps deliver the real promise of model-driven development.

With 'GET' Http method, 'List Domain Specific Models' operation returns the list of domain-specific models that are supported by the Computer Vision API. 
Currently, the API only supports one domain-specific model: a celebrity recognizer.

### 5. OCR (Optical Character Recognition)

Ocr is a method that allows to convert an image of typed, handwritten and printed text into machine-encoded text. It detects a text in an image and extract the recognized characters into machine usable character stream and is used for search and numerous other purposes ranging from medical records to security and banking. .

**The supported languages:** <br />
Chinese Simplified, Chinese Traditional, Czech, Danish, Dutch, English, Finnish, French, German, Greek, Hungarian, Italian, Japanese, Korean, Norwegian, Polish, Portuguese, Russian, Spanish, Swedish, and Turkish.<br/>

The request method is HTTP POST. Input passed within the POST body.<br/> 

**Supported input methods:** raw image binary or image URL. <br/>
**Input requirements for OCR:**<br/>
Supported image formats: JPEG, PNG, GIF, BMP.<br/>
The size of the input image must be between 40 x 40 and 32000 x 32000 pixels.<br />
The image cannot be bigger than 100 megapixels.<br/>
Image file size must be less than 4MB.<br/>

**Responses for OCR:**<br/>
The OCR results in the hierarchy of region/line/word. The results include text, bounding box for regions, lines and words.<br/>
**1. TextAngle** - The angle, in degrees, of the detected text with respect to the closest
horizontal or vertical direction. <br/>
**2. Orientation** - Orientation of the text recognized in the image.<br/>
**3. Language** - The BCP-47 language code of the text detected in image.<br/>
**4. Regions** - An array of objects, where each object represents a region of recognized text.<br/>
**5. Lines** - An array of objects, where each object represents a line of recognized text.<br/>
**6. Words** - An array of objects, where each object represents a recognized word.<br/>
**7. BoundingBox** - Bounding box of a recognized region, line, or word, depending on the
parent object.<br/>

**Possible Errors:** InvalidImageUrl, InvalidImageFormat, InvalidImageSize, NotSupportedImage, NotSupportedLanguage, InternalServerError

### 6.Recognize Domain Specific Content 

This operation recognizes content within an image by applying a domain-specific model. The list of domain-specific models that are supported by the Computer Vision API can be retrieved using the /models GET request. Currently, the API only provides a single domain-specific model: celebrities. 

Two input methods are supported -- (1) Uploading an image or (2) specifying an image URL.


A successful response will be returned in JSON. If the request failed, the response will contain an error code and a message to help understand what went wrong.

Possible Errors:

* InvalidImageUrl   
Image URL is badly formatted or not accessible.

* InvalidImageFormat   
Input data is not a valid image.

* InvalidImageSize   
Input image is too large.

* NotSupportedImage   
Unsupported image, e.g. child pornography.

* BadArgument   
Unsupported domain-specific model.

### 7. Tag Image  
  
This feature of the Computer Vision API creates an output of a list of tags based on the contents of the given image. The tags may include objects, living beings, scenery or actions. To resolve the possible ambiguity may be caused by different meanings of a tag in different contexts, the output may include "hints". The API accepts an uploaded image or image URL as an input. [Reference Web Page](https://westus.dev.cognitive.microsoft.com/docs/services/56f91f2d778daf23d8ec6739/operations/56f91f2e778daf14a499e1ff)  
**Example:**<br>
![Example Image for Tag Image](https://portalstoragewuprod2.azureedge.net/media/Default/Documentation/Computer-vision/Images/house_yard.jpg)<br>
**Returned Json:**<br>
`{
  "tags": [`<br>`
    {
      "name": "grass",
      "confidence": 0.9999997615814209
    },`<br>`
    {
      "name": "outdoor",
      "confidence": 0.99997067451477051
    },`<br>`
    {
      "name": "sky",
      "confidence": 0.99928975105285645
    },`<br>`
    {
      "name": "building",
      "confidence": 0.99646323919296265
    },`<br>`
    {
      "name": "house",
      "confidence": 0.99279803037643433
    },`<br>`
    {
      "name": "lawn",
      "confidence": 0.82268029451370239
    },`<br>`
    {
      "name": "green",
      "confidence": 0.64122253656387329
    },`<br>`
    {
      "name": "residential",
      "confidence": 0.31403225660324097
    }
  ],`<br>`
  "requestId": "1ad0e45e-b7b4-4be3-8042-53be96103337",
  "metadata": {
    "width": 400,
    "height": 400,
    "format": "Jpeg"
  }
}`



***

References:

https://www.microsoft.com/