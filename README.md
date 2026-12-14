# Kafka - Basic configuration

**Kafka** minimal configuration (test only): 
- 1 service
- roles `BROKER` + `CONTROLLER`
- no authentication

## Makefile

Use these commands to start and stop the Kafka service:

|Command          |Description                               |
|-----------------|------------------------------------------|
| `make up`       |Start the service.                        |
| `make down`     |Stop the service.                         |
| `make downwipe` | Stop the service and delete the volumes. |
| `make shell`    | Enter container's shell.                 |

## Ports

Public port : `9092` .