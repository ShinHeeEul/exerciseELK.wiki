# Spark란?
- 대규모 데이터 처리 및 분석을 위한 분산 클러스터 컴퓨팅 프레임워크
- 인 메모리 방식 활용
- MapReduce 형태의 클러스터 컴퓨팅 패러다임의 한계(디스크 기반)를 극복하고자 등장
- Cluster들을 관리하는 Cluster Manager(YARN, Mesos, EC2 등)와 분산 저장하는 Distributed Storage System(HDFS, S3 등)이 필요.
- 주로 HDFS와 함께 많이 쓰임.

# RDD(Resilient Distributed Dataset)란?
- 탄력적인 분산 데이터 셋
- mapreduce 작업을 수행하고, transformation과 action이라는 두가지 방식으로 동작
- Spark에서 RDD를 메모리에 유지하여 병렬 작업 시 효율적으로 재사용 가능
- 병렬 작업에서 사용할 수 잇는 공유 변수 제공( 메모리에 값을 캐싱하는 : broadCast, 오직 더해지기만 하는 : accumulators)
- 드라이버 프로그램에서 기존 컬렉션을 병렬화 or HDFS와 같은 외부 스토리지 시스템에서 데이터 세트 참조
```java
List<Integer> data = Arrays.asList(1, 2, 3, 4, 5);
JavaRDD<Integer> distData = sc.parallelize(data);
```
- 데이터가 병렬적으로 연산되는데, 이때 하나가 망가지면 이전 버전으로 데이터를 돌려 다시 연산 가능하다.
- Data Frame과 Data Set의 기본 자료형이 됨.

# Data Frame이란?
- 정형 데이터를 효과적으로 사용 가능
- SQL 쿼리 이용 가능
![img1 daumcdn](https://github.com/user-attachments/assets/90991b96-0f64-47b0-af5a-9d0b10b90d6a)


# Data Set이란?
- 분산된 데이터 컬렉션
- RDD의 이점과 Spark SQL의 최적화된 실행 엔진의 이점 제공
- JVM 위에서 동작 

# 참조
[Apache Spark란?](https://mangkyu.tistory.com/128)

[Apache Spark Ref](https://spark.apache.org/docs/latest/index.html)

[RDD란?](https://mengu.tistory.com/27)

[Data Set & Data Frame](https://spark.apache.org/docs/latest/sql-programming-guide.html)