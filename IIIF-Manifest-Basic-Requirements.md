# Standard Manifest-Level Features
* We are using IIIF Presentation API 3 so the **`@context`** will point to that:
```
"@context":http://iiif.io/api/presentation/3/context.json"
```
* The manifest level **`"label"` property** will use the title of the object
> * A placeholder title may be necessary if the objects are not cataloged yet and will be replaced during the 2nd round of manifest editing when the metadata fields are enhanced.

* The manifest level **`"type"` property** will be set to `"Manifest"'

## Behavior Property
* For books, 1-up, set to `"paged"` to display two images side-by-side 
* For books, 2-page spreads set to `"indvidiuals"` to display one image at a time
* For photographs with no particular order, set to `"unordered"` 
* For objects captured in parts running left-to-right set to `"continuous"`, which will display the images as a single continuous image

## Rights Property
* For the **`"rights"` property** insert `"http://creativecommons.org/licenses/by-nc/4.0/"`

## Required Statement Property
* The **`"requiredStatement"` property** will refer to the holding institution
```
"requiredStatement":{
  "label": {"en": ["Attribution"]}, 
  "value": {"en": {["insert-holding-institution"]
}
```
## Metadata Property
* The first verison of the IIIF Manifests will have the 4-core fields "Title" "Description" "Date" and "Persistent Link" 
* The second version will have the final version of the metadata (determined by the project team) 
 > * The fields are pulled from OCHRE and then mapped into the manifests.

```
"metadata": [
  { "label": { "en": ["Title"] },               "value": { "en": ["[245 $a : $b / $c]"] } },
  { "label": { "en": ["Description"] },		"value": { "en": ["[short description of collection it is a part of]"] } },
  { "label": { "en": ["Date"] },		"value": { "en": ["[YYYY]"] } },
  { "label": { "en": ["Persistent Link"] },     "value": { "en": ["[https://ark.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX]"] } },
]
```  

## Homepage Property
* The **`"homepage"` property** points to the **collection website**, not the Library's home webpage 
```
"homepage": [
 {
   "id": "http://node.uchicago.edu/collections/collection-website",
   "type": "Text",
   "label": {"en": ["Input Collection Name"]},
   "format": "text/html"
  }
 ]  
```

## Thumbnail Property
* The **`"thumbnail"` property**
> *  `"id"` should retain the same region, size, rotation, quality, and format across all manifests for the MCL project 
> > `https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX/00000001/full/500,/0/default.jpg`
> * For IIIF Image API, we utilize Image Service 2 (see below). 

```
"thumbnail": [
    {
      "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001/full/500,/0/default.jpg",
      "type": "Image",
      "format": "image/jpeg",
      "service": [
        {
          "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001",
          "type": "ImageService2",
          "profile": "http://iiif.io/api/image/2/level2.json"
        }
          ]
        }
      ]  
```
# Standard Canvas Level Features
* For every image a canvas and corresponding annotation (motivation as "painting") are needed. 
* For every canvas the image height and width are needed at the canvas level and at the annotation level. 
## Image Service API
* The Image Service API should always be:  
```
"service": [
  {
   "id":https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX/8-digit-image-id 
   "type": "ImageService2",
   "profile": http://iiif.io/api/image/2/level2.json
  }
]
```  
## ID Property
* The **`"id"` property** is a URI that identifies the resource. Here is the hierarchy and pattern used for Atlases: 

> * **Canvas**   
`"id": https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX/8-digit-image-no/canvas/label-name`

> * **AnnotationPage (painting annotations)**  
`"id": https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX/8-digit-image-no/annotation/label-name `

> > * **Annotation (painting): Target**   
> `"id": https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX/8-digit-image-no/annotation/label-name-image`  

> > > * **Annotation (painting): body:Image**   
> > > `"id":https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX/8-digit-image-no/full/full/0/default.jpg`  

> > > > * **Annotation (painting): ImageService**   
> > > > `"id":https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX/8-digit-image-no`  
  
* The Canvas **`"target"`** should match the Canvas `"id"`
> `"id": https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX/8-digit-image-no/canvas/label-name`