1- Build component images
```
mvn clean package
```

2- Run all components
```
docker-compose up -d
```

3- Hit `http://localhost:8761/` from browser to see ACCOUNT, TRANSACTION and GATEWAY components are running and registered to eureka-server.
