# 도입 이유
Spring Data JPA가 기본적으로 제공해주는 CRUD 메서드 및 쿼리 메서드 기능을 사용하더라도, 원하는 조건의 데이터를 수집하기 위해서는 
추가적으로 데이터베이스에 더 접근을 해야 하거나 JPQL을 작성해야 하는데, 컴파일 시점에서 오류를 잡아주지 못하니 문제가 될 여지가 너무 많다고 생각함
# 문제 해결 및 의견 결정

**QueryDsl 도입으로 얻은 이점**
- 문자가 아닌 코드로 쿼리를 작성함으로써, 컴파일 시점에 문법 오류를 쉽게 확인할 수 있다.
- 자동 완성 등 IDE의 도움을 받을 수 있다.
- 동적인 쿼리 작성이 편리하다.

![image](https://user-images.githubusercontent.com/108817236/193940827-e4f396e8-b4eb-4247-93af-7d497ef1f0cb.png)
![image](https://user-images.githubusercontent.com/108817236/193941674-59b0173d-aa95-4a18-abe6-614380feeb70.png)


정적인 쿼리로 해결하기 힘든 위와같은 경우를 JPQL보다 안정적인 QueryDsl을 도입하여 해결


