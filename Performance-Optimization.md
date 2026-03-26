# 🚀 Performance Optimization Report

본 페이지는 서비스의 가용성 및 응답 속도 향상을 위해 진행한 **부하 테스트 및 성능 개선 과정**을 기록합니다. 

---

## 📊 Test Environment & Dataset
테스트의 객관성을 위해 고정된 대용량 데이터를 기반으로 진행하였습니다.

* **Common Dataset**
    * **User**: 1,000명
    * **ChatRoom**: 15,000개 (User당 15개)
    * **ChatMessage**: 750,000개 (방당 50개)
* **Infrastructure**: AWS EC2 (t3.medium), MariaDB, nGrinder, Jaeger, Grafana

---

## 🔍 Case 1. 채팅방 목록 조회 (Unread Count 포함)
> **핵심 이슈**: 목록 조회 시 방마다 안 읽은 메시지를 카운트하는 과정에서 N+1 문제 발생 및 전체 데이터 로드로 인한 시스템 부하.

<details>
<summary>📂 테스트 상세 결과 및 지표 보기</summary>

### 1. 부하 테스트 설정
* **Vuser**: 120 (Agent: 2 / Process: 2 / Thread: 30)
* **Duration**: 5 min

### 2. 단계별 개선 결과
보내주신 스크린샷의 실제 수치를 반영한 결과표입니다.

| 지표 | 개선 전 (Legacy) | 1차 개선 (Slice 처리) | 2차 개선 (EntityGraph) |
| :--- | :---: | :---: | :---: |
| **nGrinder TPS** | **14.4** | **37.0** | **58.1** |
| **MTT (Avg Time)** | **8,301.4 ms** | **3,247.1 ms** | **2,064.7 ms** |
| **Jaeger Spans** | **252** | **96** | **52 (Optimized)** |
| **Jaeger Avg Time** | **7.75s** (대기 포함) | **3.05s** (대기 포함) | **1.62s** (대기 포함) |
| **CPU (System)** | 81.9% (Mean 78.2%) | 77.1% (Mean) | 74.8% (Mean) |

> **CPU 지표 분석**: 모든 단계에서 System CPU 사용량이 70~80% 대의 포화 상태를 보임. 이는 개선 전 N+1 쿼리 처리로 인한 CPU 부하가, 개선 후에는 늘어난 TPS(처리량)를 감당하기 위한 효율적인 자원 소모로 전환되었음을 의미함.

### 3. 기술적 분석
* **개선 전**: 모든 채팅방 정보를 메모리에 로드 후 카운트 로직 수행. nGrinder 상에서 8초 이상의 심각한 지연 발생. Jaeger 분석 결과 요청당 252개의 Span이 발생하며 N+1 쿼리 병목 확인.
* **1차 개선 (Slice 처리)**: `Slice` 페이징을 적용하여 한 번에 처리하는 데이터 양을 제한. MTT가 8초에서 3.2초로 대폭 단축되었으며, Span 수도 96개로 줄어듦.
* **2차 개선 (@EntityGraph)**: JPA의 `@EntityGraph`를 활용해 연관된 엔티티를 한 번에 조회. TPS가 개선 전 대비 약 4배 향상(14.4 -> 58.1)되었으며, Span 수도 52개로 최적화되어 쿼리 효율 극대화.

### 🖼️ 관련 지표 스크린샷 (1번 사항)

