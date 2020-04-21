## 서버 접속
ssh -i "aws_sidedish-08.pem" ubuntu@13.125.127.249

## Deploy
```
> pwd
/home/ubuntu
> ./deploy.sh {branch_name}
```

## Swagger
http://13.125.127.249:8080/swagger-ui.html#