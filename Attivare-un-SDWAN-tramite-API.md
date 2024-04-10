L’attivazione di un servizio di SDWAN tramite API può prevedere diversi step in base alle necessità

## A) Attivazione SDWAN prendendo un IP pubblico randomico dal pool

1. recuperare l’ID ed il management_ip del device (Device / List Devices)
2. recuperare l’ID del concentratore SDWAN (SDWAN / Get SDWAN Concentrators List)
3. chiamare l’aggiunta delle connessioni SDWAN (SDWAN / Add connection) `{{backofficeUrl}}/customers/{{customer_id}}/sdwan/config` con il seguente body

    ```json
    {
      "contract_id": null,
      "description": "SDWAN - RB4011-EVOSEED-TS",
      "sdwanType": "1",
      "lan_network": "192.168.88.0/24",
      "cpe": {
        "host": "10.1.22.232"
      },
      "gateways": [
        {
          "gateway": "pppoe-out1",
          "is_voice": false,
          "options": {
            "max_latency_up": 100000,
            "max_latency_down": 100000,
            "max_latency_count": 5,
            "max_packet_loss_up": 20,
            "max_packet_loss_down": 5,
            "max_packet_loss_count": 2,
            "max_jitter_up": 200000,
            "max_jitter_down": 10000,
            "max_jitter_count": 10000,
            "bad_counter": 60,
            "check_frequency": 1,
            "local_preference": 100
          }
        },
        {
          "gateway": "pppoe-out2",
          "is_voice": false,
          "options": {
            "max_latency_up": 100000,
            "max_latency_down": 100000,
            "max_latency_count": 5,
            "max_packet_loss_up": 20,
            "max_packet_loss_down": 5,
            "max_packet_loss_count": 2,
            "max_jitter_up": 200000,
            "max_jitter_down": 10000,
            "max_jitter_count": 10000,
            "bad_counter": 60,
            "check_frequency": 1,
            "local_preference": 100
          }
        }
      ],
      "device_id": 1515,
      "shield_active": false,
      "aggregationMode": true,
      "concentrator_id": 3,
      "sdwan_cidr": ""
    }

    ```

`cpe - host` è il management_ip del device

`sdwanType` impostarlo ad 1 per attivare versione aggiornata SDWAN2.0

[DEPRECATED] ~~`aggregationMode` (true|false) se true è attiva l’aggregazione di banda tra i vari gateway indicati~~

`sdwan_cidr` deve restare vuoto in questo modo il sistema auto-assegna l’IP

`local_prefence`  questo valore deve essere compreso fra 110 e 100. Questo parametro determina l’ordine di utilizzo dei gateway d’uscita. Vince la local_preference più alta. Se due gateway hanno la stessa local_precerence il traffico verrà bilanciato su di essi. 

Esempio:
```
gateway1 con local_preference a 110
gateway2 con local_preference a 110
gateway3 con local_preference a 109
```

In questo esempio il traffico verrà bilanciato sul gateway1 e gateway2 e solo se entrambi vanno down, il traffico verrà spostato sul gateway3 (gateway di backup)

## B) Attivazione SDWAN indicando l’IP pubblico da assegnare

1. scegliere l’IP che si vuole assegnare (Elastic IP / ListIps) `{{backofficeUrl}}/customers/{{customer_id}}/elasticIp/listIps/0?onlyFree=false&onlyMine=true&notAssociated=true`
2. riservare l’IP da voler usare (Elastic IP / ReserveIp) `{{backofficeUrl}}/customers/{{customer_id}}/elasticIp/reserve/{{elastic_ip_id}}`
3. recuperare l’ID ed il management_ip del device (Device / List Devices)
4. recuperare l’ID del concentratore SDWAN (SDWAN / Get SDWAN Concentrators List)
5. chiamare l’aggiunta delle connessioni SDWAN (SDWAN / Add connection) `{{backofficeUrl}}/customers/{{customer_id}}/sdwan/config` con il seguente body

    ```json
    {
      "contract_id": null,
      "description": "SDWAN - RB4011-EVOSEED-TS",
      "sdwanType": "1",
      "lan_network": "192.168.88.0/24",
      "cpe": {
        "host": "10.1.22.232"
      },
      "gateways": [
        {
          "gateway": "pppoe-out1",
          "is_voice": false,
          "options": {
            "max_latency_up": 100000,
            "max_latency_down": 100000,
            "max_latency_count": 5,
            "max_packet_loss_up": 20,
            "max_packet_loss_down": 5,
            "max_packet_loss_count": 2,
            "max_jitter_up": 200000,
            "max_jitter_down": 10000,
            "max_jitter_count": 10000,
            "bad_counter": 60,
            "check_frequency": 1,
            "local_preference": 100
          }
        },
        {
          "gateway": "pppoe-out2",
          "is_voice": false,
          "options": {
            "max_latency_up": 100000,
            "max_latency_down": 100000,
            "max_latency_count": 5,
            "max_packet_loss_up": 20,
            "max_packet_loss_down": 5,
            "max_packet_loss_count": 2,
            "max_jitter_up": 200000,
            "max_jitter_down": 10000,
            "max_jitter_count": 10000,
            "bad_counter": 60,
            "check_frequency": 1,
            "local_preference": 100
          }
        }
      ],
      "device_id": 1515,
      "shield_active": false,
      "aggregationMode": true,
      "concentrator_id": 3,
      "sdwan_cidr": "84.245.57.217/32"
    }

    ```

