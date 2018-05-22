Login to MySQL Command Line Client with your password.  

create database   
mysql> create database rolaguru;  

Update [application.properties](https://github.com/vineetsaurabh/rolaguru/blob/master/server/src/main/resources/application.properties) as below -  

spring.datasource.url=jdbc:mysql://localhost:3306/rolaguru?useSSL=false  
spring.datasource.username=<username>  
spring.datasource.password=<password>  