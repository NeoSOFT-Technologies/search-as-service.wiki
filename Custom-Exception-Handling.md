# Description

### Need For Custom Exceptions

These are the main reasons for introducing custom exceptions:
* **Business logic exceptions** – exceptions that are specific to the business logic and workflow. These help the application users or the developers understand what the exact problem is.
* To catch and provide specific treatment to a subset of existing Java exceptions

### Advantage
The Advantages of Custom Exception are as follows: 
* Greater Code Trace-ability
* Greater Code Usability
* Improved Exception Handling
* Ease in Debugging

### Types Of Custom Exceptions
* The Types of Custom Exceptions are as follows:
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cafb4fc6-7fff-6f41-2227-4ca10ba4f99e"><div dir="ltr" style="margin-left:0pt;" align="center">

HTTP Status Code | Error Message | HTTP Status
-- | -- | --
101 | invalid table name | INVALID_TABLE_NAME
102 | invalid SKU name | INVALID_SKU_NAME
105 | invalid json input or json format | INVALID_INPUT_JSON
107 | under deletion process | UNDER_DELETION_PROCESS
108 | does not exist | TABLE_NOT_FOUND
109 | not under deletion | TABLE_NOT_UNDER_DELETION
110 | already exists | TABLE_ALREADY_EXISTS
111 | invalid column name provided | INVALID_COLUMN_NAME
112 | wrong datatype selected for non multivalued field | WRONG_DATA_TYPE
</div></b><!--EndFragment-->
</body>
</html>


### 1. Invalid Table Name
* The Invalid Table Name Exception is thrown when we provide table name with special characters in it while creating a new table.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170238535-a9daab37-bce3-470a-9465-b31f3ec9b3df.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170238867-b36ede0f-2913-458d-b318-c1f0b9a6b915.png)

### 2. Invalid Sku Name
* The Invalid Sku Name Exception is thrown while we provide any plan other than the already predefined plans while creating a new table.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170218448-e78df86b-28ba-48a8-9dc1-f6583c7a0983.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170218688-77d82e23-f9bd-471b-b203-9ea381897239.png)


### 3. Invalid Input Json
* The Invalid Input Json Exception is thrown when we are inserting some data which is in improper format or structure.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170234802-75c2c63b-3969-4661-81b1-29dc45fbd5f1.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170235553-9c0f202d-e1e4-48c7-949a-85362fde1ba4.png)

### 4. Table Not Found
* The Table Not Found Exception is thrown when we attempt to perform various with the table which does not existing on the backend server.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170236319-5dbefe7e-cfc9-4c1f-8e1b-8e346b1486ce.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170236619-b2030d1e-5337-4f4e-b5d5-3a2dd88c1f1e.png)

### 5. Table Not Under Deletion
* The Table Not Under Deletion Exception is thrown when we are performing restoration of a table which is not under deletion.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170237262-59fe7b0f-7b4a-4393-90bb-03d1af40a373.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170237373-762d0cce-36f9-4dd9-acdf-06590855af21.png)

### 6. Table Already Exists
* The Table Already Exists Exception is thrown when we create a new table having same name and tenant id as of the already existing table.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170237834-d4086f7f-c728-47c4-93e8-dc4ce9f37705.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170237949-ba47eb54-ea8d-447f-ae36-786500776d0d.png)

### 7. Invalid Column Name
* The Invalid Column Name Exception is thrown when we provide column name other than the alphanumeric format while performing create table.
* **Request API** 

![image](https://user-images.githubusercontent.com/52093993/170219615-675320c7-3aaf-415a-bc76-11d3a0ab5d2f.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170217488-dbf40f2a-fae8-4970-be78-c8ecd18e302b.png)

### 8. Wrong Data Type
* The Wrong Data Type Exception is thrown when we provide an invalid type for a column which has multivalued property enabled.
* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170240537-a885521a-c23f-4d82-9728-e2ade8a0bbd3.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170240178-c1c2a308-d52e-4c52-999a-8f174f3e15a0.png)

![159251631-5d69d709-3d0f-451c-9aac-3943049580a4](https://user-images.githubusercontent.com/52093993/170483250-2a89f314-f2ab-4dfb-8a9d-bb4226084061.png)

