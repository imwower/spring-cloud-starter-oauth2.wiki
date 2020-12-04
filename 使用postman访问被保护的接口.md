1. postman打开一个接口的URL：
```
   http://localhost:7775/demo
   #直接访问，会报没有授权的错误：
   {
    "error": "unauthorized",
    "error_description": "Full authentication is required to access this resource"
   }
```

   ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/6.png)

2. 使用上一步获取到的授权码，再次访问接口，就可以拿到数据了：
```
   GET /demo HTTP/1.1
   Host: localhost:7775
   Authorization: Bearer be0df546-d3cc-45f7-a6ac-23c7526bf244
   #
   [
    "abc",
    "def"
   ]
```
   
   ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/7.png)

   ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/8.png)
