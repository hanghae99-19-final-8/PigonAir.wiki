### 문제점

- 좌석을 선택하면 예약 내역(확보한 좌석)을 볼 수 있다
- 예약 내역을 조회할 때 N+1문제가 발생한 것을 확인 하였다(예약 하나당 4번의 쿼리 발생)
- 문제 코드
    
    ```java
    package com.example.pigonair.domain.reservation.entity;
    
    import java.time.LocalDateTime;
    
    import com.example.pigonair.domain.flight.entity.Flight;
    import com.example.pigonair.domain.member.entity.Member;
    import com.example.pigonair.domain.seat.entity.Seat;
    
    import jakarta.persistence.Entity;
    import jakarta.persistence.FetchType;
    import jakarta.persistence.GeneratedValue;
    import jakarta.persistence.GenerationType;
    import jakarta.persistence.Id;
    import jakarta.persistence.ManyToOne;
    import jakarta.persistence.OneToOne;
    import lombok.AccessLevel;
    import lombok.Builder;
    import lombok.Getter;
    import lombok.NoArgsConstructor;
    
    @Getter
    @NoArgsConstructor(access = AccessLevel.PROTECTED)
    @Entity
    public class Reservation {
    	@Id
    	@GeneratedValue(strategy = GenerationType.IDENTITY)
    	private Long id;
    
    	@ManyToOne(fetch = FetchType.LAZY)
    	private Member member;
    
    	@OneToOne(fetch = FetchType.LAZY)
    	private Seat seat;
    
    	@ManyToOne(fetch = FetchType.LAZY)
    	private Flight flight;
    
    	private LocalDateTime reservationDate;
    
    	private boolean isPayment = false;
    
    	@Builder
    	public Reservation(Member member, Seat seat, Flight flight, LocalDateTime reservationDate, boolean isPayment) {
    		this.member = member;
    		this.seat = seat;
    		this.flight = flight;
    		this.reservationDate = reservationDate;
    		this.isPayment = isPayment;
    	}
    
    	public void updateIsPayment() {
    		this.isPayment = true;
    	}
    
    }
    ```
    
    ```java
        @Override
        public List<ReservationResponseDto> getReservations(UserDetailsImpl userDetails) {
            // 로그인 정보 확인 및 가져오기
            // Member member = getMember(userDetails);
            Member member = userDetails.getUser();
            // 해당 사용자의 예약 중 결제되지 않은 예약 가져오기
            List<Reservation> reservations = 
    		        reservationRepository.findByMemberAndIsPayment(member, false);// 쿼리 메서드
            return reservationResponseDtos;
        }
    ```
    

### 문제 분석

- Reservation 엔티티에 3개의 엔티티가 연관관계 매핑이 되어있었다.
- 모든 연관 관계가 지연로딩으로 설정 되어 있었음
- Reservation에서 ReservationResponseEntity로 추출하는 과정에서 모든 엔티티들이 한번씩 조회됨

### 해결 방안

✔️ Entity Graph

❎ FetchType.EAGER

✔️ JPQL ← 최종 채택

### 채택이유

- ReservationResponseDto에서 사용하는 필드는 Reservation 엔티티와 그와 매핑된 엔티티들의 필드 중 극히 일부였음
- EntityGraph를 사용하게 되면 가독성이 뛰어나고 유지보수가 쉬운 장점이 있지만, 원하는 컬럼을 선택적으로 가져오는 것은 사실상 어려움
- 따라서 원하는 컬럼만 조회하여 추출해내기 위해 JPQL을 사용하여 쿼리문을 생성함

### 수정 후 코드

```java
	@Override
	public List<ReservationResponseDto> getReservations(UserDetailsImpl userDetails) {
		// 로그인 정보 확인 및 가져오기
		// Member member = getMember(userDetails);
		Member member = userDetails.getUser();
		// 해당 사용자의 예약 중 결제되지 않은 예약 가져오기
		List<Object[]> reservationInfo = reservationRepository.findReservationInfoByMemberAndIsPaymentWithFlightAndSeat(
			member, false);
		// responseDto 만들기
		List<ReservationResponseDto> reservationResponseDtos = new ArrayList<>();
		for (Object[] row : reservationInfo) {
			Long id = (Long)row[0];
			LocalDateTime departureDate = (LocalDateTime)row[1];
			Airport origin = (Airport)row[2];
			Airport destination = (Airport)row[3];
			int seatNumber = (int)row[4];
			Long price = (Long)row[5];

			reservationResponseDtos.add(
				new ReservationResponseDto(id, departureDate, origin.name(), destination.name(), seatNumber, price));
		}

		return reservationResponseDtos;
	}
```

```java
	@Query("SELECT r.id, f.departureTime, f.origin, f.destination, s.number, s.price " +
		"FROM Reservation r " +
		"JOIN r.flight f " +
		"JOIN r.seat s " +
		"WHERE r.member = :member AND r.isPayment = :isPayment")
	List<Object[]> findReservationInfoByMemberAndIsPaymentWithFlightAndSeat(@Param("member") Member member,
		@Param("isPayment") boolean isPayment);
```

### 추 후 보완해야 할 점

- 현재 복잡한 연관관계 매핑으로 인해 ReservationResponseDto와 데이터 타입이 맞지 않아 ReservationResponse로 바로 매핑이 되지 않고 있음
- 따라서 Object로 데이터를 받아와 서비스 로직에서 형변환을 하여 dto에 넣어주는 형식임
- 원인 분석을 하고 해결하려 했지만 현재 DB구조의 문제로 인해 비효율적인 코드가 짜여짐
- 시간 관계 상 최종 발표 이후 DB구조를 조정하여 DTO에 바로 매핑되도록 수정
    - DTO 매핑 이후 EntityGraph를 적용할 예정