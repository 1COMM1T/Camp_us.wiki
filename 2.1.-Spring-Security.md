## 개념

- Spring Security란?
    - 인증(Authentication), 권한(Authorize) 부여 및 보호 기능을 제공하는 프레임워크
- 인증(Authentication), 인가(Authorization)
    - 인증: 해당 사용자가 본인이 맞는지를 확인하는 절차
    - 인가: 인증된 사용자가 요청된 자원에 접근 가능한가를 결정하는 절차
- 인증 방식
    1. credential방식 
        1. username, password를 이용하는 방식
    2. 이중인증(twofactor 인증) 
        1. 사용자가 입력한 개인 정보를 인증 후, 다른 인증 체계를 이용하여 두가지의 조합으로 인증하는 방식
    3. 하드웨어 인증 
        1. 자동차 키와 같은 방식 
    
    ⇒ 이중에서 스프링 시큐리티는 credential패턴을 가짐
    

- Spring Security의 특징
    - Filter를 기반으로 동작
        - Spring MVC와 분리되어 관리하고 동작할 수 있음
    - Bean으로 설정 가능
        - Spring Security 3.2부터는 XML설정을 하지 않아도 됨

- Spring Security 아키텍처

![시큐리티 아키텍처](https://github.com/1COMM1T/Camp_us/assets/105986200/a3e47d13-306b-462e-916c-2572bd36bfe8)

## 작동순서

1. Http Request 수신
    1. 사용자가 로그인 정보와 함께 인증 요청을 한다.
2. 유저 자격을 기반으로 인증토큰 생성
    1. AuthenticationFilter가 요청을 가로채고, 가로챈 정보를 통해 UsernamePasswordAuthenticationToken의 인증용 객체를 생성한다.
3. Filter를 통해 AuthenticationToken을 AuthenticationManager로 위임
    1. AuthenticationManager의 구현체인 ProviderManager에게 생성한 UsernamePasswordToken객체를 전달한다.
4. AuthenticationProvider의 목록으로 인증을 시도
    1. AuthenticationManager는 등록된 AuthenticationProvider들을 조회하며 인증을 요구한다.
5. UserDetailsService의 요구
    1. 실제 데이터베이스에서 사용자 인증정보를 가져오는 UserDetailsService에 사용자 정보를 넘겨준다.
6. UserDetails를 이용해 User 객체에 대한 정보 탐색
    1. 넘겨받은 사용자 정보를 통해 데이터베이스에서 찾아낸 사용자 정보인 UserDetails 객체를 만든다.
7. User객체의 정보들을 UserDetails가 UserDetailsService(LoginService)로 전달
    1. AuthenticationProvider들은 userDetails를 넘겨받고 사용자 정보를 비교한다.
8. 인증 객체 or AuthenticationException
    1. 인증이 완료가 되면 권한 등의 사용자 정보를 담은 Authentication객체를 반환한다.
9. 인증 끝
    1. 다시 최초의 AuthenticationFilter에 Authentication 객체가 반환된다.
10. SecurityContext에 인증 객체를 설정
    1. Authentication 객체를 Security Context에 저장한다.

⇒ 최종적으로 SecurityContextHolder는 세션 영역에 있는 SecurityContext에 Authentication객체를 저장

## 각 역할별 정리

- AuthenticationFilter
    - 사용자의 인증 요청을 가로채고 처리한다. 보안 필터 체인의 일부로, 사용자가 로그인할때 인증 프로세스를 시작하는 역할
    - 사용자의 아이디와 비밀번호를 받고 AuthenticationManager로 전달하여 인증을 시도
    - 인증 요청 가로채기
        - /login 같은 특정 URL패턴에 대한 요청을 가로챔
    - 자격 증명 추출
        - 가로챈 요청에서 아이디와 비밀번호를 추출
    - AuthenticationManager에 인증 요청 전달
    - 인증 결과 처리
        - 인증이 성공하면 인증된 사용자 정보를 시큐리티 컨텍스트에 저장하고 인증 성공 후의 처리를 진행
- UsernamePasswordAuthenticationToken
    - 아이디와 비밀번호를 포함하는 토큰
    - UsernamePasswordAuthenticationToken을 사용함으로써 추가적인 정보를 포함 가능
    - 인증상태를 나타내는 속성을 가지고 있다
    
    ⇒ 스프링 시큐리티가 다양한 인증 요구사항을 통일된 방식으로 처리하고, 추가 정보 전달과 인증 상태 관리를 효율적으로 수행할 수 있도록 하기 위함
    
- AuthenticationManager
    - 스프링 시큐리티에서 인증 요청을 처리하는 핵심 인터페이스
    - ProviderManager 구현체를 통해 동작
    - ProviderManager는 여러개의 AuthenticationProvider를 관리
    - ProviderManager는 각 AuthenticationProvider에게 인증 요청을 전달하여 인증을 시도
- UserDetailsService
    - 데이터베이스나 기타 사용자 저장소에서 사용자 세부 정보를 로드
    - 사용자 세부정도는 ‘UserDetails’ 인터페이스를 구현한 객체로 반환됨
- DaoAuthenticationProvider
    - AuthenticationProvider 인터페이스의 구현체 중 하나
    - 일반적으로 데이터베이스 또는 기타 지속성 저장소에서 사용자 인증 정보를 로드하고 인증하는데 사용됨
    - UserDetailsService를 사용하여 사용자 정보를 로드하고, 비밀번호 검증하고 인증이 성공하면 Authentication 객체를 생성하여 반환