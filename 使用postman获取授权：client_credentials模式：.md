## 1. 使用postman访问授权接口：

```
    POST /oauth/token HTTP/1.1
    Host: localhost:7775
    Authorization: Basic Y2xpZW50OnBhc3N3b3Jk        #这里多了这个Basic
    Content-Type: application/x-www-form-urlencoded
    Cookie: JSESSIONID=A9BD8852E767F7BCFC9A54A2C632C69B

    grant_type=client_credentials&scope=all&username=user&password=user
```


## 2. 设置界面：
   ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/10.png)

   ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/11.png)

   ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/12.png)