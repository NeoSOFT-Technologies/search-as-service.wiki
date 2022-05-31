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

# Capacity Plans

Capacity planning is a type of production planning that involves determining production capacity and workforce needs to make sure your supply chain is equipped to meet demand.Capacity planning provides two properties which have non functional requirement(NFR) that are :
* **Scalability -** To increase scalability we need shards because the number of shards the increase the number of the size of tables also increases hence more increases scalability.
* **Availability-** If our one server goes down due to some unavoidable reasons ,due to which node1 also goes down then we can use another server by creating the replicas of node1 in the node2 .

### Shards
* Every document or the record inside a particular collection will be stored inside one shard only. 
* Now the question arise what is shard and why its used , let us take an example to have a clear picture , if we have a collection name students which contains record of each student in form of documents present in college , but the record for all student under a single node can be  difficult so what can be done here is to split our collection into multiple sections in form of shards. 
* In this example the department field of each student can be used to denote the shard that they belong to so that it helps in fetching the student record based on department as well as for insertion of new students . 
* The capacity plan as we see have section of shards mentioned which denotes the number of section the collection can be divided and stored

### Replicas
* A replica is a physical copy of a shard
* Replicas is used to denote the number of replication , that is the number of duplicate copies of the table to be stored across multiple servers.
* To achieve high-availability/fault-tolerant behavior, every node of the cluster must have a replica of every collection.

### Types of Capacity Plans
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-12643a74-7fff-5ce6-a016-b7fa1a1a0ff4"><div dir="ltr" style="margin-left:0pt;" align="left">

Sku | Name | Replicas | Shards
-- | -- | -- | --
B | Basic | 1 | 1
S1 | Standard | 2 | 2
S2 | Standard | 2 | 3
S3 | Standard | 3 | 5
P | Premium | 3 | 7

</div><br /></b><!--EndFragment-->
</body>
</html>


* Server sharding involves splitting a single Server index into multiple parts, which may be on different machines.
* When the data is too large for one node, you can break it up and store it in sections by creating one or more shards, each containing a unique slice of the index.
* The capacity plan configurations might change in future

# Near Real Time Searching

* Near Real Time (NRT) search means that documents are available for search almost immediately after being indexed.

* This allows additions and updates to documents to be seen in 'near' real time. Solr does not block updates while a commit is in progress. Nor does it wait for background merges to complete before opening a new search of indexes and returning.

* With NRT, you can modify a commit command to be a soft commit, which avoids parts of a standard commit that can be costly. You will still want to do standard commits to ensure that documents are in stable storage, but soft commits let you see a very near real time view of the index in the meantime.

However, pay special attention to cache and autowarm settings as they can have a significant impact on NRT performance.

### RealTime Get

* For index updates to be visible (searchable), some kind of commit must reopen a searcher to a new point-in-time view of the index.

* The realtime get feature allows retrieval (by unique-key) of the latest version of any documents without the associated cost of reopening a searcher. This is primarily useful when using Solr as a NoSQL data store and not just a search index.

Real Time Get relies on the update log feature, which is enabled by default and can be configured in
solrconfig.xml:

```
<updateLog>
  <str name="dir">${solr.ulog.dir:}</str>
</updateLog>

```

Real Time Get requests can be performed using the /get handler which exists implicitly in Solr - see Implicit RequestHandlers - it’s equivalent to the following Service:

```

public String parseSolrSchemaArray(String collectionName, String jsonString) {
		SolrClient solrClient = new HttpSolrClient.Builder(baseSolrUrl + "/" + collectionName).build();

		JSONObject jsonObject = new JSONObject(jsonString);
		log.debug("json Object :-" + jsonObject);
		JSONArray jArray = new JSONArray();

		for (@SuppressWarnings("rawtypes")
		Iterator iterator = jsonObject.keySet().iterator(); iterator.hasNext();) {
			String key = (String) iterator.next();
			jArray = (JSONArray) jsonObject.get(key);
		}
		log.debug("input array :-" + jArray.toString());

		return jArray.toString();
	}

```

For example, if you started Solr using the bin/solr -e techproducts example command, you could then index a new document (with out committing it) like so:

```
curl 'http://localhost:8983/solr/techproducts/update/json?commitWithin=10000000' \
  -H 'Content-type:application/json' -d '[{"id":"mydoc","name":"realtime-get test!"}]'

```
### Batching 

* Combine multiple requests in one HTTP call using JSON batching

* JSON batching allows you to optimize your application by combining multiple requests  into a single JSON object.

### Request format


* A JSON batch request body consists of a single JSON object with one required property: requests. The requests property is an array of individual requests. For each individual request, the id, method, and url properties are required.

* The id property functions primarily as a correlation value to associate individual responses with requests. This allows the server to process requests in the batch in the most efficient order.

