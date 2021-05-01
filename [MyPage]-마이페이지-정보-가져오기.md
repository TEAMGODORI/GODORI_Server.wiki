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
        "profile": {
            "name": "김지현",
            "image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619658203630.52648"
        },
        "join": {
            "achive_rate": 0,
            "week_count": 0
        },
        "certi_list": [
            {
                "id": 103,
                "image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619658203630.52648"
            },
            {
                "id": 102,
                "image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619657916662.52643"
            },
            {
                "id": 101,
                "image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619621699465.52625"
            },
            {
                "id": 99,
                "image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619514135489.jpg"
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

