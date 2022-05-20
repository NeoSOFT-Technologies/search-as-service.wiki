# Description

* **Exception handling** is one of the most important features of any Software application, either a monolithic web or REST full API or microservice. Certainly, we will not want our end-users to see a long error stack trace of null pointer exception or any database exception which is just meaningless and annoying to a very laymen users. Even you are an experienced developer and trying to call a third party REST API and something goes wrong, you must be figure out from the JSON response, what actually is happening under the hood.

### Difference between local exception handling vs global exception handling

* In SpringBoot the request is handled by Controller classes method - if any error occurred in any particular method of the controller class then it can be handled in that @Controller class only. This is the local exception handling.

* Alternatively we can have Multiple @Controller class throwing the same kind of exception, grouping them, and handling them by the group can be called global exception handling.

### Advantage
* The advantage of global exception handling is all the code necessary for handling any kind of error in the whole of our application can be separated and modularized.

# ManageTables APIs Exception Handling
### 1. CREATE Table 

In **Create table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong SKU then got exception as "BAD_REQUEST" in response

* **Request API**

![Create table](https://user-images.githubusercontent.com/65208936/154263204-b7f7285d-91f7-49f4-b882-1e3cf44bf113.png)

* **Exception Response**

![Create table)](https://user-images.githubusercontent.com/65208936/154265539-f9ca379c-b837-461b-bc3f-9a8620fd193a.png)

### 2. UPDATE Table

In **Update table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong name which is not present in table then got exception as "BAD_REQUEST" i.e Uncaught Error Occured: null in response

* **Request API**
![Update table](https://user-images.githubusercontent.com/65208936/154289030-c0542e0b-1258-48ab-8065-69f086a310cf.png)

* **Exception Response**
![Update table](https://user-images.githubusercontent.com/65208936/154289068-e6a37553-0bf1-4194-a450-e7309bf783fb.png)

### 3. DELETE Table

In **Delete table** request, if we try to delete already deleted table then we got error and that error we handle this using the exception. In below images we are passing wrong table name then got exception as "BAD_REQUEST" i.e Table name For Client ID is Already Under Deletion in response

* **Request API and Exception Response**
![Delete table](https://user-images.githubusercontent.com/65208936/154291193-e9b92b73-a721-470d-9f31-a4bff9c6aa8d.png)


### 4. Restore Table

In **Update table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong client id then got exception as "BAD_REQUEST" i.e Exception Occured While Performing Restore Delete For Table in response


* **Request API and Exception Response**
![Undo table](https://user-images.githubusercontent.com/65208936/154411960-32b27b4e-5733-4f1f-8f24-df66cbb706ad.png)


### 5. GET Table Info

In **Get table Info** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong client id then got exception as "BAD_REQUEST" i.e Table does not exist in response

* **Request API and Exception Response**<br/>
![Get table Info](https://user-images.githubusercontent.com/65208936/154413217-59dccbb3-40af-40e8-ad07-14e803a8f4ca.png)
