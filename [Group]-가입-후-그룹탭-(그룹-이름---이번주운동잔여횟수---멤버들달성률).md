# 가입 후 그룹탭 (그룹 이름 + 이번주운동잔여횟수 + 멤버들달성률)

```
    GET /group/member/:kakaoId
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Params

|   name   |  type  |       description        | required |
| :------: | :----: | :----------------------: | :------: |
| kakaoId | Int | 로그인된 사용자 kakaoId |    O     |

EX) localhost:3000/group/member/1234567890





## Response

|  name   |                             type                             | description |
| :-----: | :----------------------------------------------------------: | :---------: |
| status  |                             Int                              |             |
| success |                           Boolean                            |             |
| message |                            String                            |             |
|  data   | {group_id, group_name, left_count, group_cycle, today_member, not_today_member} |             |



## Data 설명

|    name     |  type  |         description         |
| :---------: | :----: | :-------------------------: |
|  group_id   |  Int   |          그룹 주키          |
| group_name  | String |      그룹 이름(방제목)      |
| left_count  |  Int   | 이번주 남은 운동횟수 (내것) |
| group_cycle |  Int   |        그룹 운동주기        |
| today_member, not_today_member |   []   |      그룹 멤버 리스트       |



## today_member, not_today_member 설명

|    name    |  type   |                 description                 |
| :--------: | :-----: | :-----------------------------------------: |
|  user_id   |   Int   |               멤버(user) 주키               |
| user_name  | String  |                  멤버 이름                  |
|  user_img  | String  |        멤버 프로필 사진 (없으면 "")         |
| week_count |   Int   |          멤버가 이번주 운동한 횟수          |



### Sample (가입 된 그룹 이 있을 때)


```js
{
    "status": 200,
    "success": true,
    "message": "가입 후 그룹탭 필요 정보들 불러오기 성공",
    "data": {
        "group_id": 7,
        "group_name": "필라테스",
        "left_count": 3,
        "group_cycle": 3,
        "today_member": [
            {
                "week_count": 8,
                "user_id": 1,
                "user_name": "김지현",
                "user_img": ""
            },
            {
                "week_count": 1,
                "user_id": 4,
                "user_name": "오송아",
                "user_img": ""
            }
        ],
        "not_today_member": [
            {
                "week_count": 0,
                "user_id": 2,
                "user_name": "정혜인",
                "user_img": ""
            },
            {
                "week_count": 0,
                "user_id": 3,
                "user_name": "박진희",
                "user_img": ""
            },
            {
                "week_count": 0,
                "user_id": 5,
                "user_name": "고도리",
                "user_img": ""
            }
        ]
    }
}
```



### Sample (가입 된 그룹이 없을 때)


```js
{
    "status": 200,
    "success": true,
    "message": "가입된 그룹이 없습니다",
    "data": {
        "group_id": 0
    }
}
```

