# 보안 설계: JWT RSA + Refresh Token Rotation

## 이 문서에서 다루는 것

- 왜 세션이 아닌 JWT를 선택했는가
- 왜 HMAC이 아닌 RSA 비대칭키를 선택했는가
- Access Token / Refresh Token을 목적별로 다른 알고리즘으로 분리한 이유
- Refresh Token Rotation과 재사용 감지 구현
- 로그아웃 설계 결정과 트레이드오프
- 현재 구조의 한계와 확장 방향

---

## 1. 왜 세션이 아닌 JWT인가

### 문제 인식: 세션의 요청별 DB 검증 부담

세션 방식은 매 요청마다 서버가 세션 저장소(DB 또는 메모리)를 조회해 사용자를 검증합니다. 단일 API 호출 하나도 "세션 유효성 확인 → 세션에 연결된 사용자 조회 → 실제 비즈니스 로직 처리"의 순서를 거칩니다.

Timefit은 B2B SaaS로, 로그인한 사업자가 메뉴 목록을 열람하는 것처럼 인증이 필요한 일반적인 API도 "세션 확인 → 권한 검증 → 메뉴 조회"의 다단계 DB 조회가 발생합니다. 부하 테스트에서 500명이 동시에 접속한다면, 비즈니스 로직을 위한 쿼리와 별도로 세션 조회 쿼리 500건이 추가로 발생하는 구조입니다. DB 병목을 의도적으로 줄이고 싶었습니다.

JWT는 토큰 자체에 사용자 정보(userId)가 포함됩니다. 서버는 서명 검증만으로 사용자를 확인하고, 세션 조회를 위한 별도 DB I/O가 없습니다.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant DB as Database

    rect rgb(255, 235, 235)
        Note over C,DB: 세션 방식 — 요청마다 DB 조회 발생
        C->>S: GET /menus (Session ID: abc123)
        S->>DB: SELECT * FROM sessions WHERE id='abc123'
        DB-->>S: 세션 데이터 (userId)
        S->>DB: SELECT * FROM menus WHERE business_id=...
        DB-->>S: 메뉴 목록
        S-->>C: 응답
    end

    rect rgb(235, 255, 235)
        Note over C,DB: JWT 방식 — 서명 검증만으로 인증 완료
        C->>S: GET /menus (Authorization: Bearer {JWT})
        S->>S: RS256 서명 검증 (DB 조회 없음)
        S->>DB: SELECT * FROM menus WHERE business_id=...
        DB-->>S: 메뉴 목록
        S-->>C: 응답
    end
```

### MVP 기간 내 확장 가능한 설계

한정된 기간 내에 모든 것을 완벽하게 구현할 수는 없습니다. 그러나 처음부터 확장에 닫힌 설계를 선택하고 싶지 않았습니다.

세션은 단일 서버에서는 단순하지만, 서버가 수평 확장되면 세션 공유 문제가 생깁니다. 모든 서버가 같은 세션 저장소를 바라봐야 하고, 이것이 새로운 중앙 병목이 됩니다. JWT는 서버가 몇 대로 늘어나도 토큰 검증 로직이 각 서버에서 독립적으로 동작합니다.

요구사항이 고도화될수록 다양한 구성 요소가 붙을 수 있습니다.

```mermaid
graph TD
    subgraph "현재: 단일 서버"
        C1["Client"]-->|"JWT 검증"| A1["Spring Boot\n(단일 인스턴스)"]
        A1-->DB1["PostgreSQL"]
    end

    subgraph "확장 시나리오: API Gateway + 다중 서버"
        C2["Client"]-->GW["API Gateway\nJWT 서명 검증만"]
        GW-->|"검증 완료 요청"| A2["API Server 1"]
        GW-->|"검증 완료 요청"| A3["API Server 2"]
        GW-->|"검증 완료 요청"| A4["Auth Server\n(분리 가능)"]
        A2-->DB2["PostgreSQL"]
        A3-->DB2
        A4-->R["Redis\n(Refresh Token)"]
    end
