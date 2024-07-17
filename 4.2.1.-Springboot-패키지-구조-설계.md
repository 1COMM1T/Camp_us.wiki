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


각 디렉토리 역할:

- **common**: 공통 설정 파일 및 유틸리티.
- **controller**: 웹 요청 처리.
- **entity**: 데이터베이스 엔티티 클래스.
- **dto**: 데이터 전송 객체.
- **repository**: 데이터베이스 접근 레이어.
- **service**: 비즈니스 로직 처리.
- **view**: 프론트엔드 뷰 템플릿.