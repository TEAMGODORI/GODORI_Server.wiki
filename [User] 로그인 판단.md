# 첫 로그인 판단

```
    GET /user/:kakaoId
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Params

|  name   | type |             description              | required |
| :-----: | :--: | :----------------------------------: | :------: |
| kakaoId | Int  | 로그인한 사용자의 카카오 Id (10자리) |    O     |

EX) localhost:3000/user/1234567890





## Response

|  name   |  type   | description |
| :-----: | :-----: | :---------: |
| status  |   Int   |             |
| success | Boolean |             |
| message | String  |             |
|  data   |         |             |



### Sample (로그인 한 적 있지만 가입된 그룹이 없을 때 == 가입 전 그룹탭으로 넘어감)


```js
{
    "status": 200,
    "success": true,
    "message": "첫 로그인은 아니지만 가입된 그룹이 없습니다",
    "data": {
        "group_id": 0
    }
}
```



### Sample (로그인 한 적 있고, 가입된 그룹이 있을 때 == 가입 후 그룹탭으로 넘어감)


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



### Sample (로그인 한 적 없음 == 튜토리얼 이어서)


```js
{
    "status": 200,
    "success": true,
    "message": "첫 로그인 입니다",
    "data": 1
}
```

