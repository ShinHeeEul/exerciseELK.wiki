# Kafka란?
-  이벤트 스트리밍 플랫폼
- TCP 기반 서버 - 클라이언트 구조로 이루어진 고성능 분산 시스템

## Kafka가 이벤트 스트리밍 플랫폼이라는 것은?
- 타 시스템들이 이벤트를 발행하고(publish), 이벤트를 소비할 수 있는(consum) 플랫폼이다.
- 원하는 만큼 이벤트 스트림을 저장할 수 있다. (default는 10일이다)
- 실시간 스트리밍과 배치 처리를 모두 지원한다.

## Kafka Server(Broker)
- 여러 서버를 클러스터로 활용 가능
- `broker`라 불리는 스토리지 계층으로 이루어져 있음.
- 원한다면 Kafka Connect를 활용하여 RDB와도 연결 가능
- 확장성이 뛰어나고, 내결함성이 좋음.

## Kafka Client
- 분산 환경에서 이벤트 스트림을 병렬적으로 읽어들이고 쓰고 처리할 수 있게 도와줌
- Java나 Scala에서 Kafka Stream 라이브러리를 활용해서 처리 가능

## 메인 컨셉
- 이벤트를 발행하는 여러 Producer와 이를 소비하는 여러 Consumer로 이루어져있음.
- 이벤트들은 Topic으로 저장되고 관리됨. (쉽게 말한다면, Topic은 파일시스템이고, 이벤트는 폴더 안에 파일들이다)
- 이벤트는 소비된 이후에도 지워지지 않음. (설정 파일로 얼마나 오래 유지될 지 선택 가능)
- 토픽은 여러 파티션으로 나누어져 있음.
- 각 파티션들은 독립적으로 관리되어, 동시적으로 처리 가능
- 같은 이벤트 키를 가진 이벤트는 동일한 파티션에 기록.
- 같은 파티션에 저장된 이벤트는 항시 순서 보장
- 고가용성 구성을 위해 주제는 replicated 될 수 있음. -> 여러 개의 브로커가 데이터의 복사본을 항시 소유하고 있음. (리더 - 팔로워 형태로 비동기 복제 형태)
- replicated는 파티션 단위로 이루어짐.


<img width="728" alt="streams-and-tables-p1_p4" src="https://github.com/user-attachments/assets/2e0c8e12-f100-42ec-a4e5-ed1c0521d522" />

# 사용 사례
- 메시지 브로커
- 웹사이트 활동 추적( Kafka의 원래 목표였음)
  - 실시간 데이터 처리
  - 모니터링
  - 데이터 웨어하우스로 저장 후 배치 분석
- 메트릭 수집
  - 운영 데이터 및 성능 지표 중앙 집중화
  - 실시간 모니터링 및 이상 탐지
- 로그 집계
- 스트림 처리
- 이벤트 소싱
- 커밋 로그

# Zookeeper vs KRaft
- Kafka 2.8버전부터 KRaft가 추가되었음
- 메타 데이터 관리를 위해 구성 정보 관리를 위해 Zookeeper에 의존했음
- KRaft 모드는 Zookeeper 없이 독립적으로 클러스터 메타데이터를 관리할 수 있게 해줌
- KRaft로 가며 성능이 개선되었음.
- zookeeper의 역할이 KRaft Controller가 담당하게 되었음.

## Rabbit MQ vs Kafka vs Redis Pub/Sub
![image](https://github.com/user-attachments/assets/68c74f83-ebbf-48e2-805a-02d2dbe333b7)

# 참고
https://kafka.apache.org/documentation/

https://syk531.tistory.com/89#Raft%--%ED%--%--%EB%A-%-C%ED%--%A-%EC%BD%-C%EC%-D%B-%EB%-E%--%-F

https://www.sktenterprise.com/bizInsight/blogDetail/dev/9570

https://velog.io/@mdy0102/MQ-%EB%B9%84%EA%B5%90-Kafka-RabbitMQ-Redis