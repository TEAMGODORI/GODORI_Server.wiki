# 유저 취향 수정하기

```
    PUT /mypage/:userName
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Path

|   name   |  type  |    description     | required |
| :------: | :----: | :----------------: | :------: |
| userName | String | 취향 수정할 사용자 |    O     |

EX) localhost:3000/mypage/김지현



## Request Body

|     name     |  type  |      description      | required |
| :----------: | :----: | :-------------------: | :------: |
|   ex_cycle   |  Int   | 운동 주기 (3 4 5 ...) |    O     |
| ex_intensity | String | 운동 강도 (상 중 하)  |    O     |
|    sports    | String |  ex. 헬스,런닝,수영   |    O     |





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
    "message": "운동 취향 수정 성공"
}
```

