---
description: Check HTTP services, databases, queues and custom connections with hofund, print them at startup, draw them in Grafana and set up alerts.
---

# hofund Usage Guide

This page assumes that hofund is [already in your application](getting-started.md).

## HTTP connections

The shortest version needs a name and a URL:

```java
@Bean
public SimpleHofundHttpConnection paymentApi() {
    return new SimpleHofundHttpConnection("payment-api", "https://payment-api.example.com/actuator/health");
}
```

A response with a status from 100 to 399 means that the connection works. hofund waits at most one second to connect and one second for data.

You can pass a different method or turn the check off:

```java
new SimpleHofundHttpConnection("legacy-api", "https://legacy.example.com/ping", RequestMethod.POST);
new SimpleHofundHttpConnection("legacy-api", "https://legacy.example.com/ping", CheckingStatus.INACTIVE);
```

### Headers, timeouts and conditions

For more control extend `AbstractHofundBasicHttpConnection`:

```java
@Component
public class PaymentConnection extends AbstractHofundBasicHttpConnection {

    @Value("${payment.url}")
    private String url;

    @Value("${payment.token}")
    private String token;

    @Value("${payment.enabled:true}")
    private boolean enabled;

    @Override
    protected String getTarget() {
        return "payment-api";
    }

    @Override
    protected String getUrl() {
        return url + "/actuator/health";
    }

    @Override
    protected List<RequestHeader> getRequestHeaders() {
        return List.of(RequestHeader.of("Authorization", "Bearer " + token));
    }

    @Override
    protected int getReadTimeout() {
        return 2000;
    }

    @Override
    protected CheckingStatus getCheckingStatus() {
        return enabled ? CheckingStatus.ACTIVE : CheckingStatus.INACTIVE;
    }
}
```

Send secrets in headers, not in the URL, because the URL is written to logs.

### Required version

Tell hofund which version of the other service you need:

```java
return new SimpleHofundHttpConnection("catalog-api", "https://catalog.example.com/actuator/info")
        .withRequiredVersion("1.0.1");
```

The checked address has to return the version in this form, without spaces and line breaks, otherwise it is `UNKNOWN`:

```json
{"application":{"name":"catalog-api","version":"1.0.4"}}
```

If the other service is a Spring Boot application, this configuration is enough:

```yaml title="application.yml of catalog-api"
management:
  endpoints:
    web:
      exposure:
        include: "health,info,prometheus"
  info:
    env:
      enabled: true

info:
  application:
    name: "@project.name@"
    version: "@project.version@"
```

Both versions are visible in the metric. If the detected one is too low, the [connection table](#connection-table) also logs an error.

## Database connections

Every `DataSource` in the application is checked automatically, also when there are several of them. PostgreSQL, Oracle and H2 are recognized and named, for example `cart_database_postgresql`. Others are checked with `SELECT 1` and get a name that ends with `_database_unknown`. [Read more](faq.md#why-is-my-database-missing) if you see this name for a known database.

*Since 3.1.4.* A check of a database takes at most 2 seconds. If during this time the database does not answer, or the connection pool has no free connection, the metric shows `0`.

## Queue connections

*Since 3.1.0.* hofund does not depend on any messaging client. You give it a function that connects to the broker: if it returns, the connection works, if it throws, it does not.

```java
@Bean
public SimpleHofundQueueConnection broker(ConnectionFactory probeConnectionFactory) {
    return new SimpleHofundQueueConnection("broker", "amqp://broker.example.com:5672", () -> {
        try (Connection connection = probeConnectionFactory.createConnection()) {
            connection.start();
        }
    });
}
```

- Use a separate connection factory without caching or pooling. A cached connection can report that everything is fine long after the broker went down.
- Keep the timeout short, because the function runs when Prometheus collects metrics.
- Never create a consumer on a real queue, it could take a real message.

## Custom connections

For everything else create a `HofundConnectionsProvider` and build the connections yourself. A single `HofundConnection` bean is not enough, hofund reads only providers.

```java
@Component
public class RedisConnectionsProvider implements HofundConnectionsProvider {

    private final RedisConnectionFactory redis;

    public RedisConnectionsProvider(RedisConnectionFactory redis) {
        this.redis = redis;
    }

    @Override
    public List<HofundConnection> getConnections() {
        return List.of(new HofundConnection(
                "sessions",
                "redis://redis.example.com:6379",
                Type.DATABASE,
                new AtomicReference<>(this::check),
                "redis"
        ));
    }

    private HofundConnectionResult check() {
        try (RedisConnection connection = redis.getConnection()) {
            connection.ping();
            return HofundConnectionResult.db(Status.UP);
        } catch (Exception e) {
            return HofundConnectionResult.db(Status.DOWN);
        }
    }
}
```

The same way works for connections known only at startup, for example read from service discovery.

Names have to be unique: the application does not start if two connections have the same target, or if a target has the same name as the application.

## Turn off a check

Set a variable for the connection and restart the application:

```bash
HOFUND_CONNECTION_PAYMENT_API_DISABLED=true
```

The exact name for each connection is in the startup log. The metric then has the value `-1`, so alerts for broken connections stay quiet. It works for HTTP and queue connections.

To turn off all metrics, for example in tests, set `hofund.enabled=false`.

## Connection table

Print the state of all connections when the application starts:

```java
@Configuration
public class PrintConnectionsTable {

    private static final Logger log = LoggerFactory.getLogger(PrintConnectionsTable.class);

    @Bean
    public CommandLineRunner printHofundTable(HofundConnectionsTable table) {
        return args -> log.info("\n{}", table.print());
    }
}
```

```text
+----------+-------------+----------+--------------------------------------------------+---------+------------------+
| TYPE     | NAME        | STATUS   | URL                                              | VERSION | REQUIRED VERSION |
+----------+-------------+----------+--------------------------------------------------+---------+------------------+
| QUEUE    | broker      | DOWN     | amqp://broker.example.com:5672                   | N/A     | N/A              |
| HTTP     | catalog-api | UP       | https://catalog.example.com/actuator/info        | 1.0.0   | 1.0.1            |
| HTTP     | legacy-api  | INACTIVE | https://legacy.example.com/ping                  | N/A     | N/A              |
| DATABASE | cart        | UP       | jdbc:postgresql://db.example.com:5432/cart       | N/A     | N/A              |
+----------+-------------+----------+--------------------------------------------------+---------+------------------+
```

It saves time after a deployment to a new environment: a wrong address or a closed firewall is visible in the first lines of the log.

## Grafana dashboard

Download [hofund-dashboard.json](hofund-dashboard.json){ download } and upload it in **Dashboards > New > Import**. Grafana asks for your Prometheus data source. On the graph:

- a **green** node works, a **red** one does not respond, a **blue** one is not monitored by hofund, for example a database or an external service
- the upper number in a node is its current state, the lower one is the share of the last week when it was up
- a line shows the current state of a connection and the share of the last day when it was up

## Alerts

```yaml title="Prometheus rules"
groups:
  - name: hofund
    rules:
      - alert: ConnectionDown
        expr: hofund_connection == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.source }} cannot reach {{ $labels.target }}"
```

Other useful queries:

```promql
# versions running now
count by (application_name, application_version) (hofund_info)

# who depends on payment-api
hofund_connection{target="payment-api"}

# availability of each connection during the last day, without disabled checks
avg_over_time((hofund_connection >= 0)[1d:1m])
```
