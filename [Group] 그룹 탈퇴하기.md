# 그룹 탈퇴하기

```
    PUT /group/:userName
```

(그룹 탈퇴하면 current_group_id가 0으로 초기화)

## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Path

|   name   |  type  |      description      | required |
| :------: | :----: | :-------------------: | :------: |
| userName | String | 현 그룹 탈퇴할 사용자 |    O     |

EX) localhost:3000/group/김지현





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
    "message": "그룹 탈퇴 성공"
}
```

