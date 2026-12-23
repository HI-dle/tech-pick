---
type: 후보
링크: https://cloud.google.com/blog/ko/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks?hl=ko
출처: Google Cloud
추천자: 강혜주
생성일시: "2026-12-23T23:08"
종류: 블로그
한줄이유:
관련링크: []
태그: [ai, agent, security, threat-intelligence]
선정주차:
선정일:
토론일:
---

# 개요

- 2026-10-30 게시. Google Threat Intelligence Group·Mandiant
- LLM 기반 자율형 공격 프레임워크(ARTEX, PentAGI 등)가 실제 침해 사고에서 쓰인 정황을 2026년 8월 말부터 관찰한 분석
- 일부 사례에서 에이전트가 내부망 이동, 데이터베이스 공격, 유출 준비의 상당 부분을 사람 개입 없이 수행
- 실행은 수 초 단위로 빠르지만 시행착오가 많아 로그와 포렌식 흔적이 많이 남음
- 공격자의 LLM 활용을 7단계로 나누고 현재를 5단계로 평가. 방어는 5개 계층으로 제안

# 글 구성

1. **현장 분석 및 관찰 결과**
2. **ARTEX 프레임워크 상세 분석**: Go 로 작성된 멀티 에이전트 공격 플랫폼. 원본 저장소 삭제 뒤에도 포크·변종 확산
3. **실제 공격 집단들의 ARTEX 도입 동향**
4. **인간 해커 vs ARTEX 에이전트**: 결정적인 차이점
5. **웹쉘 제작 및 자율 실행 메커니즘 분석**: 공격 단계별 관찰 기법 표 포함
6. **PentAGI 공격 프레임워크**: 목표만 입력하면 격리된 샌드박스에서 모의침투를 자동화
7. **자율형 공격 프레임워크의 진화 단계와 향후 전망**
8. **AI 기반 공격에 맞서는 5단계 방어 체계**: 제어 평면 보호, 계정·보안 키 최소화, 구성 보호와 공격 경로 축소, 애플리케이션 가드레일, 행동 기반 탐지
9. **Google SecOps를 통한 실전 위협 차단 안내**

# 키워드

ARTEX, PentAGI, 멀티 에이전트, C2, 최소 권한, 단기 자격 증명, 속도 제한, 행동 기반 탐지, GTIG, Mandiant
