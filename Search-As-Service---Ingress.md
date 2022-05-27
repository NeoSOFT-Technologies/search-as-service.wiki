# Description

* **Search as a service(SaaS) :**   It's a product for searching documents which is based on apache lucene. Solr is highly reliable, scalable and fault tolerant, providing distributed indexing, replication and load-balanced querying, automated failover and recovery, centralized configuration and more. Solr powers the search and navigation features of many of the world's largest internet sites.

### **Apache Solr schema** 

* The Solr search engine uses a schema.xml file to describe the structure of each data index. This XML files determines how Solr will build indexes from input documents, and how to perform index and query time processing. As well as describing the structure of the index, schema.xml contains detailed information about the data types used by the engine, including how they are analyzed and filtered during searches. Each data type is defined in a field within the file.

* Solr structures its data as a set of documents. Each document consists of one or more fields. In WebSphere Commerce, one document contains the description of one product, category, or attachment

* When Solr builds its index schema, it uses data from several different XML files instead of one source. This composite structure enables Solr to reuse common artifacts such as field types, and to enable customization extensions as separate files. The files Solr accesses are the index-specific schema.xml file, the common schema-field-types.xml file, and schema-generic-fields.xml files. The schema.xml file is the only place where XML elements such as uniqueKey, field, dynamicField, and copyField are defined. The schema-field-types.xml and schema-generic-fields.xml files are used to define fieldType XML elements.

### **1. Unique key:**
* Unique keys assign a unique identity to each Solr document, similarly to the way primary keys work in databases. For example, the CategoryEntry index's schema.xml file defines catentry_id field as a unique key. Each of the default index types defines a single uniqueKey element in their corresponding schema.xml file.

### **2. Field:**
* Every field must declare a unique name and associate it with one of the defined field types. For example:

```<field name="mfName" type= "wc_text_${lang:en}" indexed="true" stored="true"  multiValued="false"/>```

```<field name="mfName" type= "wc_text_${lang:en}" indexed="true" stored="true"  multiValued="false"/>```


### Creating Schema And Updating Schema

#### 1) **Creating Schema** :

 * For Example:
```
public SolrSchemaResponseDTO create(String tableName,String name,SolrSchemaDTO newSolrSchemaDTO) {
		log.debug("Create Solr Schema: {}", name);
                CloudSolrClient solr = solrSchemaAPIAdapter.getCloudSolrClient(URL_STRING_SOLR_CLOUD, tableName);
		solr.setDefaultCollection(tableName);
		SchemaRequest schemaRequest = new SchemaRequest();
		SolrSchemaResponseDTO solrSchemaResponseDTOBefore = new SolrSchemaResponseDTO();
		SolrSchemaResponseDTO solrSchemaResponseDTOAfter = new SolrSchemaResponseDTO();
		String schemaName = "";
		String errorCausingField = null;
		String payloadOperation = "";
		try {
			// logic
			SchemaResponse schemaResponse = schemaRequest.process(solr);
			solrSchemaResponseDTOBefore.setStatusCode(200);
		        SchemaRepresentation retrievedSchema = schemaResponse.getSchemaRepresentation();
			schemaName = retrievedSchema.getName();
			List<Map<String, Object>> schemaFields = schemaResponse.getSchemaRepresentation().getFields();
			solrSchemaResponseDTOBefore = get(tableName, "default-config");
			// explore response content
			log.debug("\nResponse header : {}", schemaResponse.getResponseHeader());
			log.debug("Response class : {}", schemaResponse.getResponseHeader().getClass());
			log.debug("\nDefault Schema fields : {}", schemaFields);
			// Add new fields present in the Target Schema to the given collection schema
			SolrFieldDTO[] newSolrFieldDTOs = newSolrSchemaDTO.getAttributes();
			log.debug("\nTarget Schema fields : {}", (Object[]) newSolrFieldDTOs);
			// ####### Add Schema Fields logic #######
			UpdateResponse addFieldResponse = new UpdateResponse();
			NamedList<Object> schemaResponseAddFields = new NamedList<>();
			payloadOperation = "SchemaRequest.AddField";
			boolean newFieldFound = false;
			for(SolrFieldDTO fieldDto : newSolrFieldDTOs) {
				boolean isPresent = false;
				for(Map<String, Object> field: schemaFields) {
					if(field.containsKey(fieldDto.getName())) {
						isPresent = true;
						break;
					}
				}
				if(!isPresent)
					newFieldFound = true;
			}
			if(!newFieldFound) {
				solrSchemaResponseDTOAfter.setStatusCode(400);
			}
			for(SolrFieldDTO fieldDto : newSolrFieldDTOs) {
				if(!validateSchemaField(fieldDto)) {
					log.debug("Validate SolrFieldDTO before updating the current schema- {}", schemaName);
					solrSchemaResponseDTOAfter.setStatusCode(400);
					break;
				}
				errorCausingField = fieldDto.getName();
				Map<String, Object> newField = new HashMap<>();
				newField.put("name", fieldDto.getName());
				newField.put("type", SolrFieldType.fromEnumToString(fieldDto.getType()));
				newField.put("required", fieldDto.isRequired());
				newField.put("stored", fieldDto.isStorable());
				newField.put("multiValued", fieldDto.isMultiValue());
				/*
				 * newField.put("default", fieldDto.getDefault_()); 
				 * newField.put("filtered", fieldDto.isFilterable()); 
				 * newField.put("sorted", fieldDto.isSortable());
				 */

				SchemaRequest.AddField addFieldRequest = new SchemaRequest.AddField(newField);
				addFieldResponse = addFieldRequest.process(solr);
				solrSchemaResponseDTOAfter.setStatusCode(200);
				
				schemaResponseAddFields.add(fieldDto.getName(), addFieldResponse.getResponse());
			}
			log.debug("Logging newly added fields' responses--");
			for(Object field: schemaResponseAddFields) {
				log.debug("### Added Field Response : {}", field);
			}
		} catch (SolrServerException | IOException e) {
			solrSchemaResponseDTOAfter.setStatusCode(400);
			log.debug(e.toString());
		} catch (RemoteExecutionException e) {
			solrSchemaResponseDTOAfter.setStatusCode(400);
			log.error("There's been an error in executing {} operation via schema API. Perhaps the target field- {} isn't present.", payloadOperation, errorCausingField);
			log.debug(e.toString());
		} catch (SolrException e) {
			solrSchemaResponseDTOAfter.setStatusCode(400);
			log.error("The collection- {} is Not Found in the Solr Cloud. So schema fields can't be found/deleted!", tableName);
			log.debug(e.toString());
		} 
		solrSchemaResponseDTOAfter = get(tableName, name);
		log.debug("Schema for collection- {}, before CREATE: {}", tableName, solrSchemaResponseDTOBefore);
		log.debug("Schema for collection- {}, after CREATE: {}", tableName, solrSchemaResponseDTOAfter);
		return solrSchemaResponseDTOAfter;
	}

```
#### 2) Updating Schema:
 * For Example:
