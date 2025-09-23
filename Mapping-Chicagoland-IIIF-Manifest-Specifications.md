# Standard Manifest-Level Features
* We are using IIIF Presentation API 3 so the **`@context`** will point to that:
```
"@context":http://iiif.io/api/presentation/3/context.json"
```
* The manifest level **`"label"` property** will use the title of the object
> * Pull this from the metadata extracted from OCHRE.
> * For atlases, the titles will have the alternate title appended by separating the two with a period. 
* The manifest level **`"type"` property** will be set to `"Manifest"'
## Behavior Property
* The **`"behavior"`property** will be set to `"[individuals]"`
> We are not using `"paged"` or `"unordered"`. The stakeholders would like to see each page of the atlas presented individually due to the number of atlases that have two-page spreads. Furthermore, they were concerned that presenting the images side by side might be confusing, given the type of information being displayed. 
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
* The project team identified the primary fields of metadata that should travel with the manifests for each map/atlas. 
* The fields are pulled from OCHRE and then mapped into the manifests.
* Blank fields can be deleted. 

```
"metadata": [
  { "label": { "en": ["Title"] },               "value": { "en": ["[245 $a : $b / $c]"] } },
  { "label": { "en": ["Alternative Title"] },   "value": { "en": ["[246]"] } },
  { "label": { "en": ["Description"] },		"value": { "en": ["[short description of collection it is a part of]"] } },
  { "label": { "en": ["Date"] },		"value": { "en": ["[YYYY]"] } },
  { "label": { "en": ["Language"] },            "value": { "en": ["[008/35–37 → human-readable language]"] } },

  { "label": { "en": ["Creator"] },             "value": { "en": ["[100]"] } },
  { "label": { "en": ["Creator"] },             "value": { "en": ["[110]"] } },
  { "label": { "en": ["Creator"] },             "value": { "en": ["[111]"] } },
  { "label": { "en": ["Place of Publication"] }, "value": { "en": ["[264 _1 $a]"] } },
  { "label": { "en": ["Publisher"] },           "value": { "en": ["[264 _1 $b]"] } },
  { "label": { "en": ["Date Issued"] },         "value": { "en": ["[264 _1 $c]"] } },
  { "label": { "en": ["Copyright Date"] },      "value": { "en": ["[264 _4 $c]"] } },

  { "label": { "en": ["Contributor"] },         "value": { "en": ["[700]"] } },
  { "label": { "en": ["Contributor"] },         "value": { "en": ["[710]"] } },

  { "label": { "en": ["Scale"] },               "value": { "en": ["[255 $a]"] } },

  { "label": { "en": ["Subject"] },             "value": { "en": ["[600 $a $c $d $q  (use FAST if $2=fast)]"] } },
  { "label": { "en": ["Subject"] },             "value": { "en": ["[610 $a  ($2 source)]"] } },
  { "label": { "en": ["Subject"] },             "value": { "en": ["[650 $a  ($2 source)]"] } },
  { "label": { "en": ["Subject (Geographic)"] }, "value": { "en": ["[651 $a  (use FAST if $2=fast)]"] } },

  { "label": { "en": ["Genre/Form"] },          "value": { "en": ["[655 $a  ($2=fast or LCGFT) — repeat, do not concatenate]"] } },
  { "label": { "en": ["Persistent Link"] },     "value": { "en": ["[https://ark.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX]"] } },

  { "label": { "en": ["General Note"] },        "value": { "en": ["[500 $a — repeat, do not concatenate]"] } },

  { "label": { "en": ["Access Rights"] },       "value": { "en": ["[506]"] } },
  { "label": { "en": ["Rights"] },              "value": { "en": ["[540]"] } },
  { "label": { "en": ["Copyright Status"] },    "value": { "en": ["[542]"] } }
]
```  

## Homepage Property
* The **`"homepage"` property** points to the **collection website**, not the Library's home webpage 
```
"homepage": [
 {
   "id": "http://node.uchicago.edu/collections/mappingchicagoland",
   "type": "Text",
   "label": {"en": ["Mapping Chicagoland"]},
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

# Single-Sheet Specific Manifest Features 
## Manifest-Level
### See Also Property
* Single sheet images have the `"seeAlso"` property at the manifest level, not at the canvas level. 
> * The `"seeAlso"` property will have one item linked within the section:
> > * AllMaps Annotation Link: `https://annotations.allmaps.org/maps/XXXXXXXXXXXXXXX/`

```
       "seeAlso": [
    {
      "id": "https://viewer.allmaps.org/?url=https://annotations.allmaps.org/maps/2af28f87acc654ff/",
      "type": "Dataset",
      "format": "application/json",
      "label": { "en": ["Allmaps Georeferencing Data for Map"] },
      "profile": "https://allmaps.org/profile/georeference"
     }
```   

## Structures Property
* The URI structures `"id"` property should follow this pattern: `"https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXXX/range/toc"` 
* The structures `"label"` should list `"Table of Contents"`
* The `"range"` property:
> * range `"id"` property should follow this pattern `"https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXXX/range/sheet"`  
> > example: `"https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/sheet"`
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
          "id": "https://iiif-collection.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/sheet",
          "type": "Range",
          "label": { "en": ["Sheet"] },
          "items": [
            { "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001/canvas/sheet", "type": "Canvas" }
          ]
        }
      ]
    }
  ]
```  

# Atlas-Specific Manifest Features 

## Manifest-Level Features

### Rendering Property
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

## Canvas Level Features
### Non-Map Images
* Non-map content refers to pages that do not contain map content and were not georeferenced (i.e., Covers, pastedowns, fly-leaves, and table of contents)
* The **`"label"` property** for each canvas is reliant on the structuring data generated by the MCL team. 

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
```  

### Map Images
* Map images will follow the same rules as above, with a `"seeAlso"` property added at the canvas level. 
> * The `"seeAlso"` property will have two items linked within the section:
> > * AllMaps Annotation Link: `https://annotations.allmaps.org/maps/XXXXXXXXXXXXXXX/`
> > * Individually cataloged item: `https://iiif-server.lib.uchicago.edu/ark:61001/b2XXXXXXXXXX`

* **Here is an example of a canvas:**  
```
   {
      "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/Index-Map",
      "type": "Canvas",
      "label": { "en": ["Index Map"] },
      "height": 9202,
      "width": 7495,

       "seeAlso": [
    {
      "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91",
      "type": "Dataset",
      "format": "application/json",
      "label": { "en": ["Individually Cataloged Map"] },
    },
    {
      "id": "https://viewer.allmaps.org/?url=https://annotations.allmaps.org/maps/2af28f87acc654ff/",
      "type": "Dataset",
      "format": "application/json",
      "label": { "en": ["Allmaps Georeferencing Data for Map"] },
      "profile": "https://allmaps.org/profile/georeference"
     }
    ],
      "items": [
        {
          "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/Index-Map",
          "type": "AnnotationPage",
          "items": [
            {
              "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/annotation/index-map-image",
              "type": "Annotation",
              "motivation": "painting",
              "body": {
                "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/full/full/0/default.jpg",
                "type": "Image",
                "format": "image/jpeg",
                "height": 9202,
                "width": 7495,
                "service": [
                  {
                    "id": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002",
                    "type": "ImageService2",
                    "profile": "http://iiif.io/api/image/2/level2.json"
                  }
                ]
              },
              "target": "https://iiif-server.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/Index-Map"
            }
          ]
        }
      ]
    },  
```  

## Structures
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

