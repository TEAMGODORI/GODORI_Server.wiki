# 그룹 상세보기

```
    GET /group/after/detail/:groupId
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Path

|  name   | type |            description            | required |
| :-----: | :--: | :-------------------------------: | :------: |
| groupId | Int  | 그룹 상세보기를 할 그룹의 주키 id |    O     |

EX) localhost:3000/after/group/detail/6





## Response

|  name   |            type            | description |
| :-----: | :------------------------: | :---------: |
| status  |            Int             |             |
| success |          Boolean           |             |
| message |           String           |             |
|  data   | group_datail, group_member |             |



### Sample


```js
{
    "status": 200,
    "success": true,
    "message": "그룹 상세내용 불러오기 성공",
    "data": {
        "group_detail": {
            "id": 7,
            "group_sport": "필라테스",
            "group_name": "필라테스",
            "intro_comment": "필라테스 하는 사람들 오세요 !",
            "ex_cycle": 3,
            "ex_intensity": "중",
            "created_at": "2021-03-28T07:58:31.000Z",
            "recruit_num": 5,
            "recruited_num": 5,
            "group_maker": "김지현",
            "achive_rate": 59
        },
        "group_member": [
            {
                "id": 1,
                "name": "김지현",
                "profile_img": ""
            },
            {
                "id": 2,
                "name": "정혜인",
                "profile_img": ""
            },
            {
                "id": 3,
                "name": "박진희",
                "profile_img": ""
            },
            {
                "id": 4,
                "name": "오송아",
                "profile_img": ""
            },
            {
                "id": 5,
                "name": "고도리",
                "profile_img": ""
            }
        ]
    }
}
```

