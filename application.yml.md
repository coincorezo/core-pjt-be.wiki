``` yaml
spring:
  profiles:
    default: local

  servlet:
    multipart:
      max-request-size: 100MB
      max-file-size: 100MB

  jpa:
    hibernate:
      ddl-auto: none
    show-sql: true
    properties:
      hibernate:
        format_sql: true

mybatis:
  mapper-locations: classpath:mapper/**/*.xml
  configuration:
    map-underscore-to-camel-case: true

---

spring:
  config:
    activate:
      on-profile: local

  datasource:
    url: jdbc:mysql://localhost:3306/pjt?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
    username: root
    password:

  jpa:
    hibernate:
      ddl-auto: update

---

spring:
  config:
    activate:
      on-profile: dev

  datasource:
    url: jdbc:mysql://core.crugw6444lao.ap-northeast-2.rds.amazonaws.com:3306/core?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
    username: core
    password: core1q2w3e4r

  jpa:
    hibernate:
      ddl-auto: none

---

spring:
  config:
    activate:
      on-profile: test

  datasource:
    url: jdbc:mysql://localhost:3306/pjt_test?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
    username: root
    password:

  jpa:
    hibernate:
      ddl-auto: update
```

# log4j2 적용 방법

spring.datasource.url 해당 부분에 **log4jdbc** 추가

- 변경전
```
jdbc:mysql://localhost:3306/pjt_test?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
```

- 변경후
```
jdbc:log4jdbc:mysql://localhost:3306/pjt_test?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
```