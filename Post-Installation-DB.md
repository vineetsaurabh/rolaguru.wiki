Login to MySQL Command Line Client with your password.  

create database   
mysql> create database rolaguru;   

mysql> insert into users (userid, email, first_name, last_name, password, active, username) values (1, "test@test.com", "Test", "Everything", "$2b$10$hZ7gpUyVcTILWt9uwoisy.0yvYax7VMGl/Dk2ngiVxWBSpahAmbVu", 0, "test");

This will create a user with below credential -  
username = test  
password = 123  

Update [application.properties](https://github.com/vineetsaurabh/rolaguru/blob/master/server/src/main/resources/application.properties) as below -  

spring.datasource.url=jdbc:mysql://localhost:3306/rolaguru?useSSL=false  
spring.datasource.username=<username>  
spring.datasource.password=<password>  