# 
## **계층형 디렉터리 구조**

```java
com 
ㄴ example     
	ㄴ commit       
		ㄴ config       
		ㄴ controller       
		ㄴ domain       
		ㄴ repository       
		ㄴ service       
		ㄴ security       
		ㄴ exception
```

## **도메인 디렉터리 구조**

```
com
 ㄴ example
     ㄴ vivid
         ㄴ domain
         |   ㄴ user
         |   |   ㄴ api
         |   |   ㄴ application
         |   |   ㄴ dao
         |   |   ㄴ domain
         |   |   ㄴ dto
         |   |   ㄴ exception
         |   ㄴ video
         |   |   ㄴ api
         |   |   ㄴ application
         |   |   ㄴ dao
         |   |   ㄴ domain
         |   |   ㄴ dto
         |   |   ㄴ exception
         |   ...
         ㄴ global
             ㄴ auth
             ㄴ common
             ㄴ config
             ㄴ error
             ㄴ infra
             ㄴ util
```

### Spring 패키지 구조 설계 요약

### 1. [[오늘의 기록 - 스프링 디렉터리 패키지 구조](https://gksdudrb922.tistory.com/271)](https://gksdudrb922.tistory.com/271)

- **설계 개요**: 프로젝트 구조 정립 필요성
- **구조 유형**
- **계층형 구조 (Layered Architecture)**:
    - **특징**: 기능별로 계층화 (컨트롤러, 서비스, 리포지토리 등).
    - **장점**: 명확한 책임 분리, 유지보수 용이.
    - **단점**: 클래스 간의 강한 결합 발생 가능.
- **도메인형 구조 (Domain-Driven Design)**:
    - **특징**: 도메인 모델에 따라 패키지 구성.
    - **장점**: 도메인 논리에 따른 높은 응집도.
    - **단점**: 초기 설계 복잡성, 개발자 숙련도 요구.

### 2. [[토이플랜트 - Spring 패키지 구조 설계하기](https://beluga9.tistory.com/440)](https://beluga9.tistory.com/440)

- **설계 과정**: 사이드 프로젝트 Fillsa 개발 일지
- **패키지 구조**:
    - **도메인형**: 각 기능별로 도메인 단위 패키지 구성.
    - **유틸리티 및 공통 모듈**: 도메인과 별도로 관리.
- **설계 전략**:
    - 도메인별 책임과 역할 분리.
    - 코드 재사용성을 위한 공통 모듈 정의.

### 3. [[Mson IT Devlog - 패키지 구조](https://mson-it.tistory.com/2)](https://mson-it.tistory.com/2)

- **구조 유형**:
    - **계층형 구조**: 서비스 계층별 구성.
    - **도메인형 구조**: 도메인별로 패키지 구성.
- **장단점**:
    - **계층형**:
        - **장점**: 명확한 역할 분리, 이해 용이.
        - **단점**: 변경 시 상위 계층 모두 수정 필요.
    - **도메인형**:
        - **장점**: 높은 응집도, 도메인별 독립적 개발 가능.
        - **단점**: 설계 복잡성, 순환 참조 문제 가능성.

### 종합

- **계층형 구조**:
    - 장점: 이해 용이, 코드 중복 적음
    - 단점: 수정 어려움, 협업 시 충돌 가능성
- **도메인형 구조**:
    - 장점: 코드 응집도 높음, 클래스 찾기 쉬움
    - 단점: 구조 설계가 개발자 취향에 따라 달라질 수 있음, 순환 참조 가능성

### 결론

- 프로젝트의 복잡성과 팀 협업 방식에 따라 적합한 구조를 선택.
- 계층형 구조는 이해와 유지보수가 용이, 도메인형 구조는 코드 응집도가 높고 관리가 쉬움.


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
