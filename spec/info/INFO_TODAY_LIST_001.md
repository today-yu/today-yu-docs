---
id: INFO_TODAY_LIST_001
title: 오늘의 정보 조회
context: info
api: GET /api/v1/infos/today
---

# INFO_TODAY_LIST_001. 오늘의 정보 조회

## [1] 접근 권한

- `MEMBER` 역할을 가진 회원 (이미 로그인된 사용자)

## [2] 사전 조건

- 유효한 Access Token으로 인증된 상태
- 오늘의 정보는 요청 시점에 선정하지 않고, 노출일별로 저장된 오늘의 정보를 조회한다.
  - 같은 노출일에 오늘의 정보가 여러 개일 수 있으며, 같은 노출일에 같은 정보는 한 번만 저장된다.
  - 오늘의 정보 지정·선정은 이 문서의 범위가 아니다.

## [3] 입력

| 이름 | 위치 | 타입 | 제약 |
| --- | --- | --- | --- |
| Authorization | Header | String | 필수, `Bearer {AccessToken}` 형식 |

- 조회할 날짜는 입력받지 않는다. 서버가 조회 시각 기준으로 정한다.
- 페이징, 카테고리 필터, 정렬 기준은 입력받지 않는다.

## [4] 처리 로직

1. 조회 시각의 `Asia/Seoul` 기준 날짜를 노출일로 하는 오늘의 정보를 지정한 순서(먼저 지정된 순)로 조회한다.
   - 연결된 정보가 존재하지 않는 오늘의 정보는 제외한다.
   - 오늘의 정보가 없으면 빈 배열을 응답한다.
2. 각 정보의 '도움이 되는 정보에요'(HelpfulMark) 수를 조회한다. 표시가 없는 정보는 0으로 응답한다.
   - 누적 수이며, [INFO_LIST_001](INFO_LIST_001.md)과 같다.
3. 요청한 회원의 각 정보에 대한 스크랩 여부를 조회한다.

## [5] 정상 출력

`200 OK`

- 응답 메시지: `오늘의 정보 조회에 성공하였습니다.`
- `data`는 오늘의 정보 배열이며, 배열 순서가 지정한 순서다. (없으면 빈 배열)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| [].infoId | Long | 정보 ID |
| [].category | String | 카테고리. `ACADEMIC`(학사), `STUDY`(학업), `CAREER`(취업), `SCHOLARSHIP`(장학), `FACILITY`(시설), `WELFARE`(복지), `FOOD_AND_CAFE`(맛집·카페) |
| [].title | String | 제목 |
| [].helpfulMarkCount | long | '도움이 되는 정보에요' 누적 수 |
| [].updatedAt | LocalDateTime | 최종 수정 시각 |
| [].scrapped | boolean | 요청한 회원의 스크랩 여부 |

- 응답 형식은 [INFO_POPULAR_LIST_001](INFO_POPULAR_LIST_001.md)의 배열 원소와 같다.
- 빈 배열일 때 섹션 숨김·안내 문구 표시는 클라이언트에서 처리한다.

## [6] 예외

| 상황 | 응답 | 에러 코드 |
| --- | --- | --- |
| Access Token 검증 실패 | [공통 사항](../README.md#인증이-필요한-api의-access-token-검증) 참고 | |

## [7] 관련 문서

- [INFO_LIST_001](INFO_LIST_001.md) — 정보 목록 조회
- [INFO_DETAIL_001](INFO_DETAIL_001.md) — 정보 상세 조회
- [INFO_POPULAR_LIST_001](INFO_POPULAR_LIST_001.md) — 최근 인기 정보 조회
- [`design/ubiquitous-language.md`](../../design/ubiquitous-language.md) — 정보, 오늘의 정보, 도움이 되는 정보에요
