# Description
* Keycloak is an open source Identity and Access Management solution. Add authentication to applications and secure services with minimum effort. No need to deal with storing users or authenticating users. Keycloak provides user federation, strong authentication, user management, fine-grained authorization, and more.

# Steps to install Keycloak

### 1. Before you start 
Make sure you have JDK 11 or newer version installed or you can download it from [[https://www.oracle.com/in/java/technologies/javase/jdk11-archive-downloads.html | jdk 11.0.10]].

### 2. Download Keycloak 
To download and extract keycloak-16.1.0.zip from the Keycloak website.

[[https://www.keycloak.org/archive/downloads-16.1.0.html|keycloak-16.1.0]]

### 3. Start Keycloak 
From a terminal open the directory keycloak-16.1.0/bin, then to start Keycloak run the following command. 

```C:\Keycloak\keycloak-16.1.0\bin>standalone.bat```

# Create an Admin User
*  Keycloak does not come with a default admin user, which means before you can start using Keycloak you need to create an admin user.

* To do this open **[[localhost:8080/auth|]]**, then fill in the form with your preferred username and password.

## Login to the admin console

Go to the [[http://localhost:8080/admin|links-admin-console]] and login with the username and password
you created earlier.

## 1. Create a realm

A realm in Keycloak is the equivalent of a tenant. It allows creating isolated groups of applications and users. By default
there is a single realm in Keycloak called `Master`. This is dedicated to manage Keycloak and should not be used for
your own applications.

Let's create our first realm.

*  Open the link [[http://localhost:8080/admin|links-admin-console]]

*  Hover the mouse over the dropdown in the top-left corner where it says `Master`, then click on `Add realm`

*  Fill in the form with the following values:
  
     **Name**: `myrealm`

*  Click `Create`

![create realm](https://user-images.githubusercontent.com/65208936/158318386-92f864f4-2350-4444-9a18-2e1e56b663b4.png)

## 2. Create a client
Initially there are no client in a new realm, so let's create one:

* Open the link [[http://localhost:8080/auth/admin|links-admin-console]] and select newly created realm
* Click `Client` (left-hand top menu)
* Click `create ` (top-right corner of table)
* Fill in the form with the following values:

   **Client ID**: `demo_client`

* Click `save`
![create client](https://user-images.githubusercontent.com/65208936/158530278-9268b285-4a3b-423b-b44e-115bd9429cbd.png)

* Click `Setting` (at top bar)
* Fill in the form with the following values:

   **Access Type**: `confidential`

   **Valid Redirect URIs**:`http://localhost:8081/*`

* Click `save`
 
![client-setting](https://user-images.githubusercontent.com/65208936/158536161-f26c9988-9a9d-4455-a915-d031cf4ef70a.png)

* Click `Credentials` (at top bar)

![Screenshot (1780)](https://user-images.githubusercontent.com/65208936/158539766-ea6cb9f5-e037-44ea-8b6d-db9e17c8261e.png)

* Copy `Secret` key and paste it on `application.yml` file


## 3. Create a user

Initially there are no users in a new realm, so let's create one:

* Open the link [[http://localhost:8080/auth/admin|links-admin-console]]
* Click `Users` (left-hand menu)
* Click `Add user` (top-right corner of table)
* Fill in the form with the following values:

   **Username**: `myuser`
   
* Click `Save`

![Create user](https://user-images.githubusercontent.com/65208936/158316132-d9df44b4-c4fa-48a0-b3a8-fd70a11943d1.png)

The user will need an initial password set to be able to login. so for that:

* Click `Credentials` (top of the page)
* Fill in the `Set Password` form with a password
* Click `ON` next to `Temporary` to prevent having to update password on first login or if you don't want Temporary password you can set it to `OFF`.
* Click `Set Password`

![Credentials](https://user-images.githubusercontent.com/65208936/158324793-e6c83a89-04c8-4ac7-9c0e-7cbaf40efe35.png)

# Keycloak Server Configurations

```
keycloak:
  realm: myrealm
  credentials: 
    secret: fe29A10X2658dsBSf1KNiLGDw27GbKkg
  resource: demo_cli
  auth-server-url: http://localhost:8080/auth
  ssl-required: external
  public-client: false
```

* **realm** - realm name which you created

* **credentials** - you have to provide secret key as JWT token

* **resource** - client id