* The method and url properties are exactly what you would see at the start of any given HTTP request. The method is the HTTP method, and the URL is the resource URL the individual request would typically be sent to.

* Individual requests can optionally also contain a headers property and a body property. Both of these properties are typically JSON objects, as shown in the previous example. In some cases, the body might be a base64 URL-encoded value rather than a JSON object - for example, when the body is an image. When a body is included with the request, the headers object must contain a value for Content-Type.

For Example:

```

{
"batch":
[
  {
        "books" :[
  {
    "id" : 1,
    "color" : "The Lightning Thief",
    "author" : "Rick Riordan",
    "price" : 123
  } 
],
"movie" :[
  {
    "id" : 1,
    "movie" : "The Lightning Thief",
    "actor" : "Rick Riordan",
    "price" : 123
  }  
],
"hero" :[
  {
    "id" : 1,
    "movie" : "The Lightning Thief",
    "actor" : "Rick Riordan",
    "price" : 123
  }
  ]
  }
]
}

```
### Response format

* The status code on a batch response is typically 200 or 400. If the batch request itself is malformed, the status code is 400. If the batch request is parseable, the status code is 200. A 200 status code on the batch response does not indicate that the individual requests inside the batch succeeded. This is why each individual response in the responses property has a status code.

For Example:

```

[[{"color":"The Lightning Thief","author":"Rick Riordan","price":123,"id":1}],[{"actor":"Rick Riordan","movie":"The Lightning Thief","price":123,"id":1}],[{"actor":"Rick Riordan","movie":"The Lightning Thief","price":123,"id":1}]]

```
# Generate JWT Token

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

Although JWTs can be encrypted to also provide secrecy between parties, we will focus on signed tokens. Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.

# user-resource

Here we are generate JWT token and for that we are passing username and password which created in keycloak User section.

## Request

