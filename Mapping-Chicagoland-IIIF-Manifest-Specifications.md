# Atlas Manifests
## Key Components: 
### Manifest-Level
* at the manifest level the `"label"` insert the title of the atlas 
* `"behavior"` insert `"[individuals]"`
> We are not using `"paged"` or `"unordered"`. The stakeholders would like to see each page of the atlas presented individually due to the number of atlases that have two-page spreads. Furthermore, they were concerned that presenting the images side by side might be confusing, given the type of information being displayed. 
* `"rights"` insert `"[https://creativecommons.org/licenses/by-nc-sa/4.0/"`
* `"requiredStatement"` will refer to the holding institution
> `"label": {"en": ["Attribution"]}, "value": {"en": {["insert-holding-institution"]}`
* The `"metadata"` section will have a specific set of fields pulled from ODS. The exact fields can be found [here](https://github.com/uchicago-library/IIIF/blob/0bacd358f1ba53db059823ed1da6ebeed350226d/mcl-manifest-metadata). 

* `"homepage"` 
> example:
> ```
> "homepage": [
> {
> "id": "https://iiif-server.lib.uchicago.edu/object/ark:61001/bXXXXXXXXXXX/file.pdf",
> "type": "Text",<br>
> label": {"en": ["Mapping Chicagoland"]},
> "format": "text/html"
>   }
> ]
```

* `"rendering"`
* `"thumbnail"`