### 문제점

- 결제 완료 후 티켓 확인 시 **`org.hibernate.LazyInitializationException`** 예외가 **`member`**, **`flight`**, **`seat`** 객체에 대하여 발생했다.
- 이 에러 로그를 추적한 결과 `**fetchType = Lazy**`로 설정된 `reservation` 객체에서 에러가 발생함을 알 수 있었고, 요소들이 로딩이 안돼있을 때 불러오려고 할 때 발생한다는 것을 알 수 있었다.

### 해결 방안

❎ @Transactional 어노테이션 적용(n+1 문제 발생으로 배제)

❎ JPQL 쿼리 사용

✔️ @EntityGraph 어노테이션 사용

❎ QueryDSL 사용

### 의견 조율

1. @Transactional의 경우 에러 자체는 해결되었지만, n+1 쿼리가 발생하여 채택하지 않음.
2. JPQL, QueryDSL의 경우 직관적인 쿼리문 작성 가능
3. @EntityGraph의 경우 어노테이션을 사용하여 편리하게 연관관계 설정이 가능
    1. 쿼리문을 불러올 때 fetch join하는 테이블의 모든 column을 불러온다는 단점이 존재한다.
4. QueryDSL의 경우 JPQL보다 타입 안전성을 제공하지만, Q엔티티 타입 빌드와 같은 적절한 사전 설정 작업이 필요하다.

### 의견 결정

1. 서비스가 동적 쿼리를 아직 채택하지 않았고, 다른 엔티티에 대하여 사용되지 않았는데, 함수 한 개만을 위해 QueryDSL을 적용하는 것은 과한 투자라고 판단하여 QueryDSL 을 채택하지 않았다.
2. JPA 기반으로 코드를 작성하고 있었기에, JPA에 속한 어노테이션인 @EntityGraph를 채택했다. 
    1. 바로 적용 가능 및 코드의 전반적인 가독성 향상 기대
    2. 티켓을 불러올 때 fetch join하는 member, seat, flight entity의 모든 컬럼 값을 사용하기 때문에 단점이 중요하지 않다고 판단하여 채택