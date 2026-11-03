---
id: AUTH_SOCIAL_SIGNIN_001
title: 소셜 로그인 (인가 코드)
context: auth
api: POST /api/v1/auth/sign-in/{provider}
---

# AUTH_SOCIAL_SIGNIN_001. 소셜 로그인 (인가 코드)

## [1] 접근 권한

- 누구나 (인증 불필요)

## [2] 사전 조건

- 클라이언트가 인증 제공자(AuthProvider)의 인가 요청을 통해 인가 코드(authorization code)를 발급받은 상태
- 인가 요청에 사용한 `redirect_uri`가 서버에 설정된 `redirect_uri`와 같아야 한다.
- 인증 제공자에서 OpenID Connect가 활성화되어, 토큰 발급 시 ID Token이 함께 발급되어야 한다.

## [3] 입력

| 이름 | 위치 | 타입 | 제약 |
| --- | --- | --- | --- |
| provider | Path | String | 필수, 지원하는 인증 제공자: `KAKAO` (대문자) |
| authorizationCode | Body | String | 필수, 공백 불가 |

## [4] 처리 로직

1. 인가 코드를 인증 제공자의 토큰 발급 API로 교환하여 ID Token을 발급받는다.
2. ID Token을 검증한다.
   - 서명: 인증 제공자의 공개키 목록(JWKS)에서 ID Token 헤더의 `kid`와 일치하는 공개키로 검증
   - 클레임: `iss`(인증 제공자), `aud`(서버의 client ID), `exp`(만료)
3. ID Token의 `sub` 클레임을 인증 제공자 내 사용자 ID(AuthProviderUserId)로 하여, 인증 제공자와 함께 사용자 식별 정보(SocialIdentity)를 만든다.
4. 사용자 식별 정보로 소셜 계정(SocialAccount)을 가진 회원을 조회한다.
5. 회원이 없으면 같은 요청 안에서 소셜 회원가입을 진행한다.
   - 이메일 없이 회원을 생성한다.
   - 닉네임은 일반 회원가입과 같은 규칙으로 자동 생성한다. ([MEMBER_SIGNUP_001](../member/MEMBER_SIGNUP_001.md) 참고)
   - 역할은 `MEMBER`
6. 새로운 세션 ID(SessionId)를 생성하고, Access Token과 Refresh Token을 발급한다. (만료 기한은 [AUTH_SIGNIN_001](AUTH_SIGNIN_001.md)과 같다.)
7. Refresh Token을 회원 ID + 세션 ID 단위로 저장한다.

### 처리 규칙

- 인증 제공자를 호출하는 동안 DB 커넥션을 점유하지 않도록, 로그인 전체에는 트랜잭션을 적용하지 않는다. 회원가입만 별도 트랜잭션으로 처리한다.
- 인증 제공자가 발급한 토큰(ID Token, Access Token)은 서버 외부로 응답하거나 저장하지 않는다.
- 기존 회원 여부를 클라이언트가 판별하지 않는다. 로그인과 가입을 하나의 API로 처리한다.

## [5] 정상 출력

`200 OK`, `Cache-Control: no-store`

- 응답 메시지: `소셜 로그인에 성공하였습니다.`
- 기존 회원 로그인과 신규 가입 후 로그인의 응답은 구분하지 않는다.

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| tokenType | String | `Bearer` |
| accessToken | String | Access Token |
| accessTokenExpiresAt | Instant | Access Token 만료 시각 |
| refreshToken | String | Refresh Token |
| refreshTokenExpiresAt | Instant | Refresh Token 만료 시각 |

## [6] 예외

| 상황 | 응답 | 에러 코드 |
| --- | --- | --- |
| 인가 코드 누락 또는 공백 | 422 Unprocessable Content | `COMMON-0002` |
| 지원하지 않는 인증 제공자 (`provider` 값 오류) | 400 Bad Request | `COMMON-0003` |
| 인가 코드 교환 실패 (만료·재사용된 인가 코드, `redirect_uri`·client 정보 불일치 등) | 401 Unauthorized | `AUTH-1005` |
| 인증 제공자 서버 연결 실패 | 401 Unauthorized | `AUTH-1005` |
| 토큰 응답에 ID Token 없음 | 401 Unauthorized | `AUTH-1005` |
| ID Token 검증 실패 (서명·`iss`·`aud`·`exp`) 또는 `sub` 없음 | 401 Unauthorized | `AUTH-1005` |

## [7] 미결정 사항

- 앱 클라이언트용 로그인: 앱에서는 인증 제공자 SDK가 발급한 ID Token을 서버로 보내고, 서버는 토큰 교환 없이 검증만 하는 방식을 별도 기능으로 추가할 예정이다. 이 경우 `aud`는 앱 키 기준으로 검증해야 한다.
- nonce 검증: ID Token 재사용(replay) 방지를 위한 nonce 발급·검증은 아직 적용하지 않았다.
- 소셜 회원의 이메일: 소셜 회원은 이메일이 없으므로, [MEMBER_ME_001](../member/MEMBER_ME_001.md)의 `email` 응답 처리를 정해야 한다.

## [8] 관련 문서

- [AUTH_SIGNIN_001](AUTH_SIGNIN_001.md) — 일반 로그인
- [AUTH_REISSUE_001](AUTH_REISSUE_001.md), [AUTH_SIGNOUT_001](AUTH_SIGNOUT_001.md)
- [MEMBER_SIGNUP_001](../member/MEMBER_SIGNUP_001.md) — 닉네임 생성 규칙
- [`design/ubiquitous-language.md`](../../design/ubiquitous-language.md) — 인증 제공자
