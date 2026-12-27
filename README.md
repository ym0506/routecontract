# RouteContract

[![CI](https://github.com/ym0506/routecontract/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ym0506/routecontract/actions/workflows/ci.yml?query=branch%3Amain)
[![Maven Central 0.1.4](https://img.shields.io/badge/Maven_Central-0.1.4-277DA1)](https://central.sonatype.com/artifact/io.github.ym0506.routecontract/routecontract-shardingsphere-5.5/0.1.4)
[![Apache License 2.0](https://img.shields.io/badge/license-Apache_2.0-182C38)](LICENSE)

[한국어](README.ko.md)

RouteContract is a Java library that checks, in a test, how many times SQL was executed and on which databases. You add it to the integration tests of a project that uses [Apache ShardingSphere-JDBC](https://github.com/apache/shardingsphere).

ShardingSphere-JDBC spreads data across several databases and picks the ones each SQL statement runs on. After you change a query or a sharding rule, a lookup that used to read one database can start reading two. It still returns the same rows, so a test that only checks the result keeps passing. With RouteContract you write down how many times the SQL should run and on which databases, and the test fails when the actual execution differs.

It supports synchronous `PreparedStatement` calls on Java 17 and 21 with ShardingSphere-JDBC 5.5.3. Batch execution is not supported.

<a id="smallest-usage-example"></a>
<a id="가장-작은-사용-예"></a>

## Usage

Wrap the code you want to check in `RouteContract.capture` inside an existing integration test.

```java
import io.github.ym0506.routecontract.RouteAssertions;
import io.github.ym0506.routecontract.RouteContract;
import io.github.ym0506.routecontract.RouteSnapshot;

import static org.junit.jupiter.api.Assertions.assertEquals;

RouteSnapshot snapshot = RouteContract.capture("orders.find-by-user-id", () -> {
    Order actual = orderRepository.findByUserId(3L);
    assertEquals(201L, actual.id()); // Keep the business-result assertion.
});

RouteAssertions.assertThat(snapshot)
        .hasCompleteCapture()
        .hasNoReportedExecutionFailures()
        .hasExactlyObservedPhysicalAttempts(1)
        .observesExactlyDataSourceNames("ds_1");
```

Replace `Order` and `orderRepository` with the type and repository in your own test. The expected result, the number of executions and the data source name depend on your test data and sharding rules.

The number of executions is the count of physical JDBC execution attempts reported by ShardingSphere's `SQLExecutionHook`. One SQL call in your code counts as 2 if ShardingSphere runs it once on each of two databases. It is not a count of the tables that were read or a full routing plan, and it does not tell you whether a transaction was committed.

<a id="see-it-work"></a>

## A query that returns the same row but runs twice

The example in this repository looks up the paid orders of user 3. Changing the condition from `=` to `BETWEEN` returns the same order, but under the sharding rules of this example the `BETWEEN` query reads both databases.

| Condition | Order returned | Executions | Data sources used |
|---|---|---:|---:|
| `user_id = ?` (value 3) | order 201, user 3, `PAID` | 1 | 1 |
| `user_id BETWEEN ? AND ?` (values 3, 3) | order 201, user 3, `PAID` | 2 | 2 |

The test in this example allows one execution and one data source. With `BETWEEN` it fails, and the report file (`build/routecontract/review.md`) shows `POLICY_VIOLATION` with too many executions (`RCM201`) and too many data sources (`RCM202`). If you meant to make the change, set a new expectation. If not, fix the query or the configuration. A higher count does not by itself mean the query got slower.

Sometimes the number of executions stays the same and only the database changes. In [a reproduction, on MySQL, of a ShardingSphere bug that someone else reported](experiments/shadow-insert-select/README.md), a row inserted with `INSERT ... SELECT` was stored in the `shadow` data source when it should have gone to `primary`. The affected-row count and the number of executions were both 1, so a test that checks only those two passes. A test that also checks the data source name fails.

You can read an [example report](docs/evidence/ci-review-report-example.md) and the [queries in the example](examples/first-project/src/test/java/io/github/ym0506/routecontract/examples/firstproject/OrderRepository.java) without installing anything.

<a id="install-013"></a>
<a id="install-014"></a>

## Install

Gradle (Groovy or Kotlin DSL)

```kotlin
repositories { mavenCentral() }

dependencies {
    testImplementation("io.github.ym0506.routecontract:routecontract-shardingsphere-5.5:0.1.4")
}
```

Maven

```xml
<dependency>
  <groupId>io.github.ym0506.routecontract</groupId>
  <artifactId>routecontract-shardingsphere-5.5</artifactId>
  <version>0.1.4</version>
  <scope>test</scope>
</dependency>
```

Keep your existing ShardingSphere and data source configuration. Every ShardingSphere module used by the tests must be 5.5.3, and RouteContract does not align the versions for you.

<a id="other-shardingsphere-versions"></a>

### ShardingSphere 5.4.1 to 5.5.2

ShardingSphere 5.5.3 moved a class that `SQLExecutionHook` uses, so one JAR cannot support both 5.5.3 and earlier releases. `routecontract-shardingsphere-5.4.1-5.5.2` is the same library built for 5.4.1, 5.5.0, 5.5.1 and 5.5.2. It is on `main` but not on Maven Central yet.

To try it, clone this repository and publish the artifact to your local Maven repository. Then add `mavenLocal()` and a test dependency on `io.github.ym0506.routecontract:routecontract-shardingsphere-5.4.1-5.5.2` at the project version on `main`.

```bash
./gradlew :routecontract-shardingsphere-5.4.1-5.5.2:publishToMavenLocal
```

On `main`, each of the two artifacts checks the version of `shardingsphere-infra-executor` and `shardingsphere-infra-spi` before the first capture. If you picked the wrong artifact, the error names the other one. The error in 0.1.4 only says that it supports 5.5.3.

Two of these ShardingSphere releases have a dependency problem of their own:

- 5.5.0 declares `shardingsphere-test-util`, which is not published, in compile scope. Exclude `org.apache.shardingsphere:shardingsphere-test-util`.
- With Gradle, 5.4.1 gets `org.yaml:snakeyaml` 2.0 through Calcite and fails in `Representer()`. Pin `org.yaml:snakeyaml:1.33`, the version 5.4.1 manages.

`./gradlew :mysql-5.4.1-5.5.2-example:check` runs the same six MySQL tests once on each of the four versions, with MySQL 8.4.11. The regression corpus and the comparison with datasource-proxy run on 5.5.3 only.

<a id="quick-start"></a>

## Run the example

You need Java 17 or 21, Maven 3.9.x and a running Docker engine. The first run downloads the dependencies and the MySQL image.

```bash
git clone https://github.com/ym0506/routecontract.git
cd routecontract/examples/first-project
mvn -B test
```

The test passes and `build/routecontract/review.md` says `MATCH`. Now run it with the `BETWEEN` query.

```bash
mvn -B test -Droutecontract.query=range
```

This time the test should fail. The same file now shows `RCM201` and `RCM202`, and it is rewritten on every run. If it fails because of a download, a compile error or Docker, that is not the failure this example is meant to show.

The [first project guide](docs/first-project.md) has the Gradle commands and the steps for your own test. If you fork the repository, you can also [run the example on GitHub Actions](docs/first-project.md#try-in-your-browser) without installing anything.

<a id="approved-manifests-and-structural-manifest-diffs"></a>
<a id="review-a-baseline-then-check-it-in-ci"></a>

## Compare with an approved record

You can also save the execution as a JSON file and compare later runs with it. Someone reviews the file from the current run (`candidate`) and approves it as the `baseline`, and CI checks each run against that baseline. A candidate never becomes the baseline on its own, and you still write the maximum number of executions and data sources in code. See the [API reference](docs/reference-guide.md#approved-manifests-and-structural-manifest-diffs) and the [CI report guide](docs/ci-review-report.md).

## Supported scope

- ShardingSphere-Proxy, batch and reactive execution, async work started by the application, and SQL Federation are not supported.
- A check does not pass if no SQL execution was recorded, if the hook reported a failure, or if the calling thread is interrupted when the capture ends.
- [Installing and running 0.1.4](docs/evidence/release-0.1.4-central.md) was checked in this repository with MySQL 8.4.11. I don't know yet of an outside project that uses it in its tests.
- The project is maintained. Support for ShardingSphere 5.5.4 is planned once it is released, and 5.4.1 to 5.5.2 will be in the next release.

RouteContract does not store the SQL text, bind values, connection settings or exception messages. The JSON record keeps the operation name, data source aliases, the Java type names of the parameters and a hash of the SQL, and a failed assertion can print the real data source names. A common SQL statement can be guessed from its hash, so read [SECURITY.md](SECURITY.md) before you share any of this. The full list of limits is in the [reference guide](docs/reference-guide.md#v01-support-boundary).

## Documentation

- [First project guide](docs/first-project.md): how to add it to your own test
- [Reference guide](docs/reference-guide.md): the API and how records are compared
- [Design decisions](docs/design-decisions.md), [architecture](docs/architecture.md)
- [Three experiments with code from public projects](docs/application-evaluations.md)
- [Comparison with other tools](docs/competitive-analysis.md)
- [Source](routecontract-shardingsphere-5.5/src/main/java/io/github/ym0506/routecontract), [tests](routecontract-shardingsphere-5.5/src/test)
- [Roadmap](docs/product-roadmap.md), [all documents](docs/start-here.md)

## Feedback and bugs

If you use ShardingSphere-JDBC, please tell me [which version you use and how you check changes to SQL or configuration](https://github.com/ym0506/routecontract/issues/new?template=stable-feedback.yml). You don't need to have installed RouteContract. For a bug, open an [issue](https://github.com/ym0506/routecontract/issues/new/choose) with code that reproduces it on made-up data. Please keep SQL text, bind values, connection details and full logs out of public issues. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to send a change.

## License

[Apache License 2.0](LICENSE). See also the [third-party notices](THIRD_PARTY.md), the [prior-work disclosure](docs/ORIGIN_AND_PRIOR_WORK.md) and the [AI-assistance disclosure](AI_ASSISTANCE.md).

RouteContract is not an official project of the Apache Software Foundation. Apache and Apache ShardingSphere are trademarks of the Apache Software Foundation.
