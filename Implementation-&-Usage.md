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
    }
  }
}
```
Note that the `"$id"` can be inferred from the `"title"` and that the `"title"` together with the `"description"` defines what set of metadata (`"properties"`) the schema contains. 

Under `"properties"`, each metadata (property) is defined by its label and `"description"`. The entry for each property is at least defined by its expected `"type"` (`"string"`, `"number"`, `"object"`, `"array"`, `"boolean"`, `"null"`). 

In addition, an entry of `"type": "string"` can be further defined by its `"format"` (`"date"`, `"email"`, `"uri"`, `"iri"`, etc.), or `"pattern"` ([Regular Expressions](https://json-schema.org/understanding-json-schema/reference/regular_expressions.html#regular-expressions)). 

Moreover, the entry itself can be restricted to a value specified in `"enum"` (list of valid entries), or `"const"` (single valid entry). 

Two properties (`"@type"` and `"@id"`) are required in each schema, because these are keywords needed for the JSON-LD syntax specification (see [Usage](https://github.com/HumanBrainProject/openMINDS/wiki/Implementation-&-Usage#usage)). The `"@type"` property provides the node type (schema type) of the JSON-LD file and is restricted to a single valid entry defined in `"const"`. The `"@id"` property provides the node identifier of the JSON-LD file and is defined by the regular expression given in `"pattern"`. 

The openMINDS JSON-Schemas can be used to generate and validate corresponding JSON-LD metadata files which, if correctly organized in a hierarchical collection, can be automatically digested into the Knowledge Graph (KG) database by the HBP curation team. How the structure of each JSON-LD openMINDS metadata file and a valid openMINDS metadata collection of such files look like is described under [Usage](https://github.com/HumanBrainProject/openMINDS/wiki/Implementation-&-Usage#usage).

## Usage
The openMINDS schemas should be serialized using the [JSON-LD](https://json-ld.org/) format which can be directly digested into the database of the Knowledge Graph (KG). 

For this the keywords of the openMINDS JSON-Schemas need to be translated to the following structure:
```json
{
  "@id": "<<schema-@id>>",
  "@type": "https://schema.hbp.eu/<<openMINDS-version>>/<<schema-label>>.schema.json",
  "<<property-label>>": "<<entry-value>>",
  "<<property-label>>": [
    {"@id": "<<schema-@id>>"}
  ]
}
```