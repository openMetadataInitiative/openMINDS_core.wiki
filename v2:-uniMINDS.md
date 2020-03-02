### @type: uniminds/core/modelinstance/v1.0.0
* **title** [expects: free text]
* **description** [expects: free text]
* **fundedBy** [expects: free text]
* **createdAs** [expects: uniminds/options/organization/v1.0.0]
* **custodian** [expects: uniminds/core/person/v1.0.0]
* **mainContact** [expects: uniminds/core/person/v1.0.0]
* **contributor** [expects: uniminds/core/person/v1.0.0]
* **species** [expects: uniminds/options/species/v1.0.0]
* **mainFileBundle** [expects: uniminds/core/filebundle/v1.0.0]
* **subjectGroup** [expects: uniminds/core/subjectgroup/v1.0.0]
* **brainStructure** [expects: uniminds/options/brainstructure/v1.0.0]
* **sub_cellularTarget** [expects: uniminds/options/cellulartarget/v1.0.0]
* **DOI** [expects: uniminds/options/doi/v1.0.0]
* **license** [expects: uniminds/options/license/v1.0.0]
* **releaseStatus** [expects: uniminds/options/embargostatus/v1.0.0]
* **intendedReleaseDate** [expects: date (mm/dd/yyyy)]
* **releaseDate** [expects: date (mm/dd/yyyy)]
* **HBPcomponent** [expects: uniminds/core/hbpcomponent/v1.0.0]
* **project** [expects: uniminds/core/project/v1.0.0]
* **ethicsApproval** [expects: uniminds/core/ethicsapproval/v1.0.0]
* **publication** [expects: uniminds/options/publicationid/v1.0.0]
* **fundingInformation** [expects: uniminds/core/fundinginformation/v1.0.0]
* **method_paradigm** [expects: uniminds/core/method/v1.0.0]
* **studyTarget** [expects: uniminds/core/studytarget/v1.0.0]
* **oldRepresentation_MINDS** [expects: minds/core/dataset/v1.0.0]

### @type: uniminds/core/ethicsapproval/v1.0.0
* **alias** [expects: free text]
* **authority** [expects: uniminds/options/ethicsauthority/v1.0.0]
* **country** [expects: uniminds/options/country/v1.0.0]
* **SP12approval** [expects: free text]
* **oldRepresentation_MINDS** [expects: minds/ethics/approval/v1.0.0]

### @type: uniminds/core/file/v1.0.0
* **alias** [expects: free text]
* **URL** [expects: free text (URL)]
* **content** [expects: free text]
* **documentation** [expects: free text]
* **format** [expects: uniminds/options/mimetype/v1.0.0]
* **subjectGroup** [expects: uniminds/core/subjectgroup/v1.0.0]
* **subject** [expects: uniminds/core/subject/v1.0.0]
* **tissueSample** [expects: uniminds/core/tissuesample/v1.0.0]
* **brainStructure** [expects: uniminds/options/brainstructure/v1.0.0]
* **sub_cellularTarget** [expects: uniminds/options/cellulartarget/v1.0.0]
* **modelInstance** [expects: uniminds/core/modelinstance/v1.0.0]
* **method_paradigm** [expects: uniminds/core/method/v1.0.0]
* **studyTarget** [expects: uniminds/core/studytarget/v1.0.0]

### @type: uniminds/core/filebundle/v1.0.0
* **alias** [expects: free text]
* **content** [expects: free text]
* **usageNotes** [expects: free text]
* **groupedBy** [expects: uniminds/options/filebundlegroup/v1.0.0]
* **files** [expects: uniminds/core/file/v1.0.0]
* **subfileBundles** [expects: uniminds/core/filebundle/v1.0.0]
* **subjectGroup** [expects: uniminds/core/subjectgroup/v1.0.0]
* **subject** [expects: uniminds/core/subject/v1.0.0]
* **publication** [expects: uniminds/options/publicationid/v1.0.0]
* **tissueSample** [expects: uniminds/core/tissuesample/v1.0.0]
* **brainStructure** [expects: uniminds/options/brainstructure/v1.0.0]
* **sub_cellularTarget** [expects: uniminds/options/cellulartarget/v1.0.0]
* **modelInstance** [expects: uniminds/core/modelinstance/v1.0.0]
* **method_paradigm** [expects: uniminds/core/method/v1.0.0]
* **format** [expects: uniminds/options/mimetype/v1.0.0]
* **URL** [expects: free text (URL)]
* **studyTarget** [expects: uniminds/core/studytarget/v1.0.0]

### @type: uniminds/core/fundinginformation/v1.0.0
* **funderName** [expects: free text]
* **alias** [expects: free text]
* **grantId** [expects: free text]

### @type: uniminds/core/hbpcomponent/v1.0.0
* **componentID** [expects: free text]
* **alias** [expects: free text]
* **associatedTaskID** [expects: free text]
* **componentOwner** [expects: uniminds/core/person/v1.0.0]
* **phase** [expects: free text]

