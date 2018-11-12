* 方式一

eureka-server通过spring-boot-actuator模块的/health端点来实现的保持eureka-client是UP还是DOWN.
需要添加需要spring-boot-starter-actuator依赖
eureka.client.healthcheck.enabled=true

注意：eureka.client.healthcheck.enabled=true只应该写在application.yml中

* 方式二

默认情况下eureka-client是通过心跳来告知eureka-server自己是UP还是DOWN.
这种方式可以有效的检查eureka-client进程是否正常运作，但是无法保证eureka-client能够正常提供服务.
