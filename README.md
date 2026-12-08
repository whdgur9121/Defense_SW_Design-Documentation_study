# 방위산업 SW 설계 및 문서화 스터디

방위산업 소프트웨어의 요구사항 분석부터 아키텍처·상세설계·인터페이스 구현과 코드 리뷰까지 한 사이클로 수행하며, 그 과정과 산출물을 문서화하는 스터디입니다.

> 이 저장소는 공개 저장소입니다. 공개 출처로 확인할 수 있는 정보와 학습용 모의 데이터만 사용하며, 군사기밀·대외비·회사 내부자료·개인정보·인증정보는 저장하지 않습니다.

## 목표

- 요구사항에서 구현까지 이어지는 SW 설계 흐름을 경험합니다.
- 모든 설계 결정에 근거와 추적성을 남깁니다.
- 동일한 6주 과정을 총 2회 수행합니다.
- 1사이클 종료 후 피드백을 반영해 디렉터리 구조와 진행 방식을 보완합니다.

## 대상 시스템

설계 대상은 **교전통제 모의기**입니다. 다음 시스템은 외부 컴포넌트로 취급하며, 교전통제 모의기와 UDP로 통신합니다.

- 운용 통제기
- 공중위협 모의기
- 대공유도탄 모의기

```mermaid
flowchart LR
    OCC[운용 통제기] <-->|UDP| ECS[교전통제 모의기]
    ATS[공중위협 모의기] <-->|UDP| ECS
    SAM[대공유도탄 모의기] <-->|UDP| ECS
```

## 산출물

| 번호 | 산출물 | 디렉터리 |
|---:|---|---|
| 01 | SW 기능 요구사항 | [`01_SW_Functional_Requirements`](01_Result/01_SW_Functional_Requirements/) |
| 02 | Context Diagram | [`02_Context_Diagram`](01_Result/02_Context_Diagram/) |
| 03 | Use Case Diagram | [`03_UseCase_Diagram`](01_Result/03_UseCase_Diagram/) |
| 04 | SRS | [`04_SRS`](01_Result/04_SRS/) |
| 05 | 품질속성 시나리오 | [`05_Quality_Attribute_Scenarios`](01_Result/05_Quality_Attribute_Scenarios/) |
| 06 | ADR | [`06_ADR`](01_Result/06_ADR/) |
| 07 | 시퀀스 다이어그램 | [`07_Sequence_Diagrams`](01_Result/07_Sequence_Diagrams/) |
| 08 | 클래스 다이어그램 | [`08_Class_Diagrams`](01_Result/08_Class_Diagrams/) |
| 09 | 디자인 패턴 | [`09_Design_Patterns`](01_Result/09_Design_Patterns/) |
| 10 | SDD | [`10_SDD`](01_Result/10_SDD/) |
| 11 | 클래스 껍데기 및 인터페이스 | [`11_Interface_Skeleton`](01_Result/11_Interface_Skeleton/) |
| 12 | LLM 생성 코드 | [`12_LLM_Generated_Code`](01_Result/12_LLM_Generated_Code/) |

산출물 사이의 연결은 [`TRACEABILITY.md`](01_Result/TRACEABILITY.md)에 기록합니다.

## 마일스톤

| 주차 | 일정 | 활동 | 주요 결과 |
|---:|---|---|---|
| 1주차 | 화 | 운영 규칙과 마일스톤 확정, 최초 요구사항 도출 | 초기 요구사항 |
| 1주차 | 토 | 개인별 기능 요구사항 검토 및 확정 | SW 기능 요구사항 |
| 2주차 | 화 | 개인별 Context/Use Case Diagram 검토 및 통합 | Context/Use Case Diagram |
| 2주차 | 금 | 개인별 SRS 통합 및 SRR(Software Requirements Review) 수행 | SRS |
| 3주차 | 화 | 품질속성 시나리오와 제약사항 검토 및 확정 | 품질속성 시나리오, 제약사항 |
| 3주차 | 금 | 품질속성 기반 아키텍처 후보와 근거 논의 | 아키텍처 드라이버와 근거 |
| 4주차 | 화 | 아키텍처·프레임워크 결정 및 ADR 작성 | ADR |
| 4주차 | 금 | CSC/CSU 식별 및 상호작용 구체화 | 시퀀스 다이어그램 |
| 5주차 | 화 | 클래스 구조·디자인 패턴·STL/RAII 적용 검토 | 클래스 다이어그램, 패턴, 추가 제약사항 |
| 5주차 | 금 | 개인별 SDD 통합 및 SDR(Software Design Review) 수행 | SDD |
| 6주차 | 화 | 클래스 껍데기와 인터페이스 구현 | 인터페이스 코드 |
| 6주차 | 금 | LLM 생성 코드 비교 및 코드 리뷰 | 검토된 구현 코드와 리뷰 기록 |

## 저장소 구조

```text
.
├─ 01_Result/            # 회의를 통해 확정된 공식 산출물
├─ 02_Members/           # 개인별 조사, 초안 및 작업 기록
├─ 03_Meeting_Minutes/   # Result 반영 근거가 되는 회의록
└─ .github/              # PR 템플릿과 자동 검사
```

## 협업 방식

1. 상시 유지하는 브랜치는 `master` 하나로 합니다.
2. 작업할 때만 임시 브랜치를 만들고 PR 병합 후 삭제합니다.
3. 개인 작업은 `02_Members/NN_이름/`에 작성합니다.
4. 개인 디렉터리만 변경하는 PR은 별도 승인을 요구하지 않습니다.
5. `01_Result/`를 변경하는 PR은 관련 회의록을 `03_Meeting_Minutes/`에 함께 추가하고 통합 검토를 거칩니다.
6. PR은 squash merge하여 변경 단위를 명확하게 유지합니다.

브랜치 이름 예시는 다음과 같습니다.

```text
member/01-name/sfr-001
result/srs-integration
result/adr-0001
```

## 스터디 규칙

- 반대 의견에는 판단 근거와 가능한 대안을 함께 제시합니다.
- 이해와 구체화를 위한 질문은 자유롭게 진행합니다.
- 회의 녹음은 참석자 전원의 사전 동의를 받은 경우에만 진행합니다.
- 공개 저장소에는 녹음 원본을 올리지 않고 정리된 회의록만 게시합니다.
- 외부 자료를 인용할 때는 출처와 라이선스를 기록합니다.

