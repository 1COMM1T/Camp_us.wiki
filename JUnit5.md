### 구조

- JUnit Platform + JUnit Jupitor + JUnit Vintage 세개가 합쳐진 것
    - JUnit Platform
        - JVM에서 테스트 프레임워크를 실행하는데 기초를 제공
        - TestEngineAPI를 제공해 테스트 프레임워크를 개발할 수 있다
    - JUnit Jupiter
        - JUnit5에서 테스트를 작성하고 확장을 하기 위한 새로운 프로그래밍 모델과 확장 모델의 조합
    - JUnit Vintage
        - 하위 호환성을 위해 JUnit3과 JUnit4를 기반으로 돌아가는 플랫폼에 테스트엔진을 제공해줌

### 요구사항

- java8부터 지원
- 이전 버전으로 작성된 테스트 코드여도 컴파일이 정상적으로 지원됨

### 어노테이션

- @DisplayName
    - 테스트 클래스나 테스트 메소드에 이름을 붙여줄 때 사용
- @DisplayNameGeneration
    - 클래스에 해당 어노테이션을 붙이면 @Test 메소드 이름에 언더바로 표시한 모든 부분은 공백으로 처리됨
- @BeforeEach
    - 각각 테스트 메소드가 실행되기전에 실행되어야 하는 메소드를 명시해준다.
    - @Test, @RepeatedTest, @ParameterizedTest, @TestFactory 가 붙은 메소드 실행하기 전에 실행된다.
    - 테스트하기 전에 필요한 목업 데이터를 미리 세팅해주기 위해 주로 사용한다.
- @AfterEach
    - @Test, @RepeatedTest, @ParameterizedTest, @TestFactory 가 붙은 메소드가 실행된 
    후에 실행된다.
- @BeforeAll
    - @BeforeEach는 각 테스트 메소드마다 실행되지만, 얘는 테스트가 시작하기 전 딱 한번만 실행된다.
- @AfterAll
    - 테스트가 완전히 끝난 후 딱 한 번만 실행 된다.
- @Nested
    - test 클래스안에 Nested 테스트 클래스를 작성할 때 사용되며, static이 아닌 중첩클래스, 즉 Inner 클래스여야만 한다.
    - 테스트 인스턴스 라이플사이클이 per-class 로 설정되어 있지 않다면 @BeforeAll , @AfterAll 가 동작안한다.
- @Tag
    - 테스트를 필터링할 때 사용한다. 클래스또는 메소드레벨에 사용한다.
- @Disabled
    - 테스트 클래스나, 메소드의 테스트를 비활성화 한다. JUnit4의 @Ignore와 같다.
- @Timeout
    - 주어진 시간안에 테스트가 끝나지 않으면 실패한다.
- @ExtendWith
    - extension을 등록한다. 이 어노테이션은 상속이 된다. 확장팩이라고 생각하면 될 것 같다.
- @RegisterExtension
    - 필드를 통해 extension을 등록한다. 이런 필드는 private이 아니라면 상속된다.
- @TempDir
    - 필드주입이나 파라미터 주입을 통해 임시적인 디렉토리를 제공할 때 사용한다.

### Assertions

- assertEquals(expected, actual)
    - 예상값과 실제값이 동일한지 확인한다.
- assertArrayEquals(expected, actual)
    - 예상 배열과 실제 배열이 동일한지 확인한다.
- assertNull(object)
    - 객체가 null인지 확인한다.
- assertNotNull(object)
    - 객체가 null이 아닌지 확인한다.
- assertSame(expected, actual)
    - 예상값과 실제값이 같은 객체인지 확인한다.
- assertNotSame(expected, actual)
    - 예상값과 실제값이 다른 객체인지 확인한다.
- assertTrue(condition)
    - 조건이 참인지 확인한다.
- assertFalse(condition)
    - 조건이 거짓인지 확인한다.
- assertAll(Executable..executables)
    - 모든 단언문(assertion)이 성공하는지 확인한다.
- assertIterableEquals(Iterable<?> expected, Iterable<?> actual)
    - 예상 가능한 순서로 반복 가능한 항목이 동일한지 확인한다.
- assertLinesMatch(List<String> expectedLines, List<String> actualLines)
    - 두 문자열 목록이 일치하는지 확인한다.
- assertNotEquals(Object unexpected, Object actual)
    - 예상값과 실제값이 동일하지 않은지 확인한다.
- assertThrows(Class<T> expectedType, Executable executable)
    - 지정된 예외가 발생하는지 확인한다.
- assertTimeout(Duration timeout, Executable executable)
    - 주어진 시간 내에 작업이 완료되는지 확인한다.
- assertTimeoutPreemptively(Duration timeout, Executable executable)
    - 주어진 시간내에 작업이 완료되는지 확인하며, 작업이 중단될 수 있다.

### Given - when - then패턴

- 테스트 케이스를 더 가독성있고 유지보수하기 쉽게 구조화하는 방법
    - Given - 설정
        - 테스트의 초기 상태 또는 사전 조건을 설정
        - 입력 데이터나 테스트가 실행될 문맥을 지정
    - When - 동작
        - 테스트되는 동작 또는 이벤트를 설명
        - 테스트되는 특정 메서드나 동작을 나타냄
    - Then - 검증
        - “When” 섹션에서 설명한 동작으로 인해 기대되는 결과 또는 동작을 정의

### JUnit 라이프 사이클

- Setup
    - 각테스트 메서드가 실행되기 전에 필요한 설정 작업을 수행
- Test
    - 실제 테스트가 진행되는 주요단계. 각 테스트 메서드는 개별적으로 실행되며, 코드의 예상동작을 
    확인하기 위해 assertion 또는 verification이 수행됨
- Cleanup
    - 각 테스트 메서드가 실행된 후 필요한 정리 작업을 수행
- Suite-level setup and cleanup
    - 테스트 스위트의 모든 테스트 메서드 실행전후에 한번씩 발생.
    - 테스트 스위트 전체에 적용되어야 하는 설정 또는 정리 작업을 수행하는데 사용

![Junit 라이프사이클](https://github.com/user-attachments/assets/8621dc42-2c95-4056-b72a-83f93d55a0e8)

- 기본적으로 위에서 아래로 @Test를 선언한 순서에 따라 수행이 됨
    1. **[@BeforeAll]** JUnit 클래스가 수행되면 최초 한번 @BeforeAll 어노테이션을 선언한 메서드가 실행
    2.  **[@BeforeEach]** @Test을 찾았다면 테스트 실행 전 @BeforeEach을 선언한 메서드가 실행됩니다.
    3. **[@Test]** @Test를 선언한 메서드가 실행됩니다.
    4. **[@AfterEach]** @Test 실행을 마치면 @AfterEach를 선언한 메서드가 실행됩니다.
    5. @Test를 선언한 메서드가 있는지 찾으며 존재하면 (2. 과정)을 반복수행하며, 존재하지 않는 경우 
    (6. 과정)을 수행합니다.
    6. **[@AfterAll]** 실행할 @Test가 존재하지 않는다면 @AfterAll을 선언한 메서드를 수행합니다.
    7. 테스트를 종료합니다.