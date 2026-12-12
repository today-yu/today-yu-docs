---
id: MEMBER_PASSWORD_CHANGE_001
title: 비밀번호 변경
context: member
api: PATCH /api/v1/members/password
---

# MEMBER_PASSWORD_CHANGE_001. 비밀번호 변경

## [1] 접근 권한

- `MEMBER` 역할을 가진 회원 (이미 로그인된 사용자)
- 로그인한 회원 본인의 비밀번호만 변경한다.
- 로컬 계정(일반 회원가입 계정)이 있는 회원만 변경할 수 있다.

## [2] 사전 조건

- 유효한 Access Token으로 인증된 상태

## [3] 입력

| 이름 | 위치 | 타입 | 제약 |
| --- | --- | --- | --- |
| Authorization | Header | String | 필수, `Bearer {AccessToken}` 형식 |
| currentPassword | Body | String | 필수, 8자 이상 20자 이하 |
| newPassword | Body | String | 필수, 8자 이상 20자 이하 |

- 변경 대상 회원은 Access Token으로 인증된 회원으로 정해지며, 별도의 회원 ID를 입력받지 않는다.

## [4] 처리 로직

1. 인증된 회원의 회원 ID로 회원(Member)을 조회한다.
2. 회원의 로컬 계정(LocalAccount)을 확인한다.
   - 로컬 계정이 없는 회원(소셜 계정만 있는 회원)이면 예외가 발생한다.
3. 입력한 현재 비밀번호가 로컬 계정의 비밀번호와 일치하는지 확인한다.
4. 새 비밀번호를 암호화하여 로컬 계정의 비밀번호를 변경한다.

## [5] 정상 출력

`200 OK`, 응답 데이터 없음

```json
{
  "message": "비밀번호 변경에 성공하였습니다.",
  "data": null
}
```

## [6] 예외

| 상황 | 응답 | 에러 코드 |
| --- | --- | --- |
| Access Token 검증 실패 | [공통 사항](../README.md#인증이-필요한-api의-access-token-검증) 참고 | |
| `currentPassword`, `newPassword` 누락, 공백 또는 길이 오류 | 422 Unprocessable Content | `COMMON-0002` |
| 회원 없음 | 404 Not Found | `MEMBER-1002` |
| 로컬 계정이 없는 회원 (소셜 계정만 있는 회원) | 400 Bad Request | `MEMBER-1003` |
| 현재 비밀번호 불일치 | 400 Bad Request | `MEMBER-1004` |

- 토큰의 회원이 존재하지 않으면 일반적으로 인증 단계에서 `AUTH-1001`(401)로 응답한다. `MEMBER-1002`는 인증 이후 조회 시점에 회원이 존재하지 않는 경우에만 응답한다.

## [7] 관련 문서

- [MEMBER_SIGNUP_001](MEMBER_SIGNUP_001.md) — 일반 회원가입
- [MEMBER_PASSWORD_RESET_ISSUE_001](MEMBER_PASSWORD_RESET_ISSUE_001.md) — 비밀번호 초기화 인증 코드 발급
- [`design/ubiquitous-language.md`](../../design/ubiquitous-language.md) — 계정
