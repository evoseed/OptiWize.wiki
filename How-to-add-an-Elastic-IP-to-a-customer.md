1. [login](https://documenter.getpostman.com/view/20042027/2sA358e64Y#cbefb4f4-e68c-40e7-a303-e3ba40de9026) with your admin user and save `access_token`

    ```
    curl --location 'https://dashboard.optiwize.cloud/api-backoffice/auth/login' \
    --header 'Content-Type: application/json' \
    --data-raw '{
        "username": "USER",
        "password": "PASSWORD"
    }'
    ```

1. call the [List Customers](https://documenter.getpostman.com/view/20042027/2sA358e64Y#9917a00e-5183-4889-836b-3350e8ac7144) to choose which customer to associate the IP with and save the `customer_id`

    ```
    curl --location 'https://dashboard.optiwize.cloud/api-backoffice/customers/1' \
    --header 'Authorization: Bearer ACCESS_TOKEN'
    ```

1. call the [List Regions](https://documenter.getpostman.com/view/20042027/2sA358e64Y#c4a65fda-e438-4c58-a94b-a9cf152122f1) to choose which region to associate the IP with and save the `region_id`

    ```
    curl --location 'https://dashboard.optiwize.cloud/api-backoffice/customers/1/elasticIp/listRegions' \
    --header 'Authorization: Bearer ACCESS_TOKEN'
    ```

1. call the [Add Elastic IP](https://documenter.getpostman.com/view/20042027/2sA358e64Y#f21d2030-da53-4576-a9a4-e89fb4b6c879) using the `customer_id` in the URL and the `subnet` and `region_id` in the body of the request

    ```
    curl --location 'https://dashboard.optiwize.cloud/api-backoffice/customers/1/elasticIp/add' \
    --header 'Content-Type: application/json' \
    --header 'Authorization: Bearer ACCESS_TOKEN' \
    --data '{
      "subnet": "1.2.3.4/29",
      "region_id": 3
    }'
    ```