* To add, remove or replace fields, dynamic field rules, copy field rules, or new field types, you can send a POST request to the /collection/schema/ endpoint with a sequence of commands to perform the requested actions

```
public SolrSchemaResponseDTO update(String tableName, String name, SolrSchemaDTO newSolrSchemaDTO) {
		log.debug("Update Solr Schema: {}", name);
		log.debug("Target Schema: {}", newSolrSchemaDTO);
		
		SchemaRequest schemaRequest = new SchemaRequest();
		CloudSolrClient solr = solrSchemaAPIAdapter.getCloudSolrClient(URL_STRING_SOLR_CLOUD, tableName);
		solr.setDefaultCollection(tableName);
		
		SolrSchemaResponseDTO solrSchemaResponseDTOBefore = new SolrSchemaResponseDTO();
		SolrSchemaResponseDTO solrSchemaResponseDTOAfter = new SolrSchemaResponseDTO();
		String schemaName = "";
		String errorCausingField = null;
		String payloadOperation = "";
		try {
			SchemaResponse schemaResponse = schemaRequest.process(solr);
			solrSchemaResponseDTOBefore.setStatusCode(200);
			
			SchemaRepresentation retrievedSchema = schemaResponse.getSchemaRepresentation();
			schemaName = retrievedSchema.getName();
			solrSchemaResponseDTOBefore = get(tableName, schemaName);
			// explore response content
			log.debug("\nResponse header : {}", schemaResponse.getResponseHeader());
			log.debug("Response class : {}", schemaResponse.getResponseHeader().getClass());
			
			List<Map<String, Object>> schemaFields = schemaResponse.getSchemaRepresentation().getFields();
			int numOfFields = schemaFields.size();
			log.debug("Total number of fields: {}", numOfFields);
			
			// Get all fields from incoming(from req Body) schemaDTO
			SolrFieldDTO[] newSchemaFields = newSolrSchemaDTO.getAttributes();
			List<Map<String, Object>> targetSchemafields = parseSchemaFieldDtosToListOfMaps(newSolrSchemaDTO);
			// Validate Solr Schema Fields
			Map<String, Object> validationEntry = targetSchemafields.get(0);
			if(validationEntry.containsKey("validated")) {
				Object validatedFields = validationEntry.get("validated");
				if(validatedFields.equals(false))
					throw new SolrSchemaValidationException("Target Schema Fields validation falied!");
			}
				
			int totalUpdatesRequired = newSchemaFields.length;
			
			// Update Schema Logic
			UpdateResponse updateFieldsResponse = new UpdateResponse();
			NamedList<Object> schemaResponseUpdateFields = new NamedList<Object>();
			payloadOperation = "SchemaRequest.ReplaceField";
			int updatedFields = 0;
			for(Map<String, Object> currField: targetSchemafields) {
				errorCausingField = (String) currField.get("name");
				// Pass all fieldAttributes to be updated
				SchemaRequest.ReplaceField updateFieldsRequest = new SchemaRequest.ReplaceField(currField);
				updateFieldsResponse = updateFieldsRequest.process(solr);
				solrSchemaResponseDTOAfter.setStatusCode(200);
				
				schemaResponseUpdateFields.add((String) currField.get("name"), updateFieldsResponse.getResponse());
				updatedFields++;
				log.debug("Field- {} is successfully updated", currField.get("name"));
			}
			// Compare required Vs Updated Fields
			log.debug("Total field updates required in the current schema: {}", totalUpdatesRequired);
			log.debug("Total fields updated in the current schema: {}", updatedFields);
			log.debug("Logging newly added fields' responses--");
			for(Object field: schemaResponseUpdateFields) {
				log.debug("### Updated Field Response : {}", field);
			}
		} catch (SolrServerException e) {
			solrSchemaResponseDTOAfter.setStatusCode(400);
			log.debug(e.toString());
		} catch (IOException e) {
			solrSchemaResponseDTOAfter.setStatusCode(400);
			log.debug(e.toString());
		} catch (NullPointerException e) {
			solrSchemaResponseDTOAfter.setStatusCode(400);
			log.error("Null value detected!", e);
			log.debug(e.toString());
		} catch (RemoteExecutionException e) {
			solrSchemaResponseDTOAfter.setStatusCode(400);
			log.error("There's been an error in executing {} operation via schema API. "
					+ "Perhaps the target field- {} isn't present.", payloadOperation, errorCausingField);
			log.debug(e.toString());
		} catch (SolrException e) {
			solrSchemaResponseDTOAfter.setStatusCode(400);
			log.error("The collection- {} is Not Found in the Solr Cloud. So schema fields can't be found/deleted!", tableName);
			log.debug(e.toString());
		} catch (SolrSchemaValidationException e) {
			solrSchemaResponseDTOAfter.setStatusCode(400);
			log.error("Error Message: {}", e.getMessage());
			log.debug(e.toString());
		}
		solrSchemaResponseDTOAfter = get(tableName, schemaName);
		log.debug("Schema for collection- {}, before CREATE: {}", tableName, solrSchemaResponseDTOBefore);
		log.debug("Schema for collection- {}, after CREATE: {}", tableName, solrSchemaResponseDTOAfter);
		return solrSchemaResponseDTOAfter;
	}
	
```

