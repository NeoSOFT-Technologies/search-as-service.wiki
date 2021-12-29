# Apache Solr schema 
* The Solr search engine uses a schema.xml file to describe the structure of each data index. This XML files determines how Solr will build indexes from input documents, and how to perform index and query time processing. As well as describing the structure of the index, schema.xml contains detailed information about the data types used by the engine, including how they are analyzed and filtered during searches. Each data type is defined in a field within the file.


* Solr structures its data as a set of documents. Each document consists of one or more fields. In WebSphere Commerce, one document contains the description of one product, category, or attachment

* When Solr builds its index schema, it uses data from several different XML files instead of one source. This composite structure enables Solr to reuse common artifacts such as field types, and to enable customization extensions as separate files. The files Solr accesses are the index-specific schema.xml file, the common schema-field-types.xml file, and schema-generic-fields.xml files. The schema.xml file is the only place where XML elements such as uniqueKey, field, dynamicField, and copyField are defined. The schema-field-types.xml and schema-generic-fields.xml files are used to define fieldType XML elements.

# Unique key
Unique keys assign a unique identity to each Solr document, similarly to the way primary keys work in databases. For example, the CategoryEntry index's schema.xml file defines catentry_id field as a unique key. Each of the default index types defines a single uniqueKey element in their corresponding schema.xml file.

# Field
Every field must declare a unique name and associate it with one of the defined field types. For example:

```<field name="mfName" type= "wc_text_${lang:en}" indexed="true" stored="true"  multiValued="false"/>```

```<field name="mfName" type= "wc_text_${lang:en}" indexed="true" stored="true"  multiValued="false"/>```


# Creating Schema And Updating Schema

