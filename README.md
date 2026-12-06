![Display Screen Page](./resources/screen_page.png)

# Kafka Messaging System Bitnami

A simple Docker Compose lab for publishing and consuming messages with Apache Kafka, inspecting topics in Redpanda Console, and setting up monitoring with Zabbix and Grafana. An Nginx page provides shortcuts to the web interfaces.

**Strength.** The Bitnami Kafka broker runs in KRaft mode alongside Zabbix agents, the Zabbix database, and Grafana. The stack covers the full workflow from publishing a message to configuring service monitoring in the same environment.

## Run locally

The Compose file references `bitnami/kafka:3.4.0`, a tag that is unavailable on Docker Hub. To pull the same version from Bitnami's legacy repository, set the `kafka` service image to `bitnamilegacy/kafka:3.4.0`. [docker-compose.yml](./docker-compose.yml)

With Docker and Docker Compose installed, run this from the project directory:

```sh
docker compose up -d
```

| Service | Use |
| --- | --- |
| [Home page](http://localhost:8081) | Find links to the web interfaces |
| [Redpanda Console](http://localhost:8082) | Inspect topics and messages |
| [Zabbix](http://localhost:8080) | Configure hosts and collect metrics |
| [Grafana](http://localhost:3000) | Set up the Zabbix data source and build dashboards |

## Messaging and monitoring

- The broker advertises `kafka:9092` to clients on the Docker network. To run the Python examples on that network, install `kafka-python` and replace the hardcoded IP address in both scripts with `kafka:9092`. Both scripts use the `ghibli-movies` topic. [Producer and consumer examples](./configs/kafka/kafka-pub-sub/)
- Once the services are running, register your hosts in Zabbix and add Zabbix as a Grafana data source. [Zabbix setup](./configs/zabbix/basic-zabbix-host-config.md) · [Grafana setup](./configs/grafana/basic-grafana-config.md)

Run `docker compose down` to stop the services.

## Which project to use

Use this project to explore Kafka messaging and monitoring in the same stack. The Confluent project uses `confluentinc/cp-kafka` with ZooKeeper and has a dedicated listener for producers running on the host.
