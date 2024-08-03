<html>
<body>
<!--StartFragment--><p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/a5d02dc5-2dbe-4c02-b7f1-1d4455c09064/41275399-061c-4d80-83e7-f3595802e3ce/AI_CHATBOT_%EC%84%A4%EA%B3%84_%EC%88%9C%EC%84%9C.jpg" alt="AI CHATBOT 설계 순서.jpg"></p>
<p><a href=""></a></p>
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
</body>
</html>