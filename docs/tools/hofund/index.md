---
title: hofund, a live map of Spring Boot services and their connections
description: Live map of your Spring Boot system. Each application reports its version and the state of its databases, APIs and queues to Prometheus and Grafana.
---

# 🗡️ hofund

**A live map of your system: what is running, in which version, and what it cannot reach.**

<p>
  <a href="https://github.com/logchange/hofund"><img src="https://img.shields.io/github/stars/logchange/hofund" alt="GitHub stars"/></a>
  <a href="https://central.sonatype.com/artifact/dev.logchange.hofund/hofund-spring-boot-starter"><img src="https://img.shields.io/maven-central/v/dev.logchange.hofund/hofund-spring-boot-starter" alt="Maven Central"/></a>
</p>

![Graph of applications and connections in Grafana](https://raw.githubusercontent.com/logchange/hofund/refs/heads/master/hofund.gif){ loading=lazy }

[Add it to your application](getting-started.md){ .md-button .md-button--primary }

## The question it answers

An application returns errors at night. Its own health check says `UP`. Is it the database, the payment API or the broker, and who else depends on it?

With hofund every application checks its own connections and reports them as metrics. You look at one graph and see the red line:

![The cart application works, but it cannot reach the payment API, the session store and the broker](../../assets/hofund-connections.png){ loading=lazy }

Checking an API takes one bean:

```java
@Bean
public SimpleHofundHttpConnection paymentApi() {
    return new SimpleHofundHttpConnection("payment-api", "https://payment-api.example.com/actuator/health");
}
```

And this is what Prometheus gets:

```text
hofund_info{application_name="cart",application_version="1.4.0",id="cart"} 1
hofund_connection{source="cart",target="payment-api",type="http",...} 1.0
hofund_connection{source="cart",target="cart_database_postgresql",type="database",...} 0.0
```

Databases are found automatically, with no code at all.

## What you get

- **The architecture diagram is never out of date.** The ready [Grafana dashboard](usage.md#grafana-dashboard) draws it from what applications really connect to.
- **You see versions, not only health.** It shows which version runs where, from which commit it was built, and whether it needs a newer version of its neighbour.
- **No new infrastructure.** It uses Spring Boot Actuator, Prometheus and Grafana, which you probably already have.
- **No client libraries forced on you.** HTTP checks are built in. For queues you give a short function that uses the client you already have.
- **Easy to silence.** One environment variable turns off a single check, without a new build.

## Is it for you?

| Choose hofund when | Choose something else when |
|--------------------|----------------------------|
| you run several Spring Boot applications that depend on each other | you have a single application, Actuator health is enough |
| you use Prometheus, or plan to | your monitoring does not read Prometheus metrics |
| you want to know which connection is broken | you need traces of single requests, use OpenTelemetry |

[See how hofund compares](../../guides/spring-boot-connection-monitoring.md) with your own metric and the Tempo service graph.

## Versions

| hofund | Spring Boot | Java |
|--------|-------------|------|
| **3.x** | 4.0 and newer | 17 |
| 2.x, deprecated | 3.3 to 3.5 | 17 |
| 1.x, deprecated | 2.2 to 3.2 | 8 |

## Next step

[Getting Started](getting-started.md) takes you to the first metric. Then see the [Usage Guide](usage.md), the [Reference](reference.md) and the [FAQ](faq.md). The [changelog](https://github.com/logchange/hofund/blob/master/CHANGELOG.md) is written with [logchange](../logchange/index.md).
