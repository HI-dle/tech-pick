---
type: 후보
링크: https://discord.com/blog/how-we-moved-discord-voice-to-the-edge
출처: Discord
추천자: 박지은
생성일시: "2026-11-30T00:00"
종류: 블로그
한줄이유:
관련링크: ["https://discord.com/blog/behind-the-scenes-of-the-3-25-26-voice-outage"]
태그: [network, edge, rust, infra]
선정주차:
선정일:
토론일:
---

# 개요

- 2026-06-09 게시. David Chen (Audio/Video Infrastructure)
- 음성·영상 서버를 약 30개 도시 중심 구조에서 Cloudflare 엣지(300여 개 도시)로 옮긴 1년 기록
- 교훈: 지리적으로 가까운 서버가 항상 좋은 건 아님 (호스트 배치, 망 경로 문제)
- 결과: 음성·영상 트래픽 80% 이상이 엣지에서 처리, 유럽·라틴아메리카 패킷 손실 감소

# 글 구성

1. **A Different Shape of Network**: 대형 데이터센터 중심 클라우드 vs PoP 중심 구조. 실시간 UDP를 엣지에서 처리하는 이유
2. **Two Regions, Two Surprises**
	- Iceland: 로컬 통화는 좋아졌지만 혼합 지역 통화 지연 2.7배
	- Rotterdam: 통신사 망 혼잡으로 품질 저하 → 10일 만에 롤백, 피어링 점검을 롤아웃 기준으로
3. **What Changed**: 마이그레이션 순서·속도를 바꾼 판단
4. **Discovery: Hosts Dial In**: 호스트가 스스로 등록하는 디스커버리. Valkey로 etcd 부하 줄임
5. **Hosts as Spot Instances**: 언제든 회수되는 호스트에 맞춘 배포 (재시작 대신 재생성, 워커 밀도 조정)
6. **The Twenty-five-second(!) Hangs**: 25초 멈춤 → 페이지 캐시 플러시 문제
7. **The European Ping Spikes**: eBPF 프로브로 추적. Tokio의 write starvation, softirq noisy neighbor를 CPU 어피니티·RPS로 해결

# 키워드

Cloudflare, PoP, SFU, UDP, Valkey, etcd, eBPF, Rust/Tokio, softirq
