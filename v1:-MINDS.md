### @type: minds/core/dataset/v1.0.0
* **name** [expects: text entry] 
  * corresponds to KG Search *DATASET* card **title** 
* **description** [expects: text entry]
  * corresponds to KG Search *DATASET* card **abstract** 
* **activities** [expects: minds/core/activity/v1.0.0]
* **project** [expects: minds/core/project/v1.0.0]
  * corresponds to KG Search *DATASET* card **project** (link to *PROJECT* card)
* **modality** [expects: minds/core/modality/v1.0.0]
* **containerURL** [expects: URL (to CSCS container)]
  * corresponds to KG Search *DATASET* card **download button**
* **contributors** [expects: minds/core/person/v1.0.0]
  * corresponds to KG Search *DATASET* card **authors** (link to *PERSON* card)
* **dataLink** [expects: ???]
* **DOI** [expects: datacite/core/doi/v1.0.0]
  * corresponds to KG Search *DATASET* card **DOI**
* **embargoStatus** [expects: minds/core/embargostatus/v1.0.0]
  * corresponds to KG Search *DATASET* card **files** accessibility
* **formats** [expects: minds/core/format/v1.0.0]
* **license** [expects: licenses/core/information/v1.0.0]
  * corresponds to KG Search *DATASET* card **license** (link to license terms)
* **owners** [expects: minds/core/person/v1.0.0]
  * corresponds to KG Search *DATASET* card **custodians** (links to *PERSON* card)
* **parcellationAtlas** [expects: minds/core/parcellationatlas/v1.0.0]
  * corresponds to KG Search *DATASET* card **brain atlas** 
* **parcellationRegion** [expects: minds/core/parcellationregion/v1.0.0]
  * corresponds to KG Search *DATASET* card **brain region**  (can link to interactive atlas viewers)
* **publications** [expects: minds/core/publication/v1.0.0]
  * corresponds to KG Search *DATASET* card **related publications** 
* **referenceSpace** [expects: minds/core/referencespace/v1.0.0]
* **specimenGroups** [expects: minds/core/specimengroup/v1.0.0]
* **file** [expects: cscs/core/file/v1.0.0]
  * corresponds to KG Search *DATASET* card **files** 
* **versionOf** [expects: minds/core/dataset/v1.0.0]

### @type: minds/core/placomponent/v1.0.0
* **name** [expects: text entry]
* **description** [expects: text entry]
* **file** [expects: ???]

### @type: minds/core/person/v1.0.0
* **name** [expects: text entry]
* **shortName** [expects: text entry]

### @type: minds/experiment/sample/v1.0.0
* **name** [expects: text entry]
* **methods** [expects: minds/experiment/method/v1.0.0]
* **parcellationAtlas** [expects: minds/core/parcellationatlas/v1.0.0]
* **parcellationRegion** [expects: minds/core/parcellationregion/v1.0.0]
* **file** [expects: cscs/core/file/v1.0.0]

### @type: minds/core/specimengroup/v1.0.0
* **name** [expects: text entry]
* **subjects** [expects: minds/experiment/subject/v1.0.0]

### @type: minds/experiment/subject/v1.0.0
* **name** [expects: text entry]
* **age** [expects: text entry (number unit)]
* **ageCategory** [expects: minds/core/agecategory/v1.0.0]
* **genotype** [expects: text entry]
* **sex** [expects: minds/core/sex/v1.0.0]
* **species** [expects: minds/core/species/v1.0.0]
* **samples** [expects: minds/experiment/sample/v1.0.0]
* **strain** [expects: text entry]
* **weight** [expects: text entry (number unit)]

***

### @type: minds/core/activity/v1.0.0
* **name** [expects: text entry]
* **description** [expects: text entry]
* **approval** [expects: minds/ethics/approval/v1.0.0]
* **authority** [expects: minds/ethics/authority/v1.0.0]
* **methods** [expects: minds/experiment/method/v1.0.0]
* **preparation** [expects: minds/core/preparation/v1.0.0]
* **protocol** [expects: minds/experiment/protocol/v1.0.0]

### @type: minds/core/agecategory/v1.0.0
* **name** [expects: text entry]

### @type: minds/ethics/approval/v1.0.0
* **name** [expects: text entry]
* **generatedBy** [expects: minds/ethics/authority/v1.0.0]

### @type: minds/ethics/authority/v1.0.0
* **name** [expects: text entry]

### @type: brainviewer/viewer/link/v1.0.0
* **link** [expects: URL]
* **alias** [expects: text entry]
* **referenceToSample** [expects: minds/experiment/sample/v1.0.0]
* **referenceToDataset** [expects: minds/core/dataset/v1.0.0]

### @type: minds/core/embargostatus/v1.0.0
* **name** [expects: text entry]

### @type: hbppreview/core/filepreview/v1.0.0
* **previewURL** [expects: URL]
* **isPreviewAnimated** [expects: boolean]
* **staticImageUrl** [expects: URL]
* **thumbnailImageUrl** [expects: URL]
* **file** [expects: cscs/core/file/v1.0.0]

### @type: minds/core/format/v1.0.0
* **name** [expects: text entry]

### @type: minds/core/licenseType/v1.0.0
* **name** [expects: text entry]

### @type: minds/experiment/method/v1.0.0
* **name** [expects: text entry]

### @type: minds/core/method/v1.0.0
* **name** [expects: text entry]

### @type: neuroglancer/viewer/neuroglancer/v1.0.0
* **alias** [expects: text entry]
* **postfix** [expects: ???]
* **dataset** [expects: minds/core/dataset/v1.0.0]

### @type: minds/core/parcellationatlas/v1.0.0
* **name** [expects: text entry]

### @type: minds/core/parcellationregion/v1.0.0
* **name** [expects: text entry]
* **alias** [expects: text entry]
* **ontologicalTerm** [expects: ontologies/core/parcellationregion/v1.0.1]
* **viewerURL** [expects: URL ???]

### @type: minds/core/preparation/v1.0.0
* **name** [expects: text entry]

### @type: minds/experiment/protocol/v1.0.0
* **name** [expects: text entry]

### @type: minds/core/publication/v1.0.0
* **name** [expects: text entry]
* **DOI** [expects: text entry (doi) ???]
* **authors** [expects: minds/core/person/v1.0.0]
* **cite** [expects: text entry]

### @type: minds/core/referencespace/v1.0.0
* **name** [expects: text entry]

### @type: minds/prov/role/v1.0.0
* **name** [expects: text entry]

### @type: neuroglancer/seeg/coordinate/v1.0.0
* **name** [expects: text entry]
* **referenceSpace** [expects: text entry ???]
* **dataset** [expects: minds/core/dataset/v1.0.0]

### @type: minds/core/sex/v1.0.0
* **name** [expects: text entry]

### @type: minds/core/softwareagent/v1.0.0
* **name** [expects: text entry]
* **description** [expects: text entry]

### @type: minds/core/species/v1.0.0
* **name** [expects: text entry]
* **ontologicalTerm** [expects: ontologies/core/organism/v1.0.0]

### @type: minds/core/modality/v1.0.0
* **name** [expects: text entry]