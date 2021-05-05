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
            "id": 5,
            "name": "고도리",
            "ex_cycle": 4,
            "ex_intensity": "중",
            "sports": "요가/필테"
        },
        "group_list": [
            {
                "id": 2,
                "group_sport": "요가/필테",
                "group_name": "필라테스/요가",
                "group_image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619939737828.png",
                "intro_comment": "주 4회 필라테스 인증해요! 초보환영",
                "ex_cycle": 4,
                "ex_intensity": "중",
                "created_at": "2021-05-02T07:59:17.000Z",
                "recruit_num": 7,
                "recruited_num": 7,
                "parse_date": "5월 2일"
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

