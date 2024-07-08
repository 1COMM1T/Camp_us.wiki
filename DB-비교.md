<html>
<body>
<!--StartFragment-->
DB 종류 | 유형 | 장점 | 단점
-- | -- | -- | --
MongoDB | NoSQL | 유연한 스키마, 높은 쓰기 성능, 수평 확장 가능 | 복잡한 쿼리에 대한 지원 부족, 데이터 일관성 문제 발생 가능
DynamoDB | NoSQL | 완전 관리형, 높은 확장성, 높은 가용성 | 비용이 높을 수 있음, 복잡한 쿼리 기능 제한
MySQL | SQL | 높은 안정성, 복잡한 쿼리 지원, ACID 준수 | 수평 확장이 어려움, NoSQL만큼의 유연성 부족
PostgreSQL | SQL | 복잡한 쿼리 및 데이터 무결성 보장, JSON 데이터 타입 지원 | 수평 확장이 어려움, NoSQL에 비해 쓰기 성능이 낮음
Cassandra | NoSQL | 뛰어난 확장성 및 가용성, 빠른 쓰기 성능 | 데이터 모델링이 어려움, 읽기 성능이 다소 떨어짐
Redis | NoSQL | 매우 빠른 읽기/쓰기 성능, 캐싱에 최적화 | 데이터 영속성 부족, 복잡한 데이터 구조에 비적합
Firebase | NoSQL | 실시간 데이터베이스 기능, 모바일 및 웹 애플리케이션에 적합 | 제한된 쿼리 기능, 대규모 데이터 처리에 비효율적


<ul>
<li>복잡한 데이터 모델과 쿼리가 필요한 경우, <strong>MongoDB Atlas</strong> 추천.</li>
<li>고성능, 자동 스케일링, 그리고 AWS 서비스와의 통합이 중요한 경우, <strong>AWS DynamoDB</strong> 추천.</li>
</ul>
<!-- notionvc: fdab675f-4a5c-4de3-86a2-9ee604ce77d2 --><!--EndFragment-->
</body>
</html>