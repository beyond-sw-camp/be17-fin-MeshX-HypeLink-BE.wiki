# Sprint 2 : 모놀리식에서 MSA로의 전환

> **2차 스프린트 목표**: 1차 스프린트에서 구축한 모놀리식 아키텍처의 한계를 극복하고, 확장 가능하며 안정적인 시스템을 구축한다.

---

## 📌 요약

| 항목 | 내용 |
|------|------|
| **문제** | 단일 애플리케이션 구조로 인한 장애 전파, 느린 배포, 결제 병목 |
| **해결** | MSA 전환 + Kafka 비동기 처리 + Redis 분산 락 + **CQRS 패턴** |
| **결과** | 서비스별 독립 배포, 결제 처리 속도 개선, 재고 동시성 제어 |

---

## 1. 문제 상황: "강남점 주말 오후의 악몽"

### 🎬 시나리오

> **주말 오후 2시**, HypeLink 강남점은 고객들로 붐빈다. 계산대 앞 김매니저는 POS 화면을 보며 진땀을 흘린다.
>
> "결제 처리 중..." 화면이 5초째 멈춰있다.
>
> 같은 시각, 본사에서는 분석팀이 무거운 매출 집계 쿼리를 돌리고 있었고, 홍대점 직원은 본사 담당자와 긴급 AS 문의 채팅을 주고받고 있었다.
>
> **모든 기능이 하나의 서버, 하나의 DB를 공유**하다 보니, 한곳의 부하가 전체 시스템을 느리게 만들었다.

### 🔴 핵심 문제점

#### 1.1. 장애 전파 (Fault Propagation)
- **문제**: 한 기능의 오류가 전체 시스템 마비로 이어짐
- **예시**: 본사 분석 쿼리 부하 → 가맹점 POS 결제까지 느려짐

#### 1.2. 동기 처리 병목 (Synchronous Bottleneck)
- **문제**: 결제 → 재고 차감 → 매출 집계를 순차 처리
- **결과**: 피크 타임에 결제 대기 시간 증가

#### 1.3. 재고 동시성 문제 (Race Condition)
- **문제**: 여러 지점에서 본사에 동시 발주 시 DB 락으로 인한 성능 저하 발생
- **원인**: DB의 트랜잭션 락 범위가 넓어, 관련 없는 상품의 발주까지 대기하는 병목 현상 발생

#### 1.4. 느린 배포 (Slow Deployment)
- **문제**: 작은 수정에도 전체 애플리케이션 재빌드/재배포 필요
- **결과**: 긴급 버그 수정 대응 지연

---

## 2. 해결 방안: 새로운 아키텍처와 기술 스택

### 🏗️ 아키텍처 변화

**Before (Sprint 1):**
```mermaid
graph TD
    Client[Client] --> Monolith[Monolith Application<br/>Auth, POS, Item, Notice, Chat]
    Monolith --> DB[(MariaDB)]
```

**After (Sprint 2):**
```mermaid
graph LR
    Client --> Gateway[API Gateway]

    subgraph "Microservices"
        direction TB
        Auth[api-auth]
        Item[api-item]
        Direct[api-direct]
        Notice[api-notice]
    end

    Gateway --> Auth
    Gateway --> Item
    Gateway --> Direct
    Gateway --> Notice
    
    Auth --> Infra[Kafka + Redis + MariaDB]
    Item --> Infra
    Direct --> Infra
    Notice --> Infra

    subgraph "Service Discovery"
        Eureka[Eureka Server]
    end

    Gateway -.-> Eureka
    Auth -.-> Eureka
    Item -.-> Eureka
    Direct -.-> Eureka
    Notice -.-> Eureka
```

### 2.1. MSA (Microservice Architecture)

**왜 선택했는가?**
- 기능별 독립 배포로 빠른 개발/운영 사이클 확보
- 장애 격리로 시스템 안정성 향상

**어떻게 구현했는가?**
```
📁 프로젝트 구조
├── monolith/          # 1차 스프린트 (레거시)
├── api-auth/          # 인증 서비스 (JWT, 회원 관리)
├── api-direct/        # 직영점 서비스 (POS, 결제)
├── api-item/          # 상품 서비스 (본사 상품 관리)
├── api-notice/        # 공지사항 서비스
├── api-gateway/       # API Gateway (단일 진입점)
├── api-discovery/     # Eureka Server (서비스 디스커버리)
└── api-clients/       # 공통 Feign Client 모듈
```

**구현 내용:**
- API Gateway가 Eureka에서 서비스 검색 (`lb://api-auth`)
- 경로 기반 라우팅 (`/api/auth/**` → api-auth 서비스)
- 각 서비스는 독립적으로 스케일 아웃 가능

