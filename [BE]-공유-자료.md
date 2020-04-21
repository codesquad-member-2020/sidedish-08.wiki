## Server Setting 
### mysql 
- https://github.com/Hyune-c/TIL/blob/master/BackEnd/Setup/Mysql.md
- User : sidedish08
- Url : jdbc:mysql://13.125.127.249:3306/sidedish_db

## Connect Server
ssh -i "aws_sidedish-08.pem" ubuntu@13.125.127.249

## Deploy
```
> pwd
/home/ubuntu
> ./deploy.sh {branch_name}
```

## Swagger
http://13.125.127.249:8080/swagger-ui.html#