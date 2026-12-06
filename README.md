![Display Screen Page](./resources/screen_page.png)

# Kafka Messaging System Bitnami

A simple, complete Kafka system for local testing. Publish a Studio Ghibli movie event from Python, find it in Redpanda Console, and read it back with a consumer. Then use Zabbix to check whether the broker is reachable and Grafana to see how its availability changes over time.

## What runs in Docker

Docker Compose starts the services on the shared `messaging-net` network. The broker and the two monitoring tools each have a named volume for their data.

| Compose service | What it does |
| --- | --- |
| `kafka` | Runs Bitnami's Apache Kafka image. One KRaft node acts as both broker and controller, so the broker stores events and the controller manages cluster metadata without a separate ZooKeeper service. Kafka data lives in `kafka_data`. |
| `redpanda-console` | Connects to `kafka:9092` and provides a browser for Kafka topics, records, partitions, and consumer groups. |
| `zabbix-server` | Schedules monitoring checks, processes results, and stores monitoring history in MySQL. |
| `zabbix-web` | Serves the Zabbix interface for configuring hosts and checks. It also exposes the API Grafana queries. |
| `zabbix-mysql` | Runs the database for Zabbix configuration, events, and collected values. Data lives in `zabbix_mysql_data`. |
| `zabbix-agent` | Provides a general-purpose agent for testing collection from a monitored host. |
| `zabbix-agent-kafka` | Provides a separate agent for broker reachability checks over the Docker network. Kafka also exposes JMX on port `9999` for clients configured to collect JVM and broker metrics. |
| `grafana` | Uses the Zabbix plugin to query monitoring data and visualize it in dashboards. Grafana's local configuration and dashboards live in `grafana_data`. |
| `web-static` | Uses Nginx to serve the project's home page at port `8081`. |

The Python examples are clients you run separately on the Compose network. They use `kafka-python` to publish and consume JSON on `ghibli-movies`. [Python producer and consumer examples](./configs/kafka/kafka-pub-sub/)

## Run locally

The original `bitnami/kafka:3.4.0` tag is unavailable on Docker Hub. Set the `kafka` service image to `bitnamilegacy/kafka:3.4.0` to use the archived build for this lab. [Compose file](./docker-compose.yml) · [Bitnami image catalog](https://github.com/bitnami/containers)

With Docker and Docker Compose installed, run this from the project directory:

```sh
docker compose up -d
```

| Interface | Local address |
| --- | --- |
| Nginx home page | [localhost:8081](http://localhost:8081) |
| Redpanda Console | [localhost:8082](http://localhost:8082) |
| Zabbix | [localhost:8080](http://localhost:8080) |
| Grafana | [localhost:3000](http://localhost:3000) |

Allow time for Zabbix to initialize its MySQL schema on the first run. Run `docker compose down` when you finish the lab.

## Follow an event in Redpanda Console

Install `kafka-python` in a Python environment on `messaging-net` and change the broker in both scripts to `kafka:9092`. Run the producer, open `ghibli-movies` in Redpanda Console, and inspect a record's JSON payload, partition, and offset. Run the consumer to read the same events from Kafka. [Python examples](./configs/kafka/kafka-pub-sub/)

<img src="./resources/redpanda-console.webp" alt="Redpanda Console showing Kafka topics and partitions" width="640">

*Example topic browser from [Redpanda](https://www.redpanda.com/data-streaming/redpanda-console-kafka-ui).*

## Check broker availability in Zabbix

Register a Kafka host in Zabbix and point its agent interface at `zabbix-agent-kafka` on port `10050`. Add a **Zabbix agent** item with key `net.tcp.service[tcp,kafka,9092]` and value type **Numeric (unsigned)**. In **Latest data**, `1` means the agent can reach the Kafka listener and `0` means the connection failed. [Project host setup](./configs/zabbix/basic-zabbix-host-config.md) · [Zabbix agent item keys](https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/zabbix_agent)

<img src="./resources/zabbix-dashboard.png" alt="Zabbix Global view dashboard showing monitored hosts and system status" width="640">

*Example Global view dashboard from the [Zabbix documentation](https://www.zabbix.com/documentation/current/en/manual/web_interface/frontend_sections/dashboards).*

## Build a Grafana dashboard

Enable the Zabbix plugin and add a Zabbix data source using `http://zabbix-web:8080/api_jsonrpc.php`. Use your Zabbix credentials and click **Save & test**. Add a time series panel for the broker reachability item to see when Kafka was available. [Project Grafana setup](./configs/grafana/basic-grafana-config.md) · [Grafana Zabbix data source guide](https://grafana.com/docs/plugins/alexanderzobnin-zabbix-app/latest/configure/)

<img src="./resources/grafana-dashboard.png" alt="Grafana dashboard displaying time series from Zabbix" width="640">

*Example dashboard from the [Grafana Zabbix plugin](https://github.com/grafana/grafana-zabbix).*

## Why Bitnami and not the Confluent official Docker image?

Bitnami was founded to make open-source applications easier to install and run. Its Kafka image applies that idea by packaging Apache Kafka, its runtime dependencies, and startup scripts that translate container settings into Kafka configuration. [Bitnami's packaging approach](https://docs.bitnami.com/general/faq/get-started/understand-installation/) · [Bitnami's origins](https://opensource.microsoft.com/blog/2016/06/24/bitnami-makes-deploying-open-source-apps-cloud-easy/)

- **Configuration.** Bitnami uses `KAFKA_CFG_*` to populate Kafka properties. For example, `KAFKA_CFG_PROCESS_ROLES=broker,controller` sets `process.roles`. Confluent's official `confluentinc/cp-kafka` image maps broker properties using `KAFKA_*`, so the equivalent is `KAFKA_PROCESS_ROLES`. [Bitnami Kafka image configuration](https://github.com/bitnami/containers/blob/main/bitnami/kafka/README.md) · [Confluent Docker configuration](https://docs.confluent.io/platform/current/installation/docker/config-reference.html)
- **Startup conventions.** The Bitnami 3.4.0 image used here accepts `KAFKA_ENABLE_KRAFT=yes` and `ALLOW_PLAINTEXT_LISTENER=yes` as image-specific startup settings for this lab. It runs as a non-root user and expects the persistent volume at `/bitnami/kafka`. These settings and paths belong to the image's packaging.
- **Why it fits this lab.** The Bitnami setup keeps the Kafka side to one KRaft container and exposes the broker settings directly in Compose. Confluent's image also supports KRaft. The choice here is about practicing Bitnami's configuration and storage conventions with the same Apache Kafka clients and monitoring tools. [Confluent KRaft configuration](https://docs.confluent.io/platform/current/installation/docker/config-reference.html)
