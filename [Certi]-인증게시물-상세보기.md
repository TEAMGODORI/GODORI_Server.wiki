# 그룹 상세보기

```
    GET /certi/detail/:userName?certiId
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Path

|  name   | type |                description                | required |
| :-----: | :--: | :---------------------------------------: | :------: |
| certiId | Int  | 인증게시물 상세보기를 할 게시물의 주키 id |    O     |
| userName | Int  | 인증게시물을 보는 사용자 이름 |    O     |

EX) localhost:3000/certi/detail/김지현?certiId=33





## Response

|  name   |          type           | description |
| :-----: | :---------------------: | :---------: |
| status  |           Int           |             |
| success |         Boolean         |             |
| message |         String          |             |
|  data   | 인증게시물 상세 정보 {} |             |



### Sample


```js
{
    "status": 200,
    "success": true,
    "message": "인증 게시물 상세보기 성공",
    "data": {
        "ex_time": "60분",
        "ex_intensity": "중",
        "ex_evalu": "시원하게 땀 흘렸어요 ",
        "ex_comment": "그냥 그냥 그랬음 ",
        "user_id": 1,
        "user_name": "김지현",
        "user_image": null,
        "sports": "헬스,런닝,수영",
        "certi_images": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1617439629519.png"
    }
}
```

