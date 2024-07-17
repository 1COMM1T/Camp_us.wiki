패키지 구조 설계 시작

해당 구조의 장점으로 프로젝트 모듈화가 쉽고 유지보수도 용이하게 만들 수 있어 설계함.

현재 구상중인 패키지 구조

```java
com
ㄴcommit
	ㄴ camp_reserve
		ㄴ common
			ㄴ config
		ㄴ controller
		ㄴ entity
		ㄴ dto
		ㄴ repository
		ㄴ service
		ㄴ view
```
```
com
ㄴ commit
    ㄴ camp_reserve
        ㄴ common
            ㄴ config
                ㄴ ApplicationConfig.java
                ㄴ DatabaseConfig.java
                ㄴ ApiConfig.java
        ㄴ controller
            ㄴ UserController.java
            ㄴ CampingController.java
            ㄴ CampingFacilitiesController.java
            ㄴ FacilityTypeController.java
            ㄴ ReservationController.java
            ㄴ ReviewController.java
            ㄴ BookmarkController.java
            ㄴ AvailabilityController.java
        ㄴ entity
            ㄴ User.java
            ㄴ Camping.java
            ㄴ CampingFacilities.java
            ㄴ FacilityType.java
            ㄴ Reservation.java
            ㄴ ReviewHistory.java
            ㄴ RatingSummary.java
            ㄴ UserStatusType.java
            ㄴ UserStatusHistory.java
            ㄴ Bookmark.java
            ㄴ Availability.java
        ㄴ dto
            ㄴ UserDTO.java
            ㄴ CampingDTO.java
            ㄴ CampingFacilitiesDTO.java
            ㄴ FacilityTypeDTO.java
            ㄴ ReservationDTO.java
            ㄴ ReviewHistoryDTO.java
            ㄴ RatingSummaryDTO.java
            ㄴ UserStatusTypeDTO.java
            ㄴ UserStatusHistoryDTO.java
            ㄴ BookmarkDTO.java
            ㄴ AvailabilityDTO.java
        ㄴ repository
            ㄴ UserRepository.java
            ㄴ CampingRepository.java
            ㄴ CampingFacilitiesRepository.java
            ㄴ FacilityTypeRepository.java
            ㄴ ReservationRepository.java
            ㄴ ReviewHistoryRepository.java
            ㄴ RatingSummaryRepository.java
            ㄴ UserStatusTypeRepository.java
            ㄴ UserStatusHistoryRepository.java
            ㄴ BookmarkRepository.java
            ㄴ AvailabilityRepository.java
        ㄴ service
            ㄴ UserService.java
            ㄴ CampingService.java
            ㄴ CampingFacilitiesService.java
            ㄴ FacilityTypeService.java
            ㄴ ReservationService.java
            ㄴ ReviewService.java
            ㄴ ApiService.java
            ㄴ BookmarkService.java
            ㄴ AvailabilityService.java
            ㄴ impl
                ㄴ UserServiceImpl.java
                ㄴ CampingServiceImpl.java
                ㄴ CampingFacilitiesServiceImpl.java
                ㄴ FacilityTypeServiceImpl.java
                ㄴ ReservationServiceImpl.java
                ㄴ ReviewServiceImpl.java
                ㄴ ApiServiceImpl.java
                ㄴ BookmarkServiceImpl.java
                ㄴ AvailabilityServiceImpl.java
        ㄴ view
            ㄴ index.html
            ㄴ userProfile.html
            ㄴ campingList.html
            ㄴ reservationForm.html
            ㄴ reviewForm.html
```
### 테이블과 관계

1. **camping**: 캠핑장 정보 담는 테이블.
    - `campid` (기본 키): 캠핑장 식별자.
    - `factNm`: 캠핑장 이름.
    - 그 외 주소, 연락처, 위치 좌표, 홈페이지 등 정보 포함.
2. **camping_facilities**: 캠핑장 시설 정보 담는 테이블.
    - `camp_facis_id` (기본 키): 시설 식별자.
    - `camp_id` (외래 키): `camping` 테이블의 캠핑장 식별자와 연결.
    - 화장실 수, 수영장 수, BBQ 옵션 등 정보 포함.
3. **facility_type**: 시설 유형 정보 담는 테이블.
    - `fac_type_id` (기본 키): 시설 유형 식별자.
    - `facility_name`: 시설 이름.
    - `capacity`: 시설 수용 인원.
4. **user**: 사용자 정보 담는 테이블.
    - `user_id` (기본 키): 사용자 식별자.
    - 이메일, 비밀번호, 이름, 닉네임, 생년월일, 전화번호, 주소, 프로필 이미지 URL, 역할, 등록 날짜 등 정보 포함.
5. **user_status_type**: 회원 상태 유형 정의하는 테이블.
    - `status_type_id` (기본 키): 상태 유형 식별자.
    - `status_type`: 상태 유형 설명.
6. **user_status_history**: 회원 상태 변경 이력 기록하는 테이블.
    - `history_id` (기본 키): 이력 식별자.
    - `modified_date`: 수정 날짜.
    - `user_id`: `user` 테이블의 사용자 식별자와 연결.
    - `status_type_id`: `user_status_type` 테이블의 상태 유형 식별자와 연결.
7. **reservation**: 예약 정보 담는 테이블.
    - `reservation_id` (기본 키): 예약 식별자.
    - `camp_facs_id`: `camping_facilities` 테이블의 시설 식별자와 연결.
    - `user_id`: `user` 테이블의 사용자 식별자와 연결.
    - 예약 날짜, 입실 날짜, 퇴실 날짜, 예약 상태, 장비 대여 상태 등 정보 포함.
8. **review_history**: 리뷰 이력 기록하는 테이블.
    - `camp_id` (기본 키): 캠핑장 식별자.
    - `user_id` (기본 키): 사용자 식별자.
    - 리뷰 내용, 평점, 리뷰 생성 날짜, 리뷰 수정 날짜, 리뷰 이미지 URL 등 정보 포함.
9. **rating_summary**: 평점 요약 정보 담는 테이블.
    - `camp_id` (기본 키): 캠핑장 식별자.
    - 평점 합계, 평점 개수 등 정보 포함.

각 디렉토리 역할:

- **common**: 공통 설정 파일 및 유틸리티.
- **controller**: 웹 요청 처리.
- **entity**: 데이터베이스 엔티티 클래스.
- **dto**: 데이터 전송 객체.
- **repository**: 데이터베이스 접근 레이어.
- **service**: 비즈니스 로직 처리.
- **view**: 프론트엔드 뷰 템플릿.