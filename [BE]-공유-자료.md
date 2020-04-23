# Local Setting
## # H2
- http://localhost:8080/h2-console/
- JDBC URL `jdbc:h2:mem://localhost/sidedish_db`

# Server Setting 
## # mysql 
- https://github.com/Hyune-c/TIL/blob/master/BackEnd/Setup/Mysql.md
- User `sidedish08`
- JDBC URL `jdbc:mysql://13.125.127.249:3306/sidedish_db`

# Connect Server
ssh -i "aws_sidedish-08.pem" ubuntu@13.125.127.249

# Deploy

https://github.com/Hyune-c/TIL/blob/master/BackEnd/Deploy%20Script.md
https://github.com/Hyune-c/TIL/blob/master/BackEnd/Setup/WAS.md

```
> pwd
/home/ubuntu
> ./deploy.sh {branch_name}
```

# Swagger
http://13.125.127.249:8080/sidedish08/swagger-ui.html#/