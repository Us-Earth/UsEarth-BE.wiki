### 문제 상황 : LocalDate를 기준으로 조회하는 api 테스트 중 하루 전 날짜가 출력되는 오류 발생 + 로컬데이트 타입이 하루 전으로 DB에 들어오는 문제
![image](https://user-images.githubusercontent.com/99243066/194022776-1587a50a-f5fe-4a95-a22b-4cde897899bf.png)
<br>
서버 시간의 문제인 줄 알고 LocalDate.now()를 호출하는 테스트 api 만들어 실행했으나 정상적으로 출력 DB에 들어갈 당시 하루 전으로 들어가는 것 확인


시도해 본 것 : 
<br>
1.RDS 타임존 바꾸기 (실패)<br>
2.EC2 타임존 바꾸기 (실패)<br>
3.실행시 -Duser.timezone=Asia/Seoul 매개변수 줘서 실행 (성공 했으나 스프링 내부에서 start로 주는 방식은 실패) <br>
4.LocalDateTime으로 받기 (날짜를 기준으로 데이터를 뽑기 때문에 비효율적인 추가 작업이 필요함)<br>
<br>
문제 원인 : MySQL 버전 이슈로 인해 발생하는 오류 
[![image](https://user-images.githubusercontent.com/99243066/198197002-04efbcb8-ad22-4d13-859b-0eaa7ec46a1c.png)](https://okky.kr/articles/666641)
https://dev.mysql.com/doc/relnotes/connector-j/8.0/en/news-8-0-20.html
<br>
해결 : LocalDate 대신 String 포맷을 지정하고 타입으로 저장하는 것으로 해결