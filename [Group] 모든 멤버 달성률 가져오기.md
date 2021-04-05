# 특정 날짜 인증게시물 가져오기

```
    GET /group/member/:userName
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Params

|   name   |  type  |       description        | required |
| :------: | :----: | :----------------------: | :------: |
| userName | String | 로그인된 사용자 userName |    O     |

EX) localhost:3000/group/member/김지현





## Response

|  name   |                       type                       | description |
| :-----: | :----------------------------------------------: | :---------: |
| status  |                       Int                        |             |
| success |                     Boolean                      |             |
| message |                      String                      |             |
|  data   | {group_id, group_name, group_cycle, member_list} |             |



## Data 설명

|    name     |  type  |    description    |
| :---------: | :----: | :---------------: |
|  group_id   |  Int   |     그룹 주키     |
| group_name  | String | 그룹 이름(방제목) |
| group_cycle |  Int   |   그룹 운동주기   |
| member_list |   []   | 그룹 멤버 리스트  |



## member_list 설명

|    name    |  type   |                 description                 |
| :--------: | :-----: | :-----------------------------------------: |
|  user_id   |   Int   |               멤버(user) 주키               |
| user_name  | String  |                  멤버 이름                  |
|  user_img  | String  |        멤버 프로필 사진 (없으면 "")         |
| week_count |   Int   |          멤버가 이번주 운동한 횟수          |
| today_done | boolean | 멤버가 오늘 운동인증을 했는지 안했는지 flag |





### Sample


```js
{
    "status": 200,
    "success": true,
    "message": "모든 멤버의 달성률 가져오기 성공",
    "data": {
        "group_id": 7,
        "group_name": "필라테스",
        "group_cycle": 3,
        "member_list": [
            {
                "week_count": 4,
                "user_id": 1,
                "user_name": "김지현",
                "user_img": "",
                "today_done": false
            },
            {
                "week_count": 0,
                "user_id": 2,
                "user_name": "정혜인",
                "user_img": "",
                "today_done": false
            }
        ]
    }
}
```