**결과:**
- ✅ 인증 서비스 장애 시에도 상품 조회는 정상 작동
- ✅ 각 팀이 담당 서비스만 독립적으로 배포 가능

---

### 2.2. Apache Kafka (이벤트 기반 비동기 처리)

**왜 선택했는가?**
- 결제 같은 시간이 걸리는 작업을 비동기로 처리하여 사용자 대기 시간 단축
- 서비스 간 느슨한 결합(Loose Coupling) 구현

**어떻게 구현했는가?**

**결제 흐름 (Before vs After):**
```
Before:
POS → [결제 검증 → DB 저장 → 재고 차감 → 매출 집계] → 응답 (동기 처리)

After:
POS → [결제 검증 → DB 저장] → 즉시 응답 ✅
      ↓
      Kafka 이벤트 발행 (payment.sync 토픽)
      ↓
[Consumer가 재고 차감, 매출 집계 비동기 처리]
```

**구현 내용:**
- `PaymentSyncProducer`: 결제 완료 후 Kafka 토픽(`payment.sync`)으로 이벤트 발행
- `PaymentKafkaConsumer`: 이벤트 수신 후 재고 차감, 매출 집계 등 후속 작업 처리
- 결제 실패해도 Kafka 전송 실패가 결제에 영향 없음 (나중에 배치로 재동기화)

**결과:**
- ✅ 사용자 체감 결제 응답 시간 대폭 단축 (즉시 응답)
- ✅ 트래픽 급증 시 Kafka가 버퍼 역할, 시스템 안정성 확보

---

### 2.3. Redis + Redisson (분산 락 & 세션 관리)

**왜 선택했는가?**
1. **발주 시 성능 병목**: 여러 지점에서 동시에 각기 다른 상품을 발주할 때, 데이터베이스의 트랜잭션 락(Lock)이 다른 주문까지 대기시켜 전체 시스템의 처리량(Throughput)이 급감하는 문제가 있었습니다.
2. **인증 성능**: JWT 토큰을 RDB에 저장하면 매 요청마다 DB I/O가 발생하여 인증 과정이 느려졌습니다.
3. **분산 세션**: 여러 서버에서 동일한 사용자 세션을 공유해야 했습니다.

**어떻게 구현했는가?**

#### 2.3.1. 분산 락으로 발주 성능 병목 해결

**구현 개념:**
1.  **문제**: 본사 재고 테이블의 특정 행에 트랜잭션이 발생하면, DB의 락 메커니즘(Locking Mechanism)에 따라 관련 없는 다른 행의 작업까지 대기(Blocked)하는 현상이 발생했습니다.
2.  **해결**: DB 락 대신, **오직 변경이 일어나는 '상품 하나'에 대해서만** Redis에 아주 짧은 시간 동안 락을 거는 `분산 락`을 도입했습니다.
3.  **결과**: 다른 상품에 대한 발주 작업은 대기 없이 동시에 처리되어, 전체 발주 시스템의 처리 속도와 처리량이 대폭 향상되었습니다.

**분산 락 동작 원리:**
```
시나리오: 강남점은 '상의 A'를 발주하고, 동시에 홍대점은 '하의 B'를 발주하는 상황

Without 분산 락 (DB 락 사용 시):
강남점 발주 → '재고' 테이블 트랜잭션 시작, '상의 A' 행에 락 획득
홍대점 발주 → '하의 B'를 발주하려 하지만, 강남점의 트랜잭션이 끝날 때까지 대기 (Blocked!) ❌
결과: 관련 없는 주문끼리 서로를 방해하여 전체 발주 시스템의 처리량 급감

With 분산 락 (Redis 사용 시):
강남점 발주 → Redis에서 'lock:item:상의A' 키에 락 획득 → '상의 A' 재고 차감 → 락 해제 ✅
홍대점 발주 → Redis에서 'lock:item:하의B' 키에 락 획득 → '하의 B' 재고 차감 → 락 해제 ✅
결과: 두 주문이 서로에게 전혀 영향을 주지 않고 동시에 처리됨. 시스템 성능 대폭 향상
```

#### 2.3.2. Redis 기반 JWT 토큰 저장

**구현 내용:**
- Refresh Token을 Redis에 저장 (`refresh_token:{email}`)
- TTL(Time To Live) 설정으로 자동 만료
- 여러 `api-auth` 서버가 동일한 Redis 참조

