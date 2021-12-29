# Apache Solr schema 
* The Solr search engine uses a schema.xml file to describe the structure of each data index. This XML files determines how Solr will build indexes from input documents, and how to perform index and query time processing. As well as describing the structure of the index, schema.xml contains detailed information about the data types used by the engine, including how they are analyzed and filtered during searches. Each data type is defined in a field within the file.


* Solr structures its data as a set of documents. Each document consists of one or more fields. In WebSphere Commerce, one document contains the description of one product, category, or attachment

* When Solr builds its index schema, it uses data from several different XML files instead of one source. This composite structure enables Solr to reuse common artifacts such as field types, and to enable customization extensions as separate files. The files Solr accesses are the index-specific schema.xml file, the common schema-field-types.xml file, and schema-generic-fields.xml files. The schema.xml file is the only place where XML elements such as uniqueKey, field, dynamicField, and copyField are defined. The schema-field-types.xml and schema-generic-fields.xml files are used to define fieldType XML elements.

## Unique key
Unique keys assign a unique identity to each Solr document, similarly to the way primary keys work in databases. For example, the CategoryEntry index's schema.xml file defines catentry_id field as a unique key. Each of the default index types defines a single uniqueKey element in their corresponding schema.xml file.

## Field
Every field must declare a unique name and associate it with one of the defined field types. For example:

```<field name="mfName" type= "wc_text_${lang:en}" indexed="true" stored="true"  multiValued="false"/>```

```<field name="mfName" type= "wc_text_${lang:en}" indexed="true" stored="true"  multiValued="false"/>```


Every field can define the following attributes:
### name
Each field must use a unique name. Certain naming conventions are used in default fields such as:
### fieldName
Tokenized and not case sensitive. For example, mfName.

### fieldName_cs
Tokenized and case sensitive. For example, mfName_cs.

### fieldName_ntk
Non-tokenized and not case sensitive. For example, mfName_ntk.

### fieldName_ntk_cs
Non-tokenized and case sensitive. For example, catenttype_id_ntk_cs.

A non-tokenized field can be used when you want to search for exact matches. For example, use non-tokenized field for brand names, so that when a shopper searches for "Econo Sense," products from Econo Sense appear in search results, instead of products from Sense.
### type
A field can use either locale-specific data type, or generic data type. A variable lang is used to overload the same field for different locales. A type must be predefined in order to be usable.

### multiValued
When set to true, a field can hold as many values as it is assigned, separated by characters defined in the wc-data-config.xml file.

### indexed
When set to true, the field is used in the search index, and can be used for searching, sorting, and faceting in the storefront.

### stored
When set to true, the field can be included in the search result set. It is used to permanently save the original data value for a field, whether it is indexed (and used for searches) or not.

The stored text is not used for searching. It is stored separately and only returned when requested. That is, if a particular field is used for searching but is never displayed to shoppers, it can be set to false.

For example:

```<field name="categoryname" type="wc_text_${lang:en}" indexed="true" stored="false" multiValued="true" />```


