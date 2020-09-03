⚠️ **NOTE:** the following documentation is not final but serves final adaptations and modifications for the new implementation of openMINDS-v3.


***


## OVERVIEW OF SCHEMAS

***

## OPENMINDS/PRODUCTS

### $id: https\://schema.ebrains.eu/openminds/products/product
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `@type` | req | string (`"https://schema.ebrains.eu/openminds/Product"`) | 1 |
| `@id` | req | string (`"openminds/products/product/([A-Za-z0-9_-]+).json"`) | 1 |
| `alias` | req | string (free text) | 1 |
| `name` | req | string (free text) | 1 |
| `summary` | req | string (free text) | 1 |
| `conceptIdentifier` | req | object (`https://schema.ebrains.eu/openminds/GlobalIdentifier`) | 1 |
| `homepage` | opt | string (IRI) | 1 |

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/products/datasetversion
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Datasetversion"]
* **@id** [required; expects: "openminds/products/datasetversion/([A-Za-z0-9_-]+).json" (regex pattern)]
* **title** [required; expects: free text]
* **contributors** [required; expects: openminds/contributor]
* **description** [required; expects: free text]
* **versionId** [required; expects: free text]
* **license** [required; expects: openminds/license]
* **ethicsApproval** [required; expects: openminds/ethicsapproval]
* **availability** [required; expects: openminds/availability]
* **DOI** [expects: openminds/identifier]
* **createdAt** [expects: date]
* **fundedBy** [expects: openminds/funding]
* **repository** [expects: IRI]
* **isVersionOf** [expects: openminds/dataset]
* **isPartOf** [expects: openminds/project]
* **studyTarget** [expects: openminds/studytarget]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/products/model
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Model"]
* **@id** [required; expects: "openminds/products/model/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/products/modelversion
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Modelversion"]
* **@id** [required; expects: "openminds/products/modelversion/([A-Za-z0-9_-]+).json" (regex pattern)]
* **title** [required; expects: free text]
* **description** [required; expects: free text]
* **versionId** [required; expects: free text]
* **contributors** [required; expects: openminds/contributor]
* **abstractionLevel** [required; expects: openminds/abstractionlevel]
* **fundedBy** [expects: openminds/funding]
* **license** [required; expects: openminds/license]
* **modelFormat** [required; expects: openminds/modelformat]
* **modelScope** [required; expects: openminds/modelscope]
* **isVersionOf** [required; expects: openminds/model]
* **isPartOF** [expects: openminds/project]
* **outputDataset** [expects: openminds/datasetversion]
* **inputDataset** [expects: openminds/datasetversion]
* **studyTarget** [expects: openminds/studytarget]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/products/project
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Project"]
* **@id** [required; expects: "openminds/products/project/([A-Za-z0-9_-]+).json" (regex pattern)]
* **description** [required; expects: free text]
* **name** [required; expects: free text]
* **products** [required; expects: openminds/(model|software|dataset)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/products/software
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Software"]
* **@id** [required; expects: "openminds/products/software/([A-Za-z0-9_-]+).json" (regex pattern)]

Previously known as [softwareproject.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v2:-uniMINDS#id-httpsschemahbpeusoftwarecatalogsoftwaresoftwareprojectschemajson).  
Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/products/softwareversion
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Softwareversion"]
* **@id** [required; expects: "openminds/products/softwareversion/([A-Za-z0-9_-]+).json" (regex pattern)]
* **name** [expects: free text]
* **description** [expects: free text]
* **citation** [expects: free text]
* **createdAt** [expects: date (`mm/dd/yyyy`)]
* **applicationCategory** [expects: openminds/applicationcategory]
* **license** [expects: openminds/license]
* **operatingSystem** [expects: openminds/operatingsystem]
* **releaseNotes** [expects: free text]
* **screenshots** [expects: IRI] ???
* **softwareRequirements** [expects: free text]
* **summary** [expects: free text]
* **authors** [expects: openminds/contributor]
* **copyrightHolder** [expects: openminds/organization]
* **copytightYear** [expects: free text]
* **homepage** [expects: IRI]
* **documentation** [expects: IRI]
* **help** [expects: IRI]
* **sourceCode** [expects: IRI]
* **programmingLanguage** [expects: openminds/programminglanguage]
* **funder** [expects: openminds/organization]
* **components** [expects: openminds/(software|softwareproject)]
* **isAccessibleForFree** [expects: boolean]
* **image** [expects: IRI]
* **keywords** [expects: openminds/keywords] ???
* **version** [expects: free text]
* **device** [expects: openminds/device]
* **softwareFeature** [expects: openminds/softwarefeature]
* **inputFormat** [expects: openminds/format
* **outputFormat** [expects: openminds/format]
* **language** [expects: openminds/language]
* **softwareProject** [expects: openminds/softwareproject]
* **reviewed** [expects: boolean]

Previously known as [software.schema.json](https://github.com/HumanBrainProject/openMINDS/wiki/v2:-uniMINDS#softwarecatalogsoftware).  
Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

***

## OPENMINDS/PRODUCTOPTIONS

### $id: https\://schema.ebrains.eu/openminds/productoptions/applicationcategory
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Applicationcategory"]
* **@id** [required; expects: "openminds/productoptions/applicationcategory/([A-Za-z0-9_-]+).json" (regex pattern)]
* **name** [required; expects: free text]
* **linkExtDefinition** [expects: IRI]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/productoptions/contributor
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Contributor"]
* **@id** [required; expects: "openminds/productoptions/contributor/([A-Za-z0-9_-]+).json" (regex pattern)]
* **contributor** [required; expects: "openminds/productoptions/(organization|person)/([A-Za-z0-9_-]+).json" (regex pattern)]
* **contributorType** [required; expects: "openminds/productoptions/contributortype/([A-Za-z0-9_-]+).json"]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/productoptions/contributortype
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Contributortype"]
* **@id** [required; expects: "openminds/productoptions/contributor/([A-Za-z0-9_-]+).json" (regex pattern)]
* **name** [required; expects: DataCite contributor option]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/productoptions/identifier
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Contributortype"]
* **@id** [required; expects: "openminds/productoptions/contributor/([A-Za-z0-9_-]+).json" (regex pattern)]
* **identifier** [required; expects: string]
* **identifierType** [required; expects: "openminds/productoptions/identifiertype/([A-Za-z0-9_-]+).json"]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/productoptions/identifiertype
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Contributortype"]
* **@id** [required; expects: "openminds/productoptions/contributor/([A-Za-z0-9_-]+).json" (regex pattern)]
* **identifierScheme** [required; expects: DataCite (all) identifier schemes]
* **schemeURI** [required; expects: DataCite (all) identifier scheme URIs]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/productoptions/license
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/License"]
* **@id** [required; expects: "openminds/productoptions/license/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/productoptions/operatingsystem
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Operatingsystem"]
* **@id** [required; expects: "openminds/productoptions/operatingsystem/([A-Za-z0-9_-]+).json" (regex pattern)]
* **name** [required; expects: free text]
* **linkExtDefinition** [expects: IRI]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/productoptions/organization
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Organization"]
* **@id** [required; expects: "openminds/productoptions/organization/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/productoptions/person  
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Person"]
* **@id** [required; expects: "openminds/productoptions/person/([A-Za-z0-9_-]+).json" (regex pattern)]
* **givenName** [required; expects: free text]
* **email** [expects: idn-email] 
* **familyName** [expects: free text]
* **ORCID** [expects: "openminds/productoptions/identifier/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

***

## OPENMINDS/SPECIMEN

### $id: https\://schema.ebrains.eu/openminds/specimen/subject
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Subject"]
* **@id** [required; expects: "openminds/specimen/subject/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/specimen/subjectstate
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Subjectstate"]
* **@id** [required; expects: "openminds/specimen/subjectstate/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/specimen/tissuesample
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Tissuesample"]
* **@id** [required; expects: "openminds/specimen/tissuesample/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/specimen/tissuesamplestate
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Tissuesamplestate"]
* **@id** [required; expects: "openminds/specimen/tissuesamplestate/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

***

## OPENMINDS/SPECIMENOPTIONS

### $id: https\://schema.ebrains.eu/openminds/specimenoptions/age
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Age"]
* **@id** [required; expects: "openminds/specimenoptions/age/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/specimenoptions/agecategory
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Agecategory"]
* **@id** [required; expects: "openminds/specimenoptions/agecategory/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/specimenoptions/agerange
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Agerange"]
* **@id** [required; expects: "openminds/specimenoptions/agerange/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/specimenoptions/biologicalsex
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Biologicalsex"]
* **@id** [required; expects: "openminds/specimenoptions/biologicalsex/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/specimenoptions/genotype
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Genotype"]
* **@id** [required; expects: "openminds/specimenoptions/genotype/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/specimenoptions/phenotype
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Phenotype"]
* **@id** [required; expects: "openminds/specimenoptions/phenotype/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/specimenoptions/species
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Species"]
* **@id** [required; expects: "openminds/specimenoptions/species/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/specimenoptions/strain
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Strain"]
* **@id** [required; expects: "openminds/specimenoptions/strain/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

***

## OPENMINDS/EXPERIMENTS

### $id: https\://schema.ebrains.eu/openminds/experiments/performance
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Performance"]
* **@id** [required; expects: "openminds/experiments/performance/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/experiments/protocol
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Protocol"]
* **@id** [required; expects: "openminds/experiments/protocol/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/experiments/task
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Task"]
* **@id** [required; expects: "openminds/experiments/task/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/experiments/technique
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Technique"]
* **@id** [required; expects: "openminds/experiments/technique/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/experiments/studytarget
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Studytarget"]
* **@id** [required; expects: "openminds/experiments/studytarget/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

***

## OPENMINDS/EXPERIMENTOPTIONS

### $id: https\://schema.ebrains.eu/openminds/experimentoptions/parameters
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Parameters"]
* **@id** [required; expects: "openminds/experimentoptions/parameters/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/experimentoptions/tasksequence
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Tasksequence"]
* **@id** [required; expects: "openminds/experimentoptions/tasksequence/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/experimentoptions/techniqueapplication
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Techniqueapplication"]
* **@id** [required; expects: "openminds/experimentoptions/techniqueapplication/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

***

## OPENMINDS/FILES

### $id: https\://schema.ebrains.eu/openminds/files/filebundle
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Filebundle"]
* **@id** [required; expects: "openminds/files/filebundle/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/files/fileinstance
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Fileinstance"]
* **@id** [required; expects: "openminds/files/fileinstance/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/files/filerepository
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Filerepository"]
* **@id** [required; expects: "openminds/files/Filerepository/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

***

## OPENMINDS/FILEOPTIONS

### $id: https\://schema.ebrains.eu/openminds/fileoptions/anatomicalattribution
* **@type** [required; expects: "https\://schema.hbp/openminds/Anatomicalattribution"]
* **@id** [required; expects: "openminds/fileoptions/anatomicalattribution/([A-Za-z0-9_-]+).json" (regex pattern)]
* **source** [required; expects: ontology/term] (relatedOntologyTerm -> e.g., atlas)
* **location** [expects: free text | ontology/term]
* **type** [required; expects: ontology/term]
  * brain
  * brain part
  * brain region
  * cortical layer
  * fibre bundle
  * hemisphere
  * spinal cord
  * nervous system
  * central nervous system
  * peripheral nervous system
  * muscle
* **laterality** [expects: openminds/fileoptions/laterality]
* **anatomicalDefinition** [expects: sands/fileoptions/anatomicaldefinition]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/fileoptions/fileformat
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Fileformat"]
* **@id** [required; expects: "openminds/fileoptions/fileformat/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/fileoptions/filerole
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Filerole"]
* **@id** [required; expects: "openminds/fileoptions/filerole/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).

### $id: https\://schema.ebrains.eu/openminds/fileoptions/formatmapping
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Formatmapping"]
* **@id** [required; expects: "openminds/fileoptions/formatmapping/([A-Za-z0-9_-]+).json" (regex pattern)]

Back to [OVERVIEW OF SCHEMAS](https://github.com/HumanBrainProject/openMINDS/wiki/v3:-openMINDS#overview-of-schemas).
