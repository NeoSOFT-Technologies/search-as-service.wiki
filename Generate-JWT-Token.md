# Description

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

Although JWTs can be encrypted to also provide secrecy between parties, we will focus on signed tokens. Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.

# user-resource

Here we are generate JWT token and for that we are passing username and password which created in keycloak User section.

## Request

![image](https://user-images.githubusercontent.com/52093993/170485691-0acf6fd0-c816-4521-a680-5521ad5075e1.png)

## Response

![image](https://user-images.githubusercontent.com/52093993/170487099-9c71fcbe-acee-4b83-8bd6-fbc4956edb75.png)