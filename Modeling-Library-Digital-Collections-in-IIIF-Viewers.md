# Overview
under construction

# IIIF Foundations
IIIF (International Image Interoperability Framework) is a set of open standards for delivering, displaying, and sharing high-quality and often times complex digital image, audio, and video online at scale. It is community driven with a large international community developing and implementing the IIIF APIs. IIIF is backed by a consortium of leading cultural institutions. ([iiif.io](https://iiif.io/))

Core Components:
* IIIF utilizes a common language for describing digital objects in a machine-readable format based on JSON-LD (JavaScript Object Notation for Linked Data).
* IIIF leverages a suite of APIs (Application Programming Interfaces) to standardize the format at which different systems and viewers can access, display, and navigate digital collections.

## IIIF APIs Overview
At the Library, you'll primarily work with two APIs for modeling digital collections: Image API and Presentation API. New versions of these APIS are released periodically, introducing enhancements and feature roll outs. Updates may impact existing workflows, automated manifest generation scripts, or functionality of IIIF-compatible viewers. Due to this, migration to a newer API version should always be discussed in advance with teams who support this infrastructure and resulting workflows. Currently supported APIs and versions are: **Image API 2.0** and **Presentation API 3.0**.

| API           |   Function    | Documentation
| ------------- | ------------- | -------------
| Image API     | Delivers images in standard zoomable tiles and allows for image transformations (size, region, rotation, quality, format)  | [Image API 2](https://iiif.io/api/image/2.1/))
| Presentation API | Describes the structure and relationships of digital objects (manifests, canvases, etc.) | [Presentation API 3](https://iiif.io/api/presentation/3.0/)

Other APIs that exist but are not supported in our deployment: 
* Search API which enables full-text search within an object through the viewer [https://iiif.io/api/search/2.0/](https://iiif.io/api/search/2.0/)

## Core Concepts
|Concept       |  Description  | Example 
|------------- | ------------- | -------------
|Manifest| a JSON-LD document describing a single digital object (single image or multi-image) with information such as how the item should be displayed, utilizing technical, descriptive and structural metadata to model canvases, sequences, structuring, and linking of related services, objects, or data. | A digitized book, photograph, or map
|Canvas|
|Annotation|
|AnnotationPage|
|Range|
|Collection|
