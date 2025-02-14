# LogStash란?
- 실시간 파이프라인 기능을 갖춘 오픈 소스 데이터 수집 엔진
- 크게 입력, 필터, 출력으로 나누어짐.
- LogStash는 형식이나 복잡성과 관계 없이 데이터를 동적으로 수집, 전환, 전송
- Persistent Queue, Dead Letter Queue를 활용해 최소 1회 전송 보장 (메시지를 저장하고, 실패한 메시지를 따로 모아 전송)

![logstash2](https://github.com/user-attachments/assets/c22a27da-aa14-440e-9f1e-de9badd8aba5)

## grok 플러그인?
- filter 플러그인 中 비구조적 데이터에서 구조를 도출하는 플러그인
- 문자열 포맷개념

## 입력
### 모든 형태, 크기, 소스의 데이터 수집
- 일반적인 다수의 소스에서 동시에 이벤트를 가져오는 다양한 입력을 지원.
- 로그, 메트릭, 웹 애플리케이션, 데이터 저장소, AWS 서비스 등에서 스트리밍 방식으로 수집 가능

## 필터
### 데이터 이동 과정에서의 구문 분석 및 변환
- Logstash 필터는 데이터가 소스에서 저장소로 이동하는 과정에서 각 이벤트를 구문 분석
- 공통 형식으로 변환 통합하여 분석을 비즈니스 가치를 높여줌.
- 비정형 데이터에서 구조화, IP 주소에서 위치 좌표 해독, PII 데이터 익명화, 데이터 소스나 형태, 스키마의 용이한 처리 가능

## 출력
### 스태시를 선택하여 데이터 전송
- ElasticSearch, cloudwatch, csv, datadog 등 다양한 출력 플러그인 선택 가능

# FileBeat와의 차이?
![image](https://github.com/user-attachments/assets/89631d95-aa42-4b96-a2b4-79533d7734dc)

## Logback-LogStash-Encoder
```xml
<appender name="LOGSTASH" class="net.logstash.logback.appender.LogstashTcpSocketAppender">
    <destination>logstash-host:5044</destination> <!-- Logstash 서버 주소 -->
    <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>
</appender>
```
- 이런 식으로 하면 FileBeat 없이 애플리케이션 레벨에서 log Stash로 전송 가능
- Filebeat가 최소 한번 전송을 보장해주다보니, 안정성은 좀 떨어지되, 실시간성이 더 좋음.

# 참조
[logstash 공식 문서](https://www.elastic.co/kr/logstash)

[logstash grok pattern](https://sjh836.tistory.com/69)
