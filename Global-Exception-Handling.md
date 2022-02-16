# Description

**Exception handling** is one of the most important features of any Software application, either a monolithic web or REST full API or microservice. Certainly, we will not want our end-users to see a long error stack trace of null pointer exception or any database exception which is just meaningless and annoying to a very laymen users. Even you are an experienced developer and trying to call a third party REST API and something goes wrong, you must be figure out from the JSON response, what actually is happening under the hood.

### Difference between local exception handling vs global exception handling

In SpringBoot the request is handled by Controller classes method - if any error occurred in any particular method of the controller class then it can be handled in that @Controller class only. This is the local exception handling.

Alternatively we can have Multiple @Controller class throwing the same kind of exception, grouping them, and handling them by the group can be called global exception handling.

### Advantage
The advantage of global exception handling is all the code necessary for handling any kind of error in the whole of our application can be separated and modularized.

# ManageTables
### API for CREATE ManageTable 

In **Create table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong SKU then got exception as "BAD_REQUEST" in response

* Request

![Create table](https://user-images.githubusercontent.com/65208936/154263204-b7f7285d-91f7-49f4-b882-1e3cf44bf113.png)

* Response

![Create table)](https://user-images.githubusercontent.com/65208936/154265539-f9ca379c-b837-461b-bc3f-9a8620fd193a.png)

### API for UPDATE ManageTable

In **Update table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong name then got exception as "BAD_REQUEST" i.e Uncaught Error Occured: null in response

* Request
![Update table](https://user-images.githubusercontent.com/65208936/154289030-c0542e0b-1258-48ab-8065-69f086a310cf.png)

* Response
![Update table](https://user-images.githubusercontent.com/65208936/154289068-e6a37553-0bf1-4194-a450-e7309bf783fb.png)

### API for DELETE ManageTable

In **Delete table** request, if we try to delete already deleted table then we got error and that error we handle this using the exception. In below images we are passing wrong table name then got exception as "BAD_REQUEST" i.e Table name For Client ID is Already Under Deletion in response

* Request
![Delete table](https://user-images.githubusercontent.com/65208936/154291193-e9b92b73-a721-470d-9f31-a4bff9c6aa8d.png)

* Response

### API for undo  ManageTable

In **Update table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong SKU then got exception as "BAD_REQUEST" i.e Uncaught Error Occured: null in response


* Request
* Response

### API for GET all ManageTable

In **Update table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong SKU then got exception as "BAD_REQUEST" i.e Uncaught Error Occured: null in response


* Request
* Response

### API for GET ManageTable Schema

In **Update table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong SKU then got exception as "BAD_REQUEST" i.e Uncaught Error Occured: null in response


* Request
* Response

### API for GET all ManageTable Details

In **Update table** request, if we pass wrong input then we got error and that error we handle this using the exception. In below images we are passing wrong SKU then got exception as "BAD_REQUEST" i.e Uncaught Error Occured: null in response


* Request
* Response