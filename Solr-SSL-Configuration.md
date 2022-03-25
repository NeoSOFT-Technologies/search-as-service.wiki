## **Introduction**
An SSL certificate is a digital certificate that authenticates a website's identity and enables an encrypted connection. SSL stands for Secure Sockets Layer, a security protocol that creates an encrypted link between a web server and a web browser.SSL keeps internet connections secure and prevents criminals from reading or modifying information transferred between two systems. When you see a padlock icon next to the URL in the address bar, that means SSL protects the website you are visiting.
In order to start Solr Server with SSL configurations , we need to follow some steps which are described as below:

## Steps For Solr SSL Configuration
**1. Generating SSL Certificate**  
For generating the SSL certificate which we will be used to authenticate for client and server we will be using keytool. There is no additional need for installing keytool as it comes along with JDK. The next part is run the below to commands. These commands will be executed under the server/etc path of the installed Solr directory.

*** Command For Setting Up SSL Certificate:  **
keytool -genkeypair -alias solr-ssl -keyalg RSA -keysize 2048 -keypass secret -storepass secret -validity 9999 -keystore solr-ssl.keystore.jks -ext SAN=DNS:localhost,IP:192.168.29.5,IP:127.0.0.1,IP:172.28.96.1 -dname "CN=localhost, OU=Organizational Unit, O=Organization, L=Location, ST=State, C=Country"