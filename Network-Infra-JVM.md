# 네트워크·인프라·JVM 학습

> 기준일: 2026-11-11 · 출처: 학습 설계서(확정본)

병목과 장애는 DB가 아닌 계층에서도 생긴다. 요청 경로 전체를 대상으로, 그 계층의 문제가 실제로 드러나는 단계에서 배운다.

| 영역 | 다루는 내용 | 단계 |
| --- | --- | --- |
| 요청 경로 | HTTP 요청에서 Tomcat 스레드, HikariCP, JDBC 소켓, MySQL 스레드, 버퍼 풀까지의 흐름 | 0, 2 |
| Docker 네트워크 | 브리지 네트워크, 컨테이너 DNS, 포트 매핑 | 0 |
| OS·Linux | 컨테이너 CPU·메모리 제한과 스로틀링, 파일 디스크립터 한도, 디스크 I/O 관찰 | 0, 2 |
| TCP와 커넥션 | 연결 수립 비용, keep-alive와 커넥션 재사용, TIME_WAIT, connect 타임아웃과 read 타임아웃의 차이 | 2, 4 |
| 스레드 모델 | Tomcat 스레드 수와 처리량, Java 21 가상 스레드 적용 전후 비교, 가상 스레드와 커넥션 풀의 관계, `synchronized` 고정(pinning) | 2 |
| JVM | 힙과 GC(G1, ZGC) 비교, GC 로그, 힙 덤프로 메모리 누수 분석, 컨테이너 메모리 제한과 OOM Killed | 3, 7 |
| 로드밸런서 | Nginx 리버스 프록시, L4와 L7, 분산 알고리즘, 헬스 체크, 업스트림 keep-alive, 무중단 재기동 | 4, 10 |
| 네트워크 장애 | Toxiproxy로 지연, 대역폭 제한, 단절 주입. 타임아웃과 재시도 설계 | 5, 10 |
| Redis·Kafka 내부 | Redis 단일 스레드와 느린 명령, 영속화. Kafka 파티션, 복제, ISR, acks | 5, 6 |
| MySQL 복제 | binlog, 비동기·반동기 복제, GTID | 9 |
| 클라우드(AWS) | 배포하지 않는다. 로컬 구성과 AWS 서비스의 대응 관계(RDS, ElastiCache, MSK, ALB)만 표로 정리한다 | 10 |


---

[← Home](Home) · [로드맵](Roadmap) · [Project Design Baseline](Project-Design-Baseline)
