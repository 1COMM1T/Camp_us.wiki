
![image](https://github.com/user-attachments/assets/b5926d65-0af0-4812-8e33-c5ce864740b5)
<h3>설계 구조 설명</h3>
<ol>
<li><strong>Amazon CloudWatch</strong>: 모니터링 및 경고 설정.</li>
<li><strong>Amazon SNS</strong>: CloudWatch 경고를 수신하는 주제 설정.</li>
<li><strong>AWS Lambda</strong>: SNS 메시지를 받아 처리.</li>
<li><strong>AWS Chatbot</strong>: Lambda 함수에서 전송된 메시지를 Slack 채널로 전달.</li>
<li><strong>Slack Channel</strong>: AWS Chatbot을 통해 전달된 메시지를 수신.</li>
</ol>
<h3>전체적인 흐름</h3>
<ol>
<li><strong>Amazon CloudWatch</strong>가 특정 이벤트나 지표가 임계값을 초과할 경우 알림을 생성</li>
<li>이 알림은 <strong>Amazon SNS</strong> 주제로 전송</li>
<li><strong>AWS Lambda</strong> 함수는 SNS 주제로부터 메시지를 받아 필요한 처리</li>
<li><strong>AWS Lambda</strong> 함수는 처리된 메시지를 <strong>AWS Chatbot</strong>으로 전달</li>
<li><strong>AWS Chatbot</strong>은 이 메시지를 <strong>Slack Channel</strong>로 전달</li>
<li><strong>Slack Channel</strong>에서 최종 사용자에게 메시지가 도달</li>
</ol>
<h3>정리</h3>
<p>Amazon CloudWatch에서 발생하는 경고를 SNS와 Lambda를 통해 처리하고, AWS Chatbot을 사용하여 Slack 채널로 알림을 전송</p>
<p>두가지가 가장 이상적인 선택으로 보임. 각 기능별 비교표</p>

기능 | Amazon Lex | ChatGPT
-- | -- | --
NLP (자연어 처리) | 지원 | 지원
음성 인식 (ASR) | 실시간 음성-텍스트 변환 및 이해 | 음성 인식 기능 없음
AWS 서비스와의 통합 | AWS Lambda, CloudWatch, DynamoDB, S3 등과 통합 | 타사 서비스와 제한된 통합
슬롯 채우기 | 다단계 대화를 관리하여 특정 정보를 요청 | 기본적인 대화 관리
수명 주기 관리 | 봇의 버전 관리 및 별칭 지정 기능 제공 | 기본적인 대화 모델 관리
광범위한 작업 처리 | 주로 대화 인터페이스 용도 | 복잡한 질문 답변, 콘텐츠 생성 등 다양한 작업 처리
컨텍스트 이해 | 다단계 대화에서 슬롯 기반 관리 | 긴 대화의 맥락을 유지하며 인간 같은 응답 생성
다중 플랫폼 배포 | 웹, 모바일, 메시징 서비스 지원 | 웹, 모바일, 메시징 서비스 지원
고급 학습 및 지능 | 특정 도메인에 최적화된 대화형 AI | 일반 인공지능으로 광범위한 작업 가능
무료 시험판 | 제공하지 않음 | 제공
가격 | 음성 요청당 $0.004, 스트림 대화 간격당 $0.0065 | 입력 토큰(1K)당 $0.005-$0.03, 출력 토큰(1K)당 $0.015-$0.12


<p>고유 기능 설명을 하자면.</p>
<ul>
<li><strong>Amazon Lex의 고유 기능</strong>:
<ul>
<li><strong>자동 음성 인식 (ASR)</strong>: 실시간으로 음성을 텍스트로 변환하고 이해하는 기능.</li>
<li><strong>AWS 서비스 통합</strong>: AWS 생태계와 원활하게 통합되어 이미 AWS를 사용하는 개발자에게 유리.</li>
<li><strong>슬롯 채우기</strong>: 특정 정보를 얻기 위해 다단계 대화를 관리하는 기능.</li>
<li><strong>수명 주기 관리</strong>: 봇의 개발, 스테이징, 프로덕션 환경을 관리하기 위한 버전 관리 및 별칭 지정 기능.</li>
</ul>
</li>
<li><strong>ChatGPT의 고유 기능</strong>:
<ul>
<li><strong>광범위한 작업 처리</strong>: 대화 인터페이스뿐만 아니라 복잡한 질문 답변, 콘텐츠 생성 등 다양한 작업에 사용 가능.</li>
<li><strong>컨텍스트 이해</strong>: 긴 대화에서도 맥락을 유지하며 자연스러운 응답 생성.</li>
</ul>
</li>
</ul>
<!-- notionvc: df230c3f-5493-4525-90a3-6bb0e1ad6094 --><!--EndFragment-->

<br><br>

### OpenAI GPT-4 (ChatGPT)와 AWS Lex 선택시

### OpenAI GPT-4 (ChatGPT)

- **강점**:
    - **자연스러운 대화**: 매우 자연스러운 대화 생성 능력.
    - **복잡한 문맥 이해**: 다양한 주제에 대해 포괄적인 응답 생성 가능.
    - **적용 예시**: 심화 정보 제공, 복잡한 사용자 요청 처리.

### AWS Lex

- **강점**:
    - **AWS 통합**: Lambda, DynamoDB, RDS 등 AWS 서비스와의 원활한 통합.
    - **구조화된 대화 흐름**: 인텐트와 슬롯을 사용하여 대화 흐름을 쉽게 정의.
    - **적용 예시**: 예약 절차 안내, 정형화된 질의응답.


### 주요 기능 및 활용 방안

### 1. 캠핑장 검색 및 추천

- **목적**: 사용자가 원하는 캠핑장을 쉽게 찾도록 지원.
- **OpenAI GPT-4 (ChatGPT)**:
    - **활용 예시**: 자연스러운 대화로 사용자의 요구를 이해하고, 외부 API를 통해 캠핑장 정보를 조회하여 추천.
    - **백엔드 구현**:
        - 사용자 입력 → ChatGPT 처리 → 외부 API 호출 → 결과 반환.
- **AWS Lex**:
    - **활용 예시**: 구조화된 인텐트를 사용하여 캠핑장 유형을 묻고, Lambda 함수를 통해 RDS(MySQL)에서 데이터 조회.
    - **백엔드 구현**:
        - 사용자 입력 → Lex 인텐트 → Lambda 함수 → RDS 조회 → 결과 반환.

### 2. 예약 절차 안내

- **목적**: 사용자가 예약 방법을 쉽게 이해하고 예약 진행.
- **OpenAI GPT-4 (ChatGPT)**:
    - **활용 예시**: 자연스러운 대화로 사용자의 질문에 응답하고, 예약 절차를 단계별로 안내.
    - **백엔드 구현**:
        - 사용자 입력 → ChatGPT 처리 → 외부 API 호출 → RDS에 예약 정보 저장.
- **AWS Lex**:
    - **활용 예시**: 인텐트와 슬롯을 사용하여 사용자가 필요한 정보를 입력하도록 유도하고, 예약 절차를 안내.
    - **백엔드 구현**:
        - 사용자 입력 → Lex 인텐트 → Lambda 함수 → RDS에 예약 정보 저장.

### 3. 리뷰 및 평점 관리

- **목적**: 사용자가 캠핑장 리뷰와 평점을 남기고 확인.
- **OpenAI GPT-4 (ChatGPT)**:
    - **활용 예시**: 사용자의 리뷰 요청을 이해하고, 자연스러운 대화로 리뷰 작성 및 조회를 지원.
    - **백엔드 구현**:
        - 사용자 입력 → ChatGPT 처리 → 외부 API 호출 → DynamoDB에 리뷰 저장/조회.
- **AWS Lex**:
    - **활용 예시**: 사용자가 리뷰를 남기거나 조회할 수 있도록 인텐트와 슬롯을 사용.
    - **백엔드 구현**:
        - 사용자 입력 → Lex 인텐트 → Lambda 함수 → DynamoDB에 리뷰 저장/조회.

### 4. 찜하기 기능

- **목적**: 사용자가 관심 있는 캠핑장을 찜하여 나중에 확인.
- **OpenAI GPT-4 (ChatGPT)**:
    - **활용 예시**: 자연스러운 대화로 사용자가 찜하기 요청을 이해하고, 찜 목록 관리 지원.
    - **백엔드 구현**:
        - 사용자 입력 → ChatGPT 처리 → 외부 API 호출 → DynamoDB에 찜 목록 저장/조회.
- **AWS Lex**:
    - **활용 예시**: 인텐트와 슬롯을 사용하여 찜하기 요청을 처리.
    - **백엔드 구현**:
        - 사용자 입력 → Lex 인텐트 → Lambda 함수 → DynamoDB에 찜 목록 저장/조회.