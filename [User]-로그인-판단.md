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
|  data   | kakao_id |             |



### Sample (로그인 한 적 있지만 가입된 그룹이 없을 때 == 가입 전 그룹탭으로 넘어감), (로그인 한 적 있고, 가입된 그룹이 있을 때 == 가입 후 그룹탭으로 넘어감)


```js
{
    "status": 200,
    "success": true,
    "message": "첫 로그인이 아닙니다",
    "data": 1234567890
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

