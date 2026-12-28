---
description: Answers to common questions about hofund and solutions for missing metrics, connections that are down and unknown versions.
---

# hofund FAQ

## General

### How is it different from Spring Boot Actuator?

Actuator tells you whether one application is healthy. hofund tells you how applications see each other: which connections each of them has, whether they work and in which versions. It uses Actuator to publish the metrics, so you need both.

### Does it work without Spring Boot?

The ready integration is for Spring Boot. The `hofund-core` module does not depend on Spring and uses Micrometer, so you can register its metrics yourself.

### Which version should I choose?

3.x for Spring Boot 4, 2.x for Spring Boot 3.3 to 3.5. The older lines are deprecated. See the [compatibility table](index.md#versions).

### Where does the name come from?

Hofund is the sword of Heimdall, the guardian in Norse mythology who sees everything that happens in the nine worlds. You can pronounce it `ho` `fund`.

## Connections

### When are connections checked?

Each time Prometheus collects metrics, there are no checks in the background. The time of all checks adds to the time of the scrape, so keep timeouts short and make sure that `scrape_timeout` is long enough. A database adds at most 2 seconds, in versions older than 3.1.4 [much more](#all-metrics-disappear-when-a-database-is-down).

### Why is my connection down when the service works?

Check from the place where the application runs, for example from inside the container:

1. Is the address reachable from there? `localhost` in a container is the container itself.
2. Does it return a status below 400? Secured addresses often return 401 or 403, see [headers](usage.md#headers-timeouts-and-conditions).
3. Does it answer within one second? If not, increase the timeout.
4. Is the HTTPS certificate trusted by Java?

More details are in the log after you set:

```properties
logging.level.dev.logchange.hofund=DEBUG
```

### Why is my database missing?

hofund finds beans of type `DataSource`. For databases other than PostgreSQL, Oracle and H2 look for a name that ends with `_database_unknown`. The three known ones get this name too when they were not available while the application was starting. Databases without a `DataSource`, such as Redis or MongoDB, need a [custom connection](usage.md#custom-connections).

### Why does my `HofundConnection` bean do nothing?

hofund collects connections from `HofundConnectionsProvider` beans, and from beans that extend the ready HTTP and queue classes. Return your connection [from a provider](usage.md#custom-connections).

### What does the `UNKNOWN` version mean?

The checked address does not return the version in the [expected form](usage.md#required-version). `N/A` means that the version does not apply, for example for databases.

### Why is the detected version old after a deployment?

The `detected_version` label is read once, when the application that checks starts. After the other service is upgraded, the label changes with the next restart of the checking application. For current versions use `hofund_info` of the other service.

## Problems at startup

### Required a bean of type HofundWebServerInfoProvider

hofund older than 3.1.3 stops the application when there is no embedded Tomcat. With Spring Boot 4 update hofund. With Spring Boot 2 and 3 there is no fixed version, so exclude this part. Other metrics work without it:

```yaml title="application.yml"
spring:
  autoconfigure:
    exclude: dev.logchange.hofund.web.springboot.autoconfigure.HofundWebServerInfoAutoConfiguration
```

### URL cannot end with '/prometheus'

An application that checks the metrics address of another one would start its checks, and that one the next ones. Use a health address, for example `/actuator/health`. For HTTP connections this message is only a warning in the log, and the connection is missing in metrics.

### Connection target id must be unique

Two connections have the same target. Give them different names, or different descriptions for databases and queues. The message `Application name must be unique` means that a target is called the same as the application.

## Metrics

### I do not see any hofund metrics

1. Is `prometheus` in `management.endpoints.web.exposure.include`?
2. Is `micrometer-registry-prometheus` among the dependencies?
3. Is `hofund.enabled` or the export of Prometheus metrics turned off, for example in tests?

### All metrics disappear when a database is down

hofund older than 3.1.4 waits for a broken database as long as the connection pool does, in HikariCP 30 seconds by default. Prometheus gives up after 10, so you lose all metrics of the application instead of seeing `0`. With Spring Boot 4 update hofund. With Spring Boot 2 and 3 there is no fixed version, so make the timeouts of the pool shorter:

```yaml title="application.yml"
spring:
  datasource:
    hikari:
      connection-timeout: 2000 # milliseconds, the default is 30 seconds
      validation-timeout: 1000 # has to be shorter than connection-timeout
```

These settings apply to the whole application, so choose values that are also good for its normal work. If you create `DataSource` beans yourself, set the timeouts on each of them.

If it still happens, all checks together take longer than `scrape_timeout`, which is 10 seconds by default. The times of all broken connections add up, so increase `scrape_timeout`. It cannot be longer than `scrape_interval`.

### Grafana shows applications without lines

Wait about five minutes after Prometheus collects the first metrics. The dashboard calculates averages in steps of five minutes. A connection that is not checked never has a line.

### Grafana shows an empty graph

Check in Prometheus whether `hofund_node` and `hofund_edge` return data, because the graph is built from them. If they do not, Prometheus is not collecting metrics from the application.

### Why is the application name in lowercase?

hofund changes it, so that a connection to `cart` always matches the application `Cart` on the graph.

---

Did not find an answer? [Open an issue](https://github.com/logchange/hofund/issues).