## What is API Throttling?

* API throttling is the process of limiting the number of API requests a user can make in a certain period. An application programming interface (API) functions as a gateway between a user and a software application. For example, when a user clicks the post button on social media, the button click triggers an API call. This API interacts with the web server of the social media application and performs the action of posting. This user could be a human or another software application.


## How Does API Throttling Work?
While there are various algorithms for API throttling, here are the basic steps in any API throttling algorithm:

* A client/user calls an API that interfaces with a web service or application.
* The API throttling logic checks if the current request exceeds the allowed number of API calls.
* If the request is within limits, the API performs as usual and completes the user’s task.
* If the request exceeds the limit, the API returns an error response to the user.
* The user will have to wait for a pre-agreed time period, or pay to make any more API calls.

## Rate Limits

* A rate limit is the number of API calls an app or user can make within a given time period. If this limit is exceeded or if CPU or total time limits are exceeded, the app or user may be throttled. API requests made by a throttled user or app will fail.

For Example :

Max Request Size Limiter

```
public ThrottlerMaxRequestSizeResponseDTO dataInjectionRequestSizeLimiter(String incomingData) {
		/*
		 * This method can apply Request Size Limiter Filter
		 * accepting the raw incoming data in form of string as argument  
		 */
		logger.info("Max request size limiter is under process...");
		
    	double incomingRequestSizeInKBs = ThrottlerUtils.getSizeInkBs(incomingData);
    	ThrottlerMaxRequestSizeResponseDTO throttlerMaxRequestSizeResponseDTO
    		= new ThrottlerMaxRequestSizeResponseDTO();
    	throttlerMaxRequestSizeResponseDTO.setIncomingRequestSize(incomingRequestSizeInKBs+"kB");
    	
    	// Max Request Size Limiter Logic
		throttlerMaxRequestSizeResponseDTO.setMaxAllowedRequestSize(maxAllowedRequestSize);
		if(isRequestSizeExceedingLimit(throttlerMaxRequestSizeResponseDTO)) {
			throttlerMaxRequestSizeResponseDTO.setStatusCode(405);
			throttlerMaxRequestSizeResponseDTO.setResponseMessage(
					"Incoming request size exceeded the limit! "
					+ "This request can't be processed");
		} else {
			throttlerMaxRequestSizeResponseDTO.setStatusCode(202);
			throttlerMaxRequestSizeResponseDTO.setResponseMessage(
					"Incoming request size is under the limit, can be processed");
		}
		logger.info("Max request size limiting has been applied");
		return throttlerMaxRequestSizeResponseDTO;
	}


	
```

