⚠️ **NOTE:** the following documentation is not final but serves final adaptations and modifications for the new implementation of openMINDS-v3.


***


## OVERVIEW OF SCHEMAS

***

## OPENMINDS/PRODUCTS

### $id: https\://schema.ebrains.eu/openminds/products/dataset

### $id: https\://schema.ebrains.eu/openminds/products/datasetversion

### $id: https\://schema.ebrains.eu/openminds/products/model

### $id: https\://schema.ebrains.eu/openminds/products/modelversion

### $id: https\://schema.ebrains.eu/openminds/products/project

### $id: https\://schema.ebrains.eu/openminds/products/software

### $id: https\://schema.ebrains.eu/openminds/products/softwareversion

***

## OPENMINDS/PRODUCTOPTIONS

### $id: https\://schema.ebrains.eu/openminds/productoptions/contributor
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Contributor"]
* **@id** [required; expects: "openminds/productoptions/contributor/([A-Za-z0-9_-]+).json" (regex pattern)]
* **contributor** [required; expects: "openminds/productoptions/(organization|person)/([A-Za-z0-9_-]+).json" (regex pattern)]
* **contributorType** [required; expects: "openminds/productoptions/contributortype/([A-Za-z0-9_-]+).json"]

### $id: https\://schema.ebrains.eu/openminds/productoptions/contributortype
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Contributortype"]
* **@id** [required; expects: "openminds/productoptions/contributor/([A-Za-z0-9_-]+).json" (regex pattern)]
* **name** [required; expects: DataCite contributor option]

### $id: https\://schema.ebrains.eu/openminds/productoptions/identifier
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Contributortype"]
* **@id** [required; expects: "openminds/productoptions/contributor/([A-Za-z0-9_-]+).json" (regex pattern)]
* **identifier** [required; expects: string]
* **identifierType** [required; expects: "openminds/productoptions/identifiertype/([A-Za-z0-9_-]+).json"]

### $id: https\://schema.ebrains.eu/openminds/productoptions/identifiertype
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Contributortype"]
* **@id** [required; expects: "openminds/productoptions/contributor/([A-Za-z0-9_-]+).json" (regex pattern)]
* **identifierScheme** [required; expects: DataCite (all) identifier schemes]
* **schemeURI** [required; expects: DataCite (all) identifier scheme URIs]

### $id: https\://schema.ebrains.eu/openminds/productoptions/license

### $id: https\://schema.ebrains.eu/openminds/productoptions/organization

### $id: https\://schema.ebrains.eu/openminds/productoptions/person  
* **@type** [required; expects: "https\://schema.ebrains.eu/openminds/Person"]
* **@id** [required; expects: "openminds/productoptions/person/([A-Za-z0-9_-]+).json" (regex pattern)]
* **givenName** [required; expects: free text]
* **email** [expects: idn-email] 
* **familyName** [expects: free text]
* **ORCID** [expects: "openminds/productoptions/identifier/([A-Za-z0-9_-]+).json" (regex pattern)]

***

## OPENMINDS/SPECIMEN

### $id: https\://schema.ebrains.eu/openminds/specimen/subject

### $id: https\://schema.ebrains.eu/openminds/specimen/subjectstate

### $id: https\://schema.ebrains.eu/openminds/specimen/tissuesample

### $id: https\://schema.ebrains.eu/openminds/specimen/tissuesamplestate

***

## OPENMINDS/SPECIMENOPTIONS

### $id: https\://schema.ebrains.eu/openminds/specimen/age

### $id: https\://schema.ebrains.eu/openminds/specimen/agecategory

### $id: https\://schema.ebrains.eu/openminds/specimen/agerange

### $id: https\://schema.ebrains.eu/openminds/specimen/biologicalsex

### $id: https\://schema.ebrains.eu/openminds/specimen/genotype

### $id: https\://schema.ebrains.eu/openminds/specimen/phenotype

### $id: https\://schema.ebrains.eu/openminds/specimen/species

### $id: https\://schema.ebrains.eu/openminds/specimen/strain

***

## OPENMINDS/EXPERIMENTS

### $id: https\://schema.ebrains.eu/openminds/experiments/performance

### $id: https\://schema.ebrains.eu/openminds/experiments/protocol

### $id: https\://schema.ebrains.eu/openminds/experiments/task

### $id: https\://schema.ebrains.eu/openminds/experiments/technique

### $id: https\://schema.ebrains.eu/openminds/experiments/studytarget

***

## OPENMINDS/EXPERIMENTOPTIONS

### $id: https\://schema.ebrains.eu/openminds/experiments/parameters

### $id: https\://schema.ebrains.eu/openminds/experiments/tasksequence

### $id: https\://schema.ebrains.eu/openminds/experiments/techniqueapplication

***

## OPENMINDS/FILES

### $id: https\://schema.ebrains.eu/openminds/files/filebundle

### $id: https\://schema.ebrains.eu/openminds/files/fileinstance

### $id: https\://schema.ebrains.eu/openminds/files/filerepository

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

### $id: https\://schema.ebrains.eu/openminds/fileoptions/fileformat

### $id: https\://schema.ebrains.eu/openminds/fileoptions/filerole

### $id: https\://schema.ebrains.eu/openminds/fileoptions/formatmapping

