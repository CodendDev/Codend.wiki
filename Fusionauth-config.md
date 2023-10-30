## 1. Create your admin account

## 2. Create new api key
![image](https://github.com/CodendDev/Codend/assets/82521883/fcfcec31-446d-4edd-b8f3-efb0ce7226fb)

## 3. Create application (client) with reqiure registration
![image](https://github.com/CodendDev/Codend/assets/82521883/4b2a28c2-ffb8-4603-8e7e-11d802e5263e)

## 4. Change jwt key settings to default key
![image](https://github.com/CodendDev/Codend/assets/82521883/e9032164-120a-4428-8fe7-4e5980517ef7)

Here when you click green magnifier you will see this window with secret, where secret is your signing key.
![image](https://github.com/CodendDev/Codend/assets/82521883/9bf11ab4-afb6-4f74-9481-82ab87d1dca1)


## 5. Change the issuer in tenant
![image](https://github.com/CodendDev/Codend/assets/82521883/c5381164-27b1-452a-a49a-dd1ff6209f30)

## 6. Add imageUrl to JWT token with lambda (customizations => lambdas => add) (Id may be empty)
![image](https://github.com/CodendDev/Codend/assets/82521883/a871957a-76b3-45a9-b587-0ec95886d9e5)

## 7. Activate lambda in codend-backend application
![image](https://github.com/CodendDev/Codend/assets/82521883/55f233cd-720e-4a8f-9d8c-462074c39109)



## 8. Complete appsetting.Development:

``` 
"ConnectionStrings":{
  "PostgresDatabase": "Host=localhost; Database=CodendBackend; Username=postgres; Password=password;",
  "SqlServerDatabase": null
},
"Fusionauth":{
  "ApiKey": "68hla_cbIEEmM3lNt8ZaWnyZScWj5zJMzEyRCZX80OTkDCi7m3KveK_Q",
  "ApiUrl": "http://localhost:9011",
  "Issuer": "https://codend.fusionauth.com",
  "ApplicationId": "2aa24266-464f-4bbc-8464-ce46c0012012",
  "SigningKey": "C+SsXsKDPVDdR0TQkIfxOzSP5NxnwXN0VasCaqyCJOU=",
  "TenantId": "d7d09513-a3f5-401c-9685-34ab6c552453"
},
```