`cpe - host` è il management_ip del device

`sdwanType` impostarlo ad 1 per attivare versione aggiornata SDWAN2.0

[DEPRECATED] ~~`aggregationMode` (true|false) se true è attiva l’aggregazione di banda gra i vari gateway indicati~~

`sdwan_cidr` deve essere pari alla subnet scelta (Elastic IP / ListIps)

`local_prefence`  questo valore deve essere compreso fra 110 e 100. Questo parametro determina l’ordine di utilizzo dei gateway d’uscita. Vince la local_preference più alta. Se due gateway hanno la stessa local_precerence il traffico verrà bilanciato su di essi. 

Esempio:

```
gateway1 con local_preference a 110
gateway2 con local_preference a 110
gateway3 con local_preference a 109
```

In questo esempio il traffico verrà bilanciato sul gateway1 e gateway2 e solo se entrambi vanno down, il traffico verrà spostato sul gateway3 (gateway di backup)

## c) Aggiunta di un nuovo IP nel pool ed attivazione SDWAN indicando l’IP pubblico da assegnare

1. recuperare l’ID della **region** (Elastic IP / List Regions ) `{{backofficeUrl}}/customers/{{customer_id}}/elasticIp/listRegions`
1. inserimento dell’IP nella tabella **Elastic IP** (Elastic IP / Add Elastic IP) `{{backofficeUrl}}/customers/{{customer_id}}/elasticIp/add` con il seguente body

    ```json
    {
      "subnet": "1.2.3.4/32",
      "region_id": 1,
      "customer_id": 1
    }
    ```

1. riservare l’IP da voler usare (Elastic IP / ReserveIp) `{{backofficeUrl}}/customers/{{customer_id}}/elasticIp/reserve/{{elastic_ip_id}}`
1. recuperare l’ID ed il management_ip del device (Device / List Devices)
1. recuperare l’ID del concentratore SDWAN (SDWAN / Get SDWAN Concentrators List)
1. chiamare l’aggiunta delle connessioni SDWAN (SDWAN / Add connection) `{{backofficeUrl}}/customers/{{customer_id}}/sdwan/config` con il seguente body

    ```json
    {
      "contract_id": null,
      "description": "SDWAN - RB4011-EVOSEED-TS",
      "sdwanType": "1",
      "lan_network": "192.168.88.0/24",
      "cpe": {
        "host": "10.1.22.232"
      },
      "gateways": [
        {
          "gateway": "pppoe-out1",
          "is_voice": false,
          "options": {
            "max_latency_up": 100000,
            "max_latency_down": 100000,
            "max_latency_count": 5,
            "max_packet_loss_up": 20,
            "max_packet_loss_down": 5,
            "max_packet_loss_count": 2,
            "max_jitter_up": 200000,
            "max_jitter_down": 10000,
            "max_jitter_count": 10000,
            "bad_counter": 60,
            "check_frequency": 1,
            "local_preference": 100
          }
        },
        {
          "gateway": "pppoe-out2",
          "is_voice": false,
          "options": {
            "max_latency_up": 100000,
            "max_latency_down": 100000,
            "max_latency_count": 5,
            "max_packet_loss_up": 20,
            "max_packet_loss_down": 5,
            "max_packet_loss_count": 2,
            "max_jitter_up": 200000,
            "max_jitter_down": 10000,
            "max_jitter_count": 10000,
            "bad_counter": 60,
            "check_frequency": 1,
            "local_preference": 100
          }
        }
      ],
      "device_id": 1515,
      "shield_active": false,
      "aggregationMode": true,
      "concentrator_id": 3,
      "sdwan_cidr": "84.245.57.217/32"
    }

    ```

`cpe - host` è il management_ip del device

`sdwanType` impostarlo ad 1 per attivare versione aggiornata SDWAN2.0

[DEPRECATED] ~~`aggregationMode` (true|false) se true è attiva l’aggregazione di banda gra i vari gateway indicati~~

`sdwan_cidr` deve essere pari alla subnet scelta (Elastic IP / ListIps)

`local_prefence` questo valore deve essere compreso fra 110 e 100. Questo parametro determina l’ordine di utilizzo dei gateway d’uscita. Vince la local_preference più alta. Se due gateway hanno la stessa local_precerence il traffico verrà bilanciato su di essi. 

Esempio:
```
gateway1 con local_preference a 110
gateway2 con local_preference a 110
gateway3 con local_preference a 109
```
In questo esempio il traffico verrà bilanciato sul gateway1 e gateway2 e solo se entrambi vanno down, il traffico verrà spostato sul gateway3 (gateway di backup)