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

## Global Exception Handling

* **Exception handling** is one of the most important features of any Software application, either a monolithic web or REST full API or microservice. Certainly, we will not want our end-users to see a long error stack trace of null pointer exception or any database exception which is just meaningless and annoying to a very laymen users. Even you are an experienced developer and trying to call a third party REST API and something goes wrong, you must be figure out from the JSON response, what actually is happening under the hood.

### Difference between local exception handling vs global exception handling

* In SpringBoot the request is handled by Controller classes method - if any error occurred in any particular method of the controller class then it can be handled in that @Controller class only. This is the local exception handling.

* Alternatively we can have Multiple @Controller class throwing the same kind of exception, grouping them, and handling them by the group can be called global exception handling.

### Advantage
* The advantage of global exception handling is all the code necessary for handling any kind of error in the whole of our application can be separated and modularized.

# ManageTables APIs Exception Handling
### 1. CREATE Table 

In **Create table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong SKU then got exception as "BAD_REQUEST" in response

* **Request API**

![Create table](https://user-images.githubusercontent.com/65208936/154263204-b7f7285d-91f7-49f4-b882-1e3cf44bf113.png)

* **Exception Response**

![Create table)](https://user-images.githubusercontent.com/65208936/154265539-f9ca379c-b837-461b-bc3f-9a8620fd193a.png)

### 2. UPDATE Table

In **Update table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong name which is not present in table then got exception as "BAD_REQUEST" i.e Uncaught Error Occured: null in response

* **Request API**
![Update table](https://user-images.githubusercontent.com/65208936/154289030-c0542e0b-1258-48ab-8065-69f086a310cf.png)

* **Exception Response**
![Update table](https://user-images.githubusercontent.com/65208936/154289068-e6a37553-0bf1-4194-a450-e7309bf783fb.png)

### 3. DELETE Table

In **Delete table** request, if we try to delete already deleted table then we got error and that error we handle this using the exception. In below images we are passing wrong table name then got exception as "BAD_REQUEST" i.e Table name For Client ID is Already Under Deletion in response

* **Request API and Exception Response**
![Delete table](https://user-images.githubusercontent.com/65208936/154291193-e9b92b73-a721-470d-9f31-a4bff9c6aa8d.png)


### 4. Restore Table

In **Update table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong client id then got exception as "BAD_REQUEST" i.e Exception Occured While Performing Restore Delete For Table in response


* **Request API and Exception Response**
![Undo table](https://user-images.githubusercontent.com/65208936/154411960-32b27b4e-5733-4f1f-8f24-df66cbb706ad.png)


### 5. GET Table Info

In **Get table Info** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong client id then got exception as "BAD_REQUEST" i.e Table does not exist in response

* **Request API and Exception Response**  
![Get table Info](https://user-images.githubusercontent.com/65208936/154413217-59dccbb3-40af-40e8-ad07-14e803a8f4ca.png)
