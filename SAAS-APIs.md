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
