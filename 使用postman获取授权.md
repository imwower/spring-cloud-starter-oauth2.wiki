使用postman获取授权
1. 使用授权码模式：
    1.1 Authorization TYPE选择：OAuth 2.0，然后点击右侧的“Get New Access Token”：
    ![使用postman获取授权](/imwower/spring-cloud-starter-oauth2/wiki/1.png)

    1.2 弹出的页面中，输入`Token Name`

    ```
        Grant Type选择：Authorization Code
        Callback URL: http://localhost       #这个为client的redirectUris
        Auth URL: http://localhost:7775/oauth/authorize
        Access Token URL: http://localhost:7775/oauth/token
        Client ID: client
        Client Secret: password
        Scope: all
        Client Authentication： Send client credentials in body
    ```

    1.3 然后点击“Request Token”：

    ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/2.png)

    1.4 弹出的页面中，输入账号密码：user/user：

    ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/3.png)

    ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/4.png)

   1.4 得到授权码：
    
    ![获取授权](/imwower/spring-cloud-starter-oauth2/wiki/5.png)