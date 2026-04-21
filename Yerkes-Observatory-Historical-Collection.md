##  Collection-level Manifests for Multi-Volume Titles
Collection-level IIIF manifests are used in the Yerkes Observatory Historical Collection to represent logbooks that consist of multiple logical volumes or parts, while preserving clear navigation and viewer performance. This section outlines the IIIF modeling patterns used to generate a parent (collection-level) manifest that groups one or more volume-level atlas manifests into a coherent whole. It documents both standard approaches and known exceptions driven by collection practices, ARK assignment, and LDR directory structure. The following sections describes how different multi-volume logbook are represented in collection-level manifests —such as single versus multiple ARK IDs and shared versus separated directory structures—are handled in a consistent and predictable way.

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