## OVERVIEW OF SCHEMAS

**MINDS/CORE**  
[activity.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscoreactivityschemajson)  
[agecategory.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscoreagecategoryschemajson)  
[dataset.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscoredatasetschemajson)  
[embargostatus.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscoreembargostatusschemajson)  
[format.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscoreformatschemajson)  
[licensetype.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscorelicensetypeschemajson)  
[method.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscoremethodschemajson)  
[modality.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscoremodalityschemajson)  
[person.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscorepersonschemajson)  
[placomponent.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscoreplacomponentschemajson)  
[preparation.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscorepreparationschemajson)  
[publication.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscorepublicationschemajson)  
[referencespace.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscorereferencespaceschemajson)  
[sex.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscoresexschemajson)  
[softwareagent.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscoresoftwareagentschemajson)  
[species.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscorespeciesschemajson)  
[specimengroup.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindscorespecimengroupschemajson)  
**MINDS/EXPERIMENT**  
[method.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindsexperimentmethodschemajson)  
[protocol.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindsexperimentprotocolschemajson)  
[sample.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindsexperimentsampleschemajson)  
[subject.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindsexperimentsubjectschemajson)  
**MINDS/ETHICS**  
[approval.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindsethicsapprovalschemajson)  
[authority.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindsethicsauthorityschemajson)  
**MINDS/PROV**  
[role.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindsprovroleschemajson)  
**BRAINVIEWER**  
[link.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeubrainviewerviewerlinkschemajson)  
**HBPPREVIEW**  
[filepreview.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeuhbppreviewcorefilepreviewschemajson)  
**NEUROGLANCER**  
[coordinate.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeuneuroglancerseegcoordinateschemajson)  
[neuroglancer.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeuneuroglancerviewerneuroglancerschemajson)  

***


## MINDS/CORE 

### $id: https\://schema.hbp.eu/minds/core/activity.schema.json
* **@type** [required; expects: "https\://schema.hbp/minds/Activity"]
* **@id** [required; expects: "minds/core/activity/v1.0.0/([A-Za-z0-9_-]+).json" (regex pattern)]
* **name** [required; expects: free text]
* **methods** [required; expects: minds/experiment/method/v1.0.0]
* **description** [expects: free text]
* **preparation** [expects: minds/core/preparation/v1.0.0]
* **protocol** [expects: minds/experiment/protocol/v1.0.0]
* **approval** [expects: minds/ethics/approval/v1.0.0]
* **authority** [expects: minds/ethics/authority/v1.0.0]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/agecategory.schema.json
* **@type** [required; expects: "https\://schema.hbp/minds/Agecategory"]
* **@id** [required; expects: "minds/core/agecategory/v1.0.0/([A-Za-z0-9_-]+).json" (regex pattern)]
* **name** [required; expects: free text]  