![image](https://user-images.githubusercontent.com/52093993/170485691-0acf6fd0-c816-4521-a680-5521ad5075e1.png)

## Response

![image](https://user-images.githubusercontent.com/52093993/170487099-9c71fcbe-acee-4b83-8bd6-fbc4956edb75.png)

# Search As Service - Ingress API's

## ManageTable API's

### 1. CREATE Table API

* In the below post API we are creating Tables. In that, we are passing tenantId and In the Request body passing tableName, capacity planning(SKU), and columns.

![image](https://user-images.githubusercontent.com/52093993/170495879-1261aa64-576a-409e-af8e-2538413b8bdf.png)

### Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that the table is been created successfully.

![image](https://user-images.githubusercontent.com/52093993/170496739-16d88382-1568-435a-bc56-1ffa83234299.png)

* For the Unsuccessful response, if we create an table having the same name as one of the tables under deletion process then ,the response body will return a status code 107 with a response message stating that the table with same name is under deletion.

![image](https://user-images.githubusercontent.com/52093993/170497186-20eeda7c-bcdd-4eb3-98e9-0eaffa17f92a.png)

###  2. UPDATE Table API

* In the below PUT API, it is used to updates the column of the table by passing tableName and the tenantId.

![image](https://user-images.githubusercontent.com/52093993/170502512-e79ce9b6-b685-45a1-ae78-efb1b7a735ab.png)

### Response
   * For the successful response, the response body will return a status code 200 with a response message stating that the table with the name demo is updated successfully.

![image](https://user-images.githubusercontent.com/52093993/170502698-d6e6f562-5df7-4a50-bf89-25511db8b13d.png)

* For the Unsuccessful response, if we try to update the table which is been under deletion then  the response body will return a status code 107 with a status Under Deletion.

![image](https://user-images.githubusercontent.com/52093993/170497405-d3369efa-5089-4119-b71a-599fe51eb00b.png)


### 3. DELETE Table API

* In the below DELETE API we are deleting the table by passing tableName and tenantId .

![Screenshot (271)](https://user-images.githubusercontent.com/87525355/155669069-2b73c016-c9c8-4c94-a41e-b6bac962ce23.png)

### Response
  * For the successful response, the response body will return a status code 200, with a response message stating that the table having name demo is 
   deleted Successfully.

![Screenshot (272)](https://user-images.githubusercontent.com/87525355/155669225-1e1055f0-862f-45fb-aa3c-ec503f25e19d.png)

* For the Unsuccessful response, if we initialize a table for deletion which does not exist on the server then ,the response body will return a status code 108 along with a message stating that table demoss For TenantID 1 is Not Found.

![image](https://user-images.githubusercontent.com/52093993/170497559-98ddfdf3-7ba5-474b-8d3e-e49d325c029f.png)

### 4. Restore Table API

* In the below PUT API we are restoring the deleted table by passing tableName and tenantId for the table under deletion.

![image](https://user-images.githubusercontent.com/52093993/170501947-28c2f9c7-e243-45db-99ff-e1937679cdc3.png)

### Response
  * For the successful response, the response body will return a status code 200 with a response message stating that the table with the name demo1 Undo restore Successfully.  

![image](https://user-images.githubusercontent.com/52093993/170501996-7fda6dcc-077a-4e89-b33b-15c403f79db1.png)

 * For the Unsuccessful response, if we perform restoration of table which is not under deletion then , the response body will return a status code 109, and a message that the table demo is not under deletion.

![image](https://user-images.githubusercontent.com/52093993/170497711-92c234e2-5e36-422a-af1d-6eb3658b5c62.png)

### 5. GET Tables For TenantID API

* In the below GET API we are getting the Table by providing the tenantId.

![image](https://user-images.githubusercontent.com/52093993/170498223-c36e8b2a-2550-4f1c-8573-13333f901dd8.png)

### Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that all table names which is present in solr

![image](https://user-images.githubusercontent.com/52093993/170498336-5e7a81c8-0a38-45ad-b41e-c5d78fa3ce8f.png)


###  6. GET Table Details API

* In the below GET API we are getting Details. In that, we are passing tableName and tenantId.

![image](https://user-images.githubusercontent.com/52093993/170498492-79183622-97cb-46a2-ab45-3d9bc4eba5fe.png)

### Response
  * For the successful response, the response body will return all the Details.

![image](https://user-images.githubusercontent.com/52093993/170498540-8552a650-775a-4e56-9f33-a8d44d1962d6.png)

 * For the Unsuccessful response, if we attempt to get details for the table and there occurs some connection issue from the server then ,the response body will return a status code 400 with a response message stating that the Connection Refused by the server.

![image](https://user-images.githubusercontent.com/52093993/170496332-fb25aa22-5d91-41ac-b3ae-aaf1ccc83f22.png)


###  7. GET Capacity-Plans API

* In the below GET API we are getting all the capacity plans by executing a query.

![image](https://user-images.githubusercontent.com/52093993/170498615-9e92d638-3fe8-46cb-91a4-6ae6e1b48609.png)

### Response
   * For the successful response, it will return statuscode as 200 , success message . and all the capacity plans available from the server side.

![image](https://user-images.githubusercontent.com/52093993/170498820-80ba9bb2-1f0b-4543-953f-89f2708d81f8.png)

###  8. GET All Tables API

* In the below GET API we would be getting the list of all tables stored in the server. This API has pagination implemented , in which the default values for Page Number and Size is 1 and 5 respectively which we can be changed as per requirement. 

![image](https://user-images.githubusercontent.com/52093993/170498904-e1b944a2-5d6a-49ba-b221-6f09580c6b93.png)

### Response
   * For the successful response, it will return status code as 200 , along with the success message, and the table list which are present in solr.

![image](https://user-images.githubusercontent.com/52093993/170499098-2a7b8109-5576-4248-bd41-dc70de43e612.png)

###  9. GET All Deleted Tables API

* In the below GET API we would be getting the list of all tables which is been initialized or is under deletion. This API contains same pagination implementation as above for the get all tables.

![image](https://user-images.githubusercontent.com/52093993/170499437-f5508fd6-07f5-44d9-8db9-f68250c4e0ce.png)

### Response 
  * For the successful response In the response body, will return the status code as 200 ,along with success message and tables which are in deletion process

![image](https://user-images.githubusercontent.com/52093993/170499526-a9aa6c1f-d668-4527-b028-e73b040124fa.png)

## Input Documents

###  1. Input Documents API

* **commit= true**
  * This ensures that as soon as the index is updated, it is written to disk.
* **Softcommit= true**
  * Solr makes changes to Lucene quickly, but does not guarantee that Lucene is written to disk this gives faster visibility because its not waiting for background merges to finish.
* In below POST API for input documents. In that, we are passing table names and near real time (NRT).

![image](https://user-images.githubusercontent.com/52093993/170501661-f7d919a1-592b-460f-9284-357fea53e933.png)

### Response
  * For the successful response In the response body, will return the status code, and a success message stating that data is been inserted.

![image](https://user-images.githubusercontent.com/52093993/170501706-62c332f1-c615-49a9-a147-9f3dedfe4bb1.png)

 * For the Unsuccessful response, if insertion process is performed for the table which is not present in the server , then the response body will return a status code 108 with response message stating that the Table is not found.

![image](https://user-images.githubusercontent.com/52093993/170501533-8e678078-5e6a-4c62-93e6-a2a29989572f.png)

### 2. NRT Input Documents API

* In below POST API for input documents. In that, we are passing table names and near real time (NRT).

![image](https://user-images.githubusercontent.com/52093993/170501131-f56ef294-1704-45da-99f8-6d464ab8d61f.png)

### Response
  * For the successful response In the response body, will return the status code, and a success message stating that data is been added successfully.

![image](https://user-images.githubusercontent.com/52093993/170501181-337a0f64-93f7-41f6-9950-f4e32caf8f57.png)

 * For the Unsuccessful response, if the provided data for insertion process is not valid or of required form then the response body will return a status code 105 along with response message stating invalid input format.

![image](https://user-images.githubusercontent.com/52093993/170501267-1f81e7e8-5023-4146-825a-e0cd74f59ed8.png)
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

# Solr SSL Configuration
* An SSL certificate is a digital certificate that authenticates a website's identity and enables an encrypted connection. SSL stands for Secure Sockets Layer, a security protocol that creates an encrypted link between a web server and a web browser.SSL keeps internet connections secure and prevents criminals from reading or modifying information transferred between two systems. When you see a padlock icon next to the URL in the address bar, that means SSL protects the website you are visiting.
* In order to start Solr Server with SSL configurations , we need to follow some steps which are described as below:

## Steps For Solr SSL Configuration
**1. Generating SSL Certificate**  
For generating the SSL certificate which we will be used to authenticate for client and server we will be using keytool. There is no additional need for installing keytool as it comes along with JDK. The next part is run the below to commands. These commands will be executed under the server/etc path of the installed Solr directory.

* Command For Generating Keystore File (JKS):  
keytool -genkeypair -alias solr-ssl -keyalg RSA -keysize 2048 -keypass secret -storepass secret -validity 9999 -keystore solr-ssl.keystore.jks -ext SAN=DNS:localhost,IP:192.168.29.5,IP:127.0.0.1,IP:172.28.96.1 -dname "CN=localhost, OU=Organizational Unit, O=Organization, L=Location, ST=State, C=Country"  
<p align="center">
  <img width="980" height="350" src="https://user-images.githubusercontent.com/52093993/160112754-6b7c47ba-527b-4fe7-b0ea-7d6927498f1f.png">
</p>  
 
* Command For Converting the Keystore File into Certificate (PKC):  
keytool -importkeystore -srckeystore solr-ssl.keystore.jks -destkeystore solr-ssl.keystore.p12 -srcstoretype jks -deststoretype pkcs12  
<p align="center">
  <img width="860" height="150" src="https://user-images.githubusercontent.com/52093993/160114392-203d9442-b438-4d9f-bf13-82d6212c8f44.png">
</p>  

* After running the above command we will be asked for Source keystore and Destination keystore password which we have to provided as 'secret' based on the configurations made in first command which then generates the solr ssl certificate.  
<p align="center">
  <img width="660" height="80" src="https://user-images.githubusercontent.com/52093993/160115481-aca7631e-81ab-47e6-8843-5054208cb736.png">
</p>  

**2. Installing SSL Certificate**  
* For installation we need to double click on our generated certificate file , after which an popup will be opened like this:  
<p align="center">
  <img width="460" height="400" src="https://user-images.githubusercontent.com/52093993/160116046-17be1921-6719-44b8-bcfd-a71b47285f37.png">
</p>  


* Then Click Next and we will be redirected to a window which will ask for Password which will be the same 'secret'. Then an option for Certificate store will be shown under which we have to follow the steps as shown below:  

<p align="center">
 <img width="460" height="370" src="https://user-images.githubusercontent.com/52093993/160117322-1b423fff-1913-440c-8968-faf3f75a825e.png">
</p>  



* After following all the steps the certificate will be successfully installed on your local machine:  

<p align="center">
 <img width="300" height="170" src="https://user-images.githubusercontent.com/52093993/160118318-470710bd-ea3f-4ff1-8697-b97c01518e96.png">
</p>  



**3. Configuring Solr Settings For Enabling SSL**  
* In this step we will be enabling the SSL settings so that the Solr Server identifies the installed certificate and run on https, For which first we need to edit the solr.cmd.in file present in the bin folder and make the following changes:

<p align="center">
 <img width="960" height="450" src="https://user-images.githubusercontent.com/52093993/160119679-162af145-b853-419e-be03-c0acbf740200.png">
</p>


* All the congigurations related to SSL for solr is completed and now we just need to start the solr server and check whether it runs on https.  

<p align="center">
 <img width="960" height="140" src="https://user-images.githubusercontent.com/52093993/160120468-b3c328eb-fc72-45c0-9eb6-a500ed8a074e.png">
</p>

<p align="center">
 <img width="1020" height="300" src="https://user-images.githubusercontent.com/52093993/160124386-39085f6b-5712-4fdd-b948-9a07147865ff.png">
</p>
