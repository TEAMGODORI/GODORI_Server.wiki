# 운동 잔여횟수 가져오기

```
    GET /group/left/:userName
```

ex) localhost:3000/group/left/김지현

## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Params

|   name   |  type  |            description             | required |
| :------: | :----: | :--------------------------------: | :------: |
| userName | String | 가입하고자 하는 user 이름 (김지현) |    O     |



## Response

|  name   |  type   |      description      |
| :-----: | :-----: | :-------------------: |
| status  |   Int   |                       |
| success | Boolean |                       |
| message | String  |                       |
|  data   |   Int   | 이번주 운동 잔여 횟수 |

### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "잔여 운동횟수 가져오기 성공",
    "data": 3
}
```

