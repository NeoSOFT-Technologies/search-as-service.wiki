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

![Screenshot (263)](https://user-images.githubusercontent.com/87525355/155661427-a7cd2855-f15b-47e0-ae6d-968f5620de88.png)

* Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that the table with the name demo1 is created. "1" in the table name is the tenantId of the user.

![Screenshot (265)](https://user-images.githubusercontent.com/87525355/155661833-ef750d4d-4cad-4216-ae00-ddd7052e588c.png)

* For the Unsuccessful response, if we create an table having the same name as one of the tables under deletion process then ,the response body will return a status code 400 with a response message stating that the table with same name is under deletion.

![Screenshot (251)](https://user-images.githubusercontent.com/87525355/154655551-cb44290b-a9df-4f1a-b97b-35555c86af77.png)

###  2. UPDATE Table API

* In the below PUT API, it is used to updates the column of the table by passing tableName and the tenantId.


![Screenshot (267)](https://user-images.githubusercontent.com/87525355/155668660-5d4601a3-abad-49e8-872c-b139afde6896.png)

* Response
   * For the successful response, the response body will return a status code 200 with a response message stating that the table with the name demo is updated successfully.

![Screenshot (249)](https://user-images.githubusercontent.com/87525355/154415688-a39f1f11-ec37-43b2-b5de-320c456f7a53.png)

* For the Unsuccessful response, if we try to update the table which is been under deletion then  the response body will return a status code 108 with a status Under Deletion.

![Screenshot (253)](https://user-images.githubusercontent.com/87525355/154656823-7fceb8f1-7a67-4c43-a1c6-bd7bee9a573f.png)


### 3. DELETE Table API

* In the below DELETE API we are deleting the table by passing tableName and tenantId .

![Screenshot (271)](https://user-images.githubusercontent.com/87525355/155669069-2b73c016-c9c8-4c94-a41e-b6bac962ce23.png)

* Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that the table with the name demo is 
   deleted Successfully.

![Screenshot (272)](https://user-images.githubusercontent.com/87525355/155669225-1e1055f0-862f-45fb-aa3c-ec503f25e19d.png)

* For the Unsuccessful response, if we initialize a table for deletion which does not exist on the server then ,the response body will return a status code 107 along with a message stating that table demoss For TenantID 1 Not Found.

![Screenshot (255)](https://user-images.githubusercontent.com/87525355/154657274-d72ed94f-01ce-454a-b111-13fbef4e3b43.png)

### 4. Restore Table API

* In the below PUT API we are restoring the deleted table by passing tableName and tenantId.

![Screenshot (274)](https://user-images.githubusercontent.com/87525355/155669521-27a8f72b-1a98-42db-b64e-08e6b70064eb.png)

* Response
  * For the successful response, the response body will return a status code 200 with a response message stating that the table with the name demo1 Undo restore Successfully.  

![Screenshot (239)](https://user-images.githubusercontent.com/87525355/154414538-de920189-59ae-4e52-adfa-62e6d11fb950.png))

 * For the Unsuccessful response, if we perform restoration of table which is not under deletion then m the response body will return a status code 100, along with a message that the table demo is not under deletion.

![Screenshot (257)](https://user-images.githubusercontent.com/87525355/154657739-b13e903e-35ad-4582-8478-bf0bc73a5935.png)

### 5. GET Tables For TenantID API

* In the below GET API we are getting the Table bypassing the tenantId.

![Screenshot (277)](https://user-images.githubusercontent.com/87525355/155669772-634d720b-e3c1-468a-b6ad-88935d81c0d4.png)

* Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that all table names which is present in solr

![Screenshot (278)](https://user-images.githubusercontent.com/87525355/155669956-841f72ed-bf6e-4f2b-8925-2a902fd39ab6.png)


###  6. GET Table Details API

* In the below GET API we are getting Details. In that, we are passing tableName and tenantId.

![Screenshot (281)](https://user-images.githubusercontent.com/87525355/155670124-ce7f53cf-5767-4ac8-8dd2-3d11a3436563.png)

* Response
  * For the successful response, the response body will return all the Details.

![Screenshot (282)](https://user-images.githubusercontent.com/87525355/155670222-2bdb20ca-fd84-4e73-b954-aef7acc733e9.png)

 * For the Unsuccessful response, if we attempt to get details for the table and there occurs some connection issue from the server then ,the response body will return a status code 400 with a response message stating that the Connection Refused by the server.

![Screenshot (259)](https://user-images.githubusercontent.com/87525355/154658390-e9174058-e109-492b-8ecf-2b4468b82a03.png)


###  7. GET Capacity-Plans API

* In the below GET API we are getting all the capacity plans by executing a query.

![Screenshot (187)](https://user-images.githubusercontent.com/87525355/153822926-5bd0f199-3233-43db-8f2a-008d1dde4716.png)

* Response
   * For the successful response, it will return statuscode as 200 , success message . and all the capacity plans which are present in solr.

![Screenshot (104)](https://user-images.githubusercontent.com/87525355/150317456-2a639334-0f3d-46d9-909a-d94c210d305e.png)

###  8. GET All Tables API

* In the below GET API we would be getting the list of all tables stored in the server. This API has pagination implemented , in which the default values for Page Number and Size is 1 and 5 respectively which we can be changed as per requirement. 

* ** Response**
   * For the successful response, it will return status code as 200 , along with the success message, and the table list which are present in solr.

###  9. GET All Deleted Tables API

* In the below GET API we would be getting the list of all tables which is been initialized or is under deletion. This API contains same pagination implementation as above for the get all tables.

* **Response** 
  * For the successful response In the response body, will return the status code as 200 ,along with success message and tables which are in deletion process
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
