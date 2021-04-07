# 그룹 목록 가져오기

```
    GET /group/list/:userName
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Path

|   name   |  type  |                      description                      | required |
| :------: | :----: | :---------------------------------------------------: | :------: |
| userName | String | 앱을 사용하고 있는 (로그인 한) 유저 네임 ex. "김지현" |    O     |

EX) localhost:3000/group/list/김지현





## Response

|  name   |              type               | description |
| :-----: | :-----------------------------: | :---------: |
| status  |               Int               |             |
| success |             Boolean             |             |
| message |             String              |             |
|  data   | ["user" : {}, "groupList" : {}] |             |

### 

### Sample (데이터 있을 때)


```js
{
    "status": 200,
    "success": true,
    "message": "그룹 목록 불러오기 성공",
    "data": {
        "user": {
            "id": 1,
            "name": "김지현",
            "ex_cycle": 3,
            "ex_intensity": "중",
            "sports": "헬스,런닝,필라테스,수영"
        },
        "group_list": [
            {
                "id": 6,
                "group_sport": "수영",
                "group_name": "필라테스 수영",
                "intro_comment": "필라테스, 수영 하는 사람들 오세요 !",
                "ex_cycle": 3,
                "ex_intensity": "중",
                "created_at": "2021-03-28T07:58:09.000Z",
                "recruit_num": 5,
                "recruited_num": 2,
                "parse_date": "3월 28일"
            },
            {
                "id": 7,
                "group_sport": "필라테스",
                "group_name": "필라테스",
                "intro_comment": "필라테스 하는 사람들 오세요 !",
                "ex_cycle": 3,
                "ex_intensity": "중",
                "created_at": "2021-03-28T07:58:31.000Z",
                "recruit_num": 5,
                "recruited_num": 2,
                "parse_date": "3월 28일"
            },
            {
                "id": 8,
                "group_sport": "헬스",
                "group_name": "헬린이",
                "intro_comment": "헬린이들 오세요 !",
                "ex_cycle": 3,
                "ex_intensity": "중",
                "created_at": "2021-03-28T07:58:49.000Z",
                "recruit_num": 5,
                "recruited_num": 2,
                "parse_date": "3월 28일"
            },
            {
                "id": 9,
                "group_sport": "헬스",
                "group_name": "헬린이들",
                "intro_comment": "헬린이들 오세요!!",
                "ex_cycle": 3,
                "ex_intensity": "중",
                "created_at": "2021-03-28T08:00:10.000Z",
                "recruit_num": 3,
                "recruited_num": 1,
                "parse_date": "3월 28일"
            },
            {
                "id": 15,
                "group_sport": "런닝",
                "group_name": "잘 들오가나",
                "intro_comment": "화이팅~~~~",
                "ex_cycle": 3,
                "ex_intensity": "중",
                "created_at": "2021-03-31T18:01:04.000Z",
                "recruit_num": 2,
                "recruited_num": 1,
                "parse_date": "4월 1일"
            },
            {
                "id": 16,
                "group_sport": "런닝",
                "group_name": "지니박의 운동뿌셔",
                "intro_comment": "우리 건강하기로~",
                "ex_cycle": 3,
                "ex_intensity": "중",
                "created_at": "2021-03-31T19:09:30.000Z",
                "recruit_num": 15,
                "recruited_num": 1,
                "parse_date": "4월 1일"
            },
            {
                "id": 17,
                "group_sport": "런닝",
                "group_name": "고돌스",
                "intro_comment": "우리 고도리다 하하",
                "ex_cycle": 3,
                "ex_intensity": "중",
                "created_at": "2021-04-01T03:56:26.000Z",
                "recruit_num": 4,
                "recruited_num": 1,
                "parse_date": "4월 1일"
            }
        ]
    }
}
```

### Sample (데이터 없을 때)

```js
{
    "status": 200,
    "success": true,
    "message": "그룹 목록 불러오기 성공",
    "data": []
}
```

