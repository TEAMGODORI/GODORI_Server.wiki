# 그룹 검색하기

```
    GET /group/?search
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Query

|  name  |  type  | description | required |
| :----: | :----: | :---------: | :------: |
| search | String | 검색 string |    O     |

EX) localhost:3000/group/?search=필라테스





## Response

|  name   |     type     | description |
| :-----: | :----------: | :---------: |
| status  |     Int      |             |
| success |   Boolean    |             |
| message |    String    |             |
|  data   | searchResult |             |



## searchResult 설명

|    name    |  type  |   description    |
| :--------: | :----: | :--------------: |
|     id     |  Int   | 그룹(group) 주키 |
| group_name | String |    그룹 이름     |





### Sample


```js
{
    "status": 200,
    "success": true,
    "message": "그룹 검색 성공",
    "data": [
        {
            "id": 7,
            "group_name": "필라테스"
        },
        {
            "id": 6,
            "group_name": "필라테스 수영"
        },
        {
            "id": 5,
            "group_name": "필라테스 주 3회"
        }
    ]
}
```

