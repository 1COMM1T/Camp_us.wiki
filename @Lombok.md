## @Lombok

- @NoArgsConstructor
    - 파라미터가 없는 디폴트 생성자를 생성
    - 클래스에 명시적으로 선언된 생성자가 없더라도 인스턴스를 생성할 수 있다.
    - @NoArgsConstructor을 붙이면 아래와 같은 느낌
    
    ```java
    public class Person {
    	private String name;
    	private int age;
    	
    	public Person(){}
    }
    ```
    
- @AllArgsConstructor
    - 모든 필드 값을 파라미터로 받는 생성자를 생성
    - 클래스의 모든 필드를 한번에 초기화할 수 있다.
    - @AllArgsConstructor를 붙이면 아래와 같은 느낌
    
    ```java
    public class Person {
    	private String name;
    	private int age;
    	
    	public Person(String name, int age) {
    		this.name = name;
    		this.age = age;
    	}
    }
    ```
    
- @RequiredArgsConstructor
    - final이나 @NonNull으로 선언된 필드만을 파라미터로 받는 생성자를 생성
    - 클래스가 의존하는 필드를 간단하게 초기화할 수 있다.
    - @RequiredArgsConstructor를 붙이면 아래와 같은 느낌
    
    ```java
    public class Person {
    	private final String name;
    	private final int age;
    	private String address;
    	
    	public Person(final String name, final int age) {
    		this.name = name;
    		this.age = age;
    	}
    }
    ```
    
- @EqualsAndHashCode
    - equals - 두 객체의 내용이 같은지, 동등성을 비교하는 연산자
    - hashCode - 두 객체가 같은 객체인지, 동일성을 비교하는 연산자
    - 이렇게 두개를 자동으로 생성할 수 있다.
    - callSuper속성을 통해 메소드 자동 생성 시 부모 클래스의 필드까지 감안할지의 여부를 설정할 수 있다.
        - false일 경우 자신 클래스의 필드 값만 고려
        - true일 경우 부모클래스 필드 값들도 동일한지 체크

- @Data
    - @Getter / @Setter, @ToString, @EqualsAndHashCode, @RequiredArgsConstructor 모두를 합쳐놓은 어노테이션
    - 예시
    
    ```java
    @Getter
    @Setter
    @ToString(includeFieldNames = true)
    @EqualsAndHashCode
    @RequiredArgsConstructor
    public class Human {
        private String name;
        private int age;
    }
    
    // 👇 위와 같은 코드를 아래처럼 사용할 수 있다.
    
    @Data
    public class Human {
        private String name;
        private int age;
    }
    ```
    
    - @Data 사용으로 발생할 수 있는 문제점
        
        [[java:lombok:pitfall [권남]](https://kwonnam.pe.kr/wiki/java/lombok/pitfall)](https://kwonnam.pe.kr/wiki/java/lombok/pitfall)
        
        - Setter가 존재한다.
            - 값을 변경하는 의도가 분명하지 않는다는 단점 발생
            - 외부에서 값을 변경할 수 있기때문에 값의 일관성을 유지하기 어려워 사이드 이펙트를 발생할 수 있다.
        - 생성자의 인자 순서가 중요하다.
            - @Data 어노테이션은 생성자를 통해 객체를 생성할 때, 인자의 순서가 굉장히 중요하다.
            - 인자의 순서가 변경이 된다면 원하는 값이 들어가지 않을수도 있으며, 치명적인 버그를 발생시킬수 있다.