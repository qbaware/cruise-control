# Running Cruise Control in a container

## Build the image

Run this from the root of a git clone:

```sh
docker build -t cruise-control .
```

Docker (with BuildKit, the default since Docker 23) is the only prerequisite: the image builds Cruise Control from source.

The jars report their version as `unspecified` unless you set it:

```sh
docker build --build-arg VERSION=<version> -t cruise-control:<version> .
```

## Prerequisites

With the default metric sampler, the Kafka brokers need the Cruise Control metrics reporter.
See the first steps of the [Quick Start](../README.md#quick-start) for how to install it.

Cruise Control waits for the reporter's topic (`__CruiseControlMetrics` by default) when it starts.
If the topic does not appear within about a minute, the container exits.

## Provide your configuration

The image contains **no Cruise Control configuration**.
You must provide your own config directory at `/cc/config`.
Without it, the container fails at startup.

The easiest way to create it is to copy the repository's [`config/`](../config) directory and edit the copy.
Do not use its values unchanged: `bootstrap.servers` points at `localhost`, and the capacity files describe example brokers.

The directory must contain:

- `cruisecontrol.properties`, with at least `bootstrap.servers` and `capacity.config.file` set for your cluster.
- The capacity file, e.g. `capacityJBOD.json`, describing your brokers.
- Every other file Cruise Control reads, e.g. `clusterConfigs.json` (`cluster.configs.file`), and `brokerSets.json` (`broker.set.config.file`) while `BrokerSetAwareGoal` is in `goals`, which it is by default.
  Relative paths are resolved from `/cc`, so `capacity.config.file=config/capacity.json` points at `/cc/config/capacity.json`.
- Optionally `cruise_control_jaas.conf`, which the start script picks up automatically.

On a cluster with a single broker, also set `sample.store.topic.replication.factor=1`.

Either mount the directory when you start the container:

```sh
docker run -p 9090:9090 \
  -v $(pwd)/my-config:/cc/config \
  cruise-control
```

Or build it into a custom image on top of this one:

```dockerfile
FROM cruise-control
COPY my-config/ /cc/config/
```

Do not build secrets into an image. Pass them as environment variables instead.

## Pass environment variables

Use environment variables for values that differ per environment or are secret, and keep the rest in your config files.

### In `cruisecontrol.properties`

Any value can reference an environment variable with `${env:NAME}`:

```properties
bootstrap.servers=${env:BOOTSTRAP_SERVERS}
webserver.ssl.keystore.password=${env:KEYSTORE_PASSWORD}
```

```sh
docker run -p 9090:9090 \
  -v $(pwd)/my-config:/cc/config \
  -e BOOTSTRAP_SERVERS=kafka-1:9092,kafka-2:9092 \
  -e KEYSTORE_PASSWORD=... \
  cruise-control
```

If a referenced variable is not set, the value is used as-is, e.g. the literal `${env:BOOTSTRAP_SERVERS}`.

### For the JVM

The start script reads these variables:

| Variable                              | Purpose                               | Default in the image                  |
|:--------------------------------------|:--------------------------------------|:--------------------------------------|
| `CRUISE_CONTROL_HEAP_OPTS`            | Heap settings                         | `-Xmx1G`                              |
| `CRUISE_CONTROL_JVM_PERFORMANCE_OPTS` | GC and other JVM tuning               | G1 settings from the start script     |
| `CRUISE_CONTROL_JVM_OPTS`             | Any other JVM options                 | empty                                 |
| `JMX_PORT`                            | Port for Cruise Control's JMX metrics | not set                               |
| `CRUISE_CONTROL_JMX_OPTS`             | JMX options                           | remote JMX, no authentication, no SSL |
| `CRUISE_CONTROL_LOG4J_OPTS`           | Log4j2 configuration                  | `/cc/log4j2.properties`, console only |

The older `KAFKA_*` names still work but are deprecated.
The exception is `KAFKA_LOG4J_OPTS`, which has no effect because the image already sets `CRUISE_CONTROL_LOG4J_OPTS`.

## Run the image

### REST API

The REST API always listens on `0.0.0.0:9090`: the image's start command overrides `webserver.http.port` and `webserver.http.address`.

### Health checks

Use `GET /kafkacruisecontrol/state` as the liveness and readiness check.

- The REST API only opens once Cruise Control has connected to Kafka and found the metrics reporter's topic.
  Allow for a slow start with a startup probe in Kubernetes, or `start_period` in Compose.
- With `webserver.security.enable=true`, the checks need the credentials of a user with the `USER` or `ADMIN` role.

### Logging

The image logs to the console only.
To use your own logging configuration, put `log4j2.properties` in your config directory and set:

```sh
-e CRUISE_CONTROL_LOG4J_OPTS="-Dlog4j.configurationFile=file:/cc/config/log4j2.properties"
```

### JMX

To reach JMX from outside the container, set `CRUISE_CONTROL_JMX_OPTS` to the defaults from `kafka-cruise-control-start.sh` plus `-Dcom.sun.management.jmxremote.rmi.port=<JMX_PORT>` and `-Djava.rmi.server.hostname=<host>`, and publish the port.

## Persist state

`failed.brokers.file.path` defaults to `/cc/fileStore/failedBrokers.txt`.
Mount a volume there to keep the failed-broker list across restarts:

```sh
-v cc-filestore:/cc/fileStore
```

## Image details

- Working directory: `/cc`. Relative paths in the config are resolved from it.
- Config directory: `/cc/config`.
- State directory: `/cc/fileStore`.
- Port: `9090`.
- User: `root`.
- Java runtime: Eclipse Temurin 17.
