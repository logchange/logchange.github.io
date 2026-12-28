---
title: See which Spring Boot service cannot reach its database or API
description: Show broken connections of Spring Boot services on one Grafana graph. Your own Micrometer gauge, the Tempo service graph and hofund compared, with a setup to copy.
---

# See which Spring Boot service cannot reach its database or API

**Let every application check its own connections and report each one to Prometheus as 1 or 0.** One Grafana graph then shows which service lost which database, API or queue. You can write such a metric yourself, or add [hofund](../tools/hofund/index.md), a Spring Boot starter that does it and comes with the dashboard.

If you already collect traces with OpenTelemetry, look at the Tempo service graph first.

We make hofund, so read the comparison with that in mind.

## Why health checks are not enough

- `/actuator/health` describes one application. It does not show who else depends on the same broken database.
- Spring Boot does not export health as a Prometheus metric by default, so there is nothing to draw or to alert on until you add it.
- A probe from outside, for example Blackbox Exporter, checks whether the exporter can reach the payment API. Your `cart` service may have a different network, address or credentials.

## Ways to do it

| Way | Shows a broken connection when | What you need |
|-----|--------------------------------|---------------|
| Your own Micrometer gauge, for example [from health indicators](https://docs.spring.io/spring-boot/how-to/actuator.html#howto.actuator.map-health-indicators-to-metrics) | the check in your code fails | the same code in every service, and a dashboard |
| [Tempo service graph](https://grafana.com/docs/grafana/latest/datasources/tempo/service-graph/) | real requests fail. A service that does not answer at all is visible only if client spans have a peer attribute, such as `peer.service` | traces from the services, Tempo with its metrics generator or Grafana Alloy, and Prometheus |
| [hofund](../tools/hofund/index.md) | the check fails, also when there is no traffic | one starter next to Actuator, Prometheus and Grafana |

**Choose Tempo** when you need latency and error rates of real requests, or when your services are written in many languages. It [builds the graph from spans](https://grafana.com/docs/tempo/latest/metrics-from-traces/service_graphs/), so a connection that nobody uses at the moment is not there.

**Choose your own gauge** when you have one or two services.

**Choose hofund** when you have several Spring Boot services and want to know, also at night without traffic, what each of them can reach. It does not measure single requests, and you can use it next to tracing.

## Set it up with hofund

Add the starter. This version is for Spring Boot 4, for Spring Boot 3.3 to 3.5 see [Getting Started](../tools/hofund/getting-started.md):

```xml title="pom.xml"
<dependency>
    <groupId>dev.logchange.hofund</groupId>
    <artifactId>hofund-spring-boot-starter</artifactId>
    <version>3.1.3</version>
</dependency>
```

You also need `spring-boot-starter-actuator` and `micrometer-registry-prometheus`, and the application has to have a name:

```yaml title="application.yml"
spring:
  datasource:
    hikari:
      connection-timeout: 2000 # milliseconds, the default is 30 seconds
      validation-timeout: 1000 # has to be shorter than connection-timeout

management:
  endpoints:
    web:
      exposure:
        include: "health,prometheus"

hofund:
  info:
    application:
      name: "cart"
      version: "1.4.0"
```

!!! warning "Keep the connection timeout short"

    hofund checks connections [while Prometheus collects metrics](../tools/hofund/faq.md#when-are-connections-checked). When a database is down, the connection pool of Spring Boot waits 30 seconds by default, longer than Prometheus, which gives up after 10. You would then lose all metrics of the application instead of seeing `0`. The time of all checks together has to be shorter than `scrape_timeout`. These settings apply to the whole application, so choose values that are also good for its normal work. If you create `DataSource` beans yourself, set the timeouts on each of them.

Every `DataSource` is checked with no code. An API takes one bean:

```java
@Bean
public SimpleHofundHttpConnection paymentApi() {
    return new SimpleHofundHttpConnection("payment-api", "https://payment-api.example.com/actuator/health");
}
```

[Queues and other connections](../tools/hofund/usage.md#queue-connections) take a short function that uses the client you already have.

Prometheus now gets one line for each connection:

```text
hofund_connection{source="cart",target="payment-api",type="http",...} 1.0
hofund_connection{source="cart",target="cart_database_postgresql",type="database",...} 0.0
```

`1` means that the connection works, `0` that it is broken and `-1` that the check is turned off.

## See it on one graph

Import the [ready dashboard](../tools/hofund/usage.md#grafana-dashboard) into Grafana. It draws every application, its connections and their state. The lines appear after about five minutes:

![The cart application works, but it cannot reach the payment API, the session store and the broker](../assets/hofund-connections.png){ loading=lazy }

## Get an alert

```yaml title="Prometheus rules"
groups:
  - name: connections
    rules:
      - alert: ConnectionDown
        expr: hofund_connection == 0
        for: 2m
        annotations:
          summary: "{{ $labels.source }} cannot reach {{ $labels.target }}"
```

An application that is down reports nothing, so keep an alert on `up == 0` too.

To see who else is affected by a broken payment API:

```promql
hofund_connection{target="payment-api"} == 0
```
