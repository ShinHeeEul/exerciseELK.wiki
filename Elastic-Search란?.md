> Elastic Search는 상용화가 되면서 AWS의 Open Search가 주가 되었습니다.

# Elastic Search란?
- Apache Lucene(자바로 만들어진 고성능 정보 검색 라이브러리, 로그 분석에 최적)에 구축되어 배포된 검색 및 분석 엔진
- Logstash나 Kinesis Data Firehose와 같은 수집 도구나 API를 사용해 ElasticSearch로 전송
- 역 인덱스 방식으로 빠르게 탐색

## 역 인덱스 방식이란?
- 키워드를 통해 문서를 찾아내는 방식
- 토크나이징 후 해당 토큰(term)을 key로 페이지 번호 배열을 value로 활용하여 구축하는 방식
- 엄청나게 빠르지만, 어마무시하게 RAM을 많이 잡아먹는다.
- 책의 맨 뒤에 있는 주요 키워드에 대한 내용이 몇 페이지에 있는지 볼 수 있는 찾아보기 페이지
- 데이터가 늘어난다 해도 찾아야 할 행이 늘어난게 아니라, id의 배열 값이 추가된 것 뿐이기 때문에, 큰 속도 저하 없이 검색 가능 (안의 배열 크기가 M이라면 O(M)안에 탐색 가능)
![image](https://github.com/user-attachments/assets/15abbc53-cde8-4234-be8d-5aa515be3b7d)
![image](https://github.com/user-attachments/assets/b849df62-c3b5-4a9f-9ef6-12999621c9f6)
![image](https://github.com/user-attachments/assets/fcb31308-a092-4720-a0ee-b8d80759370c)

## 인덱스 vs 역 인덱스
- 만약 `fox`라는 단어를 찾는다고 가정해보자.
### 역 인덱스
- 역 인덱스 방식은 `fox`라는 단어가 포함된 페이지의 배열을 조회한다.
- 이후 이 배열을 탐색한다.
- O(M) (배열의 크기)
### 인덱스
- `fox`가 pk가 아니라면, 넌 클러스터드 인덱스를 통해 `fox`의 pk 값을 알아내고, 클러스터드 인덱스를 통해 페이지 번호를 조회한다.
- O(logN) (N : 테이블의 크기)

# 참조
[AWS - Elastic Search란 무엇인가요?](https://aws.amazon.com/ko/what-is/elasticsearch/)

[역색인이란?](https://steady-coding.tistory.com/581)

[역인덱스 ref](https://esbook.kimjmin.net/06-text-analysis/6.1-indexing-data)