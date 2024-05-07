### db 인덱싱이란?

테이블에서 데이터 검색 작업의 속도와 효율성을 향상시키는 데 사용되는 방법이다.

테이블의 데이터에 대한 순서화된 포인터 목록을 생성하여 데이터베이스 관리 시스템이 주어진 쿼리를 만족하는 행을 신속하게 찾고 액세스할 수 있도록 하는 방식으로 작동한다.

### 채택한 기능

- [x]  Single Column Index
- [x]  Composite Index
- [x]  Unique Index
- [ ]  Full-text Index

- [x]  btree(MySQL based)

### 수립한 인덱스 전략

- 로그인시 사용되는 쿼리문에는 email이 사용된다. ⇒ Unique Index 적용
- Flight table 조회 시에, id보다는 departure time, origin, destination이 검색에 사용된다.
    - departure time은 범위 내에 있는 값을 찾는데 사용된다. ⇒ Single Column Index 적용
    - (origin, destination)은 한 묶음으로 분류가 가능하다. ⇒ Composite Index 적용

### 인덱싱을 적용함으로서 기대할 수 있는 점

- 조회 속도 증가
    - 테이블에 대한 전체 스캔 대신, 인덱스를 사용하여 빠르게 목표를 탐색한다.
- 정렬된 데이터 접근 속도 증가
    - 인덱스는 기본적으로 정렬된 상태를 유지하기 때문에 ORDER BY가 사용되는 경우 성능 향상을 기대할 수 있다.

### 유의해야할 점

- 기본키와 외래키의 경우, 따로 설정을 해주지 않아도 index가 생성되어 있다.
- 데이터가 추가되는 경우, 변동되는 경우 인덱스도 업데이트 되어야 한다.
- 성능 오버헤드가 발생 할 수 있다.