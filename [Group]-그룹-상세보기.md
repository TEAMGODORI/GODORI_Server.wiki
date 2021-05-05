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
        "id": 3,
        "group_sport": "러닝",
        "group_name": "2030 러닝크루",
        "group_image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619939829808.png",
        "intro_comment": "일주일에 3번 러닝인증해요!",
        "ex_cycle": 3,
        "ex_intensity": "상",
        "created_at": "2021.05.02~",
        "recruit_num": 5,
        "recruited_num": 5,
        "group_maker": "테스트7",
        "achive_rate": 0
    }
}
```

