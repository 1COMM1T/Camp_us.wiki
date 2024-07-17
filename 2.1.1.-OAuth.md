### 개념

- OAuth란
    - 구글, 페이스북과 같은 다양한 플랫폼의 특정한 사용자 데이터에 접근하기 위해 제 3자 클라이언트(우리의 서비스)가 사용자의 접근권한을 위임받을수 있는 표준 프로토콜
- Resource Owner
    - 리소스 소유자
    - 우리의 서비스를 이용하면서 구글, 페이스북 등의 플랫폼에서 리소스를 소유하고 있는 사용자
    - 리소스의 예로 구글 캘린더 정보, 페이스북 친구 목록 등
- Authorization & Resource Server
    - Authorization Server는 Resource Owner를 인증하고 Client에게 엑세스 토큰을 발급해주는 서버
    - Resource Server는 구글, 페이스북과 같이 리소스를 가지고 있는 서버
- Client
    - Resource Server의 자원을 이용하고자 하는 서비스
    - 보통 우리가 개발하려는 서비스가 된다
- 어플리케이션 등록
    - Client를 Resource Server에 등록해야하는데 이때 Redirect URI를 등록해야함
- Redirect URI
    - OAuth2.0 서비스는 인증이 성공한 사용자를 사전에 등록된 Redirect URI로만 리디렉션 시킨다
- Client ID, Client Secret
    - Redirect URI를 등록하면 Client ID와 Client Secret를 얻을 수 있다
    - 얻은것을 바탕으로 액세스 토큰을 획득하는데 사용
    - Client Secret은 절대 유출되어서는 안됨
    

### 작동순서

![Oauth 작동순서](https://github.com/1COMM1T/Camp_us/assets/105986200/0eabfe56-b660-4bd5-a23c-ce9dfc290d60)

- 1 ~ 2. 로그인 요청
    - Client는 OAuth 프로세스를 시작하기 위해 사용자의 브라우저를 Authorization Server로 보내야한다.클라이언트는 이때 Authorization Server가 제공하는 Authorization URL에 
    **`response_type`** , **`client_id`** , **`redirect_uri`** , **`scope`** 등의 매개변수를 쿼리 스트링으로 포함하여 보낸다.
    - 매개변수 설명
        - **`response_type`** : 반드시 **`code`** 로 값을 설정해야한다. ([[참고](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1.1)](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1.1)) 인증이 성공할 경우 클라이언트는 후술할 Authorization Code를 받을 수 있다.
        - **`client_id`** : 애플리케이션을 생성했을 때 발급받은 Client ID
        - **`redirect_uri`** : 애플리케이션을 생성할 때 등록한 Redirect URI
        - **`scope`** : 클라이언트가 부여받은 리소스 접근 권한.
- 3 ~ 4. 로그인 페이지 제공, ID/PW 제공
    - 클라이언트가 빌드한 Authorization URL로 이동된 Resource Owner는 제공된 로그인 페이지에서 ID와 PW 등을 입력하여 인증
- 5 ~ 6. Authorization Code 발급, Redirect URI로 리디렉트
    - 인증이 성공되었다면, Authorization Server 는 제공된 Redirect URI로 사용자를 리디렉션시킴
    - 이때, Redirect URI에 Authorization Code를 포함하여 사용자를 리디렉션 시킴
    - Authorization Code는 Client가 Access Token을 획득하기 위해 사용하는 임시 코드
- 7 ~ 8. Authorization Code와 Access Token 교환
    - Client는 Authorization Server에 Authorization Code를 전달하고, Access Token을 응답받는다. Client는 발급받은 Resource Owner의 Access Token을 저장하고, 이후 Resource Server에서 Resource Owner의 리소스에 접근하기 위해 Access Token을 사용한다.
    - Access Token은 Https 연결을 통해서만 사용가능
    - 필수로 전달해야 하는 매개변수
        - **`grant_type`** : 항상 **`authorization_code`** 로 설정되어야 한다. ([[참고](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1.3)](https://datatracker.ietf.org/doc/html/rfc6749#section-4.1.3))
        - **`code`** : 발급받은 Authorization Code
        - **`redirect_uri`** : Redirect URI
        - **`client_id`** : Client ID
        - **`client_secret`** : RFC 표준상 필수는 아니지만, Client Secret이 발급된 경우 포함하여 요청해야한다.
- 9. 로그인 성공
    - 위의 과정을 마치면 Client는 Resource  Owner에게 로그인이 성공하였음을 알린다
- 10 ~ 13. Access Token으로 리소스 접근
    - 이후 Resource Owner가 Resource Server의 리소스가 필요한 기능을 Client에 요청한다
    - Client는 위 과정에서 발급받고 저장해둔 Resource Owner의 Access Token을 사용하여 제한된 리소스에 접근하고, Resource Owner에게 자사의 서비스를 제공한다

### Authorization Code의 필요성

- Redirect URI 를 통해 Authorization Code를 발급받는 과정이 생략된다면, Authorization Server가 Access Token을 Client에 전달하기 위해 Redirect URI를 통해야 한다. 이러면 브라우저를 통해 데이터가 곧바로 노출된다
- Access Token은 노출되면 안되기 때문에 보안사고를 방지하기위해 Authorization Code를 사용
- Redirect URI를 프론트엔드 주소로 설정하여, Authorization Code를 프론트엔드로 전달. 그리고 이 Authorization Code는 프론트엔드에서 백엔드로 전달됨. 코드를 전달받은 백엔드는 비로소 Authorization Server의 token 엔드포인트로 요청하여 Access Token을 발급