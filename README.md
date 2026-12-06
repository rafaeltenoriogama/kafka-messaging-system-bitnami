![Display Screen Page](./resources/screen_page.png)

# Kafka Messaging System Bitnami

Send a Studio Ghibli movie event from Python, watch it arrive in Redpanda Console, and read it back with a Kafka consumer. Then use Zabbix and Grafana to see how the services running that workflow are doing.

This project is a simple, complete Kafka system for local testing. Docker Compose brings up the Bitnami Apache Kafka broker in KRaft mode, Redpanda Console for inspecting topics, Zabbix for collecting metrics, and Grafana for visualizing them. Python producer and consumer examples give you a starting point for building your own clients. An Nginx home page links to the web interfaces.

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

## Try the workflow

1. **Publish and consume.** From a Python environment on the Compose network, install `kafka-python` and set the broker in both scripts to `kafka:9092`. Run the producer to publish JSON to `ghibli-movies`, then run the consumer to read the events. [Python examples](./configs/kafka/kafka-pub-sub/)
2. **Inspect the topic.** Open `ghibli-movies` in Redpanda Console to see the records sent by the producer. [Redpanda Console](http://localhost:8082)
3. **Monitor the services.** Register hosts in Zabbix, then add Zabbix as a Grafana data source to build dashboards from the metrics it collects. [Zabbix setup](./configs/zabbix/basic-zabbix-host-config.md) · [Grafana setup](./configs/grafana/basic-grafana-config.md)

Run `docker compose down` to stop the services.
