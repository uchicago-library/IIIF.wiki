# Overview
under construction

# IIIF Foundations
IIIF (International Image Interoperability Framework) is a set of open standards for delivering, displaying, and sharing high-quality and often times complex digital image, audio, and video online at scale. It is community driven with a large international community developing and implementing the IIIF APIs. IIIF is backed by a consortium of leading cultural institutions. ([iiif.io](https://iiif.io/)) 

Core Components:
* IIIF utilizes a common language for describing digital objects in a machine-readable format based on JSON-LD (JavaScript Object Notation for Linked Data).
* IIIF leverages a suite of APIs (Application Programming Interfaces) to standardize the format at which different systems and viewers can access, display, and navigate digital collections.

## IIIF APIs Overview
At the Library, you'll primarily work with two APIs for modeling digital collections: Image API and Presentation API. New versions of these APIS are released periodically, introducing enhancements and feature roll outs. Updates may impact existing workflows, automated manifest generation scripts, or functionality of IIIF-compatible viewers. Due to this, migration to a newer API version should always be discussed in advance with teams who support this infrastructure and resulting workflows. Currently supported APIs and versions are: **Image API 2.0** and **Presentation API 3.0**.

| API           |   Purpose   | Documentation | Function
| ------------- | ------------- | ------------- | -------------
| Image API     | Delivers images in standard zoomable tiles and allows for image transformations (size, region, rotation, quality, format)  | [Image API 2](https://iiif.io/api/image/2.1/)) | Answers "What does it look like?"
| Presentation API | Describes the structure and relationships of digital objects (manifests, canvases, etc.) | [Presentation API 3](https://iiif.io/api/presentation/3.0/) | Answers "What is it, and how should it be modeled?"

Other APIs that exist but are not supported in our deployment: 
* Search API which enables full-text search within an object through the viewer [https://iiif.io/api/search/2.0/](https://iiif.io/api/search/2.0/)

## Core Concepts
|Concept       |  Description  | Example 
|------------- | ------------- | -------------
|Manifest| a JSON-LD document describing a single digital object (single image or multi-image) with information such as how the item should be displayed, utilizing technical, descriptive and structural metadata to model canvases, sequences, structuring, and linking of related services, objects, or data. | a digitized book, photograph, or map
|Canvas| a coordinate surface (page, sheet, slide) on which images can be painted on for annotations | a page of a book 
|Annotation| Associates content like a single image, text, audio, etc. with a specific region of a canvas, the most common being a 'painting annotation' which paints an image onto the canvas | a folio image painted onto a canvas
|Range| dictates the navigational structure of the object for example chapters, map sheets, or a table of contents | "Chapter 1" "Plate 5-10" "Sheet 1-3"
|Collection| groups manifests together, representing a higher-level organizational object or collection | "National Audubon Society Pamphlets 1932-1945"

## Additional Resources
* [Official IIIF site](https://iiif.io/)
* [Presentation API 3.0 Specifications](https://iiif.io/api/presentation/3.0/)
* [Image API 2.0 Specification](https://iiif.io/api/search/2.0/)
* [IIIF Cookbook](https://iiif.io/api/cookbook/)
* [IIIF Community Slack](https://bit.ly/iiif-slack)
* [IIIF Community Tools List ](https://github.com/IIIF/awesome-iiif/)

# Modeling Principles
Modeling refers to the process of structuring and describing digital objects (like books, manuscripts, photographs, and maps) so that they are accurately represented and displayed as well as, easily navigated across in a IIIF viewer. 

Modeling decisions determine how users experience a singular object and more broadly an entire digital collection. The decisions made here will inform how digitization is undertaken as well as the extent at which description and organization of the digital surrogates is handled. 

Questions typically asked during this process include: 
* Object Behavior:
> * How do you want the pages served to the viewer? side-by-side or `paged` , single images or `individuals` and so on
> * Will layering be needed per image? or stitching? 
* Physical Object Structuring: 
> * How should objects be grouped and ordered? 
> * How will structural hierarchies be expressed (e.g., parts, chapters, folios, plates)?
> * How are related images connected (e.g., recto/verso, map sheets, MSI images)?
* Structural Metadata Linking:
> * Utilizing `homePage` to point to a webpage about the object like the collection page
> * Utilizing `rendering` to point to an alternate URI representation of the object like a PDF
> * Utilizing `seeAlso` to link to a dataset such as XML, TEI, EAD or MARC record
> * Utilizing `partOf` to link to other IIIF manifests related to this object 
* Metadata: 
> * What MARC metadata fields should be present in the manifest? 
> * How should individual images or canvases be labeled?

By defining the modeling components up front, it will help to provide clarity and consistency, ensuring the IIIF manifests accurately reflect the physical object or collection. 

## Granularity 
The granularity of our modeling will affect how the user navigates a digital object within the viewer and can impact overall discovery. Manifests should be structured around meaningful intellectual or physical arrangements that replicate how users would normally browse the material. 

Key aspects to keep in mind when planning:
* It standard to have one manifest per digital object.
* One collection-level manifest may be utilized in lieu of one object-level manifest for items that are multi-volume. The collection-level manifest can list each manifest for the individual volumes within it by using the `multi-part` behavior property value ([how-to](https://iiif.io/api/cookbook/recipe/0030-multi-volume/#:~:text=To%20create%20a%20single%20IIIF%20resource%20for%20a,other%20Manifests%20and%20Collections%20within%20its%20items%20property.). 
* One collection-level manifest may group several related items such as a photo series, multi-volume works, or archival series
* Avoid manifests that contain several hundred or even thousand canvases, they can degrade performance within the viewer. Instead, group them into logical parts within smaller manifests and build a collection-level manifest. 





