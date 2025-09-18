# Atlas Manifests
## Key Components: 
### Manifest-Level
* The manifest `"label"` property will use the title of the atlas 
* The `"behavior"` property will be set to `"[individuals]"`
> We are not using `"paged"` or `"unordered"`. The stakeholders would like to see each page of the atlas presented individually due to the number of atlases that have two-page spreads. Furthermore, they were concerned that presenting the images side by side might be confusing, given the type of information being displayed. 
* For the `"rights"` property insert `"[https://creativecommons.org/licenses/by-nc-sa/4.0/"`
* The `"requiredStatement"` will refer to the holding institution
> `"label": {"en": ["Attribution"]}, "value": {"en": {["insert-holding-institution"]}`
* The `"metadata"` property will have a specific set of fields pulled from ODS. The exact fields can be found [here](https://github.com/uchicago-library/IIIF/blob/0bacd358f1ba53db059823ed1da6ebeed350226d/mcl-manifest-metadata). 

* The `"homepage"` property points to the **collection website**, not the Library's home webpage 
> example:
> ```
> "homepage": [
>  {
> "id": "http://node.uchicago.edu/collections/mappingchicagoland",
> "type": "Text",<br>
> label": {"en": ["Mapping Chicagoland"]},
> "format": "text/html"
>  }
> ]


* The `"rendering"` property provides the URI of an alternate representation of the current resource, in this case, a structured PDF.
> example:
> ```
> "rendering": [
>  {
> "id": "https://iiif-server.lib.uchicago.edu/object/ark:61001/bXXXXXXXXXXX/file.pdf",
> "type": "Text",
> label": {"en": ["Download as PDF"]},
> "format": "application/pdf"
>  }
> ] 


* `"thumbnail"`