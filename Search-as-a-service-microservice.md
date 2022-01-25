
# Tables 


### Api for create tables

* In below post api we are creating table. In that we are passing collection Name and capacity planning(sku).

![Screenshot (83)](https://user-images.githubusercontent.com/87525355/150306084-10cae81d-1c0b-4570-9aca-f337bf9c13c4.png)

* Response

  * In the response body it will return statuscode, tablename and message. which can return Successfully created Solr Collection.


![Screenshot (111)](https://user-images.githubusercontent.com/87525355/150326555-c3f36d67-8371-4c44-bcf0-7a010452e45a.png)

### Api for get all tables

* In below get api we are getting all the tables.

![Screenshot (92)](https://user-images.githubusercontent.com/87525355/150307741-969c5925-c8be-4fdd-aed7-f7da2db8d13b.png)

* Response
  * In the response body it will return statuscode, message. and all the table names which is present in solr.

![Screenshot (93)](https://user-images.githubusercontent.com/87525355/150308225-9aa0e23d-619a-46ea-9b45-3108e86117bb.png)

### Api for table is exists 

* In below get api we are checking table is exists or not  exists by passing table name.

![Screenshot (96)](https://user-images.githubusercontent.com/87525355/150310206-6c424c40-360c-4c0a-8a5b-d9c4ec55cfff.png)

* Response for table is exists.
  * In the response body it will return statuscode and message contain a boolean value true  and table name if its exists.
![Screenshot (98)](https://user-images.githubusercontent.com/87525355/150310709-fc02f656-1c4f-42d6-842b-ed4cae30071e.png)

* Response for table is not exists.
  * In the response body it will return statuscode and message contain a boolean value false and the passing table name.
![Screenshot (100)](https://user-images.githubusercontent.com/87525355/150311029-292c8694-01ec-46c6-8f65-d6281cbc6be5.png)

### Api for capacity plans

* In below get api we are getting all the capacity plans by executing query.

![Screenshot (103)](https://user-images.githubusercontent.com/87525355/150317273-473021b4-0fdf-4e6e-82ad-c055c731e41a.png)

* Response
  * In the response body it will return statuscode, message. and all the capacity plans which is present in solr.
![Screenshot (104)](https://user-images.githubusercontent.com/87525355/150317456-2a639334-0f3d-46d9-909a-d94c210d305e.png)

### Api for delete tables
* In below delete api we are deleteing the table by passing table name.

![Screenshot (107)](https://user-images.githubusercontent.com/87525355/150317886-4f4ad1dc-07d7-40d2-b2c9-046222b7b0bf.png)

* Response
  * In the response body it will return statuscode, tablename and message. which can return Successfully delete Solr Collection.

![Screenshot (109)](https://user-images.githubusercontent.com/87525355/150318199-77287262-2396-46e8-b033-5427ebb1e322.png)


# Schema

### Api for create Schema 

* In below post api we are creating Schema. In that we are passing TableName, Name and Attributes.

![Screenshot (119)](https://user-images.githubusercontent.com/87525355/150480888-eee2de8b-6a7f-4b0b-b074-eb89e8409575.png)

* Response
  * In the response body it will return statuscode, tablename and Attributes. 

![Screenshot (121)](https://user-images.githubusercontent.com/87525355/150481061-2fe2f38b-5748-45c9-b528-95230e546c5e.png)

### Api for Get Schema 

* In below get Api we are getting Schema. In that we are passing TableName.

![Screenshot (113)](https://user-images.githubusercontent.com/87525355/150471918-abfb9883-4df6-4bf2-8609-9ecc5962b115.png)

* Response
  * In the response body it will return statuscode, tablename and Attributes. 

![Screenshot (115)](https://user-images.githubusercontent.com/87525355/150480147-cb2c069f-89bf-4603-8e67-edd68eeadd64.png)

* Response
  * When passing invalid table name it will response statuscode is 400, tablename is null and Attributes is null.

![Screenshot (117)](https://user-images.githubusercontent.com/87525355/150480490-621ef9fa-5e1f-4ae2-8989-4b3eda086dc0.png)

### Api for Delete Schema 

* In below delete Api we are Deleting Schema. In that we are passing TableName for  delete Schema. 

![Screenshot (123)](https://user-images.githubusercontent.com/87525355/150481367-1efecda6-dea9-41b8-80bf-063688e81c18.png)


* Response
  * In the response body it will return statuscode, tablename and Attributes.

![Screenshot (125)](https://user-images.githubusercontent.com/87525355/150481539-0b906542-d7df-4c71-8672-ca0cf9d25f01.png)

### Api for Rename Schema 

* In below put Api we are rename schema. In that we are passing TableName for  Rename Schema. 

![Screenshot (127)](https://user-images.githubusercontent.com/87525355/150481720-86c6984e-3f44-46d8-8194-5a4ed6aa24fd.png)


* Response
  * In the response body it will return statuscode, tablename and Attribute.
![Screenshot (129)](https://user-images.githubusercontent.com/87525355/150481867-1e1f2314-52f7-48ad-be82-05ef80cf998d.png)


# FileUpload

### Api for FileUpload

* In below post api we are uploading a file. In that we have to choose file from drive.

![Screenshot (139)](https://user-images.githubusercontent.com/87525355/150732662-c75e65c3-c6d6-42ca-9780-d1016a55e6cf.png)




* Response
  * In the response body it will return message.


![Screenshot (140)](https://user-images.githubusercontent.com/87525355/150732785-418d6471-c9f3-4e42-9fc8-233d5c66021f.png)



# RabbitMQ

### Api for Rabbit_MQ 

* In below post api we are creating message queue. In that we are passing message which can store in queue

![Screenshot (134)](https://user-images.githubusercontent.com/87525355/150726565-78124b78-0b5a-4458-9b84-463317e0b93c.png)


* Response
  * In the response body it will return message.

![Screenshot (136)](https://user-images.githubusercontent.com/87525355/150726918-7be9b7a0-ee19-4d6d-ba1a-ccc25872262c.png)

# Input Documents

### Api for Input Documents

* commit= true
  * this is ensure that as soon as index is updated, it is written to disk.
* Softcommit= true 
  * solr make changes to Lucene quickly, but dose not guarantee that Lucene is written to disk this gives faster visibility because its not waiting for background merges to finish.
* In below post api for input documents. In that we are passing table name and near real time (NRT).

  

![Screenshot (144)](https://user-images.githubusercontent.com/87525355/150738622-49be6f5f-ed27-4670-bbc3-3b56c75509cf.png)


* Response
  * In the response body it will return statusCode, name, message.

![Screenshot (146)](https://user-images.githubusercontent.com/87525355/150739289-7f930c0e-2c07-4785-bee3-910cb1a89ea0.png)


# Throttler

### Api for throttler test

* In below get api we are  Applying rate limiter on sample web app.

![Screenshot (149)](https://user-images.githubusercontent.com/87525355/150916467-b6992a95-7ebb-4196-afbe-0bf7c5074dbd.png)


* Response
  * In the response body it will return message.

![Screenshot (150)](https://user-images.githubusercontent.com/87525355/150916927-7deac5b3-3ad7-487d-9a45-90aa00b7ceba.png)

### Api for throttler MRS

* In below get api we are  Applying maximum request size throttling on data injection  .

![Screenshot (153)](https://user-images.githubusercontent.com/87525355/150917190-f128908b-e931-48f0-b8b1-5fcc072981e6.png)

* Response
  * In the response body it will return message.

![Screenshot (154)](https://user-images.githubusercontent.com/87525355/150917296-7868e5c7-a863-4f54-943f-bb6b49525cfa.png)


### Api for throttler health

* In below get api for health limiter.

![Screenshot (157)](https://user-images.githubusercontent.com/87525355/150917748-8743cf1d-fad3-4053-8b6b-a8e129c87a3b.png)

* Response
  * In the response body it will return message.


![Screenshot (158)](https://user-images.githubusercontent.com/87525355/150917922-17a1a7a2-86e7-4fbd-88ff-3e7b63566881.png)


### Api for throttler Tables

* In below get api we are  Applying rate limiter on table.

![Screenshot (160)](https://user-images.githubusercontent.com/87525355/150918360-2666025f-370f-4d5e-a308-e36f44a42cb0.png)


* Response
  * In the response body it will return message.

![Screenshot (161)](https://user-images.githubusercontent.com/87525355/150918516-15ff0393-eabd-446b-9847-7d5c3e69bc18.png)


# Solr Inmemeory cache

 ### Api for create cacheschema 

* In below post api we are creating cacheschema . In that we are passing TableName, Name and Attributes.

![Screenshot (164)](https://user-images.githubusercontent.com/87525355/150933471-9d10dcc5-6784-4613-b4a3-c2fc9365cccf.png)

* Response
  * In the response body it will return tableName, name, statuscode and attributes.

![Screenshot (165)](https://user-images.githubusercontent.com/87525355/150933691-494bb425-fc4d-4c10-8974-4e3e1bf297bd.png)

 ### Api for update cacheschema 

* In below put api  we are passing TableName and Name for update cacheschema.

![Screenshot (168)](https://user-images.githubusercontent.com/87525355/150934334-aa2462ae-9844-42b3-a82b-59e385a1a06d.png)

* Response
  * In the response body it will return tableName, name, statuscode and attributes.

![Screenshot (169)](https://user-images.githubusercontent.com/87525355/150934604-c47b0e1c-e5f2-4888-9199-34c9de4ebcbc.png)

 ### Api for Get cacheschema 

* In below get Api we are getting cacheschema. In that we are passing tableName and name.


![Screenshot (172)](https://user-images.githubusercontent.com/87525355/150935138-12572c40-5e5c-4e31-a812-4c11edd4bf56.png)


* Response
  * In the response body it will return tableName, name, statuscode and attributes.

![Screenshot (173)](https://user-images.githubusercontent.com/87525355/150935367-4f987962-fb70-482d-8098-0971bf8d28e3.png)

 ### Api for delete cacheschema 

* In below delete Api we are Deleting cacheschema . In that we are passing TableName and name for delete cacheschema.

![Screenshot (176)](https://user-images.githubusercontent.com/87525355/150935685-cfc89ec5-01bc-4a39-98bc-511a8f009069.png)

* Response
  * In the response body it will return tableName, name, statuscode and attributes.

![Screenshot (177)](https://user-images.githubusercontent.com/87525355/150935817-8bdce208-ef2e-4461-8caa-8e9f06036d54.png)