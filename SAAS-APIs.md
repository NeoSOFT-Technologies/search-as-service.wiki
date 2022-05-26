# Generate JWT Token

* JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

* Although JWTs can be encrypted to also provide secrecy between parties, we will focus on signed tokens. Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.

# User-Resource API

Here we are generate JWT token and for that we are passing username and password which created in keycloak User section.

* **Request**

![image](https://user-images.githubusercontent.com/52093993/170485691-0acf6fd0-c816-4521-a680-5521ad5075e1.png)

* **Response**

![image](https://user-images.githubusercontent.com/52093993/170487099-9c71fcbe-acee-4b83-8bd6-fbc4956edb75.png)

# ManageTables APIs

### 1. CREATE Table API

* In the below post API we are creating Tables. In that, we are passing tenantId and In the Request body passing tableName, capacity planning(SKU), and columns.

![image](https://user-images.githubusercontent.com/52093993/170495879-1261aa64-576a-409e-af8e-2538413b8bdf.png)

* **Response**
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that the table is been created successfully.

![image](https://user-images.githubusercontent.com/52093993/170496739-16d88382-1568-435a-bc56-1ffa83234299.png)

* For the Unsuccessful response, if we create an table having the same name as one of the tables under deletion process then ,the response body will return a status code 107 with a response message stating that the table with same name is under deletion.

![image](https://user-images.githubusercontent.com/52093993/170497186-20eeda7c-bcdd-4eb3-98e9-0eaffa17f92a.png)

###  2. UPDATE Table API

* In the below PUT API, it is used to updates the column of the table by passing tableName and the tenantId.

![image](https://user-images.githubusercontent.com/52093993/170502512-e79ce9b6-b685-45a1-ae78-efb1b7a735ab.png)

* **Response**
   * For the successful response, the response body will return a status code 200 with a response message stating that the table with the name demo is updated successfully.

![image](https://user-images.githubusercontent.com/52093993/170502698-d6e6f562-5df7-4a50-bf89-25511db8b13d.png)

* For the Unsuccessful response, if we try to update the table which is been under deletion then  the response body will return a status code 107 with a status Under Deletion.

![image](https://user-images.githubusercontent.com/52093993/170497405-d3369efa-5089-4119-b71a-599fe51eb00b.png)


### 3. DELETE Table API

* In the below DELETE API we are deleting the table by passing tableName and tenantId .

![Screenshot (271)](https://user-images.githubusercontent.com/87525355/155669069-2b73c016-c9c8-4c94-a41e-b6bac962ce23.png)

* **Response**
  * For the successful response, the response body will return a status code 200, with a response message stating that the table having name demo is 
   deleted Successfully.

![Screenshot (272)](https://user-images.githubusercontent.com/87525355/155669225-1e1055f0-862f-45fb-aa3c-ec503f25e19d.png)

* For the Unsuccessful response, if we initialize a table for deletion which does not exist on the server then ,the response body will return a status code 108 along with a message stating that table demoss For TenantID 1 is Not Found.

![image](https://user-images.githubusercontent.com/52093993/170497559-98ddfdf3-7ba5-474b-8d3e-e49d325c029f.png)

### 4. Restore Table API

* In the below PUT API we are restoring the deleted table by passing tableName and tenantId for the table under deletion.

![image](https://user-images.githubusercontent.com/52093993/170501947-28c2f9c7-e243-45db-99ff-e1937679cdc3.png)

* **Response**
  * For the successful response, the response body will return a status code 200 with a response message stating that the table with the name demo1 Undo restore Successfully.  

![image](https://user-images.githubusercontent.com/52093993/170501996-7fda6dcc-077a-4e89-b33b-15c403f79db1.png)

 * For the Unsuccessful response, if we perform restoration of table which is not under deletion then , the response body will return a status code 109, and a message that the table demo is not under deletion.

![image](https://user-images.githubusercontent.com/52093993/170497711-92c234e2-5e36-422a-af1d-6eb3658b5c62.png)

### 5. GET Tables For TenantID API

* In the below GET API we are getting the Table by providing the tenantId.

![image](https://user-images.githubusercontent.com/52093993/170498223-c36e8b2a-2550-4f1c-8573-13333f901dd8.png)

* **Response**
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that all table names which is present in solr

![image](https://user-images.githubusercontent.com/52093993/170498336-5e7a81c8-0a38-45ad-b41e-c5d78fa3ce8f.png)


###  6. GET Table Details API

* In the below GET API we are getting Details. In that, we are passing tableName and tenantId.

![image](https://user-images.githubusercontent.com/52093993/170498492-79183622-97cb-46a2-ab45-3d9bc4eba5fe.png)

* **Response**
  * For the successful response, the response body will return all the Details.

![image](https://user-images.githubusercontent.com/52093993/170498540-8552a650-775a-4e56-9f33-a8d44d1962d6.png)

 * For the Unsuccessful response, if we attempt to get details for the table and there occurs some connection issue from the server then ,the response body will return a status code 400 with a response message stating that the Connection Refused by the server.

![image](https://user-images.githubusercontent.com/52093993/170496332-fb25aa22-5d91-41ac-b3ae-aaf1ccc83f22.png)


###  7. GET Capacity-Plans API

* In the below GET API we are getting all the capacity plans by executing a query.

![image](https://user-images.githubusercontent.com/52093993/170498615-9e92d638-3fe8-46cb-91a4-6ae6e1b48609.png)

* **Response**
   * For the successful response, it will return statuscode as 200 , success message . and all the capacity plans available from the server side.

![image](https://user-images.githubusercontent.com/52093993/170498820-80ba9bb2-1f0b-4543-953f-89f2708d81f8.png)

###  8. GET All Tables API

* In the below GET API we would be getting the list of all tables stored in the server. This API has pagination implemented , in which the default values for Page Number and Size is 1 and 5 respectively which we can be changed as per requirement. 

![image](https://user-images.githubusercontent.com/52093993/170498904-e1b944a2-5d6a-49ba-b221-6f09580c6b93.png)

* **Response**
   * For the successful response, it will return status code as 200 , along with the success message, and the table list which are present in solr.

![image](https://user-images.githubusercontent.com/52093993/170499098-2a7b8109-5576-4248-bd41-dc70de43e612.png)

###  9. GET All Deleted Tables API

* In the below GET API we would be getting the list of all tables which is been initialized or is under deletion. This API contains same pagination implementation as above for the get all tables.

![image](https://user-images.githubusercontent.com/52093993/170499437-f5508fd6-07f5-44d9-8db9-f68250c4e0ce.png)

* **Response** 
  * For the successful response In the response body, will return the status code as 200 ,along with success message and tables which are in deletion process

![image](https://user-images.githubusercontent.com/52093993/170499526-a9aa6c1f-d668-4527-b028-e73b040124fa.png)

# Input Documents

###  1. Input Documents API

* **commit= true**
  * This ensures that as soon as the index is updated, it is written to disk.
* **Softcommit= true**
  * Solr makes changes to Lucene quickly, but does not guarantee that Lucene is written to disk this gives faster visibility because its not waiting for background merges to finish.
* In below POST API for input documents. In that, we are passing table names and near real time (NRT).

![image](https://user-images.githubusercontent.com/52093993/170501661-f7d919a1-592b-460f-9284-357fea53e933.png)

* **Response**
  * For the successful response In the response body, will return the status code, and a success message stating that data is been inserted.

![image](https://user-images.githubusercontent.com/52093993/170501706-62c332f1-c615-49a9-a147-9f3dedfe4bb1.png)

 * For the Unsuccessful response, if insertion process is performed for the table which is not present in the server , then the response body will return a status code 108 with response message stating that the Table is not found.

![image](https://user-images.githubusercontent.com/52093993/170501533-8e678078-5e6a-4c62-93e6-a2a29989572f.png)

### 2. NRT Input Documents API

* In below POST API for input documents. In that, we are passing table names and near real time (NRT).

![image](https://user-images.githubusercontent.com/52093993/170501131-f56ef294-1704-45da-99f8-6d464ab8d61f.png)

* **Response**
  * For the successful response In the response body, will return the status code, and a success message stating that data is been added successfully.

![image](https://user-images.githubusercontent.com/52093993/170501181-337a0f64-93f7-41f6-9950-f4e32caf8f57.png)

 * For the Unsuccessful response, if the provided data for insertion process is not valid or of required form then the response body will return a status code 105 along with response message stating invalid input format.

![image](https://user-images.githubusercontent.com/52093993/170501267-1f81e7e8-5023-4146-825a-e0cd74f59ed8.png)
