Steps to generate certificate and private key to be used when implementing the client credential flow are as follows:

1. Generate a key:

   ``` openssl genrsa -out server.pem 2048 ```

2. Create a certificate request:

   ```openssl req -new -key server.pem -out server.csr```

3. Generate a certificate:

   ```openssl x509 -req -days 365 -in server.csr -signkey server.pem -out server.crt```

4. You will have to upload this certificate (`server.crt`) on Azure Portal in your application settings. Once you save this certificate, the portal will give you the thumbprint of this certificate which is needed in the acquire token call. The key will be the `server.pem` key you generated in the first step.

5. Now you can create the credential for the client credential flow using certificate in ADAL Python as follows:
```python
client_credentials = {
    "clientId": <your app id>,
    "thumbprint": <thumbprint of cert file>,
    "privateKeyFile": <key file name>
 }
```
