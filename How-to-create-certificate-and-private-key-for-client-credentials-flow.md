The steps to generate certificate and private key to be used when implementing the client credential flow are as follows:

1. For generating a key:

   ``` openssl genrsa -out server.pem 2048 ```

2. For creating a certificate request:

   ```openssl req -new -key server.pem -out server.csr```

3. For generating a certificate:

   ```openssl x509 -req -days 365 -in server.csr -signkey server.pem -out server.crt```

You will have to upload this certificate(`server.crt`) on your Azure Portal in the application settings. Once you save this certificate, the portal will give you the thumbprint of this certifcate which is needed in the acquire token call. The key will be the `server.pem` key you generated in the first step.