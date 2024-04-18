1. build.gradle 의존성 추가

``` yaml
implementation 'org.bgee.log4jdbc-log4j2:log4jdbc-log4j2-jdbc4.1:1.16'
```

2. resources 폴더 하위에 `log4jdbc.log4j2.properties` 파일 추가

``` properties
log4jdbc.spylogdelegator.name=net.sf.log4jdbc.log.slf4j.Slf4jSpyLogDelegator
log4jdbc.dump.sql.maxlinelength=0
log4jdbc.drivers=com.mysql.cj.jdbc.Driver
```

3. application.yml

- `driver-class-name: net.sf.log4jdbc.sql.jdbcapi.DriverSpy` 추가
- url에는 jdbc:mysql 사이에 log4jdbc를 추가해준다. ex) jdbc:log4jdbc:mysql

``` yaml
datasource:
  url: jdbc:log4jdbc:mysql://localhost:3306/pjt?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
  driver-class-name: net.sf.log4jdbc.sql.jdbcapi.DriverSpy
```


---

[변경사항](https://github.com/coincorezo/core-pjt-be/commit/6905add509d2aef8ec1c0851f3e88e6f58c5d3f8)