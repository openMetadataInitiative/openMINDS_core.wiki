⚠️ **NOTE:** the following documentation is complete, but some parts might still change.

# OVERVIEW <a name="overview"></a>	
| actors | miscellaneous | research |
|:-----------|:-----------|:-----------|
| [contribution.schema.tpl.json](#contribution) | [digitalIdentifier.schema.tpl.json](#digitalIdentifier) | [parameterSetting.schema.tpl.json](#parameterSetting) |
| [organization.schema.tpl.json](#organization) | [digitalIdentifierSchema.schema.tpl.json](#digitalIdentifierSchema) | [protocol.schema.tpl.json](#protocol) |
| [person.schema.tpl.json](#person) | [funding.schema.tpl.json](#funding) | [protocolExecution.schema.tpl.json](#protocolExecution) |
| **data** | [quantitativeValue.schema.tpl.json](#quantitativeValue) | [specimen.schema.tpl.json](#specimen) |
| [contentType.schema.tpl.json](#contentType) | [quantitativeValueRange.schema.tpl.json](#quantitativeValueRange) | [specimenSet.schema.tpl.json](#specimenSet) |
| [copyright.schema.tpl.json](#copyright) | **products** | [specimenState.schema.tpl.json](#specimenState) |
| [fileBundle.schema.tpl.json](#fileBundle) | [dataset.schema.tpl.json](#dataset) | [subject.schema.tpl.json](#subject) |
| [fileInstance.schema.tpl.json](#fileInstance) | [datasetVersion.schema.tpl.json](#datasetVersion) | [subjectGroup.schema.tpl.json](#subjectGroup) |
| [fileRepository.schema.tpl.json](#fileRepository) | [model.schema.tpl.json](#model) | [subjectGroupState.schema.tpl.json](#subjectGroupState) |
| [hash.schema.tpl.json](#hash) | [modelVersion.schema.tpl.json](#modelVersion) | [subjectState.schema.tpl.json](#subjectState) |
| [license.schema.tpl.json](#license) | [project.schema.tpl.json](#project) | [tissueSample.schema.tpl.json](#tissueSample) |
| | [researchProduct.schema.tpl.json](#researchProduct) | [tissueSampleCollection.schema.tpl.json](#tissueSampleCollection) |
| | [software.schema.tpl.json](#software) | [tissueSampleCollectionState.schema.tpl.json](#tissueSampleCollectionState) |
| | [softwareVersion.schema.tpl.json](#softwareVersion) | [tissueSampleState.schema.tpl.json](#tissueSampleState) |

***

## ACTORS <a name="actors"></a>	

### https\://openminds.ebrains.eu/core/Contribution <a name="contribution"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `contributor` | object (type: `"https://openminds.ebrains.eu/core/Person"`\|`"https://openminds.ebrains.eu/core/Organization"`) | 1 - 1 |
| `contributionType` | object (type: `"https://openminds.ebrains.eu/controlledTerms/ContributionType"`) | 1 - n |

For more details have a look at the raw [contribution.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/actors/contribution.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [ACTORS](#actors).

### https\://openminds.ebrains.eu/core/Organization <a name="organization"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `digitalIdentifier` | object (type: `"https://openminds.ebrains.eu/core/DigitalIdentifier"`) | 0 - n |
| `fullName` | string (free text) | 1 - 1 |
| `homepage` | string (pattern: IRI) | 0 - 1 |
| `shortName` | string (free text) | 0 - 1 |
| `parentOrganization` | object (type: `"https://openminds.ebrains.eu/core/Organization"`) | 0 - n |

For more details have a look at the raw [organization.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/actors/organization.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [ACTORS](#actors).

### https\://openminds.ebrains.eu/core/Person <a name="person"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `email` | string (format: email) | 1 - 1 |
| `familyName` | string (free text) | 0 - 1 |
| `givenName` | string (free text) | 1 - 1 |
| `digitalIdentifier` | object (type: `"https://openminds.ebrains.eu/core/DigitalIdentifier"`) | 0 - n |

For more details have a look at the raw [person.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/actors/person.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [ACTORS](#actors).

***

## DATA <a name="data"></a>	

### https\://openminds.ebrains.eu/core/ContentType <a name="contentType"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `associatedFileExtension` | string (free text) | 1 - n |
| `category` | string (free text) | 1 - 1 |
| `ianaRef` | string (format: IRI) | 0 - n |
| `name` | string (free text) | 1 - 1 |
| `synonyms` | string (free text) | 0 - n |

For more details have a look at the raw [contentType.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/data/contentType.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [DATA](#data).

### https\://openminds.ebrains.eu/core/Copyright <a name="copyright"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `holder` | object (type: `"https://openminds.ebrains.eu/core/Person"`\|`"https://openminds.ebrains.eu/core/Organization"`) | 1 - n |
| `year` | string (pattern: ([0-9]{4}])) | 0 - n |

For more details have a look at the raw [copyright.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/data/copyright.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [DATA](#data).

### https\://openminds.ebrains.eu/core/FileBundle <a name="fileBundle"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `contentType` | object (type: `"https://openminds.ebrains.eu/core/ContentType"`) | 0 - 1 |
| `groupedBy` | object (type: `"https://openminds.ebrains.eu/controlledTerms/FileBundleGrouping"`) | 0 - 1 |
| `hash` | object (type: `"https://openminds.ebrains.eu/core/Hash"`) | 1 - 1 |
| `isPartOf` | object (type: `"https://openminds.ebrains.eu/core/FileBundle"`\|`"https://openminds.ebrains.eu/core/FileRepository"`) | 1 - 1 |
| `name` | string (free text) | 1 - 1 |
| `resourceLocator` | string (format: IRI) | 1 - 1 |
| `storageSize` | object (type: `"https://openminds.ebrains.eu/core/QuantitativeValue"`)) | 1 - 1 |

For more details have a look at the raw [fileBundle.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/data/fileBundle.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [DATA](#data).

### https\://openminds.ebrains.eu/core/FileInstance <a name="fileInstance"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `contentType` | object (type: `"https://openminds.ebrains.eu/core/ContentType"`) | 0 - 1 |
| `hash` | object (type: `"https://openminds.ebrains.eu/core/Hash"`) | 1 - 1 |
| `isPartOf` | object (type: `"https://openminds.ebrains.eu/core/FileBundle"`) | 1 - 1 |
| `name` | string (free text) | 1 - 1 |
| `resourceLocator` | string (format: IRI) | 1 - 1 |
| `storageSize` | object (type: `"https://openminds.ebrains.eu/core/QuantitativeValue"`)) | 1 - 1 |

For more details have a look at the raw [fileInstance.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/data/fileInstance.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [DATA](#data).

### https\://openminds.ebrains.eu/core/FileRepository <a name="fileRepository"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `contentType` | object (type: `"https://openminds.ebrains.eu/core/ContentType"`) | 0 - 1 |
| `hash` | object (type: `"https://openminds.ebrains.eu/core/Hash"`) | 1 - 1 |
| `name` | string (free text) | 1 - 1 |
| `hostedBy` | object (type: `"https://openminds.ebrains.eu/core/Organization"`) | 1 - 1 |
| `resourceLocator` | string (format: IRI) | 1 - 1 |
| `storageSize` | object (type: `"https://openminds.ebrains.eu/core/QuantitativeValue"`)) | 1 - 1 |

For more details have a look at the raw [fileRepository.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/data/fileRepository.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [DATA](#data).

### https\://openminds.ebrains.eu/core/Hash <a name="hash"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `digest` | string (free text) | 1 - 1 |
| `algorithm` | string (free text) | 1 - 1 |

For more details have a look at the raw [hash.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/data/hash.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [DATA](#data).

### https\://openminds.ebrains.eu/core/license <a name="license"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `disclaimer` | string (format: IRI) | 0 - 1 |
| `fullName` | string (free text) | 1 - 1 |
| `legalCode` | string (format: IRI) | 1 - 1 |
| `shortName` | string (free text) | 1 - 1 |

For more details have a look at the raw [license.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/data/license.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [DATA](#data).

***

## MISCELLANEOUS <a name="miscellaneous"></a>	

### https\://openminds.ebrains.eu/core/DigitalIdentifier <a name="digitalIdentifier"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `identifier` | string (free text) | 1 - 1 |
| `howToCite` | string (free text) | 0 - 1 |
| `identifierSchema` | object (type: `"https://openminds.ebrains.eu/core/DigitalIdentifierSchema"`)) | 1 - 1 |

For more details have a look at the raw [digitalIdentifier.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/miscellaneous/digitalIdentifier.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [MISCELLANEOUS](#miscellaneous).

### https\://openminds.ebrains.eu/core/DigitalIdentifierSchema <a name="digitalIdentifierSchema"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `type` | string (free text) | 1 - 1 |
| `IRI` | string (format: IRI) | 0 - 1 |
| `identifierPattern` | string (format: IRI) | 0 - 1 |

For more details have a look at the raw [digitalIdentifierSchema.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/miscellaneous/digitalIdentifierSchema.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [MISCELLANEOUS](#miscellaneous).

### https\://openminds.ebrains.eu/core/Funding <a name="funding"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `acknowledgement` | string (free text) | 0 - 1 |
| `awardNumber` | string (free text) | 0 - 1 |
| `awardTitle` | string (free text) | 0 - 1 |
| `funder` | object (type: `"https://openminds.ebrains.eu/core/Organization"`)) | 1 - 1 |

For more details have a look at the raw [funding.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/miscellaneous/funding.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [MISCELLANEOUS](#miscellaneous).

### https\://openminds.ebrains.eu/core/QuantitativeValue <a name="quantitativeValue"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `value` | number | 1 - 1 |
| `uncertainty` | number | 0 - 2 |
| `unit` | object (type: `"https://openminds.ebrains.eu/controlledTerms/UnitOfMeasurement"`)) | 0 - 1 |

For more details have a look at the raw [quantitativeValue.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/miscellaneous/quantitativeValue.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [MISCELLANEOUS](#miscellaneous).

### https\://openminds.ebrains.eu/core/QuantitativeValueRange <a name="quantitativeValueRange"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `maxValue` | object (type: `"https://openminds.ebrains.eu/core/QuantitativeValue"`) | 1 - 1 |
| `minValue` | object (type: `"https://openminds.ebrains.eu/core/QuantitativeValue"`) | 1 - 1 |

For more details have a look at the raw [quantitativeValueRange.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/miscellaneous/quantitativeValueRange.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [MISCELLANEOUS](#miscellaneous).

***

## PRODUCTS <a name="products"></a>	

### https\://openminds.ebrains.eu/core/Dataset <a name="dataset"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `hasVersions` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`)  | 1 - n |

This schema extends the abstract schema [researchProduct](#researchProduct).
For more details have a look at the raw [dataset.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/products/dataset.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [PRODUCTS](#products).

### https\://openminds.ebrains.eu/core/DatasetVersion <a name="datasetVersion"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `ethicsAssessment` | object (type: `"https://openminds.ebrains.eu/controlledTerms/EthicsAssessment"`) | 1 - 1 |
| `hasAlternativeVersions` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`) | 0 - n |
| `hasSupplementVersions` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`) | 0 - n |
| `isNewVersionOf` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`) | 0 - 1 |
| `modality` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Modality"`) | 1 - n |
| `type` | object (type: `"https://openminds.ebrains.eu/controlledTerms/DatasetType"`) | 1 - n |

This schema extends the abstract schema [researchProductVersion](#researchProductVersion) with required `authors` and `custodians`.
For more details have a look at the raw [datasetVersion.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/products/datasetVersion.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [PRODUCTS](#products).

### https\://openminds.ebrains.eu/core/Model <a name="model"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `hasVersions` | object (type: `"https://openminds.ebrains.eu/core/ModelVersion"`)  | 1 - n |

This schema extends the abstract schema [researchProduct](#researchProduct).
For more details have a look at the raw [model.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/products/model.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [PRODUCTS](#products).

### https\://openminds.ebrains.eu/core/ModelVersion <a name="modelVersion"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `abstractionLevel` | object (type: `"https://openminds.ebrains.eu/controlledTerms/ModelAbstractionLevel"`) | 1 - 1 |
| `format` | object (type: `"https://openminds.ebrains.eu/core/ContentType"`) | 1 - 1 |
| `hasAlternativeVersions` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`) | 0 - n |
| `hasSupplementVersions` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`) | 0 - n |
| `inputDataset` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`) | 0 - 1 |
| `isNewVersionOf` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`) | 0 - 1 |
| `scope` | object (type: `"https://openminds.ebrains.eu/controlledTerms/ModelScope"`) | 1 - n |
| `studyTarget` | object (type: `"https://openminds.ebrains.eu/controlledTerms/BiologicalSex"`\|`"https://openminds.ebrains.eu/controlledTerms/Disease"`\|`"https://openminds.ebrains.eu/controlledTerms/Genotype"`\|`"https://openminds.ebrains.eu/controlledTerms/Phenotype"`\|`"https://openminds.ebrains.eu/controlledTerms/Species"`\|`"https://openminds.ebrains.eu/controlledTerms/TermSuggestion"`\|`"https://openminds.ebrains.eu/sands/AnatomicalEntity"`) | 1 - n |

This schema extends the abstract schema [researchProductVersion](#researchProductVersion) with required `developers`.
For more details have a look at the raw [modelVersion.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/products/modelVersion.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [PRODUCTS](#products).

### https\://openminds.ebrains.eu/core/Project <a name="project"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `description` | string (free text) | 1 - 1 |
| `fullName` | string (free text) | 1 - 1 |
| `hasResearchProducts` | object (type: `"https://openminds.ebrains.eu/core/Dataset"`\|`"https://openminds.ebrains.eu/core/Model"`\|`"https://openminds.ebrains.eu/core/Software"`\|`"https://openminds.ebrains.eu/core/DatasetVersion"`\|`"https://openminds.ebrains.eu/core/ModelVersion"`\|`"https://openminds.ebrains.eu/core/SoftwareVersion"`) | 2 - n |
| `homepage` | string (format: IRI) | 0 - 1 |
| `projectLeader` | object (type: `"https://openminds.ebrains.eu/core/Person"`\|`"https://openminds.ebrains.eu/core/Organization"`) | 0 - n |
| `shortName` | string (free text) | 1 - 1 |

For more details have a look at the raw [project.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/products/project.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [PRODUCTS](#products).

### https\://openminds.ebrains.eu/core/researchProduct <a name="researchProduct"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `description` | string (free text) | 1 - 1 |
| `digitalIdentifier` | object (type: `"https://openminds.ebrains.eu/core/DigitalIdentifier"`) | 1 - 1 |
| `fullName` | string (free text) | 1 - 1 |
| `homepage` | string (format: IRI) | 0 - 1 |
| `shortName` | string (free text) | 1 - 1 |

For more details have a look at the raw [researchProduct.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/products/researchProduct.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [PRODUCTS](#products).

### https\://openminds.ebrains.eu/core/researchProductVersion <a name="researchProductVersion"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `accessibility` | object (type: `"https://openminds.ebrains.eu/controlledTerms/ProductAccessibility"`) | 1 - 1 |
| `authors` | object (type: `"https://openminds.ebrains.eu/core/Person"`\|`"https://openminds.ebrains.eu/core/Organization"`) | 0 - n |
| `custodians` | object (type: `"https://openminds.ebrains.eu/core/Person"`\|`"https://openminds.ebrains.eu/core/Organization"`) | 0 - n |
| `description` | string (free text) | 1 - 1 |
| `developers` | object (type: `"https://openminds.ebrains.eu/core/Person"`\|`"https://openminds.ebrains.eu/core/Organization"`) | 0 - n |
| `digitalIdentifier` | object (type: `"https://openminds.ebrains.eu/core/DigitalIdentifier"`) | 1 - 1 |
| `fullDocumentation` | object (type: `"https://openminds.ebrains.eu/core/DigitalIdentifier"` | 1 - 1 |
| `fullName` | string (free text) | 1 - 1 |
| `funding` | object (type: `"https://openminds.ebrains.eu/core/Funding"`) | 1 - n |
| `homepage` | string (format: IRI) | 0 - 1 |
| `license` | object (type: `"https://openminds.ebrains.eu/core/License"`) | 1 - 1 |
| `otherContributions` | object (type: `"https://openminds.ebrains.eu/core/Contributions"`) | 0 - n |
| `relatedPublications` | object (type: `"https://openminds.ebrains.eu/core/DigitalIdentifier"`) | 0 - n |
| `releaseDate` | string (format: date) | 1 - 1 |
| `repository` | object (type: `"https://openminds.ebrains.eu/core/FileRepository"`) | 1 - 1 |
| `shortName` | string (free text) | 1 - 1 |
| `versionIdentifier` | string (free text) | 1 - 1 |
| `versionInnovations` | string (free text) | 1 - 1 |

For more details have a look at the raw [researchProductVersion.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/products/researchProductVersion.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [PRODUCTS](#products).

### https\://openminds.ebrains.eu/core/Software <a name="software"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `hasVersions` | object (type: `"https://openminds.ebrains.eu/core/SoftwareVersion"`)  | 1 - n |

This schema extends the abstract schema [researchProduct](#researchProduct).
For more details have a look at the raw [software.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/products/software.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [PRODUCTS](#products).

### https\://openminds.ebrains.eu/core/SoftwareVersion <a name="softwareVersion"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `applicationCategory` | object (type: `"https://openminds.ebrains.eu/controlledTerms/ApplicationCategory"`) | 1 - 1 |
| `copyright` | object (type: `"https://openminds.ebrains.eu/core/Copyright"`) | 1 - 1 |
| `device` | object (type: `"https://openminds.ebrains.eu/core/OperatingDevice"`) | 1 - 1 |
| `hasAlternativeVersions` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`) | 0 - n |
| `hasFeature` | object (type: `"https://openminds.ebrains.eu/controlledTerms/SoftwareFeature"`) | 1 - n |
| `hasSupplementVersions` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`) | 0 - n |
| `inputFormat` | object (type: `"https://openminds.ebrains.eu/core/ContentType"`) | 0 - 1 |
| `isNewVersionOf` | object (type: `"https://openminds.ebrains.eu/core/DatasetVersion"`) | 0 - 1 |
| `language` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Language"`) | 1 - n |
| `operatingSystem` | object (type: `"https://openminds.ebrains.eu/controlledTerms/OperatingSystem"`) | 1 - n |
| `outputFormat` | object (type: `"https://openminds.ebrains.eu/core/ContentType"`) | 0 - 1 |
| `programmingLanguage` | object (type: `"https://openminds.ebrains.eu/controlledTerms/ProgrammingLanguage"`) | 1 - n |
| `softwareRequirement` | string (free text) | 1 - 1 |

This schema extends the abstract schema [researchProductVersion](#researchProductVersion) with required `developers`.
For more details have a look at the raw [softwareVersion.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/products/softwareVersion.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [PRODUCTS](#products).

***

## RESEARCH <a name="research"></a>	

### https\://openminds.ebrains.eu/core/ParameterSetting <a name="parameterSetting"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `description` | string (free text) | 1 - 1 |
| `name` | string (free text) | 1 - 1 |
| `relevantFor` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Technique"`\|`"https://openminds.ebrains.eu/controlledTerms/BehavioralTask"`) | 1 - 1 |
| `value` | string (free text) or number | 1 - 1 |
| `unit` | object (type: `"https://openminds.ebrains.eu/controlledTerms/UnitOfMeasurement"`)) | 0 - 1 |

For more details have a look at the raw [parameterSetting.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/parameterSetting.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/Protocol <a name="protocol"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `description` | string (free text) | 1 - 1 |
| `behavioralTasks` | object (type: `"https://openminds.ebrains.eu/controlledTerms/BehavioralTask"`) | 0 - n |
| `name` | string (free text) | 1 - 1 |
| `techniques` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Techniques"`) | 1 - n |
| `studyTarget` | object (type: `"https://openminds.ebrains.eu/controlledTerms/BiologicalSex"`\|`"https://openminds.ebrains.eu/controlledTerms/Disease"`\|`"https://openminds.ebrains.eu/controlledTerms/Genotype"`\|`"https://openminds.ebrains.eu/controlledTerms/Phenotype"`\|`"https://openminds.ebrains.eu/controlledTerms/Species"`\|`"https://openminds.ebrains.eu/controlledTerms/TermSuggestion"`\|`"https://openminds.ebrains.eu/sands/AnatomicalEntity"`) | 1 - n |

For more details have a look at the raw [protocol.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/protocol.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/ProtocolExecution <a name="protocolExecution"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `input` | object (type: `"https://openminds.ebrains.eu/core/SubjectGroupState"`\|`"https://openminds.ebrains.eu/core/SubjectState"`\|`"https://openminds.ebrains.eu/core/TissueSampleCollectionState"`\|`"https://openminds.ebrains.eu/core/TissueSampleState"`\|`"https://openminds.ebrains.eu/core/FileBundle"`\|`"https://openminds.ebrains.eu/core/FileInstance"`) | 1 - n |
| `output` | object (type: `"https://openminds.ebrains.eu/core/SubjectGroupState"`\|`"https://openminds.ebrains.eu/core/SubjectState"`\|`"https://openminds.ebrains.eu/core/TissueSampleCollectionState"`\|`"https://openminds.ebrains.eu/core/TissueSampleState"`\|`"https://openminds.ebrains.eu/core/FileBundle"`\|`"https://openminds.ebrains.eu/core/FileInstance"`) | 1 - n |
| `parameterSettings` | object (type: `"https://openminds.ebrains.eu/core/Protocol"`) | 0 - n |
| `protocol` | object (type: `"https://openminds.ebrains.eu/core/Protocol"`) | 1 - 1 |
| `semanticallyAnchoredTo` | object (type: `"https://openminds.ebrains.eu/sands/AnatomicalEntity"`) | 1 - 1 |
| `studyTarget` | object (type: `"https://openminds.ebrains.eu/controlledTerms/BiologicalSex"`\|`"https://openminds.ebrains.eu/controlledTerms/Disease"`\|`"https://openminds.ebrains.eu/controlledTerms/Genotype"`\|`"https://openminds.ebrains.eu/controlledTerms/Phenotype"`\|`"https://openminds.ebrains.eu/controlledTerms/Species"`\|`"https://openminds.ebrains.eu/controlledTerms/TermSuggestion"`\|`"https://openminds.ebrains.eu/sands/AnatomicalEntity"`) | 0 - n |

For more details have a look at the raw [protocolExecution.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/protocolExecution.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/Specimen <a name="specimen"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `biologicalSex` | object (type: `"https://openminds.ebrains.eu/controlledTerms/BiologicalSex"`) | 1 - 1 |
| `internalIdentifier` | string (free text) | 1 - 1 |
| `genotype` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Genotype"`) | 0 - 1 |
| `phenotype` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Phenotype"`) | 0 - 1 |
| `species` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Species"`) | 1 - 1 |
| `strain` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Strain"`) | 0 - 1 |

For more details have a look at the raw [specimen.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/specimen.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/SpecimenSet <a name="specimenSet"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `biologicalSex` | object (type: `"https://openminds.ebrains.eu/controlledTerms/BiologicalSex"`) | 1 - n |
| `internalIdentifier` | string (free text) | 1 - 1 |
| `genotype` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Genotype"`) | 0 - n |
| `phenotype` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Phenotype"`) | 0 - n |
| `quantity` | number (integer) | 1 - 1 |
| `species` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Species"`) | 1 - n |
| `strain` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Strain"`) | 0 - n |

For more details have a look at the raw [specimenSet.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/specimenSet.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/SpecimenState <a name="specimenState"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `age` | object (type: `"https://openminds.ebrains.eu/core/QuantitativeValue"`\|`"https://openminds.ebrains.eu/core/QuantitativeValueRange"`) | 0 - 1 |
| `pathology` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Pathology"`) | 1 - n |
| `weight` | object (type: `"https://openminds.ebrains.eu/core/QuantitativeValue"`\|`"https://openminds.ebrains.eu/core/QuantitativeValueRange"`) | 0 - 1 |

For more details have a look at the raw [specimenState.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/specimenState.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/Subject <a name="subject"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `studiedState` | object (type: `"https://openminds.ebrains.eu/core/SubjectState"`) | 1 - n |

This schema extends the abstract schema [specimen](#specimen).
For more details have a look at the raw [subject.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/subject.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/SubjectGroup <a name="subjectGroup"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `studiedState` | object (type: `"https://openminds.ebrains.eu/core/SubjectState"`) | 1 - n |

This schema extends the abstract schema [specimenSet](#specimenSet).
For more details have a look at the raw [subjectGroup.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/subjectGroup.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/SubjectGroupState <a name="subjectGroupState"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `ageCategory` | object (type: `"https://openminds.ebrains.eu/controlledTerms/AgeCategory"`) | 1 - n |
| `handedness` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Laterality"`) | 0 - n |

This schema extends the abstract schema [specimenState](#specimenState).
For more details have a look at the raw [subjectGroupState.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/subjectGroupState.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/SubjectState <a name="subjectState"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `ageCategory` | object (type: `"https://openminds.ebrains.eu/controlledTerms/AgeCategory"`) | 1 - 1 |
| `handedness` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Laterality"`) | 0 - 1 |

This schema extends the abstract schema [specimenState](#specimenState). 
For more details have a look at the raw [subjectState.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/subjectState.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/TissueSample <a name="tissueSample"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `laterality` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Laterality"`) | 0 - n |
| `origin` | object (type: `"https://openminds.ebrains.eu/controlledTerms/OrganOfOrigin"`) | 1 - 1 |
| `studiedState` | object (type: `"https://openminds.ebrains.eu/core/TissueSampleState"`) | 1 - n |
| `type` | object (type: `"https://openminds.ebrains.eu/controlledTerms/TissueSampleType"`) | 1 - 1 |

This schema extends the abstract schema [specimen](#specimen). 
For more details have a look at the raw [tissueSample.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/tissueSample.schema.tpl.json). 
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/TissueSampleCollection <a name="tissueSampleCollection"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `laterality` | object (type: `"https://openminds.ebrains.eu/controlledTerms/Laterality"`) | 0 - n |
| `origin` | object (type: `"https://openminds.ebrains.eu/controlledTerms/OrganOfOrigin"`) | 1 - n |
| `studiedState` | object (type: `"https://openminds.ebrains.eu/core/TissueSampleState"`) | 1 - n |
| `type` | object (type: `"https://openminds.ebrains.eu/controlledTerms/TissueSampleType"`) | 1 - n |

This schema extends the abstract schema [specimenSet](#specimenSet). 
For more details have a look at the raw [tissueSampleCollection.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/tissueSampleCollection.schema.tpl.json). 
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/TissueSampleCollectionState <a name="tissueSampleCollectionState"></a>
| property | expects | count |
| :--- | :--- | :--- |

This schema extends the abstract schema [specimenState](#specimenState). 
For more details have a look at the raw [tissueSampleCollectionState.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/tissueSampleCollectionState.schema.tpl.json). 
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).

### https\://openminds.ebrains.eu/core/TissueSampleState <a name="tissueSampleState"></a>
| property | expects | count |
| :--- | :--- | :--- |

This schema extends the abstract schema [specimenState](#specimenState). 
For more details have a look at the raw [tissueSampleState.schema.tpl.json](https://raw.githubusercontent.com/HumanBrainProject/openMINDS_core/master/v3.0/research/tissueSampleState.schema.tpl.json).  
Back to [OVERVIEW](#overview) or top of [RESEARCH](#research).