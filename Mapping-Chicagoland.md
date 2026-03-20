# Manifest Templates and Sample Manifests
* [Full-Book Atlas](https://github.com/uchicago-library/IIIF/blob/ed10a91292971352d8b979e2ae05e487986e6359/full_atlas_template)
* [Individually Catalogued Atlas Map](https://github.com/uchicago-library/IIIF/blob/ed10a91292971352d8b979e2ae05e487986e6359/atlas_single_sheet_template)
* [Sheet Map](https://github.com/uchicago-library/IIIF/blob/ed10a91292971352d8b979e2ae05e487986e6359/sheet_map_template)
* [Sheet Map with Multiple Images](https://github.com/uchicago-library/IIIF/blob/ed10a91292971352d8b979e2ae05e487986e6359/multi_image_maps_template)
* [SSMC Example Manifest](https://github.com/uchicago-library/IIIF/blob/bd16bceff84c9f55f837a47cbba470366d9fff43/SSMC_example_manifest.json)


# Standard Manifest-Level Features
* We are using IIIF Presentation API 3 so the **`@context`** will point to that:
```
"@context":http://iiif.io/api/presentation/3/context.json"
```
* The manifest level `"URI"` should point to the manifest server: `https://iiif-manifest.lib.uchicago.edu/<arkID>`
* The manifest level **`"type"` property** will be set to `"Manifest"'
* The manifest level **`"label"` property** will use the title of the object
> * Pull this from the metadata extracted from OCHRE.
> * For atlases, the titles will have the alternate title appended by separating the two with a period. 
## Behavior Property
* The **`"behavior"`property** will be set to `"[individuals]"` for atlases or multi-sheet maps, `"[non-paged]"` for single sheet maps. 
> Note for Atlases: We are not using `"paged"` or `"unordered"`. The stakeholders would like to see each page of the atlas presented individually due to the number of atlases that have two-page spreads. Furthermore, they were concerned that presenting the images side by side might be confusing, given the type of information being displayed. 
## Rights Property
* For the **`"rights"` property** insert `"http://creativecommons.org/licenses/by-nc/4.0/"`
## Required Statement Property
* The **`"requiredStatement"` property** will refer to the holding institution
```
"requiredStatement":{
  "label": {"en": ["Attribution"]}, 
  "value": {"en": {["<holding_institution>"]}
}
```
## Metadata Property
* The project team identified the primary fields of metadata that should travel with the manifests for each map/atlas. 
* The fields are pulled from OCHRE and then mapped into the manifests.
* Blank fields must be deleted. 

```
"metadata": [
  { "label": { "en": ["Title"] },               "value": { "en": ["<245 $a : $b / $c>"] } },
  { "label": { "en": ["Alternative Title"] },   "value": { "en": ["<246>"] } },
  { "label": { "en": ["Description"] },		"value": { "en": ["<short description of collection it is a part of>"] } },
  { "label": { "en": ["Date"] },		"value": { "en": ["<YYYY>"] } },
  { "label": { "en": ["Language"] },            "value": { "en": ["<008/35–37 → human-readable language>"] } },

  { "label": { "en": ["Creator"] },             "value": { "en": ["<100>"] } },
  { "label": { "en": ["Creator"] },             "value": { "en": ["<110>"] } },
  { "label": { "en": ["Creator"] },             "value": { "en": ["<111>"] } },
  { "label": { "en": ["Place of Publication"] }, "value": { "en": ["<264 _1 $a>"] } },
  { "label": { "en": ["Publisher"] },           "value": { "en": ["<264 _1 $b>"] } },
  { "label": { "en": ["Date Issued"] },         "value": { "en": ["<264 _1 $c>"] } },
  { "label": { "en": ["Copyright Date"] },      "value": { "en": ["<264 _4 $c>"] } },

  { "label": { "en": ["Contributor"] },         "value": { "en": ["<700>"] } },
  { "label": { "en": ["Contributor"] },         "value": { "en": ["<710>"] } },

  { "label": { "en": ["Scale"] },               "value": { "en": ["<255 $a>"] } },

  { "label": { "en": ["Subject"] },             "value": { "en": ["<600 $a $c $d $q  (use FAST if $2=fast)>"] } },
  { "label": { "en": ["Subject"] },             "value": { "en": ["<610 $a  ($2 source)>"] } },
  { "label": { "en": ["Subject"] },             "value": { "en": ["<650 $a  ($2 source)>"] } },
  { "label": { "en": ["Subject (Geographic)"] }, "value": { "en": ["<651 $a  (use FAST if $2=fast)>"] } },

  { "label": { "en": ["Genre/Form"] },          "value": { "en": ["<655 $a  ($2=fast or LCGFT) — repeat, do not concatenate>"] } },
  { "label": { "en": ["Persistent Link"] },     "value": { "en": ["<https://ark.lib.uchicago.edu/ark:61001/<arkID>>"] } },

  { "label": { "en": ["General Note"] },        "value": { "en": ["<500 $a — repeat, do not concatenate>"] } },

  { "label": { "en": ["Access Rights"] },       "value": { "en": ["<506>"] } },
  { "label": { "en": ["Rights"] },              "value": { "en": ["<540>"] } },
  { "label": { "en": ["Copyright Status"] },    "value": { "en": ["<542>"] } }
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
> > `https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/file.vaf.tif/full/max/0/default.jpg`
> * For IIIF Image API, we utilize Image Service 3 (see below). 

```
"thumbnail": [
    {
      "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/file.vaf.tif/full/500,/0/default.jpg",
      "type": "Image",
      "format": "image/jpeg",
      "service": [
        {
          "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/file.vaf.tif/info.json",
          "protocol": "http://iiif.io/api/image",
          "type": "ImageService3",
          "profile": "level2"
        }
          ]
        }
      ]  
```

# Standard Canvas Level Features
* For every image a canvas and corresponding annotation (motivation as "painting") are needed. 
* For every canvas the image height and width are needed at the canvas level and at the annotation level. 

--------editing everything below here----------
## Image Service API for Each Canvas
* The Image Service API should always be for a single page object:  
```
"service": [
    {
      "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/file.vaf.tif/info.json",
      "protocol": "http://iiif.io/api/image",
      "type": "ImageService3",
      "profile": "level2"
    }
]
```  


* The Image Service API should always be for a multiple paged object: 
```
"service": [
    {
      "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/<imageNum>/file.vaf.tif/info.json",
      "protocol": "http://iiif.io/api/image",
      "type": "ImageService3",
      "profile": "level2"
    }
]
```  


## ID Property or URI Patterns
### For a single page object
* The **`"id"` property** is a URI that identifies the resource. Here is the hierarchy and pattern used for Atlases: 

> * **Canvas**   
`"id": https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/single/canvas/single`

> * **AnnotationPage (painting annotations)**  
`"id": https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/single/canvas/image_single`

> > * **Annotation (painting): Target**   
> `"id": https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/single/annotation/image_single`  

> > > * **Annotation (painting): body:Image**   
> > > `"id":https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/file.vaf.tif/full/max/0/default.jpg`  

> > > > * **Annotation (painting): ImageService**   
> > > > `"id":https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/file.vaf.tif/info.json`  
  
* The Canvas **`"target"`** should match the Canvas `"id"`
> `"id": https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/single/canvas/single`

### For a multiple paged object
* The **`"id"` property** is a URI that identifies the resource. Here is the hierarchy and pattern used for Atlases: 

> * **Canvas**   
`"id": https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/<imageNum>/canvas/<imageNum>`

> * **AnnotationPage (painting annotations)**  
`"id": https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/<imageNum>/canvas/image_<imageNum> `

> > * **Annotation (painting): Target**   
> `"id": https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/<imageNum>/annotation/image_<imageNum>`  

> > > * **Annotation (painting): body:Image**   
> > > `"id":https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/<imageNum>/file.vaf.tif/full/max/0/default.jpg`  

> > > > * **Annotation (painting): ImageService**   
> > > > `"id":https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/<imageNum>/file.vaf.tif/info.json`  
  
* The Canvas **`"target"`** should match the Canvas `"id"`
> `"id": https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/<imageNum>/canvas/<imageNum>`


# Single-Sheet Specific Manifest Features 
* Includes individually cataloged atlas sheet maps
## Manifest-Level
### See Also Property
* Single sheet images have the `"seeAlso"` property at the manifest level, not at the canvas level. 
> * The `"seeAlso"` property will have one item linked within the section:
> > * AllMaps Annotation Link Types:
> > >  * For MCL Maps: `https://annotations.allmaps.org/maps/<allmaps_identifier>/` 
> > >  * For SSMC Maps: `https://annotations.allmaps.org/images/<allmaps_identifier>/` 


```
  "seeAlso": [
    {
      "id": "https://annotations.allmaps.org/maps/8dc6ced5da6b8b34",
      "type": "AnnotationPage",
      "format": "application/ld+json",
      "label": { "en": ["Allmaps Georeferencing Data"] },
      "profile": "https://iiif.io/api/extension/georef"
    }
  ]
```  
#### Multiple Sub-links within `seeAlso` Property

```
    "seeAlso": [
      {
          "id": "https://annotations.allmaps.org/maps/167473e4e1d35298/",
          "type": "AnnotationPage",
          "format": "application/ld+json",
          "label": { "en": ["Allmaps Georeferencing Data for Map 1"]},
          "profile": "https://iiif.io/api/extension/georef"
      },
      {
          "id": "https://annotations.allmaps.org/maps/d13c8f070e09eff2/",
          "type": "AnnotationPage",
          "format": "application/ld+json",
          "label": { "en": ["Allmaps Georeferencing Data for Map 2"] },
          "profile": "https://iiif.io/api/extension/georef"
      },
      {
          "id": "https://annotations.allmaps.org/maps/e1fa0b99ec6cda05/",
          "type": "AnnotationPage",
          "format": "application/ld+json",
          "label": { "en": ["Allmaps Georeferencing Data for Map 3"] },
          "profile": "https://iiif.io/api/extension/georef"
      },
      {
        "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>",
        "type": "Dataset",
        "format": "application/json",
        "label": { "en": ["Individually Cataloged Map"] },
      },
    ],
```



### Part Of Property for Atlas Sheets
* Update 12/25 We are not utilizing the `"partOf"` property. We are instead creating an additional `"seeAlso"` that will contain the Node hyperlink to the object that is part of the item. 
* Atlas sheet images that were individually cataloged have the `"partOf"` property at the manifest level, not at the canvas level. 
> * The `"partOf"` property will have one item linked within the section, the full book atlas permalink that it corresponds to. 

```
       "partOf": [{"id": "http://iiif-manifest.lib.uchicago.edu/<arkID>", "type": "Manifest"}],
```    


# Atlas-Specific Manifest Features 
## PDF File Naming Patterns
### File Naming Pattern for a Single PDF
`https://iiif-image.lib.uchicago.edu/object/ark:61001/<arkID>/file.pdf`

### File Naming Pattern for Multi-part PDFs

`https://iiif-image.lib.uchicago.edu/object/ark:61001/<arkID>/file-1.pdf`

`https://iiif-image.lib.uchicago.edu/object/ark:61001/<arkID>/file-2.pdf`

## Manifest-Level Features

### Rendering Property
* The **`"rendering"` property** provides the URI of an alternate representation of the current resource, in this case, a structured PDF.
* For a single pdf:
```
"rendering": [
 {
   "id": "https://iiif-image.lib.uchicago.edu/object/ark:61001/<arkID>/file.pdf",
   "type": "Text",
   "label": {"en": ["Download as PDF"]},
   "format": "application/pdf"
 }
]  
```

* For multi part pdfs:
```
"rendering": [
 {
   "id": "https://iiif-image.lib.uchicago.edu/object/ark:61001/<ark-id>/file-1.pdf",
   "type": "Text",
   "label": {"en": ["Volume 1: Download as PDF"]},
   "format": "application/pdf"
 },
 {
   "id": "https://iiif-image.lib.uchicago.edu/object/ark:61001/<ark-id>/file-2.pdf",
   "type": "Text",
   "label": {"en": ["Volume 2: Download as PDF"]},
   "format": "application/pdf"
  }
]  
```


## Canvas Level Features
### Non-Map Images
* Non-map content refers to pages that do not contain map content and were not georeferenced (i.e., Covers, pastedowns, fly-leaves, and table of contents)
* The **`"label"` property** for each canvas is reliant on the structuring data generated by the MCL team. 

* **Here is an example of a single page object canvas:**  

```
"items": [
    {
      "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/single/canvas/single,
      "type": "Canvas",
      "label": { "en": ["Cover"] },
      "height": 9259,
      "width": 7481,
      "items": [
        {
          "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/single/canvas/image_single",
          "type": "AnnotationPage",
          "items": [
            {
              "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/single/annotation/image_single",
              "type": "Annotation",
              "motivation": "painting",
              "body": {
                "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/file.vaf.tif/full/max/0/default.jpg",
                "type": "Image",
                "format": "image/jpeg",
                "height": 9259,
                "width": 7481,
                "service": [
                  {
                    "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/file.vaf.tif/info.json",
                    "protocol": "http://iiif.io/api/image",
                    "type": "ImageService3",
                    "profile": "level2"
                  }
                ]
              },
              "target": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/single/canvas/single" 
            }
          ]
        }
      ]
    },
```  

* **Here is an example of a multi page object canvas array:**  

```
"items": [
    {
      "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000001/canvas/00000001,
      "type": "Canvas",
      "label": { "en": ["Cover"] },
      "height": 9259,
      "width": 7481,
      "items": [
        {
          "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000001/canvas/image_00000001",
          "type": "AnnotationPage",
          "items": [
            {
              "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000001/annotation/image_00000001",
              "type": "Annotation",
              "motivation": "painting",
              "body": {
                "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000001/file.vaf.tif/full/max/0/default.jpg",
                "type": "Image",
                "format": "image/jpeg",
                "height": 9259,
                "width": 7481,
                "service": [
                  {
                    "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000001/file.vaf.tif/info.json",
                    "protocol": "http://iiif.io/api/image",
                    "type": "ImageService3",
                    "profile": "level2"
                  }
                ]
              },
              "target": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000001/canvas/00000001" 
            }
          ]
        }
      ]
    },
        {
      "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkId>/00000002/canvas/00000002,
      "type": "Canvas",
      "label": { "en": ["Pastedown"] },
      "height": 9258,
      "width": 7482,
      "items": [
        {
          "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000002/canvas/image_00000002",
          "type": "AnnotationPage",
          "items": [
            {
              "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000002/annotation/image_00000002",
              "type": "Annotation",
              "motivation": "painting",
              "body": {
                "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000002/file.vaf.tif/full/max/0/default.jpg",
                "type": "Image",
                "format": "image/jpeg",
                "height": 9258,
                "width": 7482,
                "service": [
                  {
                    "id": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000002/file.vaf.tif/info.json",
                    "protocol": "http://iiif.io/api/image",
                    "type": "ImageService3",
                    "profile": "level2"
                  }
                ]
              },
              "target": "https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/00000002/canvas/00000002" 
            }
          ]
        }
      ]
    },
```  

### Map Images
* Map images will follow the same rules as above, with a `"seeAlso"` property added at the canvas level. 
> * The `"seeAlso"` property will have two items linked within the section:
> > * AllMaps Annotation Link: `https://annotations.allmaps.org/<allmaps URL>`
> > * Individually cataloged item: `https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>`

* **Here is an example of a canvas:**  
```
   {
      "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/00000002",
      "type": "Canvas",
      "label": { "en": ["Index"] },
      "height": 9202,
      "width": 7495,

       "seeAlso": [
    {
      "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91",
      "type": "Dataset",
      "format": "application/json",
      "label": { "en": ["Individually Cataloged Map"] },
    },
    {
      "id": "https://annotations.allmaps.org/maps/2af28f87acc654ff/",
      "type": "AnnotationPage",
      "format": "application/ld+json",
      "label": { "en": ["Allmaps Georeferencing Data"] },
      "profile": "http://iiif.io/api/extension/georef"
     }
    ],
      "items": [
        {
          "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/image_00000002",
          "type": "AnnotationPage",
          "items": [
            {
              "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/annotation/image_00000002",
              "type": "Annotation",
              "motivation": "painting",
              "body": {
                "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/file.vaf.tif/full/max/0/default.jpg",
                "type": "Image",
                "format": "image/jpeg",
                "height": 9202,
                "width": 7495,
                "service": [
                  {
                    "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/file.vaf.tif/info.json",
                    "protocol": "http://iiif.io/api/image
                    "type": "ImageService3",
                    "profile": "level2"
                  }
                ]
              },
              "target": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/00000002"
            }
          ]
        }
      ]
    },  
```  

## Structures for Atlases and Multi-Sheet Objects
* The URI structures `"id"` property should follow this pattern: `"https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/range/toc"` 
* The structures `"label"` should list `"Table of Contents"`
* The `"range"` property:
> * range `"id"` property should follow this pattern `"https://iiif-image.lib.uchicago.edu/ark:61001/<arkID>/range/<range-number>"`  
> > example:
> > >  `"https://iiif-manifest.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/1"` 

> * canvas `"id"` property should have the corresponding canvas URI 

**Example Structure:**  

```
"structures": [
    {
      "id": "https://iiif-manifest.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/toc",
      "type": "Range",
      "label": {"en": ["Table of Contents"]},
      "items": [
        {
          "id": "https://iiif-manifest.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/1",
          "type": "Range",
          "label": { "en": ["Cover"] },
          "items": [
            { "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000001/canvas/00000001", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-manifest.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/2",
          "type": "Range",
          "label": { "en": ["Index"] },
          "items": [
            { "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000002/canvas/00000002", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-manifest.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/3",
          "type": "Range",
          "label": { "en": ["Body"] },
          "items": [
            { "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000003/canvas/00000003", "type": "Canvas" },
            { "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000004/canvas/00000004", "type": "Canvas" }
          ]
        },
        {
          "id": "https://iiif-manifest.lib.uchicago.edu/object/ark:61001/b2v51db9xg91/range/4",
          "type": "Range",
          "label": { "en": ["Cover"] },
          "items": [
            { "id": "https://iiif-image.lib.uchicago.edu/ark:61001/b2v51db9xg91/00000013/canvas/00000013", "type": "Canvas" }
          ]
        }
      ]
    }
  ]
```
##  Collection-level Manifests for Multi-Volume Titles
Collection-level IIIF manifests are used in the Mapping Chicagoland project to represent atlases that consist of multiple logical volumes or parts, while preserving clear navigation and viewer performance. This section outlines the IIIF modeling patterns used to generate a parent (collection-level) manifest that groups one or more volume-level atlas manifests into a coherent whole. It documents both standard approaches and known exceptions driven by atlas digitization practices, ARK assignment, and LDR directory structure. The following sections describe how atlas-level manifests are composed, how volume manifests are referenced, and how different multi-volume atlas scenarios—such as single versus multiple ARK IDs and shared versus separated directory structures—are handled in a consistent and predictable way.

### Multi-Volume Titles with a Single ARK ID
```
{
  "@context": "http://iiif.io/api/presentation/3/context.json",
  "id": "http://iiif-manifest.lib.uchicago.edu/<ark-id>/manifest.json",
  "type": "Collection",
  "label": {
    "en": [
      "<title>"
    ]
  },
  "items": [
    {
      "id": "http://iiif-manifest.lib.uchicago.edu/<ark-id>/00000001/manifest.json",
      "type": "Manifest",
      "label": {
        "en": [
          "<Volume 1>"
        ]
      }
    },
    {
      "id": "http://iiif-manifest.lib.uchicago.edu/<ark-id>/00000002/manifest.json",
      "type": "Manifest",
      "label": {
        "en": [
          "<Volume 2>"
        ]
      }
    }
  ]
}
```

### Multi-Volume Titles with a Single ARK ID, Single Directory 

```{
  "@context": "http://iiif.io/api/presentation/3/context.json",
  "id": "http://iiif-manifest.lib.uchicago.edu/<ark-id>/manifest.json",
  "type": "Collection",
  "label": {
    "en": [
      "<title>"
    ]
  },
  "items": [
    {
      "id": "http://iiif-manifest.lib.uchicago.edu/<ark-id>/manifest-1.json",
      "type": "Manifest",
      "label": {
        "en": [
          "<Volume 1>"
        ]
      }
    },
    {
      "id": "http://iiif-manifest.lib.uchicago.edu/<ark-id>/manifest-2.json",
      "type": "Manifest",
      "label": {
        "en": [
          "<Volume 2>"
        ]
      }
    }
  ]
}
```

### Multi-Volume Titles with Multiple ARK IDs

```
{
  "@context": "http://iiif.io/api/presentation/3/context.json",
  "id": "http://iiif-manifest.lib.uchicago.edu/<ark-id>/manifest.json",
  "type": "Collection",
  "label": {
    "en": [
      "<title>"
    ]
  },
  "items": [
    {
      "id": "http://iiif-manifest.lib.uchicago.edu/<ark-id>/manifest-1.json",
      "type": "Manifest",
      "label": {
        "en": [
          "<Volume 1>"
        ]
      }
    },
    {
      "id": "http://iiif-manifest.lib.uchicago.edu/<ark-id>/manifest-1.json",
      "type": "Manifest",
      "label": {
        "en": [
          "<Volume 2>"
        ]
      }
    }
  ]
}
```