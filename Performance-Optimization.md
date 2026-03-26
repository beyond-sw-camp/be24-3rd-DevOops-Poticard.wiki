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
| 지표 | 개선 전 (Legacy) | 1차 개선 (Paging) | 2차 개선 (EntityGraph) |
| :--- | :---: | :---: | :---: |
| **nGrinder TPS** | **13.3** | **약 45.0** | **약 72.0** |
| **MTT (Avg Time)** | **8,224 ms** | **약 1,500 ms** | **617.73 ms** |
| **Jaeger Spans** | 250+ | 50+ | **2 (Optimized)** |
| **System Status** | CPU 95% 이상 | CPU 70% 대 | CPU 50% 대 안정 |

### 3. 기술적 분석
* **개선 전**: 모든 채팅방 정보를 메모리에 올려 처리하려다 보니 Vuser 120 수준에서 서버 마비(응답 8초 초과).
* **1차 개선 (Paging)**: `Pageable`을 적용하여 한 번에 처리하는 데이터 양을 제한, DB I/O 부하를 분산함.
* **2차 개선 (@EntityGraph)**: JPA의 Fetch Join을 활용해 연관된 엔티티를 단일 쿼리로 조회. Jaeger 분석 결과 Span 수가 2개로 줄어들며 쿼리 효율 극대화.

### 🖼️ 관련 지표 스크린샷
* **nGrinder (개선 전/후 TPS 비교)**
    * ![nGrinder_Case1_Legacy](이미지_링크_넣기)
* **Jaeger (Trace 분석)**
    * ![Jaeger_Case1_Trace](이미지_링크_넣기)
* **Monitoring (CPU/Heap)**
    * ![Grafana_Case1_Metrics](이미지_링크_넣기)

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