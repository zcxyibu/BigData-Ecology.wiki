### gateway启动
nohup java -jar oceanmind-gateway-server-XXXX.jar -Dspring.config.location=application.yml >catalina.out 2>&1 &\
### 配置
> server:  
>   port: 9000  
> spring:  
>   application:  
>     name: oceanmind-gateway  
>   cloud:  
>     gateway:  
>       discovery:  
>         locator:  
>           enabled: false  
>       routes:  
>         - id: oceanmind-datasource  
>           uri: lb://oceanmind-datasource  
>           predicates:
>             - Path=/connection/**,/datamodel/**  
>         - id: oceanmind-authority  
>           uri: lb://oceanmind-authority  
>           predicates:  
>             - Path=/oauth/**,/authority/**  
>         - id: oceanmind-service  
>           uri: lb://oceanmind-dataservice  
>           predicates:  
>             -  Path=/dataservice/**  
>     nacos:  
>       discovery:  
>         server-addr: 10.45.150.196:8848  
> feign:  
>   client:  
>     config:  
>       default:  
>         connectTimeout: 5000  
>         readTimeout: 5000  
>         loggerLevel: basic  
> logging:  
>   level:  
>     org.springframework.cloud.gateway: info  

> security:  
>   oauth:   
>      header: Authorization  
>   permition:  
>     permitUrls:  /rest/,/static/,/oauth/token  

