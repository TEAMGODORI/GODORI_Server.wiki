# 그룹 상세보기

```
    GET /group/detail/:groupId
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Path

|  name   | type |            description            | required |
| :-----: | :--: | :-------------------------------: | :------: |
| groupId | Int  | 그룹 상세보기를 할 그룹의 주키 id |    O     |

EX) localhost:3000/group/detail/6





## Response

|  name   |       type        | description |
| :-----: | :---------------: | :---------: |
| status  |        Int        |             |
| success |      Boolean      |             |
| message |      String       |             |
|  data   | 그룹 상세 정보 {} |             |



### Sample


```js
{
    "status": 200,
    "success": true,
    "message": "그룹 상세내용 불러오기 성공",
    "data": {
        "id": 6,
        "group_sport": "수영",
        "group_name": "필라테스 수영",
        "intro_comment": "필라테스 하는 사람들 오세요 !",
        "ex_cycle": 3,
        "ex_intensity": "중",
        "created_at": "2021-03-28T07:58:09.000Z",
        "recruit_num": 5,
        "recruited_num": 2,
        "group_maker": "정혜인",
        "achive_rate": 54
    }
}
```

