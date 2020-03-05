## MINDS/CORE 

### @type: minds/core/activity/v1.0.0
* **name** [expects: free text]
* **description** [expects: free text]
* **approval** [expects: minds/ethics/approval/v1.0.0]
* **authority** [expects: minds/ethics/authority/v1.0.0]
* **methods** [expects: minds/experiment/method/v1.0.0]
* **preparation** [expects: minds/core/preparation/v1.0.0]
* **protocol** [expects: minds/experiment/protocol/v1.0.0]

### @type: minds/core/agecategory/v1.0.0
* **name** [expects: free text]

### @type: minds/core/dataset/v1.0.0
* **name** [expects: free text] 
* **description** [expects: free text]
* **activities** [expects: minds/core/activity/v1.0.0]
* **project** [expects: minds/core/project/v1.0.0]
* **modality** [expects: minds/core/modality/v1.0.0]
* **containerURL** [expects: free text (URL to CSCS container) ???]
* **contributors** [expects: minds/core/person/v1.0.0]
* **dataLink** [expects: free text ???]
* **DOI** [expects: datacite/core/doi/v1.0.0]
* **embargoStatus** [expects: minds/core/embargostatus/v1.0.0]
* **formats** [expects: minds/core/format/v1.0.0]
* **license** [expects: licenses/core/information/v1.0.0]
* **owners** [expects: minds/core/person/v1.0.0]
* **parcellationAtlas** [expects: minds/core/parcellationatlas/v1.0.0]
* **parcellationRegion** [expects: minds/core/parcellationregion/v1.0.0]
* **publications** [expects: minds/core/publication/v1.0.0]
* **referenceSpace** [expects: minds/core/referencespace/v1.0.0]
* **specimenGroups** [expects: minds/core/specimengroup/v1.0.0]
* **file** [expects: cscs/core/file/v1.0.0]
* **versionOf** [expects: minds/core/dataset/v1.0.0]

### @type: minds/core/embargostatus/v1.0.0
* **name** [expects: free text]

### @type: minds/core/format/v1.0.0
* **name** [expects: free text]

### @type: minds/core/licenseType/v1.0.0
* **name** [expects: free text]

### @type: minds/core/method/v1.0.0
* **name** [expects: free text]

### @type: minds/core/modality/v1.0.0
* **name** [expects: free text]

### @type: minds/core/person/v1.0.0
* **name** [expects: free text]
* **shortName** [expects: free text]

### @type: minds/core/placomponent/v1.0.0
* **name** [expects: free text]
* **description** [expects: free text]
* **file** [expects: ???]

### @type: minds/core/preparation/v1.0.0
* **name** [expects: free text]

### @type: minds/core/publication/v1.0.0
* **name** [expects: free text]
* **DOI** [expects: text entry (doi) ???]
* **authors** [expects: minds/core/person/v1.0.0]
* **cite** [expects: free text]

### @type: minds/core/referencespace/v1.0.0
* **name** [expects: free text]

### @type: minds/core/sex/v1.0.0
* **name** [expects: free text]

### @type: minds/core/softwareagent/v1.0.0
* **name** [expects: free text]
* **description** [expects: free text]

### @type: minds/core/species/v1.0.0
* **name** [expects: free text]
* **ontologicalTerm** [expects: ontologies/core/organism/v1.0.0]

### @type: minds/core/specimengroup/v1.0.0
* **name** [expects: free text]
* **subjects** [expects: minds/experiment/subject/v1.0.0]

***
## MINDS/EXPERIMENT 

### @type: minds/experiment/method/v1.0.0
* **name** [expects: free text]

### @type: minds/experiment/protocol/v1.0.0
* **name** [expects: free text]

### @type: minds/experiment/sample/v1.0.0
* **name** [expects: free text]
* **methods** [expects: minds/experiment/method/v1.0.0]
* **parcellationAtlas** [expects: minds/core/parcellationatlas/v1.0.0]
* **parcellationRegion** [expects: minds/core/parcellationregion/v1.0.0]
* **file** [expects: cscs/core/file/v1.0.0]

### @type: minds/experiment/subject/v1.0.0
* **name** [expects: free text]
* **age** [expects: free text (number unit)]
* **ageCategory** [expects: minds/core/agecategory/v1.0.0]
* **genotype** [expects: free text]
* **sex** [expects: minds/core/sex/v1.0.0]
* **species** [expects: minds/core/species/v1.0.0]
* **samples** [expects: minds/experiment/sample/v1.0.0]
* **strain** [expects: free text]
* **weight** [expects: free text (number unit)]

***
## MINDS/ETHICS

### @type: minds/ethics/approval/v1.0.0
* **name** [expects: free text]
* **generatedBy** [expects: minds/ethics/authority/v1.0.0]

### @type: minds/ethics/authority/v1.0.0
* **name** [expects: text entry]

***
## MINDS/PROV

### @type: minds/prov/role/v1.0.0
* **name** [expects: free text]

***
## BRAINVIEWER

### @type: brainviewer/viewer/link/v1.0.0
* **link** [expects: free text (URL)]
* **alias** [expects: free text]
* **referenceToSample** [expects: minds/experiment/sample/v1.0.0]
* **referenceToDataset** [expects: minds/core/dataset/v1.0.0]

***
## HBPPREVIEW

### @type: hbppreview/core/filepreview/v1.0.0
* **previewURL** [expects: free text (URL)]
* **isPreviewAnimated** [expects: boolean]
* **staticImageUrl** [expects: free text (URL)]
* **thumbnailImageUrl** [expects: free text (URL)]
* **file** [expects: cscs/core/file/v1.0.0]

***
## NEUROGLANCER

### @type: neuroglancer/viewer/neuroglancer/v1.0.0
* **alias** [expects: free text]
* **postfix** [expects: free text ???]
* **dataset** [expects: minds/core/dataset/v1.0.0]

### @type: neuroglancer/seeg/coordinate/v1.0.0
* **name** [expects: free text]
* **referenceSpace** [expects: free text ???]
* **dataset** [expects: minds/core/dataset/v1.0.0]