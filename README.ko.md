# RouteContract

[![CI](https://github.com/ym0506/routecontract/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ym0506/routecontract/actions/workflows/ci.yml?query=branch%3Amain)
[![Maven Central 0.1.4](https://img.shields.io/badge/Maven_Central-0.1.4-277DA1)](https://central.sonatype.com/artifact/io.github.ym0506.routecontract/routecontract-shardingsphere-5.5/0.1.4)
[![Apache License 2.0](https://img.shields.io/badge/license-Apache_2.0-182C38)](LICENSE)

[English](README.md)

테스트에서 SQL이 몇 번, 어느 DB에서 실행됐는지 확인하는 Java 라이브러리입니다. ShardingSphere-JDBC를 쓰는 프로젝트의 통합 테스트에 붙여 씁니다.

ShardingSphere-JDBC는 데이터를 여러 DB에 나눠 저장하고, SQL마다 실행할 DB를 고릅니다. 그래서 쿼리나 샤딩 설정을 바꾸면 DB 한 곳만 읽던 조회가 두 곳을 읽게 되기도 합니다. 나오는 결과는 같아서 결과만 확인하는 테스트는 그대로 통과합니다. SQL이 몇 번, 어느 DB에서 실행돼야 하는지 RouteContract로 테스트에 적어 두면, 실제 실행이 그와 다를 때 테스트가 실패합니다.

Java 17과 21, ShardingSphere-JDBC 5.5.3에서 동기식 `PreparedStatement` 실행을 지원합니다. 배치 실행은 지원하지 않습니다.

<a id="가장-작은-사용-예"></a>

## 사용 예

기존 통합 테스트에서 확인할 코드를 `RouteContract.capture`로 감쌉니다.

```java
import io.github.ym0506.routecontract.RouteAssertions;
import io.github.ym0506.routecontract.RouteContract;
import io.github.ym0506.routecontract.RouteSnapshot;

import static org.junit.jupiter.api.Assertions.assertEquals;

RouteSnapshot snapshot = RouteContract.capture("orders.find-by-user-id", () -> {
    Order actual = orderRepository.findByUserId(3L);
    assertEquals(201L, actual.id()); // 기존 반환값 검사를 유지합니다.
});

RouteAssertions.assertThat(snapshot)
        .hasCompleteCapture()
        .hasNoReportedExecutionFailures()
        .hasExactlyObservedPhysicalAttempts(1)
        .observesExactlyDataSourceNames("ds_1");
```

`Order`와 `orderRepository`는 자기 테스트에 있는 타입과 조회 객체로 바꿉니다. 예상 결과와 실행 횟수, 데이터 소스 이름은 테스트 데이터와 샤딩 설정을 보고 정합니다.

실행 횟수는 ShardingSphere의 `SQLExecutionHook`이 알려 준 물리 JDBC 실행 시도를 센 값입니다. 앱에서 SQL을 한 번 호출해도 ShardingSphere가 DB 두 곳에서 한 번씩 실행하면 2가 됩니다. 이 값만으로는 읽은 테이블 수나 전체 라우팅 계획(SQL마다 어느 DB에서 실행할지 정한 내용), 트랜잭션이 커밋됐는지를 알 수 없습니다.

## 결과는 같고 실행만 달라지는 조회

저장소에 있는 예제는 사용자 3의 결제 완료 주문을 조회합니다. 조건을 `=`에서 `BETWEEN`으로 바꿔도 같은 주문이 나오지만, 이 예제의 샤딩 규칙에서는 `BETWEEN`으로 조회하면 DB 두 곳을 모두 읽습니다.

| 조건 | 조회된 주문 | 실행 횟수 | 데이터 소스 수 |
|---|---|---:|---:|
| `user_id = ?` (값 3) | 201번, 사용자 3, `PAID` | 1 | 1 |
| `user_id BETWEEN ? AND ?` (값 3, 3) | 201번, 사용자 3, `PAID` | 2 | 2 |

이 예제의 테스트는 실행 1회, 데이터 소스 1개까지만 허용합니다. `BETWEEN`으로 바꾸면 테스트가 실패하고, 리포트 파일(`build/routecontract/review.md`)에 `POLICY_VIOLATION`과 함께 실행 횟수 초과(`RCM201`), 데이터 소스 수 초과(`RCM202`)가 나옵니다. 일부러 바꾼 것이면 기준을 다시 정하고, 아니면 쿼리나 설정을 고칩니다. 횟수가 늘었다고 꼭 느려졌다는 뜻은 아닙니다.

실행 횟수는 같은데 DB만 달라질 때도 있습니다. [다른 분이 보고한 ShardingSphere 버그를 MySQL에서 재현한 실험](experiments/shadow-insert-select/README.md)에서는 `INSERT ... SELECT`로 넣은 행이 `primary` 데이터 소스가 아니라 `shadow` 데이터 소스에 저장됐습니다. 처리된 행 수와 실행 횟수는 모두 1이어서 이 둘만 확인하는 테스트는 통과하고, 데이터 소스 이름까지 확인하면 실패합니다.

[리포트 예시](docs/evidence/ci-review-report-example.md)와 [예제의 쿼리](examples/first-project/src/test/java/io/github/ym0506/routecontract/examples/firstproject/OrderRepository.java)는 설치 없이 볼 수 있습니다.

<a id="install-013"></a>
<a id="install-014"></a>

## 설치

Gradle(Groovy와 Kotlin DSL 모두)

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

ShardingSphere와 데이터 소스 설정은 쓰던 것을 그대로 둡니다. 테스트에서 쓰는 ShardingSphere 모듈은 모두 5.5.3이어야 하고, RouteContract가 버전을 맞춰 주지는 않습니다.

<a id="other-shardingsphere-versions"></a>

### ShardingSphere 5.4.1부터 5.5.2까지

5.4.1, 5.5.0, 5.5.1, 5.5.2용은 `main`에 따로 만들어 두었고 아직 Maven Central에는 없습니다. 5.5.3에서 `SQLExecutionHook`이 쓰는 클래스의 위치가 바뀌어, JAR 하나로 함께 지원할 수 없습니다. 로컬에 설치하는 방법과 5.4.1, 5.5.0에서 따로 맞춰야 하는 의존성은 [영어 README](README.md#other-shardingsphere-versions)에 있습니다.

<a id="quick-start"></a>

## 예제 실행

Java 17이나 21, Maven 3.9.x가 필요하고 Docker가 실행 중이어야 합니다. 처음에는 의존성과 MySQL 이미지를 내려받습니다.

```bash
git clone https://github.com/ym0506/routecontract.git
cd routecontract/examples/first-project
mvn -B test
```

테스트가 통과하고 `build/routecontract/review.md`에 `MATCH`가 나옵니다. 이제 조건을 `BETWEEN`으로 바꿔 실행합니다.

```bash
mvn -B test -Droutecontract.query=range
```

이번에는 테스트가 실패해야 합니다. 같은 파일에서 `RCM201`과 `RCM202`를 확인할 수 있고, 이 파일은 실행할 때마다 새로 쓰입니다. 다운로드나 컴파일, Docker 때문에 실패했다면 이 예제가 보여 주려는 실패가 아닙니다.

Gradle로 실행하는 방법과 자기 테스트에 붙이는 방법은 [첫 프로젝트 가이드](docs/first-project.ko.md)에 있습니다. 저장소를 포크하면 컴퓨터에 아무것도 설치하지 않고 [GitHub Actions에서 실행](docs/first-project.ko.md#try-in-your-browser)할 수도 있습니다.

## 승인한 기록과 비교하기

실행 기록을 JSON 파일로 저장해 두고 비교할 수도 있습니다. 이번 실행의 기록(`candidate`)을 사람이 검토해 기준(`baseline`)으로 승인하면, CI가 다음 실행부터 그 기준과 비교합니다. 기록이 저절로 기준이 되지는 않고, 실행 횟수와 데이터 소스 수의 상한은 이때도 코드에 적습니다. 사용법은 [상세 가이드](docs/reference-guide.ko.md#실행-명세를-검토하고-비교하기)와 [CI 리포트 가이드](docs/ci-review-report.md)에 있습니다.

## 지원 범위

- ShardingSphere-Proxy, 배치와 리액티브 실행, 앱이 따로 만든 비동기 작업, SQL Federation은 지원하지 않습니다.
- 실행된 SQL이 하나도 기록되지 않았거나, 훅이 실패를 알렸거나, 수집이 끝날 때 호출한 스레드가 인터럽트된 상태라면 검사를 통과하지 못합니다.
- 0.1.4는 이 저장소에서 MySQL 8.4.11로 [설치와 실행을 확인](docs/evidence/release-0.1.4-central.md)했습니다. 외부 프로젝트가 테스트에 붙여 쓰는 사례는 아직 확인하지 못했습니다.
- 계속 관리하고 있습니다. ShardingSphere 5.5.4가 나오면 지원할 계획이고, 5.4.1부터 5.5.2까지의 지원은 다음 릴리스에 넣습니다.

RouteContract는 SQL 원문, 파라미터 값, 접속 설정, 예외 메시지를 저장하지 않습니다. JSON 기록에는 작업 이름, 데이터 소스의 별칭, 파라미터의 Java 타입 이름, SQL의 해시가 남고, 테스트 실패 메시지에는 데이터 소스 이름이 그대로 나올 수 있습니다. 흔한 SQL은 해시만 보고도 짐작할 수 있으니, 밖에 공유하기 전에 [SECURITY.md](SECURITY.md)를 확인하세요. 자세한 범위는 [상세 가이드](docs/reference-guide.ko.md#v01-지원-범위)에 있습니다.

## 문서

- [첫 프로젝트 가이드](docs/first-project.ko.md): 자기 테스트에 붙이는 순서
- [상세 가이드](docs/reference-guide.ko.md): API와 비교 기준
- [설계 결정과 이유](docs/design-decisions.ko.md), [아키텍처](docs/architecture.md)
- [공개 프로젝트의 코드로 해 본 실험 세 가지](docs/application-evaluations.ko.md)
- [다른 도구와 비교](docs/competitive-analysis.md)
- [본체 소스](routecontract-shardingsphere-5.5/src/main/java/io/github/ym0506/routecontract), [테스트](routecontract-shardingsphere-5.5/src/test)
- [전체 문서](docs/start-here.md)

## 의견과 버그

ShardingSphere-JDBC를 쓰고 있다면 [어떤 버전을 쓰는지, SQL이나 설정이 바뀐 것을 어떻게 확인하는지](https://github.com/ym0506/routecontract/issues/new?template=stable-feedback.yml) 알려 주세요. 설치하지 않았어도 괜찮습니다. 버그는 가상 데이터로 재현한 코드와 함께 [이슈](https://github.com/ym0506/routecontract/issues/new/choose)로 남겨 주세요. 공개 이슈에는 SQL 원문, 파라미터 값, 접속 정보, 전체 로그를 넣지 마세요. 코드를 고쳐 보내는 방법은 [기여 가이드](CONTRIBUTING.md)에 있습니다.

## 라이선스

[Apache License 2.0](LICENSE)을 따릅니다. [서드파티 고지](THIRD_PARTY.md), [선행 작업 공개](docs/ORIGIN_AND_PRIOR_WORK.md), [AI 사용 공개](AI_ASSISTANCE.md)는 따로 적었습니다.

RouteContract는 Apache Software Foundation의 공식 프로젝트가 아닙니다. Apache와 Apache ShardingSphere는 Apache Software Foundation의 상표입니다.
