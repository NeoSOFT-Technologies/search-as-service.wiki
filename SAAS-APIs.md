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

* Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that the table is been created successfully.

![image](https://user-images.githubusercontent.com/52093993/170496739-16d88382-1568-435a-bc56-1ffa83234299.png)

* For the Unsuccessful response, if we create an table having the same name as one of the tables under deletion process then ,the response body will return a status code 400 with a response message stating that the table with same name is under deletion.

![image](https://user-images.githubusercontent.com/52093993/170497186-20eeda7c-bcdd-4eb3-98e9-0eaffa17f92a.png)

###  2. UPDATE Table API

* In the below PUT API, it is used to updates the column of the table by passing tableName and the tenantId.


![Screenshot (267)](https://user-images.githubusercontent.com/87525355/155668660-5d4601a3-abad-49e8-872c-b139afde6896.png)

* Response
   * For the successful response, the response body will return a status code 200 with a response message stating that the table with the name demo is updated successfully.

![Screenshot (249)](https://user-images.githubusercontent.com/87525355/154415688-a39f1f11-ec37-43b2-b5de-320c456f7a53.png)

* For the Unsuccessful response, if we try to update the table which is been under deletion then  the response body will return a status code 108 with a status Under Deletion.

![image](https://user-images.githubusercontent.com/52093993/170497405-d3369efa-5089-4119-b71a-599fe51eb00b.png)


### 3. DELETE Table API

* In the below DELETE API we are deleting the table by passing tableName and tenantId .

![Screenshot (271)](https://user-images.githubusercontent.com/87525355/155669069-2b73c016-c9c8-4c94-a41e-b6bac962ce23.png)

* Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that the table with the name demo is 
   deleted Successfully.

![Screenshot (272)](https://user-images.githubusercontent.com/87525355/155669225-1e1055f0-862f-45fb-aa3c-ec503f25e19d.png)

* For the Unsuccessful response, if we initialize a table for deletion which does not exist on the server then ,the response body will return a status code 107 along with a message stating that table demoss For TenantID 1 Not Found.

![image](https://user-images.githubusercontent.com/52093993/170497559-98ddfdf3-7ba5-474b-8d3e-e49d325c029f.png)

### 4. Restore Table API

* In the below PUT API we are restoring the deleted table by passing tableName and tenantId for the table under deletion.

![Screenshot (274)](https://user-images.githubusercontent.com/87525355/155669521-27a8f72b-1a98-42db-b64e-08e6b70064eb.png)

* Response
  * For the successful response, the response body will return a status code 200 with a response message stating that the table with the name demo1 Undo restore Successfully.  

![Screenshot (239)](https://user-images.githubusercontent.com/87525355/154414538-de920189-59ae-4e52-adfa-62e6d11fb950.png))

 * For the Unsuccessful response, if we perform restoration of table which is not under deletion then , the response body will return a status code 100, along with a message that the table demo is not under deletion.

![image](https://user-images.githubusercontent.com/52093993/170497711-92c234e2-5e36-422a-af1d-6eb3658b5c62.png)

### 5. GET Tables For TenantID API

* In the below GET API we are getting the Table by providing the tenantId.

![image](https://user-images.githubusercontent.com/52093993/170498223-c36e8b2a-2550-4f1c-8573-13333f901dd8.png)

* Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that all table names which is present in solr

![image](https://user-images.githubusercontent.com/52093993/170498336-5e7a81c8-0a38-45ad-b41e-c5d78fa3ce8f.png)


###  6. GET Table Details API

* In the below GET API we are getting Details. In that, we are passing tableName and tenantId.

![image](https://user-images.githubusercontent.com/52093993/170498492-79183622-97cb-46a2-ab45-3d9bc4eba5fe.png)

* Response
  * For the successful response, the response body will return all the Details.

![image](https://user-images.githubusercontent.com/52093993/170498540-8552a650-775a-4e56-9f33-a8d44d1962d6.png)

 * For the Unsuccessful response, if we attempt to get details for the table and there occurs some connection issue from the server then ,the response body will return a status code 400 with a response message stating that the Connection Refused by the server.

![image](https://user-images.githubusercontent.com/52093993/170496332-fb25aa22-5d91-41ac-b3ae-aaf1ccc83f22.png)


###  7. GET Capacity-Plans API

* In the below GET API we are getting all the capacity plans by executing a query.

![image](https://user-images.githubusercontent.com/52093993/170498615-9e92d638-3fe8-46cb-91a4-6ae6e1b48609.png)

* Response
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

![Screenshot (285)](https://user-images.githubusercontent.com/87525355/155670821-18c5a1a7-bf2d-410f-9d35-20f8d59b2359.png)


* **Response**
  * For the successful response In the response body, will return the status code, name, message.

![Screenshot (286)](https://user-images.githubusercontent.com/87525355/155671014-3651331a-41da-4b93-8623-ff8160a20940.png)

 * For the Unsuccessful response, if insertion process is performed for the table which is not present in the server , then the response body will return a status code 400 with response message stating that Table is not found.

![Screenshot (261)](https://user-images.githubusercontent.com/87525355/154658930-978afb65-2830-4991-9363-38faf82ec140.png)

### 2. NRT Input Documents API


* In below POST API for input documents. In that, we are passing table names and near real time (NRT).

 
![Screenshot (289)](https://user-images.githubusercontent.com/87525355/155671228-81ad261e-ad8a-452a-911d-2ad38204030e.png)

* **Response**
  * For the successful response In the response body, will return the status code, name, message.

![Screenshot (290)](https://user-images.githubusercontent.com/87525355/155671371-4c4c35a6-3ea6-45eb-94f2-98f112afabe8.png)

 * For the Unsuccessful response, if the provided data for insertion process is not valid or of required form then mthe response body will return a status code 400 along with response message stating invalid input format.

![Screenshot (261)](https://user-images.githubusercontent.com/87525355/154658930-978afb65-2830-4991-9363-38faf82ec140.png)
