Welcome to the spring-cloud-starter-oauth2 wiki!

使用`spring-cloud-starter-oauth2`创建统一授权、鉴权网关。
创建项目：auth，parent：
```
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <!--这里的版本是2.3.3.RELEASE，2.4会有问题-->
        <version>2.3.3.RELEASE</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
```
添加pom依赖项：
```
        <!--这里使用的是spring cloud oauth2-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-oauth2</artifactId>
        </dependency>
```
其他内容查看：[pom.xml](/imwower/spring-cloud-starter-oauth2/blob/main/pom.xml)