### @type: uniminds/core/method/v1.0.0
* **alias** [expects: free text]
* **fullName** [expects: free text]
* **description** [expects: free text]
* **fullName** [expects: free text]
* **type** [expects: uniminds/options/methodcategory/v1.0.0]
* **experimentalPreparation** [expects: uniminds/options/experimentalpreparation/v1.0.0]
* **ethicsApproval** [expects: uniminds/core/ethicsapproval/v1.0.0]
* **publication** [expects: uniminds/core/publication/v1.0.0]
* **brainStructure** [expects: uniminds/options/brainstructure/v1.0.0]
* **sub_cellularTarget** [expects: uniminds/options/cellulartarget/v1.0.0]
* **sub_methods** [expects: uniminds/core/method/v1.0.0]
* **studyTarget** [expects: uniminds/core/studytarget/v1.0.0]
* **oldRepresentation_MINDS** [expects: minds/ethics/approval/v1.0.0]

### @type: uniminds/core/modelinstance/v1.0.0 [label in KG: modelRelease]
* **title** [expects: free text]
* **description** [expects: free text]
* **custodian** [expects: uniminds/core/person/v1.0.0]
* **mainContact** [expects: uniminds/core/person/v1.0.0]
* **contributor** [expects: uniminds/core/person/v1.0.0]
* **brainStructure** [expects: uniminds/options/brainstructure/v1.0.0]
* **sub_cellularTarget** [expects: uniminds/options/cellulartarget/v1.0.0]
* **modelScope** [expects: uniminds/options/modelscope/v1.0.0]
* **HBPcomponent** [expects: uniminds/core/hbpcomponent/v1.0.0]
* **project** [expects: uniminds/core/project/v1.0.0]
* **publication** [expects: uniminds/core/publication/v1.0.0]
* **usedDataset** [expects: minds/core/dataset/v1.0.0]
* **producedDataset** [expects: minds/core/dataset/v1.0.0]
* **fundingInformation** [expects: uniminds/core/fundinginformation/v1.0.0]
* **method_paradigm** [expects: uniminds/core/method/v1.0.0]
* **abstractionLevel** [expects: uniminds/options/apstractionlevel/v1.0.0]
* **modelFormat** [expects: uniminds/options/modelformat/v1.0.0]
* **subjectGroup** [expects: uniminds/core/subjectgroup/v1.0.0]
* **modelFormatVersionCompatibility** [expects: free text]
* **version** [expects: free text]
* **studyTarget** [expects: uniminds/core/studytarget/v1.0.0]

### @type: uniminds/core/person/v1.0.0
* **name** [expects: free text]
* **ORCID** [expects: free text (ORCID)]
* **firstName** [expects: free text]
* **lastName** [expects: free text]
* **email** [expects: free text (email)]
* **oldRepresentation_MINDS** [expects: minds/core/person/v1.0.0]

### @type: uniminds/core/project/v1.0.0
* **title** [expects: free text]
* **description** [expects: free text]
* **coordinator** [expects: uniminds/core/person/v1.0.0]

### @type: uniminds/core/publication/v1.0.0
* **alias** [expects: free text]
* **URL** [expects: free text (URL)]
* **ID** [expects: uniminds/options/publicationid/v1.0.0]
* **ID** [expects: uniminds/options/publicationidtype/v1.0.0]
* **subjectGroup** [expects: uniminds/core/subjectgroup/v1.0.0]
* **project** [expects: uniminds/core/project/v1.0.0]
* **brainStructure** [expects: uniminds/options/brainstructure/v1.0.0]
* **studyTarget** [expects: uniminds/core/studytarget/v1.0.0]
* **oldRepresentation_MINDS** [expects: minds/core/publication/v1.0.0]

### @type: uniminds/core/studytarget/v1.0.0
* **alias** [expects: free text]
* **fullName** [expects: free text]
* **type** [expects: uniminds/options/studytargettype/v1.0.0]
* **sourceOfName** [expects: uniminds/options/studytargetsource/v1.0.0]

### @type: uniminds/core/subject/v1.0.0
* **alias** [expects: free text]
* **species** [expects: uniminds/options/species/v1.0.0]
* **brainStructure** [expects: uniminds/options/brainstructure/v1.0.0]
* **sub_cellularTarget** [expects: uniminds/options/cellulartarget/v1.0.0]
* **sex** [expects: uniminds/options/sex/v1.0.0]
* **ageCategory** [expects: uniminds/options/agecategory/v1.0.0]
* **ageRange_min** [expects: free text (number unit) ???]
* **ageRange_max** [expects: free text (number unit) ???]
* **age** [expects: free text (number unit)]
* **disability_disease** [expects: uniminds/options/disability/v1.0.0]
* **handedness** [expects: uniminds/options/handedness/v1.0.0]
* **strain** [expects: uniminds/options/strain/v1.0.0]
* **genotype** [expects: uniminds/options/genotype/v1.0.0]
* **strain** [expects: uniminds/options/strain/v1.0.0]
* **phenotype** [expects: free text]
* **method_paradigm** [expects: uniminds/core/method/v1.0.0]
* **publication** [expects: uniminds/core/publication/v1.0.0]
* **studyTarget** [expects: uniminds/core/studytarget/v1.0.0]
* **oldRepresentation_MINDS** [expects: minds/experiment/subject/v1.0.0]

