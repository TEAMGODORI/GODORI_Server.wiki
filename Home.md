## ERD Table



<img src="https://user-images.githubusercontent.com/59338503/108619924-86fd4500-746b-11eb-89fc-3c8f6b57ab91.png" alt="스크린샷 2021-02-21 오후 5 36 18" style="zoom:70%;" />



### User 

| 필드        | 자료형    | 설명                                |
| ----------- | --------- | ----------------------------------- |
| id          | INT       | PK                                  |
| nickname    | VARCHAR() | 닉네임                              |
| name        | VARCHAR() | 이름                                |
| password    | VARCHAR() | 비밀번호 (혹시 몰라서 넣어놓음)     |
| salt        | VARCHAR() | 비밀번호 암호화 (클라는 쓸 일 없음) |
| profile_img | VARCHAR() | 프로필 이미지 url                   |
| sex         | VARCHAR() | 성별 (남 / 여)                      |
| height      | Double    | 키                                  |
| weight      | Double    | 몸무게                              |
| goal        | VARCHAR() | 운동 목표                           |
| created_at  | DATETIME  | 생성 날짜                           |
| updated_at  | DATETIME  | 업데이트 날짜 (별로 안필요함)       |
| deleted_at  | DATETIME  | 탈퇴 시 탈퇴 날짜 저장              |



### Group

| 필드          | 자료형     | 설명                      |
| ------------- | ---------- | ------------------------- |
| id            | INT        | PK                        |
| group_name    | VARCHAR()  | 그룹 이름                 |
| recruit_num   | INT        | 모집 인원                 |
| is_public     | TINYINT(1) | 공개 여부                 |
| intro_comment | TEXT       | 그룹 소개 코멘트          |
| ex_cycle      | INT        | 운동 주기                 |
| ex_intensity  | VARCHAR()  | 운동 강도                 |
| parse_date    | VARCHAR()  | 몇초전,몇분전 파싱 문자열 |
| created_at    | DATETIME   | 생성 날짜                 |
| updated_at    | DATETIME   | 업데이트 날짜             |



### Certification

| 필드         | 자료형    | 설명                      |
| ------------ | --------- | ------------------------- |
| id           | INT       | PK                        |
| ex_time      | VARCHAR() | 운동 시간                 |
| ex_intensity | VARCHAR() | 운동 강도                 |
| ex_evalu     | VARCHAR() | 운동 평가                 |
| ex_comment   | TEXT      | 운동 설명                 |
| parse_date   | VARCHAR() | 몇초전,몇분전 파싱 문자열 |
| created_at   | DATETIME  | 생성 날짜                 |
| updated_at   | DATETIME  | 업데이트 날짜             |
| user_id      | INT       | FK                        |
| group_id     | INT       | FK                        |



### Comment

| 필드       | 자료형    | 설명                      |
| ---------- | --------- | ------------------------- |
| id         | INT       | PK                        |
| content    | TEXT      | 댓글 내용                 |
| parse_date | VARCHAR() | 몇초전,몇분전 파싱 문자열 |
| created_at | DATETIME  | 생성 날짜                 |
| updated_at | DATETIME  | 업데이트 날짜             |
| user_id    | INT       | FK                        |
| certi_id   | INT       | FK                        |



### CertiImage

| 필드       | 자료형   | 설명          |
| ---------- | -------- | ------------- |
| id         | INT      | PK            |
| created_at | DATETIME | 생성 날짜     |
| updated_at | DATETIME | 업데이트 날짜 |
| certi_id   | INT      | FK            |



### Sport

| 필드 | 자료형    | 설명           |
| ---- | --------- | -------------- |
| id   | INT       | PK             |
| name | VARCHAR() | 운동 종목 이름 |



<br>

### Join (관계)

| 필드       | 자료형   | 설명          |
| ---------- | -------- | ------------- |
| user_id    | INT      | FK            |
| group_id   | INT      | FK            |
| created_at | DATETIME | 생성 날짜     |
| updated_at | DATETIME | 업데이트 날짜 |



### Like (관계)

| 필드       | 자료형   | 설명          |
| ---------- | -------- | ------------- |
| user_id    | INT      | FK            |
| certi_id   | INT      | FK            |
| created_at | DATETIME | 생성 날짜     |
| updated_at | DATETIME | 업데이트 날짜 |



### UserSport (관계)

| 필드       | 자료형   | 설명          |
| ---------- | -------- | ------------- |
| user_id    | INT      | FK            |
| sport_id   | INT      | FK            |
| created_at | DATETIME | 생성 날짜     |
| updated_at | DATETIME | 업데이트 날짜 |



### GroupSport (관계)

| 필드       | 자료형   | 설명          |
| ---------- | -------- | ------------- |
| group_id   | INT      | FK            |
| sport_id   | INT      | FK            |
| created_at | DATETIME | 생성 날짜     |
| updated_at | DATETIME | 업데이트 날짜 |



### CertiSport (관계)

| 필드       | 자료형   | 설명          |
| ---------- | -------- | ------------- |
| certi_id   | INT      | FK            |
| sport_id   | INT      | FK            |
| created_at | DATETIME | 생성 날짜     |
| updated_at | DATETIME | 업데이트 날짜 |