**결과:**
- ✅ **DB 락으로 인한 성능 병목 해결** 및 전체 발주 시스템 처리량 향상
- ✅ Race Condition을 방지하여 **데이터 정합성 보장** (부수적 효과)
- ✅ 인증 속도 향상 (DB I/O → In-Memory)
- ✅ 여러 `api-auth` 서버가 동일한 세션 정보 공유

---

### 2.4. CQRS 패턴 (읽기/쓰기 분리)

**왜 선택했는가?**
- 읽기(Query)와 쓰기(Command) 작업의 성격이 다름
- 복잡한 조회 쿼리가 쓰기 성능에 영향을 주는 문제 해결
- 각각 독립적으로 최적화 가능

**어떻게 구현했는가?**

**api-auth 서비스 구조:**

```
읽기 (Query)                      쓰기 (Command)
─────────────                    ──────────────
MemberQueryController           MemberCommandController
  ↓                                ↓
MemberQueryUseCase              MemberCommandUseCase
  ↓                                ↓
MemberQueryPort                 MemberCommandPort
  ↓                                ↓
MemberQueryAdapter              MemberCommandAdapter
  ↓                                ↓
MemberReadRepository            MemberWriteRepository
  (QueryDSL 활용)                 (JPA 활용)
```

**구현 내용:**
- **Controller 분리**: `MemberQueryController` (조회), `MemberCommandController` (등록/수정/삭제)
- **Port 분리**: Query용 Port와 Command용 Port 독립 정의
- **Repository 분리**: Read용과 Write용 Repository 분리
- **QueryDSL 활용**: 복잡한 동적 쿼리는 QueryDSL로 최적화

**결과:**
- ✅ 복잡한 조회 쿼리가 쓰기 작업에 영향 없음
- ✅ QueryDSL을 활용한 동적 쿼리 최적화
- ✅ 향후 읽기 DB 분리 시 확장 용이

---

### 2.5. 헥사고날 아키텍처 (Ports & Adapters)

**왜 선택했는가?**
- 비즈니스 로직(Domain)이 외부 기술(Web, DB, Kafka 등)에 의존하지 않도록 분리하여, 테스트가 용이하고 유연한 설계를 구현하기 위해 도입했습니다.

**어떻게 구현했는가?**
- **`domain`**: 순수한 비즈니스 로직과 데이터 모델을 포함합니다.
- **`usecase` / `port`**: 애플리케이션의 핵심 동작(유스케이스)을 정의하는 인터페이스(Port)를 제공합니다.
- **`adapter`**: 외부 세계와의 상호작용을 담당합니다. `in` 어댑터(ex: Web Controller)는 요청을 받아 유스케이스를 실행하고, `out` 어댑터(ex: DB, Kafka)는 유스케이스의 요청에 따라 외부 시스템과 통신합니다.

**결과:**
- ✅ 비즈니스 로직의 테스트 용이성 확보 (외부 기술과 분리되어 순수 로직 테스트 가능)
- ✅ 향후 DB를 교체하거나 새로운 외부 기술을 도입할 때, `domain` 코드의 변경 없이 `adapter`만 교체하면 되어 유지보수성이 향상되었습니다.

---

### 2.6. Feign Client + Circuit Breaker (서비스 간 통신 & 장애 격리)

**왜 선택했는가?**
- RESTful API 호출을 선언적으로 간단하게 작성 (Feign Client)
- 외부 서비스 장애 시 전파 방지 (Circuit Breaker)
- MSA 환경에서 서비스 간 장애 격리 필수

**어떻게 구현했는가?**

#### 2.6.1. Feign Client로 서비스 간 통신

**모놀리식 데이터 동기화:**
- `api-auth` 서비스 내부에 `MonolithSyncClient`를 정의하여, 모놀리식의 `/internal/sync/**` API를 호출합니다.
- 이를 통해 MSA 서버 시작 시 자동으로 회원, 매장 등 초기 데이터를 동기화하여, 복잡한 DB 마이그레이션 스크립트 없이 API 기반으로 데이터를 구축합니다.

**서비스 간 통신:**
- 향후 서비스간 통신을 위해 공용 모듈인 `api-clients`에 `AuthApiClient`와 같은 Feign Client 인터페이스를 미리 정의해두었습니다.
- 다른 서비스들이 개발되면서 `api-auth`의 기능이 필요할 때 이 클라이언트를 사용하여, Eureka 서비스 디스커버리를 통해 동적으로 엔드포인트를 찾아 통신하게 됩니다.

#### 2.6.2. Circuit Breaker로 장애 격리

