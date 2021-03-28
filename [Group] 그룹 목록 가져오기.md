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

|  name   |             type             | description |
| :-----: | :--------------------------: | :---------: |
| status  |             Int              |             |
| success |           Boolean            |             |
| message |            String            |             |
|  data   | 그룹 목록 list [{}, {} ... ] |             |

### 

### Sample (데이터 있을 때)


```js
{
    "status": 200,
    "success": true,
    "message": "그룹 목록 불러오기 성공",
    "data": [
        {
            "id": 6,
            "group_sport": "수영",
            "group_name": "필라테스 수영",
            "ex_cycle": 3,
            "ex_intensity": "중",
            "created_at": "2021-03-28T07:58:09.000Z",
            "recruit_num": 5,
            "recruited_num": 1,
            "parse_date": "2분 전"
        },
        {
            "id": 7,
            "group_sport": "필라테스",
            "group_name": "필라테스",
            "ex_cycle": 3,
            "ex_intensity": "중",
            "created_at": "2021-03-28T07:58:31.000Z",
            "recruit_num": 5,
            "recruited_num": 1,
            "parse_date": "1분 전"
        },
        {
            "id": 8,
            "group_sport": "헬스",
            "group_name": "헬린이",
            "ex_cycle": 3,
            "ex_intensity": "중",
            "created_at": "2021-03-28T07:58:49.000Z",
            "recruit_num": 5,
            "recruited_num": 1,
            "parse_date": "1분 전"
        },
        {
            "id": 9,
            "group_sport": "헬스",
            "group_name": "헬린이들",
            "ex_cycle": 3,
            "ex_intensity": "중",
            "created_at": "2021-03-28T08:00:10.000Z",
            "recruit_num": 3,
            "recruited_num": 1,
            "parse_date": "0분 전"
        }
    ]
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

