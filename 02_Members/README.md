# Members

개인별 조사, 초안, 실험 결과와 작업 기록을 관리합니다. 이 디렉터리의 내용은 공식 통합 산출물이 아니며, 회의에서 합의된 내용만 `01_Result`에 반영합니다.

## 디렉터리 규칙

```text
02_Members/
├─ 00_Template/
├─ 01_강종혁/
├─ 02_김기정/
├─ 03_안의찬/
├─ 04_전진성/
└─ 05_정원필/
```

- 두 자리 번호는 이름의 가나다순으로 부여하고 이후 고정합니다.
- 각 개인 디렉터리는 공통 시나리오 작업 폴더와 `01_Result`의 12개 산출물 폴더를 사용합니다.
- 파일명에는 가능하면 `SFR-001`, `UC-001`, `ADR-0001`과 같은 식별자를 사용합니다.
- 개인 작업 PR은 작성자가 직접 병합할 수 있지만, 공개 가능 여부와 충돌 여부를 반드시 확인합니다.

## 개인 디렉터리 공통 구조

```text
NN_이름/
├─ README.md
├─ 00_시나리오/
├─ 01_SW_Functional_Requirements/
├─ 02_Context_Diagram/
├─ 03_UseCase_Diagram/
├─ 04_SRS/
├─ 05_Quality_Attribute_Scenarios/
├─ 06_ADR/
├─ 07_Sequence_Diagrams/
├─ 08_Class_Diagrams/
├─ 09_Design_Patterns/
├─ 10_SDD/
├─ 11_Interface_Skeleton/
└─ 12_LLM_Generated_Code/
```

각 폴더에는 개인의 초안과 조사 내용을 기록합니다. 회의에서 합의된 내용만 `01_Result`에 별도로 반영합니다.

