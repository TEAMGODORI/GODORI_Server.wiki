# 그룹 가입하기

```
    POST /group/join/:userName?groupId 
```

ex) localhost:3000/group/join/김지현?groupId=7

## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Params

|   name   |  type  |            description             | required |
| :------: | :----: | :--------------------------------: | :------: |
| userName | String | 가입하고자 하는 user 이름 (김지현) |    O     |



## Request Query

|  name   | type |        description         | required |
| :-----: | :--: | :------------------------: | :------: |
| groupId | Int  | 가입하고자 하는 group 주키 |    O     |





## Response

|  name   |  type   | description |
| :-----: | :-----: | :---------: |
| status  |   Int   |             |
| success | Boolean |             |
| message | String  |             |

### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "그룹 가입하기 성공"
}
```

