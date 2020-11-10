> 예제참고 링크: https://walkingtechie.blogspot.com/2018/12/execute-schema-and-data-sql-on-startup-spring-boot.html 

## **schema.sql(DDL)**, **data.sql(DML)** 따로 작성했을 때
```
spring.jpa.generate-ddl=false
spring.jpa.hibernate.ddl-auto=none
spring.datasource.initialization-mode=always
```
이렇게 설정해야 같이 초기화되나봄

- ddl-auto(schema 생성관여)
- initialization-mode(schema, data 생성관여): 
schema.sql, data.sql이 있으면 스크립트에 따라 초기화 해줌, ddl-auto와 같이 쓰면 충돌?