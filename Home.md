
## Architecture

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

## Components
System has 3 micro-services, 1 reverse-proxy ( gateway ), 1 service discovery and a messaging-queue ( rabbit ) in our system. Each micro-service has its own database and does not share any data with other micro-services over a database.

- **customers-service**: Contains pre-defined customer base of just 3 people. This service only preserves basic customer information like name, surname etc.  
- **accounts-service**: Accounts are persisted on accounts-service with related customer's id. I also keep `initialCredit` for each account.
- **transactions-service**: Transactions persisted on transactions-service with customerId and accountId. Transaction service also has a `transactions-summaries` resource that returns calculated total balance for each customer-id. Each transaction has a field named `direction` which shows whether transaction is incoming or outgoing.
- **gateway**: It is a reverse proxy and load-balancer to APIs. You can increase the number of any service without any load-balancer definition, all requests will be distributed over gateway. Gateway use [Zuul](https://github.com/Netflix/zuul) for reverse-proxy and [Ribbon](https://github.com/Netflix/ribbon) for load-balancing.
- **eureka**: Each service registers itself to `eureka` on startup with a specific name ( spring.application.name ). Ribbon gets registered service lists from eureka periodically and load-balance inter-service communications with round-robin fashion. 
- **rabbit-mq**: Messaging queue is used for providing **eventual-consistency** (basicly) while creating accounts. When you make a request to create an account on accounts-service, accounts-service:
  - creates an account on repository
  - puts created account dto to messaging-queue's account-created channel. This channel is used for notifying other services. 
  - transaction service listens to account-created channel and when detects an account with initialCredit > 0 it creates a transaction for given account. 