```

API Gateway가 JWT 서명 검증만 수행하면, 뒷단 서버들은 세션 저장소 없이 독립적으로 확장됩니다. Auth 서버 분리, Redis 기반 채팅·알림 기능 추가, 마이크로서비스 전환 등의 확장 경로에서 JWT가 세션보다 자연스럽게 맞습니다.

### 이 선택의 트레이드오프

JWT를 선택하면 Stateless 특성 때문에 "즉시 무효화"가 어렵습니다. 로그아웃해도 Access Token이 만료될 때까지(최대 15분) 이론적으로는 사용 가능합니다. 이 문제는 이 문서 하단 섹션 5(로그아웃 설계 결정)에서 상세히 다룹니다.

---

## 2. 왜 HMAC이 아닌 RSA인가

JWT 보안의 첫 번째 결정은 서명 알고리즘입니다. 흔히 사용하는 HS256(HMAC-SHA256)은 서명과 검증에 **동일한 비밀 키**를 사용합니다. 이 구조는 키가 하나의 서버에만 있을 때는 단순하고 빠르지만, 서비스가 확장되어 여러 서버가 토큰을 검증해야 할 때 문제가 됩니다. 검증하는 모든 서버가 비밀 키를 알아야 하고, 키가 유출되면 공격자가 토큰을 위조할 수 있습니다.

RSA 비대칭키는 **Private Key로 서명, Public Key로 검증**합니다. 검증 서버는 Public Key만 가지면 되고, 서명 능력(Private Key)은 인증 서버 한 곳에만 유지됩니다.

```mermaid
graph LR
    subgraph "HMAC (HS256)"
        S1["서명 서버\n🔑 비밀키"] -->|"동일한 비밀키 공유"| V1["검증 서버들\n🔑 비밀키 복제 필요"]
    end

    subgraph "RSA (RS256/RS512)"
        S2["서명 서버\n🔒 Private Key만"] -->|"Public Key 배포"| V2["검증 서버들\n🔓 Public Key만으로 검증"]
    end
```

Timefit은 현재 단일 서버지만, 포트폴리오 목적으로 처음부터 확장 가능한 구조를 선택했습니다. 차후 Auth 서버 분리, API 서버 수평 확장, 마이크로서비스 전환 시나리오를 고려하면 RSA가 합리적인 선택입니다.

---

## 3. Access Token과 Refresh Token의 목적 분리

두 토큰을 단순히 "수명만 다른 동일한 토큰"으로 보지 않고, 목적이 다른 두 가지 인증 수단으로 설계했습니다.

| 항목 | Access Token | Refresh Token |
|------|-------------|---------------|
| 알고리즘 | RS256 (2048 bits) | RS512 (4096 bits) |
| 수명 | 15분 | 7일 |
| 저장 위치 | Stateless (DB 저장 없음) | DB 저장 (`refresh_tokens` 테이블) |
| 주요 목적 | API 인증 (빠른 검증) | 새 Access Token 발급 |
| 재사용 감지 | 불가 (Stateless) | 가능 (jti로 추적) |

**알고리즘을 다르게 선택한 이유:** Access Token은 모든 API 요청마다 검증됩니다. 빠른 검증이 필요하므로 RS256(더 짧은 키 길이)을 사용합니다. Refresh Token은 발급 빈도가 낮고 7일간 유효합니다. 탈취 시 피해가 크므로 더 강한 알고리즘인 RS512(4096 bits)를 적용했습니다.

RSA 키 쌍은 Docker 컨테이너 시작 시 `init-jwt-keys.sh` 스크립트로 자동 관리됩니다. 키가 없으면 `openssl genrsa`로 신규 생성하고, 이미 존재하면 생성일 기준 유효기간(30일)을 확인해 재사용합니다.

---

## 4. Refresh Token Rotation과 재사용 감지

### 설계 목표

Refresh Token이 탈취됐을 때 즉시 감지하고, 피해를 최소화하는 구조를 만드는 것이 목표였습니다.

### jti(JWT ID) 기반 추적

모든 Refresh Token에 고유 식별자 `jti`(UUID)를 포함합니다. 토큰이 사용될 때마다 jti로 DB를 조회해 이미 사용된 토큰인지 확인합니다.

```java
// RefreshToken Entity (user 모듈)
@Entity
@Table(name = "refresh_tokens", indexes = {
    @Index(name = "idx_refresh_tokens_jti", columnList = "jti"),
    @Index(name = "idx_refresh_tokens_user_id", columnList = "user_id"),
    @Index(name = "idx_refresh_tokens_expires_at", columnList = "expires_at")
})
public class RefreshToken {
    private String jti;        // JWT 고유 식별자
    private UUID userId;       // 사용자 ID
    private LocalDateTime expiresAt;
    private Boolean isRevoked = false;  // 사용 여부 (Rotation 핵심)

