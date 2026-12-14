---
id: INFO_POPULAR_LIST_001
title: 최근 인기 정보 조회
context: info
api: GET /api/v1/infos/popular
---

# INFO_POPULAR_LIST_001. 최근 인기 정보 조회

## [1] 접근 권한

- `MEMBER` 역할을 가진 회원 (이미 로그인된 사용자)

## [2] 사전 조건

- 유효한 Access Token으로 인증된 상태
- 최근 인기 정보는 요청 시점에 집계하지 않고, 매일 자정에 집계·저장된 결과를 조회한다. 집계 규칙은 [인기 정보 집계](#인기-정보-집계)를 따른다.

## [3] 입력

| 이름 | 위치 | 타입 | 제약 |
| --- | --- | --- | --- |
| Authorization | Header | String | 필수, `Bearer {AccessToken}` 형식 |

- 페이징, 카테고리 필터, 정렬 기준은 입력받지 않는다.

## [4] 처리 로직

1. 저장된 인기 정보를 순위 오름차순으로 조회한다. (최대 4개)
   - 저장된 인기 정보가 없으면 빈 배열을 응답한다.
2. 각 인기 정보의 '도움이 되는 정보에요'(HelpfulMark) 수를 조회한다. 표시가 없는 정보는 0으로 응답한다.
   - 집계 기간 내 수가 아닌 누적 수이며, [INFO_LIST_001](INFO_LIST_001.md)과 같다.
3. 요청한 회원의 각 정보에 대한 스크랩 여부를 조회한다.

### 인기 정보 집계

- 시점: 매일 00:00 (`Asia/Seoul`)에 기존 인기 정보를 모두 지우고 새 집계 결과로 교체한다.
- 기간: 집계일 기준 `[7일 전 00:00, 당일 00:00)`
- 순위 기준
  1. 기간 내 '도움이 되는 정보에요' 수 내림차순
  2. 수가 같으면 최종 수정 시각(`updatedAt`) 내림차순
  3. 최종 수정 시각도 같으면 정보 ID 내림차순
- 상위 4개를 선정하며, 기간 내 반응이 있는 정보가 4개 미만이면 나머지를 최근 갱신된 정보로 채운다. 전체 정보가 4개 미만이면 있는 만큼 선정한다.

## [5] 정상 출력

`200 OK`

- 응답 메시지: `최근 인기 정보 조회에 성공하였습니다.`
- `data`는 인기 정보 배열이며, 배열 순서가 순위다. (1위가 첫 번째, 없으면 빈 배열)

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| [].infoId | Long | 정보 ID |
| [].category | String | 카테고리. `ACADEMIC`(학사), `STUDY`(학업), `CAREER`(취업), `SCHOLARSHIP`(장학), `FACILITY`(시설), `WELFARE`(복지), `FOOD_AND_CAFE`(맛집·카페) |
| [].title | String | 제목 |
| [].helpfulMarkCount | long | '도움이 되는 정보에요' 누적 수 |
| [].updatedAt | LocalDateTime | 최종 수정 시각 |
| [].scrapped | boolean | 요청한 회원의 스크랩 여부 |

- 빈 배열일 때 섹션 숨김·안내 문구 표시는 클라이언트에서 처리한다.

## [6] 예외

| 상황 | 응답 | 에러 코드 |
| --- | --- | --- |
| Access Token 검증 실패 | [공통 사항](../README.md#인증이-필요한-api의-access-token-검증) 참고 | |

## [7] 관련 문서

- [INFO_LIST_001](INFO_LIST_001.md) — 정보 목록 조회
- [INFO_DETAIL_001](INFO_DETAIL_001.md) — 정보 상세 조회
- [INFO_HELPFUL_MARK_REGISTER_001](INFO_HELPFUL_MARK_REGISTER_001.md) — '도움이 되는 정보에요' 표시
- [`design/ubiquitous-language.md`](../../design/ubiquitous-language.md) — 정보, 도움이 되는 정보에요
