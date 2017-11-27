구조화된 데이터를 다루는 스파크 인터페이스인 스파크 SQL

1. 파이썬, 자파, 스칼라에서 DataFrame 추상화 클래스를 제공, DataFrame은 관계형 DB의 테이블과 유사한 개념
2. 다양한 구조적 포맷의 데이터를 읽고 쓸 수 있다(json, hive 등)
3. 스파크 프로그램 내부에서나 표준 데이터베이스 연결을 제공하는 외부툴을 써서 스파크 SQL을 통해 데이터를 질의

내부적으로 스파크SQL은 데이터프레임이라 불리는 RDD의 확장 모델에 기반

## 스파크 SQL 라이브러리 링크
- 하이브 테이블이나 UDF, SerDes, 하이브 QL 등에 접근

HiveQL과 다른 하이브 기반 기능을 사용할 수 있는 HiveContext, 기존의 하이브 설치본을 필요로 하지 않음

## 애플리케이션에서 스파크 SQL 사용하기
### 스파크 SQL 초기화
추가적인 import 구문 필요    
`
import org.apache.spark.sql.hive.HiveContext    
import org.apache.spark.sql.SQLContext
`

