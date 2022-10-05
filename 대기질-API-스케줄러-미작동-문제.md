### 상황발생 : 슬랙 에러로그에 API 정보를 제대로 불러오지 못한 경우 발생되는 에러가 발생
![Untitled](https://user-images.githubusercontent.com/99243066/193951419-003f02d2-380f-4c63-9c24-062bc5a423f3.png)
<br><br>
DB에 2022-09-27 08:00 ~ 2022-09-27 09:00 데이터가 들어오지 않음
![Untitled (1)](https://user-images.githubusercontent.com/99243066/193951459-64bdd6d8-cc1a-4409-8e92-d20a1e9913d8.png)
<br><br>
데이터가 없을 경우의 웹페이지 <br>
![Untitled (2)](https://user-images.githubusercontent.com/99243066/193951475-c5527884-b741-4cb5-9ff5-841db1b1639e.png)
<br><br>
원인 : 해당 시간대 서울의 데이터가 애초에 null이었음 (double 타입의 컬럼이므로 DB저장 시 오류)<br>
![Untitled (3)](https://user-images.githubusercontent.com/99243066/193951482-1e563747-5b06-47cc-b667-42436d0dc580.png)
<br><br><br><br>
해결 : 데이터가 null일 경우 해당 데이터만 저장하지 않도록 함 (추후 모든 지역의 대기 값을 더해서 평균을 내야 하는데 0으로 들어갈 경우 평균 측정에 오류가 생기기 때문)
<br>
이후 조회하는 시간대의 api 정보가 DB에 없을 경우 자동으로 전 시간대의 DB 데이터를 조회(반복)하도록 로직 수정