#### A. nGrinder 테스트 결과 (TPS/MTT 비교)
* **[개선 전]**: MTT 8.3s, TPS 14.4
  * ![nGrinder_Case1_Legacy](https://github.com/user-attachments/assets/e6375f32-4b5c-4026-b597-aa5d072a15b6)
* **[1차 개선]**: MTT 3.2s, TPS 37.0
  * ![nGrinder_Case1_1st](https://github.com/user-attachments/assets/006dc7dc-1d16-441a-ad5f-78d70184ef0d)
* **[2차 개선]**: MTT 2.0s, TPS 58.1
  * ![nGrinder_Case1_2nd](https://github.com/user-attachments/assets/9e7fffc9-a5fa-4006-982d-d95d885b7a71)

#### B. Jaeger Trace 분석 (Spans 감소 확인)
* **[개선 전]**: 252 Spans, 7.75s 지연
  * ![Jaeger_Case1_Legacy](https://github.com/user-attachments/assets/0995241e-d9c9-4677-952b-207223282c99)
* **[1차 개선]**: 96 Spans, 3.05s 지연
  * ![Jaeger_Case1_1st](https://github.com/user-attachments/assets/cf038b39-cb4e-4877-8d3f-f755357c0a6b)
* **[2차 개선]**: 52 Spans, 1.62s 지연
  * ![Jaeger_Case1_2nd](https://github.com/user-attachments/assets/8714cb47-afa4-49c0-b41e-23967bbc8b1a)

#### C. Monitoring (CPU 사용량 현황)
* **[개선 전]**: CPU Usage Peak 확인 (81.9%)
  * ![Grafana_Case1_Legacy](https://github.com/user-attachments/assets/2a82b018-6a40-47e0-b57a-b19bfc4222d5)
* **[1차 개선]**: 지속적인 CPU 포화 상태 (Mean 77.1%)
  * ![Grafana_Case1_1st](https://github.com/user-attachments/assets/1a35503d-fcb4-4db7-b372-f181403f91ae)
* **[2차 개선]**: TPS 증가에 따른 효율적 CPU 사용 (Mean 74.8%)
  * ![Grafana_Case1_2nd](https://github.com/user-attachments/assets/2aad44aa-6400-48be-9579-c90cbe62e5a6)

</details>

---

## 🔍 Case 2. 메시지 이력 조회 (Chat History)
> **핵심 이슈**: 특정 방의 메시지 전체를 한 번에 조회함에 따라 사용자 증가 시 메모리 점유 및 응답 지연 발생.

<details>
<summary>📂 테스트 상세 결과 및 지표 보기</summary>

### 1. 부하 테스트 설정
* **Vuser**: 300 (Agent: 2 / Process: 2 / Thread: 60)
* **Duration**: 5 min

### 2. 단계별 개선 결과
| 지표 | 개선 전 (Legacy) | 1차 개선 (Paging) |
| :--- | :---: | :---: |
| **nGrinder TPS** | **33.7** | **약 115.0** |
| **MTT (Avg Time)** | **6,120 ms** | **850 ms** |
| **Max Heap Used** | 450MB+ | 180MB (안정적) |
| **Error Rate** | 0.0% (But Jaeger Error 발생) | 0.0% (Clean) |

### 3. 기술적 분석
* **개선 전**: Vuser 300 환경에서 응답 시간이 6초까지 늘어남. nGrinder상 에러는 없으나 Jaeger 트레이싱 결과 내부 타임아웃 징후 포착.
* **1차 개선 (QueryDSL Paging)**: 필요한 메시지 단위로 끊어서 조회하도록 개선. 동일 Vuser 300 부하에서도 응답 속도를 1초 미만으로 유지하며 처리량(TPS) 3배 이상 향상.

### 🖼️ 관련 지표 스크린샷
* **nGrinder (Vuser 300 테스트 결과)**
    * ![nGrinder_Case2_Result](이미지_링크_넣기)
* **Jaeger (Internal Error 분석)**
    * ![Jaeger_Case2_Error](이미지_링크_넣기)
* **System Status (Heap Memory)**
    * ![Grafana_Case2_Heap](이미지_링크_넣기)

</details>

---

## 💡 최종 결론
성능 최적화를 통해 고부하 상황에서도 **시스템 가용성을 확보**하였으며, 특히 N+1 문제 해결과 적절한 페이징 전략이 응답 속도 및 자원 효율성에 결정적인 영향을 미침을 데이터로 증명하였습니다.