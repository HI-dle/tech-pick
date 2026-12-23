---
type: 후보
링크: https://engineering.fb.com/2020/12/10/web/how-instagram-suggests-new-content/
출처: Meta (Instagram)
추천자: 박지은
생성일시: "2026-12-23T23:08"
종류: 블로그
한줄이유:
관련링크: []
태그: [recommendation, ranking, embedding, ml]
선정주차: W08
선정일: 2026-12-23
토론일: 2027-01-07
---

# 개요

- 2020-12-10 게시. Amogh Mahapatra (Instagram)
- 피드 끝에 팔로우하지 않은 계정의 게시물을 보여주는 추천 게시물(Suggested Posts)의 설계 기록. 2020년 8월 출시
- 설계 원칙은 "Feels Like Home": 홈 피드를 이어서 보는 느낌
- 사용자의 활동에서 관심 계정·게시물(시드)을 찾아 비슷한 후보를 모으고, 반응 확률을 합친 점수로 순위 결정
- 로그 수집·저장 방법과 실제 가중치 값은 글에 없음

# 글 구성

1. **Design principle**: 홈 피드와 탐색 탭의 중간에 해당하는 추천
2. **System overview**: 후보 생성 → 후보 선택의 2단계. 팔로우 기반 추천과 활동 기반 추천의 차이
3. **Candidate generation**: 시드를 KNN 파이프라인에 넣어 비슷한 계정·게시물 탐색
	- 임베딩 유사도: 사용자가 반응한 계정의 순서를 문장 속 단어처럼 학습
	- 동시 발생 유사도: 함께 반응이 나온 게시물 쌍의 빈도 집계
4. **Cold start problem**: 1·2단계 연결 계정까지 탐색, 신규 사용자는 인기 게시물로 시작
5. **Candidate selection**: 좋아요·댓글·저장과 관심 없음 등의 확률을 하나의 점수로 결합. MTML, GBDT, LambdaRank 사용
6. **Feels Like Home**: 홈에서 얻은 시드 우선, 최신성·미디어 종류 비율을 홈 피드와 비슷하게 유지

# 키워드

Candidate Generation, Ranking, Seed, KNN, Account Embedding, Co-occurrence, Cold Start, MTML, GBDT, LambdaRank, NDCG, Bayesian Optimization
