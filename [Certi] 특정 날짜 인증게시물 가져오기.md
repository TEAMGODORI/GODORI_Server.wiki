# 특정 날짜 인증게시물 가져오기

```
    GET /certi/:userName?date
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Query

| name |  type  |        description         | required |
| :--: | :----: | :------------------------: | :------: |
| date | String | 보고자하는 날짜 YYYY-MM-DD |    O     |

EX) localhost:3000/certi/김지현?date=2021-04-03 (날짜가 YYYY-MM-DD 형식이어야함)





## Response

|  name   |          type           | description |
| :-----: | :---------------------: | :---------: |
| status  |           Int           |             |
| success |         Boolean         |             |
| message |         String          |             |
|  data   | 인증게시물 정보 list {} |             |



## Data 설명

|   name    |  type  |            description             |
| :-------: | :----: | :--------------------------------: |
|    id     |  Int   |  certification (인증게시물) 주키   |
|  user_id  |  Int   | 인증게시물 올린 사용자 (user) 주키 |
| user_name | String |    인증게시물 올린 사용자 이름     |
| user_img  | String | 인증게시물 올린 사용자 프로필 사진 |
|   image   | String |          인증게시물 사진           |

user_img, image 없으면 ""으로 통일



### Sample


```js
{
    "status": 200,
    "success": true,
    "message": "해당 날짜 인증 게시물 가져오기 성공",
    "data": [
        {
            "id": 14,
            "user_id": 2,
            "user_name": "정혜인",
            "user_img": "",
            "image": ""
        },
        {
            "id": 15,
            "user_id": 1,
            "user_name": "김지현",
            "user_img": "",
            "image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1617439629519.png"
        }
    ]
}
```

