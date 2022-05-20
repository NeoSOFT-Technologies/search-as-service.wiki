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




