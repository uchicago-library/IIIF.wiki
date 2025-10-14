# Manifest Modeling
* We are using IIIF Presentation API 3 so the **`@context`** will point to that:
```
"@context":http://iiif.io/api/presentation/3/context.json"
```
* The manifest level **`"label"` property** will use the title of the object
> * Pull this from the metadata extracted from OCHRE.
* The manifest level **`"type"` property** will be set to `"Manifest"'  
## Behavior Property
* The **`"behavior"`property** will be set to `"[paged]"`  
## Rights Property
* For the **`"rights"` property** insert `"https://creativecommons.org/licenses/by-nc/4.0/"`
## Required Statement Property
* The **`"requiredStatement"` property** will refer to University of Chicago
```
"requiredStatement":{
  "label": {"en": ["Attribution"]}, 
  "value": {"en": {["University of Chicago"]}
}
```
## Metadata Property (TBD)
* The project team will identify the primary fields of metadata that should travel with the manifests. 
* The fields are pulled from OCHRE and then mapped into the manifests.
* Blank fields can be deleted. 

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
   "id": "http://node.uchicago.edu/collections/chopin-early-editions",
   "type": "Text",
   "label": {"en": ["Chopin Early Editions"]},
   "format": "text/html"
  }
 ]  
```

## See Also Property
* `"seeAlso"` property at the manifest level will link to the two items:
> * Catalog MARK Record Link: `http://pi.lib.uchicago.edu/1001/cat/bib/00000000`
> * Special Collections Research Center homepage: `https://www.lib.uchicago.edu/scrc/`

```
       "seeAlso": [
    {
      "id": "http://pi.lib.uchicago.edu/1001/cat/bib/10339788",
      "type": "Dataset",
      "format": "text/html",
      "label": { "en": ["Allmaps Georeferencing Data for Map"] }
     },
     {
      "id": "https://www.lib.uchicago.edu/scrc/",
      "type": "text",
      "format": "text/html",
      "label": { "en": ["The Hanna Holborn Gray Special Collections Research Center]"] }
     }
```  

## Part Of Property for Multiple Editions of a Composition
* For titles with multiple editions of a composition that were individually cataloged we will utilize the `"partOf"` property at the manifest level. 

> * The `"partOf"` property may have several manifests linking to each edition of the composition that the Library holds.  

```
       "partOf": 
         [
           {"id": "http://iiif-manifest.lib.uchicago.edu/b2XXXXXXXXXX", "type": "Manifest"},
           {"id": "http://iiif-manifest.lib.uchicago.edu/b2XXXXXXXXXX", "type": "Manifest"},
           {"id": "http://iiif-manifest.lib.uchicago.edu/b2XXXXXXXXXX", "type": "Manifest"},       

         ]
```    

## Rendering Property
* The **`"rendering"` property** provides the URI of an alternate representation of the current resource, in this case, a structured PDF.

```
"rendering": [
 {
   "id": "https://iiif-server.lib.uchicago.edu/object/ark:61001/b2XXXXXXXXXX/file.pdf",
   "type": "Text",
   "label": {"en": ["Download as PDF"]},
   "format": "application/pdf"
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

##  Standard Canvas Level Features
* For every image a canvas and corresponding annotation (motivation as "painting") are needed. 
* For every canvas the image height and width are needed at the canvas level and at the annotation level. 

### Image Service API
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
### ID Property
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


## Structures
* The URI structures `"id"` property should follow this pattern: `"https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXXX/range/toc"` 
* The structures `"label"` should list `"Table of Contents"`
* The `"range"` property:
> * range `"id"` property should follow this pattern `"https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXXX/range/insert-structure-label"`  
> > example:
> > > 1. For page types (i.e., cover, fly-leaf, pastedown): `"https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/cover"`
> > > 2. For page numbers (i.e., 1, 2,3, 4): `"https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/p3"`
> * canvas `"id"` property should have the corresponding canvas URI 

### Structuring Specific to Compositions
> * Retain structuring present on the website however, eliminate the redundant "page" notation and only utilize the page number in its place
> * The **body** of the composition should be labeled as `score pages`
> * **pieces** or **movements** should be split out in subheadings

**Example Structure:**  

```
"structures": [
    {
      "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b20000000000/range/toc",
      "type": "Range",
      "label": {"en": ["Table of Contents"]},
      "items": [
        {
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b20000000000/range/cover-with-title",
          "type": "Range",
          "label": { "en": ["Cover with title"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b20000000000/00000001/canvas/cover-with-title", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b20000000000/range/blank-page",
          "type": "Range",
          "label": { "en": ["Blank Page"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b20000000000/00000002/canvas/blank-page", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b20000000000/range/p3",
          "type": "Range",
          "label": { "en": ["Score Pages"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b20000000000/00000003/canvas/p3", "type": "Canvas" },
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b20000000000/00000004/canvas/p4", "type": "Canvas" },
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b20000000000/00000005/canvas/p5", "type": "Canvas" },
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b20000000000/00000006/canvas/p6", "type": "Canvas" },
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b20000000000/00000007/canvas/p7", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b20000000000/range/p8",
          "type": "Range",
          "label": { "en": ["Advertisement"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b20000000000/00000008/canvas/p8", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b20000000000/range/back-cover",
          "type": "Range",
          "label": { "en": ["Back Cover"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b20000000000/00000009/canvas/back-cover", "type": "Canvas" }
          ]
        }
      ]
    }
  ]
```