    public void revoke() { this.isRevoked = true; }
    public boolean isValid() { return !isRevoked && !isExpired(); }
}
```

### Token Rotation 플로우

```mermaid
sequenceDiagram
    participant C as Client
    participant AS as AuthService
    participant V as RefreshTokenValidator
    participant DB as refresh_tokens 테이블
    participant TH as JwtTokenHelper

    C->>AS: POST /auth/refresh (refreshToken)
    AS->>TH: extractRefreshTokenClaims(token)
    TH->>TH: RS512 서명 검증 + jti, userId 추출 (1번만 파싱)
    AS->>V: validateJtiExists(jti)
    V->>DB: findByJti(jti)
    DB-->>V: RefreshToken Entity

    alt 재사용 감지 (isRevoked = true)
        V->>DB: revokeAllByUserId(userId) 🚨 전체 토큰 무효화
        V-->>AS: AuthException(TOKEN_REUSE_DETECTED)
        AS-->>C: 401 Unauthorized
    else 정상 토큰
        AS->>DB: refreshToken.revoke() (기존 토큰 무효화)
        AS->>TH: generateTokenPair(userId, newJti)
        TH-->>AS: 새 AccessToken + 새 RefreshToken
        AS-->>C: 새 TokenPair 반환
    end
```

**재사용 감지 시 전체 무효화:** 탈취된 토큰이 사용됐다는 것은 공격자가 이미 새 토큰을 받았을 가능성을 의미합니다. 이 경우 해당 사용자의 모든 Refresh Token을 DB에서 일괄 무효화합니다(`revokeAllByUserId`). 정상 사용자도 재로그인이 필요해지지만, 보안 이벤트 발생 시 즉각적인 차단이 더 중요합니다.

```java
// RefreshTokenValidator
public void validateForRotation(RefreshToken refreshToken, UUID userId) {
    if (refreshToken.getIsRevoked()) {
        log.error("🚨 Refresh Token 재사용 감지: jti={}, userId={}",
                refreshToken.getJti(), userId);
        // 보안 조치: 해당 사용자 모든 토큰 무효화
        refreshTokenHelper.revokeAllByUserId(userId);
        throw new AuthException(AuthErrorCode.TOKEN_REUSE_DETECTED);
    }
    if (refreshToken.isExpired()) {
        throw new AuthException(AuthErrorCode.TOKEN_EXPIRED);
    }
}
```

### 성능 최적화: Refresh Token 1번만 파싱

초기 구현에서 Refresh Token 갱신 시 토큰을 2~3번 파싱하는 코드가 있었습니다. jti 추출, userId 추출, 서명 검증을 각각 별도 메서드에서 처리했기 때문입니다. 리팩토링 후 1번 파싱으로 jti와 userId를 동시에 추출합니다.

```java
// JwtTokenHelper
public RefreshTokenClaims extractRefreshTokenClaims(String token) {
    DecodedJWT decodedJWT = verifyRefreshToken(token);  // 서명 검증 1번

    String jti = decodedJWT.getId();       // jti 추출
    UUID userId = UUID.fromString(decodedJWT.getSubject());  // userId 추출

    return RefreshTokenClaims.of(jti, userId);  // 한 번에 반환
}
```

---

## 5. 로그아웃 설계 결정과 트레이드오프

### 문제: JWT Stateless 특성

Access Token은 DB에 저장하지 않는 Stateless 구조입니다. 로그아웃 시 Refresh Token을 DB에서 무효화할 수 있지만, 이미 발급된 Access Token(15분 수명)은 만료될 때까지 유효합니다.

**완전한 즉시 차단**을 원하면 Access Token도 DB에 저장하거나 Redis Blacklist를 운영해야 합니다. 그러나 이 방식은 매 API 요청마다 DB나 Redis를 조회하는 추가 I/O가 발생하고, JWT의 Stateless 장점이 사라집니다.

### 결정: 하이브리드 구조 (현재)

```
로그아웃 시:
  Refresh Token → DB에서 즉시 무효화 (새 토큰 발급 불가)
  Access Token  → 만료 대기 (최대 15분)

