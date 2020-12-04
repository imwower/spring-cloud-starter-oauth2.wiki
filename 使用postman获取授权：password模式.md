1. postman访问授权接口：
```
    POST /oauth/token?username=user&password=user&grant_type=client_credentials&scope=all&client_id=client&client_secret=password
    #username password为当前用户密码；
```
   会直接生成token：
   
   ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/9.png)