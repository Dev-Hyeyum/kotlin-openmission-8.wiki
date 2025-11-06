## 프리코스 오픈미션의 Server 구현에서 사용된 Gradle 플러그인 및 빌드 설정을 정리한 문서입니다.
- 각 플러그인의 역할과 설정 이유를 함께 설명합니다.

## Plugins
``` kotlin
plugins {
    id("java-library")
    alias(libs.plugins.jetbrains.kotlin.jvm)
    alias(libs.plugins.ktor)
    alias(libs.plugins.kotlin.serialization)
}

```
- 플러그인 블록은 빌드 스크립트에서 사용할 플러그인을 선언합니다.
- 선언된 플러그인은 컴파일, 패키징, 애플리케이션 구성 등 `Gradle` 빌드의 동작을 바꿉니다. 
### `java-library`
- Java 라이브러리 빌드 지원(`api/implmentation` 구분 등)
### `alias(libs.plugin...)`
- `gradle/libs.versions.toml` 에 등록된 버전 카탈로그에 정의된 별칭을 통해 플러그인을 정의합니다.
### `kotlin.jvm` 
- Kotlin 언어 컴파일 및 표준 라이브러리를 설정합니다.
### `ktor`
- `ktor`  애플리케이션 개발 및 배포(`Fat JAR` 생성, 개발 서버 실행 등) Task를 추가합니다. 
- [Ktor - Gradle Plugin](https://www.google.com/url?sa=E&q=https%3A%2F%2Fktor.io%2Fdocs%2Fgradle-plugin.html)
### `kotlin.serializatoin`
- `Serializable` 어노테이션 기반 직렬화 코드를 컴파일 시점에 자동 생성합니다.
- [Kotlin Serialization Guide](https://www.google.com/url?sa=E&q=https%3A%2F%2Fgithub.com%2FKotlin%2Fkotlinx.serialization)

## JVM 호환성 설정
- 개발 환경과 배포 환경 간의 호환성 문제를 예방하기 위해 `Java/Kotlin` 컴파일 버전을 명시적으로 통일합니다. 
```kotlin
java {
    sourceCompatibility = JavaVersion.VERSION_11
    targetCompatibility = JavaVersion.VERSION_11
}
kotlin {
    compilerOptions {
        jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_11
    }
}
```
### `JavaVersion.VERSION_11`
- `Java` 버전으로 11을 선정했습니다.
- 근거: `Java 11`은 LTS(장기 지원) 버전으로 안정성이 검증되었으며, 현재 대부분의 클라우드 환경 및 라이브러리와의 호환성이 뛰어납니다.

## 외부 라이브러리 의존성(dependencies)
``` kotlin
dependencies {
    // 데이터 처리 
    implementation("io.ktor:ktor-server-content-negotiation:${libs.versions.ktor.get()}")
    implementation("io.ktor:ktor-serialization-kotlinx-json:${libs.versions.ktor.get()}")
    //ktor 핵심 모듈    
    implementation(libs.ktor.server.core)
    implementation(libs.ktor.server.netty)
    // 안정성 및 운영
    implementation("io.ktor:ktor-server-status-pages:${libs.versions.ktor.get()}")
    implementation(libs.logback.classic)
    implementation(libs.ktor.server.config.yaml)
    // 테스트 의존성
    testImplementation(libs.ktor.server.test.host)
    testImplementation(libs.kotlin.test.junit)
}
```
### `ktor` 핵심 모듈
- `ktor-server-core`: `ktor`의 핵심 API(`Application`, `Routing`, `Pipeline` 등)를 제공합니다.
- `ktor-server-netty`: 고성능 비동기 네트워크 프레임워크인 `Netty`를 서버 엔진으로 사용합니다. 대규모 트래픽 처리까지 가능하기에 `Ktor`의 표준 엔진으로 채택했습니다.
  - 참고: [Ktor - Engines](https://www.google.com/url?sa=E&q=https%3A%2F%2Fktor.io%2Fdocs%2Fengines.html)

### 데이터 처리
- `ktor-server-content-negotiation`: HTTP 헤더(`Accept`, `Content-Type`)를 기반으로 클라이언트와 콘텐츠 형식을 협상할 수 있습니다.
- `ktor-serialization-kotlinx-json`: `ContentNegotiation`이 `kotlinx.serialization`을 사용해 `JSON` ↔ `Kotlin` 객체 자동 변환을 수행하도록 합니다.
  - 참고: [Ktor - Content Negotiation](https://www.google.com/url?sa=E&q=https%3A%2F%2Fktor.io%2Fdocs%2Fserialization-server.html)


### 안정성 및 운영
- `ktor-server-status-pages`: 애플리케이션에서 발생하는 예외를 중앙에서 처리하여 일관된 오류 응답을 반환합니다.
   - 비즈니스 로직에 `try-catch`가 흩어지는 것을 방지하고 API의 안정성을 높입니다.
   - 참고: [Ktor - Status Pages](https://www.google.com/url?sa=E&q=https%3A%2F%2Fktor.io%2Fdocs%2Fstatus-pages.html)
- `logback-classic`: `SLF4J`의 구현체로, 서버의 모든 활동(요청, 응답, 에러)을 기록하는 로깅 라이브러리입니다.
   - 문제 발생 시 원인 추적 및 디버깅의 핵심적인 역할을 수행하며, `logback.xml`을 통해 유연한 설정이 가능합니다
- `ktor-server-config-yaml`: `Ktor`의 기본 설정 형식(`HOCON`) 대신 `YAML``(application.yaml)` 파일을 사용할 수 있게 합니다.
   - 설정(DB 정보, API 키 등)을 코드와 분리하여 보안과 배포 유연성을 확보합니다.

### 테스트
- testImplementation(libs.ktor.server.test.host): 실제 서버를 띄우지 않고 메모리 내에서 Ktor 애플리케이션을 테스트할 수 있는 환경을 제공합니다.
   - 참고: [Ktor - Testing](https://www.google.com/url?sa=E&q=https%3A%2F%2Fktor.io%2Fdocs%2Ftesting.html)
- testImplementation(libs.kotlin.test.junit): kotlin.test의 assertion 함수(assertEquals 등)를 JUnit 프레임워크와 연동합니다.


