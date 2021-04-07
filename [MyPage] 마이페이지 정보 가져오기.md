# 마이페이지 정보 가져오기

```
    GET /mypage/:userName
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Path

|   name   |  type  |             description              | required |
| :------: | :----: | :----------------------------------: | :------: |
| userName | String | 마이페이지 정보를 가져올 사용자 이름 |    O     |

EX) localhost:3000/mypage/김지현





## Response

|  name   |               type               | description |
| :-----: | :------------------------------: | :---------: |
| status  |               Int                |             |
| success |             Boolean              |             |
| message |              String              |             |
|  data   | ["join" : {}, "certi_list" : []] |             |



(이미지가 없으면 ""로 반환)

### Sample (데이터 있을 때)


```js
{
    "status": 200,
    "success": true,
    "message": "마이페이지 정보 불러오기 성공",
    "data": {
        "join": {
            "achive_rate": 100,
            "week_count": 4
        },
        "certi_list": [
            {
                "id": 1,
                "image": ""
            },
            {
                "id": 2,
                "image": ""
            },
            {
                "id": 3,
                "image": ""
            },
            {
                "id": 4,
                "image": ""
            },
            {
                "id": 5,
                "image": ""
            },
            {
                "id": 6,
                "image": ""
            },
            {
                "id": 7,
                "image": ""
            },
            {
                "id": 8,
                "image": ""
            },
            {
                "id": 9,
                "image": ""
            },
            {
                "id": 10,
                "image": ""
            },
            {
                "id": 11,
                "image": ""
            },
            {
                "id": 12,
                "image": ""
            },
            {
                "id": 13,
                "image": {
                    "image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1617213968482.png"
                }
            },
            {
                "id": 15,
                "image": {
                    "image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1617439629519.png"
                }
            }
        ]
    }
}
```

### Sample (가입된 그룹이 없을 때)

```js
{
    "status": 200,
    "success": true,
    "message": "가입된 그룹이 없습니다"
}
```

### Sample (인증 게시물이 없을 때)

```js
{
    "status": 200,
    "success": true,
    "message": "아직 인증 게시물이 없습니다"
}
```

