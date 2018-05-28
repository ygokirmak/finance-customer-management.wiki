# Service discovery and load balancing issue

Please keep in mind that it takes a couple of seconds to reach each service after startup. It is related to refreshing ribbon route tables on each service from eureka ( similar to DNS ). So you may have this response on first call

```
curl -X GET \
  http://localhost:8080/customers-service/api/customers \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  
...
{
    "timestamp": "2018-05-28T09:09:09.400+0000",
    "status": 500,
    "error": "Internal Server Error",
    "message": "GENERAL"
}
```

# APIs

## Get customers
```
curl -X GET \
  http://localhost:8080/customers-service/api/customers \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json'
...
...
[
    {
        "id": 1,
        "name": "elon",
        "surname": "musk",
        "balance": 0,
        "accounts": null
    },
    {
        "id": 2,
        "name": "nicola",
        "surname": "tesla",
        "balance": 0,
        "accounts": null
    },
    {
        "id": 3,
        "name": "isaac",
        "surname": "newton",
        "balance": 0,
        "accounts": null
    }
]

```

## Create account ( for Elon Musk )
```
curl -X POST \
  http://localhost:8080/accounts-service/api/accounts \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  -H 'postman-token: 9b13dcd8-a030-9f1b-b3d5-3c992fd3bfe6' \
  -d '{
	"customerId": 1,
	"initialCredit": 110
}'

```

## Get account
```
curl -X GET \
  http://localhost:8080/customers-service/api/customers/1 \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  -H 'postman-token: d6fcf418-2d10-5686-0d77-570967f48c47' 
...
...
{
    "id": 1,
    "name": "elon",
    "surname": "musk",
    "balance": 110,
    "accounts": [
        {
            "id": 1,
            "customerId": 1,
            "initialCredit": 110,
            "transactions": [
                {
                    "id": 1,
                    "amount": 110,
                    "customerId": 1,
                    "accountId": 1,
                    "direction": "IN"
                }
            ]
        }
    ]
}

```

## Add more transactions to Elon Musk's first account
```
curl -X POST \
  http://localhost:8080/transactions-service/api/transactions \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  -H 'postman-token: 499e216b-119f-9d09-a5ad-d83849a7f87a' \
  -d '    {
        "amount": 10,
        "customerId": 1,
        "accountId": 1,
        "direction": "OUT"
    }'

curl -X POST \
  http://localhost:8080/transactions-service/api/transactions \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \
  -H 'postman-token: 499e216b-119f-9d09-a5ad-d83849a7f87a' \
  -d '    {
        "amount": 15,
        "customerId": 1,
        "accountId": 1,
        "direction": "OUT"
    }'
...
...
# now balance is changed
curl -X GET \
  http://localhost:8080/customers-service/api/customers/1 \
  -H 'cache-control: no-cache' \
  -H 'content-type: application/json' \

...
...
{
    "id": 1,
    "name": "elon",
    "surname": "musk",
    "balance": 85,
    "accounts": [
        {
            "id": 1,
            "customerId": 1,
            "initialCredit": 110,
            "transactions": [
                {
                    "id": 1,
                    "amount": 110,
                    "customerId": 1,
                    "accountId": 1,
                    "direction": "IN"
                },
                {
                    "id": 2,
                    "amount": 10,
                    "customerId": 1,
                    "accountId": 1,
                    "direction": "OUT"
                },
                {
                    "id": 3,
                    "amount": 15,
                    "customerId": 1,
                    "accountId": 1,
                    "direction": "OUT"
                }
            ]
        }
    ]
}


```