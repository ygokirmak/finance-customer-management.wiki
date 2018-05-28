# Components
System has 3 micro-services, 1 reverse-proxy ( gateway ), 1 service discovery and a messaging-queue ( rabbit ) in our system. Each micro-service has its own database and does not share any data with other micro-services over database.

- **customers-service**: Contains pre-defined customer base of just 3 people. This service only preserves basic customer information like name, surname etc.  
- **accounts-service**: Accounts are persisted on accounts-service with related customer's id. I also keep `initialCredit` for each account.
- **transactions-service**: Transactions persisted on transactions-service with customerId and accountId. Transaction service also has a `transactions-summaries` resource that returns calculated total balance for each customer-id. Each transaction has a field named `direction` which shows whether transaction is incoming or outgoing.
- **gateway**: It is a reverse proxy and load-balancer to APIs. You can increase the number of any service without any load-balancer definition, all requests will be distributed over gateway. Gateway use `zuul` for reverse-proxy and `ribbon` for load-balancing.
- **eureka**: Each service registers itself to `eureka` on startup with a specific name ( spring.application.name ). Ribbon gets registered service lists from eureka periodically and load-balance inter-service communications with round-robin fashion. ( for example if you have two transaction-service and making call from customer-service to them. Customer-service's ribbon knows the IPs and PORTs for each transactions-service, your first request goes to the first transactions-service and the second to other one )  



```
                               api-call
                                  |
                                  |
                                  |
                                  |
                                  |
                            +-----v-----+
                            |           |
        +------1-a----------+  GATEWAY  |
        |                   |           |
        |                   +-----+-----+
        |                         |
        |                         |
        |                         2-a     +-------------------+
        |                         |       | Service Discovery |
        |                         |       | (Eureka)          |
        |                         |       +-------------------+
        |                         |
        |                         |
        |                         |
+-------v-----------+    +--------v---------+                           +----------------------+
|                   |    |                  |      +-------------+      |                      |
| CUSTOMERS-SERVICE |    | ACCOUNTS-SERVICE +-2-b-->   rabbitmq  +------> TRANSACTIONS-SERVICE |
|                   |    |                  |      +-------------+      |                      |
+-+----+------------+    +---^--------+-----+                           +-^----^---------------+
  |    |                     |        |                                   |    |
  |    |                     |        |                                   |    |
  |    +---------1-b---------+        +---------1-d-----------------------+    |
  |                                                                            |
  |                                                                            |
  +---------------------------1-c----------------------------------------------+

```