**구현 내용 (Resilience4j):**
- `api-auth`가 모놀리식 동기화를 시도할 때, 또는 외부 API(네이버 지도)를 호출할 때 `Resilience4j` 기반의 서킷 브레이커를 적용했습니다.
- `failure-rate-threshold` (실패율 임계값), `wait-duration-in-open-state` (차단 유지 시간) 등을 설정하여 특정 서비스의 장애가 호출하는 쪽으로 전파되는 것을 막습니다.

**동작 원리:**
```
정상 상태 (CLOSED):
api-auth → MonolithSyncClient → Monolith ✅

장애 발생 (OPEN):
api-auth → MonolithSyncClient → ❌ Circuit Open
                               → Fallback 처리 (기본값 반환 or 에러)
                               → Monolith 장애가 api-auth로 전파 방지 ✅

복구 시도 (HALF_OPEN):
10초 후 → 일부 요청만 테스트 → 성공 시 CLOSED로 전환
```

**Retry 설정:**
- 일시적인 네트워크 오류(`ConnectException` 등) 발생 시 최대 3회까지 자동으로 재시도하도록 설정하여 시스템 안정성을 높였습니다.

**모니터링:**
- Actuator 엔드포인트인 `/actuator/circuitbreakers`를 통해 실시간으로 회로의 상태(CLOSED, OPEN, HALF_OPEN)를 확인할 수 있습니다.

**결과:**
- ✅ 모놀리식 장애 시에도 MSA 서비스는 Fallback 로직을 수행하며 정상 작동합니다.
- ✅ 일시적 네트워크 오류를 자동 복구하여 안정성이 향상되었습니다.
- ✅ 장애 전파를 방지하여 전체 시스템의 가용성을 높였습니다.

---

### 2.7. Saga Pattern (Orchestration) - 분산 트랜잭션의 해법

**왜 선택했는가?**
- **문제**: `api-auth`에서 회원가입이 성공해도, 그 데이터가 `monolith`로 동기화되는 과정에서 실패하면 두 서비스 간에 데이터가 불일치하는 심각한 문제가 발생합니다. 이를 **분산 트랜잭션 문제**라고 합니다.
- **해결**: 각 서비스가 자신의 트랜잭션을 처리한 후, 다음 서비스를 Kafka 이벤트를 통해 호출하는 **Saga 패턴(Orchestration 방식)**을 도입했습니다. 만약 과정 중 하나라도 실패하면, 이전에 성공했던 서비스들이 **보상 트랜잭션(Compensating Transaction)**을 수행하여 작업을 원상 복구시킵니다.

**어떻게 구현했는가?**

**회원가입 성공/실패 흐름:**
```mermaid
sequenceDiagram
    participant Client
    participant api-auth
    participant Kafka
    participant monolith

    Client->>+api-auth: 1. 회원가입 요청
    api-auth->>api-auth: 로컬 DB에 회원 저장
    api-auth->>-Kafka: 2. 'member-registered' 이벤트 발행

    Kafka->>+monolith: 3. 이벤트 전달
    monolith->>monolith: 회원 정보 동기화 시도

    alt 동기화 성공 시
        monolith->>-Kafka: 4. 'sync-success' 이벤트 발행
    else 동기화 실패 시
        monolith->>-Kafka: 4. 'sync-failed' 이벤트 발행
        Kafka->>+api-auth: 5. 실패 이벤트 전달
        api-auth->>api-auth: 6. [보상 트랜잭션] 저장했던 회원 삭제
        api-auth-->>-Client: 회원가입 실패 응답
    end
```

**구현 내용:**
- **`SagaPublisher`**: `sync-success`, `sync-failed` 등 Saga 흐름을 제어하는 이벤트를 발행하는 역할.
- **`MemberRegisterEventConsumer`**: `monolith`에서 `member-registered` 이벤트를 받아 동기화를 수행하고, 그 결과를 다시 Kafka로 발행.
- **`api-auth`의 실패 이벤트 Consumer**: `sync-failed` 이벤트를 구독하여, 실패 시 보상 트랜잭션(회원 삭제)을 실행.

**결과:**
- ✅ 2PC(Two-Phase Commit)와 같은 강력한 락(Lock) 없이도 서비스 간 **데이터의 최종 일관성(Eventual Consistency)**을 보장할 수 있게 되었습니다.
- ✅ 특정 서비스(`monolith`)의 일시적인 장애가 다른 서비스(`api-auth`)의 데이터까지 오염시키는 것을 방지하여 시스템 전체의 안정성과 데이터 신뢰도를 높였습니다.

---

## 3. 기술 스택 요약

