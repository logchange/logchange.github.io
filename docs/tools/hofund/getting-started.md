---
description: Add hofund to a Spring Boot application, expose metrics to Prometheus and check the first connection.
---

# Getting Started with hofund

At the end of this page your application will report its version and the state of its connections at `/actuator/prometheus`.

## 1. Add dependencies

=== "Spring Boot 4"

    ```xml title="pom.xml"
    <dependency>
        <groupId>dev.logchange.hofund</groupId>
        <artifactId>hofund-spring-boot-starter</artifactId>
        <version>3.1.5</version>
    </dependency>
    ```

=== "Spring Boot 3.3 to 3.5"

    ```xml title="pom.xml"
    <dependency>
        <groupId>dev.logchange.hofund</groupId>
        <artifactId>hofund-spring-boot-starter</artifactId>
        <version>2.10.4</version>
    </dependency>
    ```

    The 2.x line is deprecated. Move to 3.x together with Spring Boot 4.

    !!! warning "Applications without embedded Tomcat"

        With Jetty, WebFlux or no web server at all, hofund 2.x stops the application at startup. [Turn off one class](faq.md#required-a-bean-of-type-hofundwebserverinfoprovider) and everything else works.

    !!! warning "Applications with a database"

        When a database is down, hofund 2.x waits so long that Prometheus gives up and you lose all metrics of the application. [Make the timeouts of the connection pool shorter](faq.md#all-metrics-disappear-when-a-database-is-down).

hofund needs Actuator and the Prometheus registry. If you do not have them yet:

```xml title="pom.xml"
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

## 2. Name the application

```yaml title="application.yml"
management:
  endpoints:
    web:
      exposure:
        include: "health,prometheus"

hofund:
  info:
    application:
      name: "@project.name@"
      version: "@project.version@"
```

Maven replaces the `@...@` values during the build if your project uses `spring-boot-starter-parent`. Otherwise turn on [resource filtering](reference.md#resource-filtering) or enter the values yourself.

## 3. Check a connection

Databases need no code, hofund checks every `DataSource` in the application. For an HTTP service add a bean:

```java
import dev.logchange.hofund.connection.SimpleHofundHttpConnection;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ConnectionsConfiguration {

    @Bean
    public SimpleHofundHttpConnection paymentApi() {
        return new SimpleHofundHttpConnection("payment-api", "https://payment-api.example.com/actuator/health");
    }
}
```

## 4. Look at the result

Start the application and open `http://localhost:8080/actuator/prometheus`:

```text
hofund_info{application_name="cart",application_version="1.4.0",id="cart"} 1
hofund_connection{detected_version="UNKNOWN",id="cart-payment-api_http",required_version="N/A",source="cart",target="payment-api",type="http"} 1.0
```

`1` means that the connection works, `0` that it is broken, `-1` that it is not checked.

## 5. Draw the map

Download [hofund-dashboard.json](hofund-dashboard.json){ download }, open **Dashboards > New > Import** in Grafana, upload the file and choose your Prometheus data source. Every application with hofund adds its own part of the graph, so the picture gets better with each one. Lines and colors appear after about five minutes, because the dashboard shows averages.

## Optional: show the commit

This plugin adds the branch, commit and build time to the `hofund_git_info` metric. It is useful on test environments, where versions change all the time:

```xml title="pom.xml"
<plugin>
    <groupId>io.github.git-commit-id</groupId>
    <artifactId>git-commit-id-maven-plugin</artifactId>
    <version>10.1.1</version>
    <executions>
        <execution>
            <id>get-the-git-infos</id>
            <goals>
                <goal>revision</goal>
            </goals>
            <phase>initialize</phase>
        </execution>
    </executions>
    <configuration>
        <generateGitPropertiesFile>true</generateGitPropertiesFile>
        <failOnNoGitDirectory>false</failOnNoGitDirectory>
        <injectAllReactorProjects>true</injectAllReactorProjects>
    </configuration>
</plugin>
```

## What next

- [Check queues, secured APIs and other services](usage.md)
- [Print a table of connections at startup](usage.md#connection-table)
- [Set up alerts](usage.md#alerts)
