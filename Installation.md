1- Build component images
```
mvn clean package
```

2- Run all components
```
docker-compose up -d
```

3- Hit `http://localhost:8761/` from browser to see ACCOUNT, TRANSACTION and GATEWAY components are running and registered to eureka-server.
![](https://github.com/ygokirmak/finance-customer-management/blob/master/wiki-images/eureka-ui.png)

4- Please keep in mind that even a service is registered to eureka it takes a couple of seconds till the service become visible to all other services. You may get server-error ( 500 ) in first requests. 