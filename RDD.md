RDD
분산되어 존재하는 데이터 요소들의 모임

트랜스포메이션
존재하는 RDD에서 새로운 RDD를 만들어 낸다.
map, flatmap, union, intersect, subtract, distinct, cartesian, sample

액션
RDD를 기초로 결과 값을 계산하며 그 값을 드라이버 프로그램에 돌려 주거나 외부 스토리지에 저장
reduce, fold, aggregate, collect, take, top, takesample 등

처음 액션을 사용하는 시점에 처리
액션이 실행될 때마다 새로 연산을 한다. 여러 액션에서 RDD 하나를 재사용하고 싶으면 RDD.persist()를 사용하여 계속 결과를 유지하도록 요청할 수 있다.

RDD 생성하기
외부 데이터 세트의 로드
직접 만든 드라이버 프로그램에서 데이터 집합을 병렬화 하는 것

영속화(캐싱)