| 기술 | 역할 | 주요 사용처 |
|------|------|------------|
| **Eureka** | 서비스 디스커버리 | 동적 서비스 등록/조회 |
| **API Gateway** | 단일 진입점, 라우팅 | 인증 필터, 경로 분배 |
| **Kafka** | 이벤트 메시징 | 결제/고객/상품 데이터 동기화 |
| **Redis** | In-Memory 캐시 | JWT 토큰 저장, 세션 관리 |
| **Redisson** | 분산 락 | 재고 동시성 제어 |
| **Feign Client** | HTTP 클라이언트 | 서비스 간 통신, 데이터 동기화 |
| **Resilience4j** | Circuit Breaker | 장애 격리 및 복원력 |
| **CQRS** | 읽기/쓰기 분리 | 조회 성능 최적화 (api-auth) |
| **QueryDSL** | 동적 쿼리 빌더 | 복잡한 조회 쿼리 작성 |
| **MariaDB** | 관계형 DB | 주문, 상품, 사용자 데이터 |

---

## 4. 회고

### ✅ 잘한 점 (What Went Well)

**1. 명확한 문제 인식**
- 1차 스프린트의 문제점을 구체적으로 정의 (장애 전파, 동기 처리 병목, 재고 동시성)
- 문제 해결에 적합한 기술 스택 선정으로 이어짐

**2. 점진적 MSA 전환**
- 가장 시급한 `api-auth`, `api-direct`부터 분리
- 레거시 시스템(`monolith`)은 유지하면서 단계적으로 기능 이관
- Feign Client를 통한 안전한 데이터 동기화

**3. 성능 개선 확인**
- Kafka 도입으로 결제 응답 시간 대폭 단축
- Redis 분산 락으로 재고 동시성 문제 해결
- CQRS 패턴 적용으로 읽기/쓰기 성능 최적화

**4. DevOps 기반 마련**
- Docker Compose로 로컬 개발 환경 통일
- Kubernetes 배포 설정 준비

---

### 🔧 아쉬운 점 (What Could Be Improved)

**1. MSA의 복잡성**
- 서비스 간 통신, 분산 트랜잭션 처리 등 고려사항 증가
- 로컬 개발 환경 구성이 복잡해짐 (Kafka, Redis, Eureka 등 다중 컨테이너)
- 통합 테스트 난이도 상승

**2. 학습 곡선**
- Kafka, Redis 분산 락, Eureka 등 새로운 기술 학습에 시간 소요
- 팀원 간 MSA 개념 이해도 차이

**3. 모니터링 부족**
- 분산 환경에서 로그 추적 어려움
- 서비스 간 호출 체인 추적 도구 미비

**4. 초기 동기화 전략의 한계**
- Feign Client 기반 동기화는 일시적 해결책
- 장기적으로 이벤트 소싱(Event Sourcing) 또는 CDC(Change Data Capture) 필요

---

### 🚀 다음 단계 (Next Steps)

#### 단기 (1개월 내)
- [ ] **분산 추적 시스템**: Zipkin/Jaeger 도입으로 서비스 간 호출 추적
- [ ] **중앙 로그 시스템**: ELK Stack 구축
- [ ] **API 문서화**: Swagger/Spring REST Docs로 서비스 간 계약 명확화

#### 중기 (3개월 내)
- [ ] **CI/CD 파이프라인**: 각 마이크로서비스별 독립 배포 자동화
- [ ] **모니터링 대시보드**: Prometheus + Grafana로 실시간 메트릭 수집
- [ ] **나머지 기능 MSA 전환**: 주문, 배송, 프로모션 서비스 분리

#### 장기 (6개월 내)
- [ ] **이벤트 소싱 도입**: Kafka를 활용한 이벤트 기반 데이터 동기화
- [ ] **CQRS 확대 적용**: api-item, api-direct에도 CQRS 패턴 적용
- [ ] **읽기 DB 분리**: CQRS 구조 활용하여 Read Replica 구성
- [ ] **Chaos Engineering**: 장애 주입 테스트로 시스템 복원력 검증

---

## 5. 결론

> 2차 스프린트는 **"왜 MSA인가?"**에 대한 답을 찾는 과정이었습니다.

단순히 유행하는 아키텍처를 따라가는 것이 아니라, **실제 문제(장애 전파, 결제 병목, 재고 동시성)**를 해결하기 위해 기술을 선택했고, 그 결과 **측정 가능한 성능 개선**을 이뤄냈습니다.

하지만 MSA는 **은탄환(Silver Bullet)**이 아닙니다. 복잡성 증가, 운영 난이도 상승 등의 대가를 지불해야 했습니다.

앞으로는 모니터링, 자동화, 문서화를 강화하여 MSA의 장점을 극대화하고 단점을 보완해 나갈 것입니다.

---