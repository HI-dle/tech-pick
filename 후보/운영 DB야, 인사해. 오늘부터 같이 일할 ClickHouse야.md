---
type: 후보
링크: https://oliveyoung.tech/2026-12-09/clickhouse-olap-offload/
출처: 올리브영
추천자: 강혜주
생성일시: "2026-12-10T00:00"
종류: 블로그
한줄이유:
관련링크: []
태그: [clickhouse, olap, cdc]
선정주차: W06
선정일: 2026-12-10
토론일: 2026-12-17
---

# 개요

- 2026-12-09 게시. 지우아범 (상품 도메인 Back-end Engineer)
- 운영 Aurora MySQL 에서 집계 쿼리가 서비스 요청과 자원을 다퉈 통계 화면이 느려지고, 세일 기간엔 집계 배치까지 부담
- OLTP 는 Aurora, 대량 집계·분석은 ClickHouse Cloud 로 역할 분리. ClickPipes 로 Aurora·DocumentDB 변경분을 CDC 연동
- 결과: 엑셀 다운로드 응답 시간 42~62% 감소, Aurora CPU 최대 54% → 평상시 수준 약 10% 유지

# 글 구성

1. **운영 DB에서 집계 쿼리가 서비스를 느리게 만드는 이유**: 행 단위 저장, 집계 비용, 서비스 요청과의 자원 경쟁
2. **운영 DB 안에서 먼저 검토한 네 가지 방법**: 배치 집계 테이블, VIEW·요약 테이블, 리드 레플리카, 캐시
3. **행 지향 저장과 열 지향 저장의 차이**
4. **OLAP 엔진 선택 기준과 ClickHouse를 고른 이유**: Druid, BigQuery, Redshift, ClickHouse 비교
5. **ClickHouse가 집계에 유리한 구조**: MergeTree 정렬 키·그래뉼, 증분 Materialized View
6. **약 2억 건의 더미 데이터로 진행한 PoC 결과**: Aurora vs ClickHouse Cloud
7. **Debezium과 Kafka 대신 ClickPipes로 구성한 CDC 파이프라인**
8. **운영 DB와 다르게 다뤄야 하는 ClickHouse의 제약**: ReplacingMergeTree 정합성, 단건 조회·대형 JOIN, 실패 시 Aurora 로 넘기지 않는 정책
9. **운영 적용 결과와 다음 적용 영역**: 엑셀 다운로드 우선 이전, 실시간 대시보드·집계 배치 대체 검토

# 키워드

OLAP/OLTP, ClickHouse Cloud, ClickPipes, CDC, Materialized View, ReplacingMergeTree, Aurora MySQL, DocumentDB
