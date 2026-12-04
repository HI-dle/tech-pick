---
type: 후보
링크: https://discord.com/blog/behind-the-scenes-of-the-3-25-26-voice-outage
출처: Discord
추천자: 박지은
생성일시: "2026-11-30T00:00"
종류: 블로그
한줄이유:
관련링크: ["https://discord.com/blog/how-we-moved-discord-voice-to-the-edge"]
태그: [incident, postmortem, elixir, kubernetes]
선정주차: W05
선정일: 2026-12-04
토론일: 2026-12-09
---

# 개요

- 2026-04-29 게시. Bo Ingram, Stephen Birarda (Realtime / Audio·Video Infrastructure)
- 2026-03-25 음성·영상 장애 사후 분석
- 쿠버네티스 마이그레이션 중 설정 변경 하나로 세션 서버가 한꺼번에 꺼짐 → 재연결 폭주 → 음성 동기화 서비스 메일박스 적체 → 음성 전체 마비로 번진 연쇄 장애

# 글 구성

1. **The Buildup**: Elixir 세션 서비스의 배포 방식과 상태 프로세스 모니터링. 리소스 조정 PR이 출발점
2. **Dropping Sessions**: 파드 절반 종료 → 세션 17%가 핸드오프 없이 끊기고 `DOWN` 메시지 대량 발생
3. **Reconnecting Users**: 게이트웨이 재연결로 노드 메모리 고갈, 다른 존으로 확산
4. **Overloading Voice Syncers**: SFU 연결 요청 폭주로 `Holster.Pool`·`gun` 프로세스 메일박스가 쌓여 etcd 등록까지 끊김
5. **Bringing Voice Back Online**: 인스턴스 재시작 → 클러스터 재시작 → 속도 제한·노드 증설로 복구
6. **Making Improvements**: 파드 축소를 막는 admission webhook, `PartitionSupervisor` 도입, 속도 제한 조정, 모니터링 추가
7. **Guided by Constraints**: 병목을 공급 증설과 수요 감소 중 무엇으로 풀지에 대한 관점

# 키워드

Kubernetes, Elixir/BEAM, GenServer, Process.monitor, SFU, etcd, 연쇄 장애(cascading failure), 백프레셔