결과:
  + Refresh Token 재사용 불가 → 장기 세션 즉시 차단
  + 매 요청마다 추가 DB I/O 없음 → 성능 유지
  - 로그아웃 후 15분 이내 Access Token 재사용 가능 (이론적)
```

이 트레이드오프를 수용한 이유: 현재 Access Token 수명이 15분으로 짧고, 로그아웃 후 15분 내 재사용 시나리오의 실질적 위험은 낮습니다. 민감한 작업(계정 삭제, 결제 등)에는 별도 재인증을 요구하는 방식으로 커버합니다.

---

## 6. 전체 인증 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant F as JwtAuthFilter
    participant SC as SecurityContext
    participant CTRL as Controller
    participant AR as ArgumentResolver

    C->>F: API 요청 (Authorization: Bearer {accessToken})
    F->>F: RS256으로 서명 검증
    
    alt 유효한 Access Token
        F->>SC: Authentication 설정 (userId)
        F->>CTRL: 요청 통과
        CTRL->>AR: @CurrentUserId → SecurityContext에서 userId 추출
        CTRL-->>C: 정상 응답
    else 만료 또는 유효하지 않은 토큰
        F-->>C: 401 Unauthorized
    end
```

```mermaid
graph TD
    subgraph "현재: 하이브리드 아키텍처"
        AT["Access Token\nStateless (RS256)\n15분 수명"]
        RT["Refresh Token\nDB 저장 (RS512)\n7일 수명"]
        DB["refresh_tokens\nDB 테이블\njti·isRevoked·expiresAt"]
        RT --> DB
    end

    subgraph "확장 시나리오: Redis 도입"
        AT2["Access Token\nStateless (RS256)"]
        BL["Redis Blacklist\n로그아웃한 jti 저장\nTTL = Access Token 수명"]
        RT2["Refresh Token\nRedis Cluster"]
        AT2 -.->|"로그아웃 시 jti 등록"| BL
        RT2 --> BL
    end
```

### 현재 한계와 확장 방향

**현재 한계:** Refresh Token이 RDB(PostgreSQL)에 저장됩니다. 동시 접속자가 많아지면 토큰 갱신 요청마다 DB를 조회하는 I/O가 병목이 될 수 있습니다.

**Redis 도입 시 개선:**

```
Access Token Blacklist → Redis (TTL = 15분)
  - 로그아웃 즉시 차단 가능
  - 만료 시 TTL로 자동 삭제 (DB보다 운영 비용 낮음)

Refresh Token 저장 → Redis Cluster
  - RDB I/O 병목 제거
  - 수평 확장 용이
  - 단점: Redis 장애 시 로그인 불가 (별도 장애 대응 필요)
```

현재는 단일 서버 운영이므로 PostgreSQL 기반으로 충분하지만, 다중 서버 환경에서는 Redis 전환이 필요한 구조입니다.

---

## 7. Spring Security 설정 요약

```
Public 경로 (인증 불필요):
  POST /api/auth/signin
  POST /api/auth/signup
  POST /api/auth/refresh
  GET  /public/**

인증 필요 경로:
  /api/** (위 Public 경로 제외 전체)

필터 체인:
  JwtAuthFilter → SecurityContextHolder 설정
  → @CurrentUserId ArgumentResolver가 SecurityContext에서 userId 추출
```

CSRF는 비활성화(REST API + JWT 구조에서 CSRF 공격 대상이 아님), Session은 STATELESS 정책으로 설정됩니다.