Available JSON LDs that were already registered in the KG can be found [here](https://github.com/HumanBrainProject/openMINDS/wiki/Usage#registered-json-lds-with-type-httpsschemahbpmindsagecategory).  
Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/dataset.schema.json
* **@type** [required; expects: "https\://schema.hbp/minds/Dataset"]
* **@id** [required; expects: "minds/core/dataset/v1.0.0/([A-Za-z0-9_-]+).json" (regex pattern)]
* **name** [required; expects: free text] 
* **description** [required; expects: free text]
* **activities** [required; expects: minds/core/activity/v1.0.0]
* **owners** [required; expects: minds/core/person/v1.0.0]
* **contributors** [required; expects: minds/core/person/v1.0.0]
* **license** [required; expects: licenses/core/information/v1.0.0]
* **embargoStatus** [required; expects: minds/core/embargostatus/v1.0.0]
* **specimenGroups** [expects: minds/core/specimengroup/v1.0.0]
* **publications** [expects: minds/core/publication/v1.0.0]
* **file** [expects: cscs/core/file/v1.0.0]
* **formats** [expects: minds/core/format/v1.0.0]
* **project** [expects: minds/core/project/v1.0.0]
* **modality** [expects: minds/core/modality/v1.0.0]
* **containerURL** [expects: free text (URL to data on EBRAINS storage)]
* **dataLink** [expects: free text (URL to data on storage outside of EBRAINS]
* **DOI** [expects: datacite/core/doi/v1.0.0]
* **parcellationAtlas** [expects: minds/core/parcellationatlas/v1.0.0]
* **parcellationRegion** [expects: minds/core/parcellationregion/v1.0.0]
* **referenceSpace** [expects: minds/core/referencespace/v1.0.0]
* **versionOf** [expects: minds/core/dataset/v1.0.0]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/embargostatus.schema.json
* **@type** [required; expects: "https\://schema.hbp/minds/Embargostatus"]
* **@id** [required; expects: "minds/core/embargostatus/v1.0.0/([A-Za-z0-9_-]+).json" (regex pattern)]
* **name** [expects: free text]

Available JSON LDs that were already registered in the KG can be found [here](https://github.com/HumanBrainProject/openMINDS/wiki/Usage#registered-json-lds-with-type-httpsschemahbpmindsembargostatus).  
Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/format.schema.json
* **@type**: https\://schema.hbp/minds/Format
* **name** [expects: free text]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/licensetype.schema.json
* **@type**: https\://schema.hbp/minds/Licensetype
* **name** [expects: free text]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/method.schema.json
* **@type**: https\://schema.hbp/minds/Method
* **name** [expects: free text]  

This schema is DEPRECATED. Please use: [$id: https\://schema.hbp.eu/minds/experiment/method.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#id-httpsschemahbpeumindsexperimentmethodschemajson)  
Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/modality.schema.json
* **@type**: https\://schema.hbp/minds/Modality
* **name** [expects: free text]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/person.schema.json
* **@type**: https\://schema.hbp/minds/Person
* **name** [expects: free text]
* **shortName** [expects: free text]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/placomponent.schema.json
* **@type**: https\://schema.hbp/minds/Placomponent
* **name** [expects: free text]
* **description** [expects: free text]
* **file** [expects: ???]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/preparation.schema.json
* **@type**: https\://schema.hbp/minds/Preparation
* **name** [expects: free text]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/publication.schema.json
* **@type**: https\://schema.hbp/minds/Publication
* **name** [expects: free text]
* **DOI** [expects: text entry (doi) ???]
* **authors** [expects: minds/core/person/v1.0.0]
* **cite** [expects: free text]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/referencespace.schema.json
* **@type**: https\://schema.hbp/minds/Referencespace
* **name** [expects: free text]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/sex.schema.json
* **@type**: https\://schema.hbp/minds/Sex
* **name** [expects: free text]  

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/softwareagent.schema.json
* **@type**: https\://schema.hbp/minds/Softwareagent
* **name** [expects: free text]
* **description** [expects: free text]  

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/species.schema.json
* **@type**: https\://schema.hbp/minds/Species
* **name** [expects: free text]
* **ontologicalTerm** [expects: ontologies/core/organism/v1.0.0]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/core/specimengroup.schema.json
* **@type**: https\://schema.hbp/minds/Specimengroup
* **name** [expects: free text]
* **subjects** [expects: minds/experiment/subject/v1.0.0]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

***
## MINDS/EXPERIMENT 

### $id: https\://schema.hbp.eu/minds/experiment/method.schema.json
* **@type**: https\://schema.hbp/minds/Method
* **name** [expects: free text]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/experiment/protocol.schema.json
* **@type**: https\://schema.hbp/minds/Protocol
* **name** [expects: free text]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/experiment/sample.schema.json
* **@type**: https\://schema.hbp/minds/Sample
* **name** [expects: free text]
* **methods** [expects: minds/experiment/method/v1.0.0]
* **parcellationAtlas** [expects: minds/core/parcellationatlas/v1.0.0]
* **parcellationRegion** [expects: minds/core/parcellationregion/v1.0.0]
* **file** [expects: cscs/core/file/v1.0.0]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/experiment/subject.schema.json
* **@type**: https\://schema.hbp/minds/Subject
* **name** [expects: free text]
* **age** [expects: free text (number unit)]
* **ageCategory** [expects: minds/core/agecategory/v1.0.0]
* **genotype** [expects: free text]
* **sex** [expects: minds/core/sex/v1.0.0]
* **species** [expects: minds/core/species/v1.0.0]
* **samples** [expects: minds/experiment/sample/v1.0.0]
* **strain** [expects: free text]
* **weight** [expects: free text (number unit)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

***
## MINDS/ETHICS

### $id: https\://schema.hbp.eu/minds/ethics/approval.schema.json
* **@type**: https\://schema.hbp/minds/Approval
* **name** [expects: free text]
* **generatedBy** [expects: minds/ethics/authority/v1.0.0]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/minds/ethics/authority.schema.json
* **@type**: https\://schema.hbp/minds/Authority
* **name** [expects: text entry]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

***
## MINDS/PROV

### $id: https\://schema.hbp.eu/minds/prov/role.schema.json
* **@type**: https\://schema.hbp/minds/Role
* **name** [expects: free text]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

***
## BRAINVIEWER

### $id: https\://schema.hbp.eu/brainviewer/viewer/link.schema.json
* **@type**: https\://schema.hbp.eu/brainviewer/Link
* **link** [expects: free text (URL)]
* **alias** [expects: free text]
* **referenceToSample** [expects: minds/experiment/sample/v1.0.0]
* **referenceToDataset** [expects: minds/core/dataset/v1.0.0]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

***
## HBPPREVIEW

### $id: https\://schema.hbp.eu/hbppreview/core/filepreview.schema.json
* **@type**: https\://schema.hbp.eu/hbppreview/Filepreview
* **previewURL** [expects: free text (URL)]
* **isPreviewAnimated** [expects: boolean]
* **staticImageUrl** [expects: free text (URL)]
* **thumbnailImageUrl** [expects: free text (URL)]
* **file** [expects: cscs/core/file/v1.0.0]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

***
## NEUROGLANCER

### $id: https\://schema.hbp.eu/neuroglancer/seeg/coordinate.schema.json
* **@type**: https\://schema.hbp.eu/neuroglancer/Coordinate
* **name** [expects: free text]
* **referenceSpace** [expects: free text ???]
* **dataset** [expects: minds/core/dataset/v1.0.0]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

### $id: https\://schema.hbp.eu/neuroglancer/viewer/neuroglancer.schema.json
* **@type**: https\://schema.hbp.eu/neuroglancer/Neuroglancer
* **alias** [expects: free text]
* **postfix** [expects: free text ???]
* **dataset** [expects: minds/core/dataset/v1.0.0]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v1:-MINDS#overview-of-schemas).

***
