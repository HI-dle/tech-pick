---
type: 후보
링크: https://clova.ai/tech-blog/%EC%86%8D%EB%8F%84%EC%99%80-%EB%B9%84%EC%9A%A9%EC%9D%98-%EC%97%B4%EC%87%A0-%EB%A9%80%ED%8B%B0%EB%AA%A8%EB%8B%AC-ai-%ED%95%99%EC%8A%B5%EC%9D%84-%EA%B0%89%EC%95%84%EB%A8%B9%EB%8A%94-%EC%9D%B4
출처: CLOVA
추천자: 한지훈
생성일시: "2026-12-10T00:00"
종류: 블로그
한줄이유:
관련링크: ["https://developer.nvidia.com/ko-kr/blog/how-naver-cloud-accelerates-multimodal-pre-training-with-nvidia-megatron-bridge/"]
태그: [ai, multimodal, gpu, training]
선정주차:
선정일:
토론일:
---

# 개요

- 2026-08-13 게시. 네이버클라우드 (HyperCLOVA X)
- 멀티모달 사전학습에서 Pack 마다 이미지 토큰 수가 달라 GPU 별 비전 인코더 연산량이 달라짐 → 빠른 GPU 가 느린 GPU 를 기다리는 Straggler 문제
- 패킹은 그대로 두고 매 Global Batch 마다 GPU 간 Pack 을 재배치해 부하를 맞추고, 재배치 통신은 계산과 겹쳐(Overlap) 숨김
- 결과: 학습 결과(Loss)는 동일, 이 최적화 단독 처리량 13.3% 향상 (30B MoE 기준 전체 최적화 합산 50.2%)
- 관련링크: 네 가지 최적화 영역 전체를 다룬 NVIDIA 개발자 블로그 글

# 글 구성

1. **Sequence Packing**: 길이가 다른 샘플을 고정 길이에 채워 패딩 줄이기 (Greedy Bin-packing)
2. **같은 상자, 다른 무게**: 토큰 수가 같아도 이미지 토큰 수에 따라 연산량이 달라 생기는 GPU 간 대기
3. **첫 번째 시도 (2D 패킹)**: 이미지 토큰 예산 추가 → 패킹 효율 99% → 66% 로 실패
4. **GPU끼리 바꿔 들기**: Global Batch 마다 Pack 재배치
5. **통신을 계산 시간 뒤에 숨기기 (Overlap)**: 백그라운드 스레드 + CUDA 스트림
6. **결과**: Loss 곡선 동일, 처리량 향상

# 키워드

Sequence Packing, Straggler, Data Parallelism, Gradient Accumulation, Computation-communication Overlap, Megatron Bridge, HyperCLOVA X
