## Crawler
![image](https://github.com/user-attachments/assets/28688404-08b8-414a-a347-2bbd9715bfe1)

- IAM 역할 생성 후 연결
- 분석할 데이터 소스 선택
- 분석된 데이터 카탈로그를 저장할 데이터 카탈로그 DB 생성
- 크롤러 실행

## 알게 된 점
- json | csv 등 반정형화된 데이터들만 기본적으로 가능하다.
- 비정형화된 데이터들을 인식하려면 추가 로직이 필요하다.
- Kinesis Data Stream으로 부터 바로 불러올 수도 있고, S3를 거쳐서 ETL로직을 거치게 할 수도 있다.
- ETL 과정을 경험하기에는 내가 너무 부족하다.