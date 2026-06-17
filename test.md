# Test Report

## 1. 검증 목적

`dummy_scatter_data2` 파일을 별도로 생성해도 현재 산포도 HTML이 정상 동작하는지 확인했다.

확인 범위는 다음과 같다.
- 지역단 수와 지점 수를 1.3배 수준으로 확장해도 렌더링이 되는지
- 추가 판정항목 `조회참석률`, `동의서확보`, `유지율`이 축 선택에 노출되는지
- 새 샘플 파일 기준으로 산포도, Top3, hover가 정상 동작하는지

## 2. 생성 결과

### 새 샘플 파일
- [`data/dummy_scatter_data2.xlsx`](C:\Users\user\Desktop\agent-monthly-report\data\dummy_scatter_data2.xlsx)
- [`data/dummy_scatter_data2.js`](C:\Users\user\Desktop\agent-monthly-report\data\dummy_scatter_data2.js)
- [`verify_dummy_scatter_data2.html`](C:\Users\user\Desktop\agent-monthly-report\verify_dummy_scatter_data2.html)

### 데이터 규모
- 지역단: 60개
- 지점: 533개
- FC: 1,066개

### 추가 판정항목
- `조회참석률` 1~100%
- `동의서확보` 0.0~20.0명
- `유지율` 0~100%

## 3. 검증 방법

1. 기존 샘플 파일은 그대로 유지했다.
2. `dummy_scatter_data2.xlsx`와 `dummy_scatter_data2.js`를 별도로 생성했다.
3. 검증용 HTML `verify_dummy_scatter_data2.html`을 새 샘플을 바라보도록 만들었다.
4. 브라우저에서 검증용 HTML을 열고 다음을 확인했다.
   - X축 드롭다운에 추가 판정항목이 보이는지
   - `조회참석률` / `동의서확보` 조합으로 렌더링되는지
   - Top3 버튼이 상위 3개 조직을 표시하는지

## 4. 검증 결과

### 통과
- X축 드롭다운에 `조회참석률`, `동의서확보`, `유지율`이 정상 표시되었다.
- `조회참석률` / `동의서확보` 조합으로 산포도가 정상 렌더링되었다.
- 렌더링 후 점 개수는 60개로 확인되었다.
- Top3 버튼 활성화 시 상위 3개 라벨이 정상 표시되었다.

### 확인 로그
- `FC영업본부 > 전체 · 60건 렌더링 완료`
- point count: 60
- top3 count: 3

## 5. 수정해야 할 사항

### 5.1 현재 확인된 보완점
1. `dummy_scatter_data2`는 검증용으로는 정상 동작했지만, 실제 운영 기준으로 사용할지 여부는 별도 결정이 필요하다.
2. 추가 판정항목을 반영한 뒤에도 `관찰` 기준과 사분면 분류가 함께 유지되므로, 운영 해석 문구는 한 번 더 점검하는 것이 좋다.
3. 현재 검증용 HTML은 `verify_dummy_scatter_data2.html`로 별도 생성되어 있으므로, 실제 서비스 본문에 반영하려면 기준 파일을 무엇으로 둘지 확정해야 한다.

### 5.2 권장 후속 조치
1. `dummy_scatter_data2`를 정식 샘플로 승격할지 결정한다.
2. 정식 반영 시 `index.html`의 기본 데이터 소스를 `dummy_scatter_data2`로 맞춘다.
3. 추가 판정항목의 범례와 hover 문구를 운영 문서에도 함께 반영한다.

## 6. 결론

새 샘플 파일 기준으로 산포도 렌더링, 추가 축 항목 선택, Top3 표시까지 정상 동작했다.
추가 판정항목을 포함한 확장 구조도 현재 HTML에서 문제없이 처리 가능했다.
