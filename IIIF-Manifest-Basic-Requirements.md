# under construction
# Standard Manifest-Level Features
* We are using IIIF Presentation API 3 so the **`@context`** will point to that:

```
"@context": "http://iiif.io/api/presentation/3/context.json",
```

* The manifest level **`"label"` property** will use the title of the object
> * A placeholder title may be necessary if the objects are not cataloged yet and will be replaced during the 2nd round of manifest editing when the metadata fields are enhanced.

* The manifest level **`"type"` property** will be set to `"Manifest"'

## Behavior Property
* For books, 1-up, set to `"paged"` to display two images side-by-side 
* For books, 2-page spreads set to `"individuals"` to display one image at a time
* For photographs with no particular order, set to `"unordered"` 
* For objects captured in parts running left-to-right set to `"continuous"`, which will display the images as a single continuous image

## Rights Property
* For the **`"rights"` property** insert `"http://creativecommons.org/licenses/by-nc/4.0/"`

## Required Statement Property
* The **`"requiredStatement"` property** will refer to the holding institution
```
"requiredStatement":{
  "label": {"en": ["Attribution"]}, 
  "value": {"en": {["insert-holding-institution"]}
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

## Rendering Property
* The **`"rendering"` property** provides the URI of an alternate representation of the current resource, in this case, a structured PDF.
* We want to use our structured OCR'd PDFs for users, where possible, which is why we point to our PDF version. 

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

* The **`"label"` property** for each canvas is reliant on the structuring data generated by the project team. 

* **Here is an example of a canvas:**  

```
"items": [
    {
      "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001/canvas/cover",
      "type": "Canvas",
      "label": { "en": ["Cover"] },
      "height": 9259,
      "width": 7481,
      "items": [
        {
          "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001/canvas/cover",
          "type": "AnnotationPage",
          "items": [
            {
              "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001/annotation/cover-image",
              "type": "Annotation",
              "motivation": "painting",
              "body": {
                "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001/full/full/0/default.jpg",
                "type": "Image",
                "format": "image/jpeg",
                "height": 9259,
                "width": 7481,
                "service": [
                  {
                    "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001",
                    "type": "ImageService2",
                    "profile": "http://iiif.io/api/image/2/level2.json"
                  }
                ]
              },
              "target": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001/canvas/cover" 
            }
          ]
        }
      ]
    },
    {
      "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/p2",
      "type": "Canvas",
      "label": { "en": ["Page 2"] },
      "height": 9259,
      "width": 7481,
      "items": [
        {
          "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/p2",
          "type": "AnnotationPage",
          "items": [
            {
              "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/annotation/p2-image",
              "type": "Annotation",
              "motivation": "painting",
              "body": {
                "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/full/full/0/default.jpg",
                "type": "Image",
                "format": "image/jpeg",
                "height": 9259,
                "width": 7481,
                "service": [
                  {
                    "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002",
                    "type": "ImageService2",
                    "profile": "http://iiif.io/api/image/2/level2.json"
                  }
                ]
              },
              "target": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/p2" 
            }
          ]
        }
      ]
    }
```  
## Structures
* Structuring is not required for single-page items, for example, for photographs where the reverse side was not captured. 
* The URI structures `"id"` property should follow this pattern: `"https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXXX/range/toc"` 
* The structures `"label"` should list `"Table of Contents"`
* The `"range"` property:
> * range `"id"` property should follow this pattern `"https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXXX/range/insert-structure-label"`  
> > example:
> > > 1. For page types (i.e., cover, fly-leaf, pastedown): `"https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/cover"`
> > > 2. For page numbers (i.e., 1, 2,3, 4): `"https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/p3"`
> * canvas `"id"` property should have the corresponding canvas URI 

**Example Structure:**  

```
"structures": [
    {
      "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/toc",
      "type": "Range",
      "label": {"en": ["Table of Contents"]},
      "items": [
        {
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/cover",
          "type": "Range",
          "label": { "en": ["Cover"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001/canvas/cover", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/index-map",
          "type": "Range",
          "label": { "en": ["Index Map"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/Index-Map", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/p3",
          "type": "Range",
          "label": { "en": ["3"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000003/canvas/p3", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/p4",
          "type": "Range",
          "label": { "en": ["4"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000004/canvas/p4", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/back-cover",
          "type": "Range",
          "label": { "en": ["Back Cover"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000013/canvas/p13", "type": "Canvas" }
          ]
        }
      ]
    }
  ]
```
