---
description: Properties, metrics, labels, environment variables and Java API of hofund.
---

# hofund Reference

Everything here applies to hofund 3.1.3. For explanations and examples see the [Usage Guide](usage.md).

## Properties

| Property | Default | Description |
|----------|---------|-------------|
| `hofund.enabled` | `true` | Turns off all metrics of hofund |
| `hofund.connections-tabel` | `true` | Creates the `HofundConnectionsTable` bean. The name of the property really is spelled this way |
| `hofund.info.application.name` | | Name of the application, changed to lowercase |
| `hofund.info.application.version` | | Version of the application |
| `hofund.info.application.type` | `app` | Type shown on the graph |
| `hofund.info.application.icon` | `docker` | [Grafana icon](https://developers.grafana.com/ui/latest/index.html?path=/story/iconography-icon--icons-overview) shown on the graph |

These values come from `git.properties` if you use the [git-commit-id plugin](getting-started.md#optional-show-the-commit). Set them only to override:

| Property | Description |
|----------|-------------|
| `hofund.git-info.commit.id-abbrev` | Short commit hash |
| `hofund.git-info.dirty` | `true` when there were uncommitted changes |
| `hofund.git-info.branch` | Branch |
| `hofund.git-info.build.host` | Machine where the application was built |
| `hofund.git-info.build.time` | Build time |

## Metrics

| Metric | Value | Description |
|--------|-------|-------------|
| `hofund_info` | always `1` | Name and version of the application |
| `hofund_connection` | `1` up, `0` down, `-1` not checked | State of one connection |
| `hofund_git_info` | always `1` | Commit, branch and build |
| `hofund_java_info` | always `1` | Java version and vendor |
| `hofund_os_info` | always `1` | Operating system |
| `hofund_webserver_info` | always `1` | Name and version of the web server. Available with embedded Tomcat or with your own [`HofundWebServerInfoProvider`](#hofundwebserverinfoprovider) bean |
| `hofund_node`, `hofund_edge` | always `1` | Nodes and lines for the Grafana graph |

### Labels of `hofund_connection`

| Label | Description | Example |
|-------|-------------|---------|
| `source` | Application that checks | `cart` |
| `target` | For HTTP the name of the connection. For databases and queues also the type and description | `payment-api`, `cart_database_postgresql`, `broker_queue` |
| `type` | `http`, `database`, `queue` or `ftp` | `http` |
| `detected_version` | Version of the other service, read when the application starts | `1.0.4`, `UNKNOWN`, `N/A` |
| `required_version` | Version you asked for | `1.0.1`, `N/A` |
| `id` | Identifier of the line on the graph | `cart-payment-api_http` |

### Example

```text
hofund_info{application_name="cart",application_version="1.4.0",id="cart"} 1
hofund_connection{detected_version="N/A",id="cart-broker_queue",required_version="N/A",source="cart",target="broker_queue",type="queue"} 0.0
hofund_connection{detected_version="N/A",id="cart-cart_database_postgresql",required_version="N/A",source="cart",target="cart_database_postgresql",type="database"} 1.0
hofund_connection{detected_version="N/A",id="cart-legacy-api_http",required_version="N/A",source="cart",target="legacy-api",type="http"} -1.0
hofund_git_info{branch="main",build_host="ci-runner",build_time="2026-12-27T12:00:00+0000",commit_id="abc123f",dirty="false"} 1
```

## Environment variables

`HOFUND_CONNECTION_<TARGET>_DISABLED` set to `true` or `1` turns off the check of an HTTP or queue connection.

`<TARGET>` is the name of the connection in uppercase, with `-` changed to `_` and other special characters removed:

| Connection | Variable |
|------------|----------|
| `payment-api` | `HOFUND_CONNECTION_PAYMENT_API_DISABLED` |
| `user.service` | `HOFUND_CONNECTION_USERSERVICE_DISABLED` |

hofund writes the name of the variable for each connection to the log at startup.

## Java API

Classes for connections are in `dev.logchange.hofund.connection`. hofund finds beans of these types:

| Type | Use it for |
|------|------------|
| `SimpleHofundHttpConnection`, `AbstractHofundBasicHttpConnection` | HTTP services |
| `SimpleHofundQueueConnection`, `AbstractHofundBasicQueueConnection` | Message brokers |
| `HofundConnectionsProvider` | Everything else, returns a list of `HofundConnection` |

All `DataSource` beans are found as well.

### `SimpleHofundHttpConnection`

```java
SimpleHofundHttpConnection(String target, String url)
SimpleHofundHttpConnection(String target, String url, RequestMethod requestMethod)
SimpleHofundHttpConnection(String target, String url, CheckingStatus checkingStatus)
SimpleHofundHttpConnection(String target, String url, CheckingStatus checkingStatus, RequestMethod requestMethod)

SimpleHofundHttpConnection withRequiredVersion(String requiredVersion)
```

Each constructor also has a version with an `icon` as the last argument.

### `AbstractHofundBasicHttpConnection`

| Method | Default | Description |
|--------|---------|-------------|
| `getTarget()` | required | Name of the connection |
| `getUrl()` | required | Address to check, cannot end with `/prometheus` |
| `getRequestMethod()` | `GET` | HTTP method |
| `getRequestHeaders()` | none | Headers, created with `RequestHeader.of(name, value)` |
| `getConnectTimeout()` | `1000` | Time to connect in milliseconds |
| `getReadTimeout()` | `1000` | Time to wait for data in milliseconds |
| `getCheckingStatus()` | `ACTIVE` | `INACTIVE` turns the check off |
| `getRequiredVersion()` | none | Required version of the other service |
| `getDescription()` | none | Additional text on the graph |
| `getIcon()` | `share-alt` | Grafana icon |

### `SimpleHofundQueueConnection`

```java
SimpleHofundQueueConnection(String target, String url, QueueProbe probe)
SimpleHofundQueueConnection(String target, String url, QueueProbe probe, String description)
SimpleHofundQueueConnection(String target, String url, QueueProbe probe, CheckingStatus checkingStatus)
```

`QueueProbe` is a function without arguments and result. When it throws an exception, the connection is down. `AbstractHofundBasicQueueConnection` has the same methods to override as the HTTP class, apart from the ones that concern requests and versions, and `probe()`.

### `HofundConnection`

```java
HofundConnection(String target, String url, Type type, AtomicReference<ConnectionFunction> fun, String description)
```

`Type` is `HTTP`, `DATABASE`, `QUEUE` or `FTP`. `ConnectionFunction` returns one of:

```java
HofundConnectionResult.db(Status.UP)
HofundConnectionResult.queue(Status.DOWN)
HofundConnectionResult.http(Status.UP, "1.2.3")
HofundConnectionResult.http(Status.DOWN, HofundConnectionResult.UNKNOWN)
```

### `HofundConnectionsTable`

A ready bean. `print()` checks all connections and returns them as a text table. It also logs an error for each service older than required.

### `HofundWebServerInfoProvider`

Return the name and version of a web server other than embedded Tomcat. The classes are in `dev.logchange.hofund.web`:

```java
@Bean
public HofundWebServerInfoProvider webServerInfo() {
    return () -> HofundWebServerInfo.create("Jetty", "12.1.0");
}
```

## Resource filtering

`spring-boot-starter-parent` replaces `@project.version@` in `application.yml` by itself. Without this parent add:

```xml title="pom.xml"
<build>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>true</filtering>
        </resource>
    </resources>
</build>
```

and use `${project.version}` in `application.yml`.

## Auto-configuration classes

If you need to exclude only a part of hofund, for example with `spring.autoconfigure.exclude`:

`HofundInfoAutoConfiguration`, `HofundGitInfoAutoConfiguration`, `HofundConnectionAutoConfiguration`, `ConnectionTabelAutoConfigure`, `HofundGraphAutoConfiguration`, `HofundJavaInfoAutoConfiguration`, `HofundOsInfoAutoConfiguration`, `HofundWebServerInfoAutoConfiguration`.
