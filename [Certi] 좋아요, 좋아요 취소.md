# 좋아요, 좋아요 취소

```
    PUT /certi/like/:userName?certiId
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Path

|   name   |  type  |     description      | required |
| :------: | :----: | :------------------: | :------: |
| userName | String | 좋아요를 누른 사용자 |    O     |



## Request Query

|  name   | type |         description          | required |
| :-----: | :--: | :--------------------------: | :------: |
| certiId | Int  | 좋아요 할 인증게시물 주키 id |    O     |

EX) localhost:3000/certi/like/김지현?certiId=15





## Response

|  name   |  type   | description |
| :-----: | :-----: | :---------: |
| status  |   Int   |             |
| success | Boolean |             |
| message | String  |             |



### Sample


```js
{
    "status": 200,
    "success": true,
    "message": "좋아요 취소 성공"
}
```

