# Description

In Search as a Service product we got some positive response like 200 for successful and as well as we got some negative response resulting in request to be a Bad Request.

# ManageTables APIs
### 1. CREATE Table 

* In **Create table** request, if we provide any invalid value for a particular column field ,then we will be getting exception with code 400 i.e. BAD_REQUEST as a response. In below request we are providing the value as string for the field **required** which is of type boolean.

### Request

![image](https://user-images.githubusercontent.com/52093993/170638007-72fae13c-a531-4674-bd9a-78c9689cc326.png)

### Response

![image](https://user-images.githubusercontent.com/52093993/170638057-8fd307f5-d4de-4c18-a84f-6664c7a45035.png)

### 2. UPDATE Table

* In **Update table** request, if we attempt to perform update for a table which is not stored in the server , then we will be getting bad request along with status code 108 and message table is not found. 

### Request
![image](https://user-images.githubusercontent.com/52093993/170639818-4c540bb5-3473-492e-9623-7d829e83d403.png)

### Response
![image](https://user-images.githubusercontent.com/52093993/170639637-ee765a3c-d291-44c8-bf9b-ad4f75396574.png)

### 3. DELETE Table

* In **Delete table** request, if we try to delete a table which is already under deletion process then we get a response resulting as bad request along status code as 107 and message table already in deletion. 

### Request
![image](https://user-images.githubusercontent.com/52093993/170639963-a5dd3bca-6a14-42db-af74-b353faa5ed40.png)

### Response
![image](https://user-images.githubusercontent.com/52093993/170640002-0a338c24-526d-42ac-8bed-fdca6a0c736e.png)

### 4. Restore Table

* In **Restore Table** request, if we attempt to restore a table not been initialized for deletion , then we will be getting status code as 109 and message table not under deletion as a response.

### Request
![image](https://user-images.githubusercontent.com/52093993/170640288-adc1063c-bb2d-4904-b079-82b19a4c4fde.png)

### Response
![image](https://user-images.githubusercontent.com/52093993/170640316-9aac9f1a-c765-49bc-bd71-1099e0bfd733.png)

### 5. GET Table Info

* In **Get table Info** request, if we try to get the detail for a table under deletion then we will be getting a response along with status code as 107 and message table under deletion.

### Request
![image](https://user-images.githubusercontent.com/52093993/170640946-7ed04e2f-e3d2-4d61-ba13-79382b6e4d2b.png)

### Response
![image](https://user-images.githubusercontent.com/52093993/170641018-d07fb2d2-70c1-440b-be8c-8609d129827c.png)

# Input Document API's
* In Input Document we have two API's one is for **nrt** and other is the * batch ingestion . For both the cases if we do provide the data for insertion  which is invalid or does not matches the column structure we would be getting a response as a bad request along with status code as 400 and message document format is invalid. For this we are taking NRT api as an example.

### Request
![image](https://user-images.githubusercontent.com/52093993/170642946-2c2fea7a-fa90-42f7-8a3b-a35f6e1e3dbc.png)

### Response
![image](https://user-images.githubusercontent.com/52093993/170643023-d1952b48-5272-4a45-ada3-598d11ca67cc.png)