# Custom Exception Handling

### Need For Custom Exceptions

These are the main reasons for introducing custom exceptions:
* **Business logic exceptions** – exceptions that are specific to the business logic and workflow. These help the application users or the developers understand what the exact problem is.
* To catch and provide specific treatment to a subset of existing Java exceptions

### Advantage
The Advantages of Custom Exception are as follows: 
* Greater Code Trace-ability
* Greater Code Usability
* Improved Exception Handling
* Ease in Debugging

### Types Of Custom Exceptions
* The Types of Custom Exceptions are as follows:
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cafb4fc6-7fff-6f41-2227-4ca10ba4f99e"><div dir="ltr" style="margin-left:0pt;" align="center">

HTTP Status Code | Error Message | HTTP Status
-- | -- | --
101 | invalid table name | INVALID_TABLE_NAME
102 | invalid SKU name | INVALID_SKU_NAME
105 | invalid json input or json format | INVALID_INPUT_JSON
107 | under deletion process | UNDER_DELETION_PROCESS
108 | does not exist | TABLE_NOT_FOUND
109 | not under deletion | TABLE_NOT_UNDER_DELETION
110 | already exists | TABLE_ALREADY_EXISTS
111 | invalid column name provided | INVALID_COLUMN_NAME
112 | wrong datatype selected for non multivalued field | WRONG_DATA_TYPE
</div></b><!--EndFragment-->
</body>
</html>


### 1. Invalid Table Name
* The Invalid Table Name Exception is thrown when we provide table name with special characters in it while creating a new table.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170238535-a9daab37-bce3-470a-9465-b31f3ec9b3df.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170238867-b36ede0f-2913-458d-b318-c1f0b9a6b915.png)

### 2. Invalid Sku Name
* The Invalid Sku Name Exception is thrown while we provide any plan other than the already predefined plans while creating a new table.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170218448-e78df86b-28ba-48a8-9dc1-f6583c7a0983.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170218688-77d82e23-f9bd-471b-b203-9ea381897239.png)


### 3. Invalid Input Json
* The Invalid Input Json Exception is thrown when we are inserting some data which is in improper format or structure.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170234802-75c2c63b-3969-4661-81b1-29dc45fbd5f1.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170235553-9c0f202d-e1e4-48c7-949a-85362fde1ba4.png)

### 4. Table Not Found
* The Table Not Found Exception is thrown when we attempt to perform various with the table which does not existing on the backend server.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170236319-5dbefe7e-cfc9-4c1f-8e1b-8e346b1486ce.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170236619-b2030d1e-5337-4f4e-b5d5-3a2dd88c1f1e.png)

### 5. Table Not Under Deletion
* The Table Not Under Deletion Exception is thrown when we are performing restoration of a table which is not under deletion.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170237262-59fe7b0f-7b4a-4393-90bb-03d1af40a373.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170237373-762d0cce-36f9-4dd9-acdf-06590855af21.png)

### 6. Table Already Exists
* The Table Already Exists Exception is thrown when we create a new table having same name and tenant id as of the already existing table.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170237834-d4086f7f-c728-47c4-93e8-dc4ce9f37705.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170237949-ba47eb54-ea8d-447f-ae36-786500776d0d.png)

### 7. Invalid Column Name
* The Invalid Column Name Exception is thrown when we provide column name other than the alphanumeric format while performing create table.
* **Request API** 

![image](https://user-images.githubusercontent.com/52093993/170219615-675320c7-3aaf-415a-bc76-11d3a0ab5d2f.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170217488-dbf40f2a-fae8-4970-be78-c8ecd18e302b.png)

### 8. Wrong Data Type
* The Wrong Data Type Exception is thrown when we provide an invalid type for a column which has multivalued property enabled.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170240537-a885521a-c23f-4d82-9728-e2ade8a0bbd3.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170240178-c1c2a308-d52e-4c52-999a-8f174f3e15a0.png)

