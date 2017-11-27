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
추가적인 import 구문 필요 : 필요한 타입 정보를 가진 RDD를 스파크 SQL에 특화된 RDD로 변환해 질의를 요청하는 데에 필요
`
import org.apache.spark.sql.hive.HiveContext    

import org.apache.spark.sql.SQLContext
`
HiveContext 혹은 하이브 의존성이 필요없는 경우 SQLContext를 만들어야 함

### 기본 퀴리 예제
테이블에 대한 쿼리를 만들려면 HiveContext나 SQLContext에서 sql()을 호출
첫 번째로 필요한 것은 스파크 SQL에 어떤 데이터에 관해 질의할지를 알려주는 것
`
input = hiveCtx.jsonFile(inputFile)

input.registerTempTable("tweets")

topTweets = hiveCtx.sql(""" select text, retweetCount fromtweets order by retweetCount limit 10""")
`

### 데이터 프레임
- 데이터를 읽어 들이는 것과 쿼리를 실행하는 것은 모두 결과로 데이터 프레임을 되돌려 줌
- 데이터 프레임은 전통적인 데이터베이스의 테이블과 비슷
- 데이터 프레임은 RDD에 접근할 수 있는 방법도 제공하므로( rdd() 호출 ) 기존의 map()이나 filter()를 쓴 연산도 가능
- 임시 테이블로 등록하여 hiveContext.sql이나 SQLContext.sql로 질의를 날릴 수 있다는 점

### 데이터프레임과 RDD 간의 변환
- row객체는 데이터프레임 내부에서 레코드를 의미하고, 단순히 필드들의 고정 길이 배열
- row객체는 인덱스가 주어진 필드의 값을 가져오기 위한 여러개의 게터 함수를 갖고 있음 
- Object 타입을 되돌려 주무로 사용자가 직접 맞는 타입으로 캐스팅해야 함

### 캐싱
- 스파크 SQL에서의 캐싱은 약간 다르게 동작
- 전체 객체를 저장하는 방식보다는 메모리를 효율적인 형태로 캐싱하도록 확실히 하기 위해서는 hiveCtx.cacheTable("tableName") 메소드를 사용
캐싱된 테이블은 메모리에 드라이버 프로그램이 실행되는 동안만 존재하므로 프로그램이 끝나면 새로 캐시해야 함

