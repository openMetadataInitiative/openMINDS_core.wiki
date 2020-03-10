## Implementation
We used [JSON-Schema](https://json-schema.org/) version 3.0.2 and [draft-07](http://json-schema.org/draft-07/schema) for implementing all versions of the openMINDS metadata schemas (v1: MINDS, v2: uniMINDS, v3: openMINDS). 

Each openMINDS JSON-Schema is generally structured in the following way: 
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://schema.hbp.eu/<<schema-version>>/<<schema-category>>/<<schema-label>>.schema.json",
  "title": "<<schema-label>>",
  "description": "<<schema-description>>",
  "@idPrefix": "<<schema-version>>/<<schema-category>>/<<schema-label>>/v1.0.0/",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "@type",
    "@id",
    "<<property-label>>"
  ],
  "properties": {
    "@type": {
      "const": "https://schema.hbp.eu/<<schema-version>>/<<node-type>>",
      "description": "Metadata node type (schema)."
    },
    "@id": {
      "type": "string",
      "pattern": "<<schema-version>>/<<schema-category>>/<<schema-label>>/v1.0.0/([A-Za-z0-9_-]+).json",
      "description": "Metadata node identifier."
    },
    "<<property-label>>": {
      "type": "<<expected-entry-type>>",
      "description": "<<property-description>>"
    },
    "<<property-label>>": {
      "type": "object",
      "description": "<<property-description>>",
      "$ref": "<<openMINDS_JSON-Schema_$id>>"
    }
  }
}
```
Note that the `"$id"` can be inferred from the `"title"` and that the `"title"` together with the `"description"` defines what set of metadata (`"properties"`) the schema contains. 

Under `"properties"`, each metadata (property) is defined by its label and `"description"`. The entry for each property is defined by a single criterion or a set of criteria. 

The `"type"` criterion defines the expected data type of the value for an entry (`"string"`, `"number"`, `"object"`, `"array"`, `"boolean"`, `"null"`). The `"enum"` criterion defines a list of valid values for an entry. The `"const"` criterion defines the only valid value for an entry). The `"$ref"` criterion defines the expected entry to be of `"type": "object"` and the value of the entry to match the `"$id"` to another openMiNDS JSON-Schema.

An entry of `"type": "string"` can be further defined by its `"format"` (`"date"`, `"email"`, `"uri"`, `"iri"`, etc.), or `"pattern"` ([Regular Expressions](https://json-schema.org/understanding-json-schema/reference/regular_expressions.html#regular-expressions)). 

An entry of `"type": "array"` defines that multiple values are expected for this property. 

If an entry of a property is defined by multiple criteria, one of the following validation rules might be defined as well:
* `"allOf"` : entry must be valid against all defined criteria
* `"anyOf"` : entry must be valid against any defined criteria
* `"oneOf"` : entry must be valid against exactly one defined criteria

Two properties (`"@type"` and `"@id"`) are required in each schema, because these are keywords needed for the JSON-LD syntax specification (see [Usage](https://github.com/HumanBrainProject/openMINDS/wiki/Usage)). The `"@type"` property provides the node type (schema type) of an individual JSON-LD file and is restricted to a single valid entry defined in `"const"`. The `"@id"` property provides the node identifier of an individual JSON-LD file and is defined by the regular expression given in `"pattern"`. 

The openMINDS JSON-Schemas can be used to generate and validate corresponding JSON-LD metadata files which, if correctly organized in a hierarchical collection, can be automatically digested into the Knowledge Graph (KG) database by the HBP curation team. How the structure of each JSON-LD openMINDS metadata file and a valid openMINDS metadata collection of such files look like is described under [Usage](https://github.com/HumanBrainProject/openMINDS/wiki/Usage).