# **Introduction**
An SSL certificate is a digital certificate that authenticates a website's identity and enables an encrypted connection. SSL stands for Secure Sockets Layer, a security protocol that creates an encrypted link between a web server and a web browser.SSL keeps internet connections secure and prevents criminals from reading or modifying information transferred between two systems. When you see a padlock icon next to the URL in the address bar, that means SSL protects the website you are visiting.
In order to start Solr Server with SSL configurations , we need to follow some steps which are described as below:

## Steps For Solr SSL Configuration
**1. Generating SSL Certificate**  
For generating the SSL certificate which we will be used to authenticate for client and server we will be using keytool. There is no additional need for installing keytool as it comes along with JDK. The next part is run the below to commands. These commands will be executed under the server/etc path of the installed Solr directory.

* Command For Generating Keystore File (JKS):  
keytool -genkeypair -alias solr-ssl -keyalg RSA -keysize 2048 -keypass secret -storepass secret -validity 9999 -keystore solr-ssl.keystore.jks -ext SAN=DNS:localhost,IP:192.168.29.5,IP:127.0.0.1,IP:172.28.96.1 -dname "CN=localhost, OU=Organizational Unit, O=Organization, L=Location, ST=State, C=Country"  
<p align="center">
  <img width="980" height="350" src="https://user-images.githubusercontent.com/52093993/160112754-6b7c47ba-527b-4fe7-b0ea-7d6927498f1f.png">
</p>  
 
* Command For Converting the Keystore File into Certificate (PKC):  
keytool -importkeystore -srckeystore solr-ssl.keystore.jks -destkeystore solr-ssl.keystore.p12 -srcstoretype jks -deststoretype pkcs12  
<p align="center">
  <img width="860" height="150" src="https://user-images.githubusercontent.com/52093993/160114392-203d9442-b438-4d9f-bf13-82d6212c8f44.png">
</p>  

After running the above command we will be asked for Source keystore and Destination keystore password which we have to provided as 'secret' based on the configurations made in first command which then generates the solr ssl certificate.  
<p align="center">
  <img width="660" height="80" src="https://user-images.githubusercontent.com/52093993/160115481-aca7631e-81ab-47e6-8843-5054208cb736.png">
</p>  

**2. Installing SSL Certificate**  
* For installation we need to double click on our generated certificate file , after which an popup will be opened like this:  
<p align="center">
  <img width="460" height="400" src="https://user-images.githubusercontent.com/52093993/160116046-17be1921-6719-44b8-bcfd-a71b47285f37.png">
</p>  


* Then Click Next and we will be redirected to a window which will ask for Password which will be the same 'secret'. Then an option for Certificate store will be shown under which we have to follow the steps as shown below:  

<p align="center">
 <img width="460" height="370" src="https://user-images.githubusercontent.com/52093993/160117322-1b423fff-1913-440c-8968-faf3f75a825e.png">
</p>  



* After following all the steps the certificate will be successfully installed on your local machine:  

<p align="center">
 <img width="300" height="170" src="https://user-images.githubusercontent.com/52093993/160118318-470710bd-ea3f-4ff1-8697-b97c01518e96.png">
</p>  



**3. Configuring Solr Settings For Enabling SSL**  
* In this step we will be enabling the SSL settings so that the Solr Server identifies the installed certificate and run on https, For which first we need to edit the solr.cmd.in file present in the bin folder and make the following changes:

<p align="center">
 <img width="960" height="450" src="https://user-images.githubusercontent.com/52093993/160119679-162af145-b853-419e-be03-c0acbf740200.png">
</p>


* All the congigurations related to SSL for solr is completed and now we just need to start the solr server and check whether it runs on https.  

<p align="center">
 <img width="960" height="140" src="https://user-images.githubusercontent.com/52093993/160120468-b3c328eb-fc72-45c0-9eb6-a500ed8a074e.png">
</p>

<p align="center">
 <img width="1020" height="300" src="https://user-images.githubusercontent.com/52093993/160124386-39085f6b-5712-4fdd-b948-9a07147865ff.png">
</p>














