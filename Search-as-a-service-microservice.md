# ManageTables 

### API for CREATE ManageTable 

* In the below post API we are creating ManageTable. In that, we are passing clientId and In the Request body passing tableName, schemaName, capacity planning(SKU), and attributes.

![Screenshot (189)](https://user-images.githubusercontent.com/87525355/153824724-a26192ec-55b9-42df-8942-67fdce90ec78.png)

* Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that the table with the name demo_1 is created. "1" in the table name is the clientID of the user.

![Screenshot (191)](https://user-images.githubusercontent.com/87525355/153825154-ca16b973-d00a-40ba-b610-034199af6acc.png)

### API for UPDATE ManageTable

* In the below PUT API, it is used to update the schema of the table by passing tableName and the clientID.

![Screenshot (215)](https://user-images.githubusercontent.com/87525355/153836502-6b8c8db3-4a09-4bd0-bdff-c3adae99497b.png)

* Response
   * For the successful response, the response body will return a status code 200 with a responseMessage stating that the table with the name demo is updated.

![Screenshot (216)](https://user-images.githubusercontent.com/87525355/153836773-4dc4444c-e671-4016-91de-faf4f3387716.png)


### API for DELETE ManageTable

* In the below DELETE API we are deleting the table by passing tableName and clientID.

![Screenshot (207)](https://user-images.githubusercontent.com/87525355/153833726-6bf2771b-06fe-480d-997d-ffd81edb926e.png)

* Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that the table with the name demo is 
   deleted Successfully.

![Screenshot (208)](https://user-images.githubusercontent.com/87525355/153833867-23ba161f-78b7-404e-8704-c37d0273d44a.png)

### API for undo  ManageTable

* In the below PUT API we are undoing the deleted table by passing tableName and clientID.

![image_2022_02_15T07_15_17_220Z](https://user-images.githubusercontent.com/87525355/154012760-656426a5-11b8-42c1-9fe6-e522511946dc.png)

* Response
  * For the successful response, the response body will return a status code 200 with a response message stating that the table with the name demo_1 Undo Deletion Successfully.  

![Screenshot (212)](https://user-images.githubusercontent.com/87525355/153835337-8c1b9cee-9202-4c64-9054-6b23ba9d8e6a.png)

### API for GET all ManageTable

* In the below GET API we are getting all the ManageTable.

![Screenshot (194)](https://user-images.githubusercontent.com/87525355/153826825-9e6f2a04-c4e8-4f14-8ec3-80c3600307bf.png)

* Response
  * For the successful response, the response body will return a status code 200 with a responseMessage stating that all table names which is present in solr

![Screenshot (195)](https://user-images.githubusercontent.com/87525355/153827233-1e422c58-7fd7-4024-9bab-dcf338357b9b.png)

### API for GET ManageTable Schema 

* In the below GET API we are getting Schema. In that, we are passing TableName and clientID.

![Screenshot (198)](https://user-images.githubusercontent.com/87525355/153827695-0d564591-706e-48a7-8ff3-8d8b2c12868d.png)

* Response
  * For the successful response, the response body will return the status code, tablename, message, and Attributes. 

![Screenshot (199)](https://user-images.githubusercontent.com/87525355/153828228-5ae09d30-7874-4dfc-b825-0364aafa58da.png)

### API for GET all ManageTable Details.

* In the below GET API we are getting Details. In that, we are passing TableName.

![Screenshot (233)](https://user-images.githubusercontent.com/87525355/154016750-e7c83524-8175-4fe9-a482-0e4ef5531c80.png)

* Response
  * For the successful response, the response body will return all the Details.

![Screenshot (234)](https://user-images.githubusercontent.com/87525355/154016996-f976515a-6c5e-473e-a2b5-834447433248.png)

### API for GET capacity plans

* In the below GET API we are getting all the capacity plans by executing a query.


![Screenshot (187)](https://user-images.githubusercontent.com/87525355/153822926-5bd0f199-3233-43db-8f2a-008d1dde4716.png)


* Response
  *For the successful response, it will return statuscode, message. and all the capacity plans which are present in solr.

![Screenshot (104)](https://user-images.githubusercontent.com/87525355/150317456-2a639334-0f3d-46d9-909a-d94c210d305e.png)

# Tables 


### Api for create tables

* In the below post api we are creating table. In that we are passing collection Name and capacity planning(sku).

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
  * In the response body it will return statuscode, tablename and attributes.

![Screenshot (125)](https://user-images.githubusercontent.com/87525355/150481539-0b906542-d7df-4c71-8672-ca0cf9d25f01.png)

### API for Rename Schema 

* In below put Api we are rename schema. In that we are passing TableName for  Rename Schema. 

![Screenshot (127)](https://user-images.githubusercontent.com/87525355/150481720-86c6984e-3f44-46d8-8194-5a4ed6aa24fd.png)


* Response
  * In the response body it will return statuscode, tablename and Attribute.
![Screenshot (129)](https://user-images.githubusercontent.com/87525355/150481867-1e1f2314-52f7-48ad-be82-05ef80cf998d.png)




# Input Documents

### API for Input Documents

* commit= true
  * This ensures that as soon as the index is updated, it is written to disk.
* Softcommit= true 
  * Solr makes changes to Lucene quickly, but does not guarantee that Lucene is written to disk this gives faster visibility because its not waiting for background merges to finish.
* In below POST API for input documents. In that, we are passing table names and near real time (NRT).

  

![Screenshot (220)](https://user-images.githubusercontent.com/87525355/154004246-be6c8086-b2eb-4f01-a596-964c8f9ada28.png)


* Response
  * For the successful response In the response body, will return the status code, name, message.

![Screenshot (221)](https://user-images.githubusercontent.com/87525355/154004477-858f584f-631c-45b3-8873-ed1f7342b56b.png)

### API for NRT Input Documents


* In below POST API for input documents. In that, we are passing table names and near real time (NRT).

  

![Screenshot (228)](https://user-images.githubusercontent.com/87525355/154012193-f5b993b2-2b1e-41eb-b525-ea001a5e0879.png)

* Response
  * For the successful response In the response body, will return the status code, name, message.

![Screenshot (229)](https://user-images.githubusercontent.com/87525355/154012338-de74f44a-47a8-41c4-b6c0-2c5a7074b521.png)