### @type: uniminds/core/subjectgroup/v1.0.0
* **alias** [expects: free text]
* **description** [expects: free text]
* **species** [expects: uniminds/options/species/v1.0.0]
* **subjects** [expects: uniminds/core/subject/v1.0.0]
* **numberOfSubjects** [expects: free text (number) ???]
* **brainStructure** [expects: uniminds/options/brainstructure/v1.0.0]
* **method** [expects: uniminds/core/method/v1.0.0]
* **ageCategory** [expects: uniminds/options/agecategory/v1.0.0]
* **ageRange_min** [expects: free text (number unit) ???]
* **ageRange_max** [expects: free text (number unit) ???]
* **sex** [expects: uniminds/options/sex/v1.0.0]
* **disability_disease** [expects: uniminds/options/disability/v1.0.0]
* **handedness** [expects: uniminds/options/handedness/v1.0.0]
* **strain** [expects: uniminds/options/strain/v1.0.0]
* **genotype** [expects: uniminds/options/genotype/v1.0.0]
* **phenotype** [expects: free text]
* **sub_cellularTarget** [expects: uniminds/options/cellulartarget/v1.0.0]
* **publication** [expects: uniminds/core/publication/v1.0.0]
* **studyTarget** [expects: uniminds/core/studytarget/v1.0.0]
* **oldRepresentation_MINDS** [expects: minds/core/specimengroup/v1.0.0]

### @type: uniminds/core/tissuesample/v1.0.0
* **alias** [expects: free text]
* **subject** [expects: uniminds/core/subject/v1.0.0]
* **subjectgroup** [expects: uniminds/core/subjectgroup/v1.0.0]
* **pathology** [expects: free text]
* **organOfOrigin** [expects: free text]
* **pieceOfSample** [expects: free text]
* **brainStructure** [expects: uniminds/options/brainstructure/v1.0.0]
* **sub_cellularTarget** [expects: uniminds/options/cellulartarget/v1.0.0]
* **method_paradigm** [expects: uniminds/core/method/v1.0.0]
* **studyTarget** [expects: uniminds/core/studytarget/v1.0.0]
* **oldRepresentation_MINDS** [expects: minds/experiment/sample/v1.0.0]

***

### @type: uniminds/options/abstractionlevel/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/agecategory/v1.0.0
* **alias** [expects: free text]
* **oldRepresentation_MINDS** [expects: minds/core/agecategory/v1.0.0]

### @type: uniminds/options/brainstructure/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/cellulartarget/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/country/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/doi/v1.0.0
* **DOI** [expects: free text (DOI)]
* **citationText** [expects: free text]
* **oldRepresentation_MINDS** [expects: datacite/core/doi/v1.0.0]

### @type: uniminds/options/disability/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/embargostatus/v1.0.0
* **alias** [expects: free text]
* **oldRepresentation_MINDS** [expects: minds/core/embargostatus/v1.0.0]

### @type: uniminds/options/ethicsauthority/v1.0.0
* **alias** [expects: free text]
* **oldRepresentation_MINDS** [expects: minds/ethics/authority/v1.0.0]

### @type: uniminds/options/experimentalpreparation/v1.0.0
* **alias** [expects: free text]
* **oldRepresentation_MINDS** [expects: minds/core/preparation/v1.0.0]

### @type: uniminds/options/filebundlegroup/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/genotype/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/handedness/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/license/v1.0.0
* **alias** [expects: free text]
* **fullName** [expects: free text]
* **URL** [expects: free text (URL) ???]
* **oldRepresentation_MINDS** [expects: free text ???]

### @type: uniminds/options/mimetype/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/methodcategory/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/modelformat/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/modelscope/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/organ/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/organization/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/pathology/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/publicationidtype/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/publicationid/v1.0.0
* **alias** [expects: free text]
* **type** [expects: uniminds/options/publicationidtype/v1.0.0]

### @type: uniminds/options/sex/v1.0.0
* **alias** [expects: free text]
* **oldRepresentation_MINDS** [expects: minds/core/sex/v1.0.0]

### @type: uniminds/options/species/v1.0.0
* **alias** [expects: free text]
* **oldRepresentation_MINDS** [expects: minds/core/species/v1.0.0]

### @type: uniminds/options/strain/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/studytargetsource/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/studytargettype/v1.0.0
* **alias** [expects: free text]

### @type: uniminds/options/tissuesamplepiece/v1.0.0
* **alias** [expects: free text]

