# Description

In Search as a Service product we got some positive response like 200 for successful and as well as we got some negative response like 400 for BAD REQUEST.

# ManageTables APIs
### CREATE Table 

In **Create table** request, if we provide any invalid value for a particular column field ,then we will be getting exception with code 400 i.e. BAD_REQUEST as a response. In below request we are providing the value as string for the field **required** which is of type boolean.

### Request

![image](https://user-images.githubusercontent.com/52093993/170638007-72fae13c-a531-4674-bd9a-78c9689cc326.png)

### Response

![image](https://user-images.githubusercontent.com/52093993/170638057-8fd307f5-d4de-4c18-a84f-6664c7a45035.png)

### UPDATE Table

In **Update table** request, if we attempt to perform update for a table which is not stored in the server , then we will be getting bad request along with status code 108 and message table is not found. 

### Request
![image](https://user-images.githubusercontent.com/52093993/170639594-c04f0f36-e4c7-4100-9084-44a407c42a68.png)

### Response
![image](https://user-images.githubusercontent.com/52093993/170639637-ee765a3c-d291-44c8-bf9b-ad4f75396574.png)

### DELETE Table

In **Delete table** request, if we try to delete already deleted table then we got 400 i.e. BAD_REQUEST as a response. In below images we are passing wrong table name then we got negative response as "BAD_REQUEST" in response.

* Request and Response
![Delete table](https://user-images.githubusercontent.com/65208936/154291193-e9b92b73-a721-470d-9f31-a4bff9c6aa8d.png)


### Restore Table

In **Update table** request, if we pass wrong input then we got 400 i.e. BAD_REQUEST as a response. In below images we are passing wrong client id then we got negative response as "BAD_REQUEST" in response.

* Request and Response
![Undo table](https://user-images.githubusercontent.com/65208936/154411960-32b27b4e-5733-4f1f-8f24-df66cbb706ad.png)


### GET Table Info

In **Get table Info** request, if we pass wrong input then we got 400 i.e. BAD_REQUEST as a response. In below images we are passing wrong client id then we got negative response as "BAD_REQUEST" in response.

* Request and Response
![Get table Info](https://user-images.githubusercontent.com/65208936/154413217-59dccbb3-40af-40e8-ad07-14e803a8f4ca.png)
