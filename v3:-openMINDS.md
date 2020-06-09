NOTE: the following documentation is not final but serves final adaptations and modifications for the new implementation of openMINDS-v3.

## OVERVIEW OF SCHEMAS

***

## OPENMINDS/PRODUCTS

### $id: https\://schema.hbp.eu/openminds/products/dataset

### $id: https\://schema.hbp.eu/openminds/products/datasetversion

### $id: https\://schema.hbp.eu/openminds/products/model

### $id: https\://schema.hbp.eu/openminds/products/modelversion

### $id: https\://schema.hbp.eu/openminds/products/project

### $id: https\://schema.hbp.eu/openminds/products/software

### $id: https\://schema.hbp.eu/openminds/products/softwareversion

***

## OPENMINDS/PRODUCTOPTIONS

### $id: https\://schema.hbp.eu/openminds/productoptions/contributor

### $id: https\://schema.hbp.eu/openminds/productoptions/contributortype

### $id: https\://schema.hbp.eu/openminds/productoptions/identifier

### $id: https\://schema.hbp.eu/openminds/productoptions/identifiertype

### $id: https\://schema.hbp.eu/openminds/productoptions/license

### $id: https\://schema.hbp.eu/openminds/productoptions/organization

### $id: https\://schema.hbp.eu/openminds/productoptions/person

***

## OPENMINDS/SPECIMEN

### $id: https\://schema.hbp.eu/openminds/specimen/subject

### $id: https\://schema.hbp.eu/openminds/specimen/subjectstate

### $id: https\://schema.hbp.eu/openminds/specimen/tissuesample

### $id: https\://schema.hbp.eu/openminds/specimen/tissuesamplestate

***

## OPENMINDS/SPECIMENOPTIONS

### $id: https\://schema.hbp.eu/openminds/specimen/age

### $id: https\://schema.hbp.eu/openminds/specimen/agecategory

### $id: https\://schema.hbp.eu/openminds/specimen/agerange

### $id: https\://schema.hbp.eu/openminds/specimen/biologicalsex

### $id: https\://schema.hbp.eu/openminds/specimen/genotype

### $id: https\://schema.hbp.eu/openminds/specimen/phenotype

### $id: https\://schema.hbp.eu/openminds/specimen/species

### $id: https\://schema.hbp.eu/openminds/specimen/strain

***

## OPENMINDS/EXPERIMENTS

### $id: https\://schema.hbp.eu/openminds/experiments/performance

### $id: https\://schema.hbp.eu/openminds/experiments/protocol

### $id: https\://schema.hbp.eu/openminds/experiments/task

### $id: https\://schema.hbp.eu/openminds/experiments/technique

### $id: https\://schema.hbp.eu/openminds/experiments/studytarget

***

## OPENMINDS/EXPERIMENTOPTIONS

### $id: https\://schema.hbp.eu/openminds/experiments/parameters

### $id: https\://schema.hbp.eu/openminds/experiments/tasksequence

### $id: https\://schema.hbp.eu/openminds/experiments/techniqueapplication

***

## OPENMINDS/FILES

### $id: https\://schema.hbp.eu/openminds/files/filebundle

### $id: https\://schema.hbp.eu/openminds/files/fileinstance

### $id: https\://schema.hbp.eu/openminds/files/filerepository

***

## OPENMINDS/FILEOPTIONS

### $id: https\://schema.hbp.eu/openminds/fileoptions/anatomicalattribution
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

MOVE TO SANDS (ideas)
# defintion
* **curatedLocation** [required; expects: ontology/term]
* **curatedLocationType** (might be auto-filled)
* **curatedLaterality** [expects: openminds/fileoptions/laterality]
* **atlas**
# mapping
* **relatedOntologicalTerm** [required; expects: ontology/term]
* **laterality**
* **relationType** 
  * exact match (identical)
  * subset (part of)
  * superset (includes)
* **confidence** 
  

### $id: https\://schema.hbp.eu/openminds/fileoptions/fileformat

### $id: https\://schema.hbp.eu/openminds/fileoptions/filerole

### $id: https\://schema.hbp.eu/openminds/fileoptions/formatmapping

