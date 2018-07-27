Login to MySQL Command Line Client with your password.  

create database   
mysql> create database rolaguru;   

Update [application.properties](https://github.com/vineetsaurabh/rolaguru/blob/master/server/src/main/resources/application.properties) as below -  

spring.datasource.url=jdbc:mysql://localhost:3306/rolaguru?useSSL=false  
spring.datasource.username=<username>  
spring.datasource.password=<password> 

Run Web Server  
JPA will create tables in db  

cd c:/projects/rolaguru/server
gradle build  
gradle bootRun  

mysql> use rolaguru;  
mysql> show tables;

in order to verify if all tables has been created  

mysql> insert into users (userid, email, first_name, last_name, password, active, username) values (1, "test.everything@rolaface.com", "Test", "Everything", "$2a$10$5b3.nip1Gu5lp9ln/3L0uOoO3BIZRExrIMX2inRSEMfSzGu6HW09O", 1, "Test Everything");

This will create a user with below credential -  
username = _Test Everything_  
password = _123_   

----

If login not working  
Try **CTRL + R** on windows