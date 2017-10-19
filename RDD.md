# RDD 프로그래밍 하기
##  RDD(Resilient Distributed DataSet) 
: 분산되어 존재하는 데이터 요서들의 모임

- 새로운 RDD를 만들거나
- 존재하는 RDD를 변형하거나
- 결과 계산을 위해 RDD에서 연산을 호출

스파크는 내부적으로 스파크는 자동으로 RDD에 있는 데이터들을 클러스터에 분배하며 클러스터 위에서 수행하는 연산들을 병렬화 한다.

###  RDD 기초

- RDD는 분산되어 존재하는 변경 불가능한 객체 모음
- RDD는 사용자 정의 클래스를 포함해 파이썬, 자바, 스칼라의 어떤 타입의 객체든 가질 수 있다.
- 두 가지 타입의 연산을 지원
     - 트랜스포메이션
     - 액션
- 스파크는 RDD를 여유로운 방식(lazy evaluation) 으로  처음 액션을 사용하는 시점에 처리한다.

트랜스포메이션
- 새로운  RDD를 만들어 돌려주는 연산
- 실제로 액션이 사용되는 시점에 계산됨
- RDD는 변경 불가능한것
- map, flatmap, union, intersect, subtract, distinct, cartesian, sample 등이 있음

액션
- 프로그램에 최종 결과 값을 돌려주거나 외부 저장소에 값을 기록하는 연산 작업
- 액션이 실행될 때마다 새로 연산
- 여러 액션에서 RDD 하나를 재사용하고 싶으면 RDD.persist()를 사용하여 계속 결과를 유지하도록 요청
- reduce, fold, aggregate, collect, take, top, takesample 등
