Welcome to the spring-cloud-starter-oauth2 wiki!

使用`spring-cloud-starter-oauth2`创建统一授权、鉴权网关。
创建项目：auth，parent：
``` xml
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <!--这里的版本是2.3.3.RELEASE，2.4会有问题-->
        <version>2.3.3.RELEASE</version>
        <relativePath/> <!-- lookup parent from repository -->
    </parent>
```
添加pom依赖项：
``` xml
        <!--这里使用的是spring cloud oauth2-->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-oauth2</artifactId>
        </dependency>
```
其他内容查看：[pom.xml](/imwower/spring-cloud-starter-oauth2/blob/main/pom.xml)

添加`WebSecurityConfig`:
``` java
@Configuration
//这里的Order一定要大于ResourceServerConfig；
//因为ResourceServerConfig默认先于WebSecurityConfig加载；
@Order(1)
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {

    @Bean
    public PasswordEncoder passwordEncoder() {
        //密码不加密；
        return NoOpPasswordEncoder.getInstance();
//        return new BCryptPasswordEncoder();
    }

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
                //打开表单登录；
                //web应用或第三方授权时，允许使用用户名密码登录
                .formLogin().and()
                //oauth相关接口不做权限校验
                .requestMatchers()
                .antMatchers("/login", "/oauth/authorize", "/oauth/token")
                .and()
                .authorizeRequests()
                .anyRequest()
                .authenticated();
    }

    @Override
    @Bean
    //grant type为password时，需要手动注入；否则会报错：Unsupported grant type: password
    public AuthenticationManager authenticationManagerBean() throws Exception {
        return super.authenticationManagerBean();
    }
}
```
添加`ResourceServerConfig`，为接口提供保护：
``` java
@Configuration
@EnableResourceServer
public class ResourceServerConfig extends ResourceServerConfigurerAdapter {

    @Override
    public void configure(HttpSecurity http) throws Exception {
        //所有资源都需要校验权限
        http
                .authorizeRequests()
                .anyRequest()
                .authenticated();
    }
}

```
添加`AuthorizationServerConfig` [AuthorizationServerConfig.java](/imwower/spring-cloud-starter-oauth2/blob/main/src/main/java/com/example/springcloudstarteroauth2/config/AuthorizationServerConfig.java)

启动应用，然后使用postman获取授权：[使用postman获取授权](使用postman获取授权)