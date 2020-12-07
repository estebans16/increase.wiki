# Increase API

<p>Información del servicio de Increase</p>

  - Primero se debe obtener el token.
  - [Obtener clientes](#obtener-clientes)

##  Headers
  
Authorization: Bearer TOKEN

## Obtener clientes

- **Método**: GET
- **URL**: {ambiente}/api/v1/clients

Query parameters
| Parameter  | type  | Description   |
|---|---|---|
|  fields |  Lista de string | email, first_name, last_name, job country, zip_code, address, phone, external_client_id|
| page  | Integer  | Nro de pagina   |
| per_page  | Integer  | Cantidad de elementos por pagina   |


<code>curl --location --request GET 'http://{host}/api/v1/clients?page=1&per_page=5&fields=email,external_client_id,id'</code>

#### Ejemplo de respuesta
```
{
    "status": "success",
    "code": 200,
    "data": [
        {
            "id": 1,
            "email": "email@fake.domain",
            "external_client_id": "d4fdeb3eb0d947c8ae9b1116fdb1a944"
        },
        {
            "id": 2,
            "email": "email2@fake.domain",
            "external_client_id": "8a67a4bde58e430a8271d80cd148910c"
        }
        ...

}
```

## Obtener cliente

- **Método**: GET
- **URL**: {ambiente}/api/v1/clients/:external_client_id

<code>curl --location --request GET '{HOST_API}/api/v1/clients/d4fdeb3eb0d947c8ae9b1116fdb1a944' \
--header 'Authorization: Bearer {TOKEN}'</code>

#### Ejemplo de respuesta
```
{
    "id": 1,
    "email": "ellsworth.douglas@kovacek.com",
    "first_name": "Arlie",
    "last_name": "Jerde",
    "job": "Senior Advertising Architect",
    "country": "Sweden",
    "address": "782 Abernathy Crest",
    "zip_code": "68992",
    "phone": "931-619-3016",
    "external_client_id": "d4fdeb3eb0d947c8ae9b1116fdb1a944",
    "created_at": "2020-12-05T13:43:02.165-03:00",
    "updated_at": "2020-12-05T13:43:02.165-03:00"
}
```

## Obtener payments


- **Método**: GET
- **URL**: {ambiente}/api/v1/clients/:external_client_id/payments

<code>curl --location --request GET '{HOST}/api/v1/clients/d4fdeb3eb0d947c8ae9b1116fdb1a944/payments' \
--header 'Authorization: Bearer TOKEN'</code>

#### Ejemplo de respuesta
```
{
    "status": "success",
    "code": 200,
    "data": [
        {
            "id": 1,
            "currency": "USD",
            "total_amount": 172001981.0,
            "total_discount": 1353670.0,
            "total_with_discounts": 170648311.0,
            "payment_date": "2020-12-11",
            "client_id": 1,
            "external_payment_id": "827294fa1b1b42e3bcfd992c1c7b455b",
            "created_at": "2020-12-05T13:43:02.169-03:00",
            "updated_at": "2020-12-05T13:43:02.169-03:00"
        },
        {
            "id": 11,
            "currency": "USD",
            "total_amount": 172001981.0,
            "total_discount": 1353670.0,
            "total_with_discounts": 170648311.0,
            "payment_date": "2020-12-11",
            "client_id": 1,
            "external_payment_id": "827294fa1b1b42e3bcfd992c1c7b455b",
            "created_at": "2020-12-05T13:44:02.634-03:00",
            "updated_at": "2020-12-05T13:44:02.634-03:00"
        }
       ...
     ]
}
```
