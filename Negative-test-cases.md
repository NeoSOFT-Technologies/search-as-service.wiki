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

In **Update table** request, if we pass wrong input then we got 400 i.e. BAD_REQUEST as a response. In below images we are passing wrong name which is not present in table then we got negative response as "BAD_REQUEST" in response.
* Request
![Update table](https://user-images.githubusercontent.com/65208936/154289030-c0542e0b-1258-48ab-8065-69f086a310cf.png)

* Response
![Update table](https://user-images.githubusercontent.com/65208936/154289068-e6a37553-0bf1-4194-a450-e7309bf783fb.png)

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
