# 그룹 생성하기

```
    POST /group
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Body

|     name      |  type   |                         description                          | required |
| :-----------: | :-----: | :----------------------------------------------------------: | :------: |
|  group_name   | String  |                          그룹 이름                           |    O     |
|  recruit_num  |   Int   |                        그룹 모집 인원                        |    O     |
|   is_public   | Boolean |              공개된 답변이면 true, 아니면 false              |    O     |
| intro_comment | String  |                           한줄소개                           |    O     |
|   ex_cycle    |   Int   |                          운동 주기                           |    O     |
| ex_intensity  | String  |                  운동 강도 ("상","중","하")                  |    O     |
|  group_sport  | String  |               그룹 운동 취향 [ex) "필라테스"]                |    O     |
|  group_maker  | String  | 그룹을 생성하는 사람의 name ( 생성하자마자 자동가입 시 사용) |    O     |



### Sample


```js
{
    "group_name" : "필라테스 주 3회",
    "recruit_num" : 5,
    "is_public" : true,
    "intro_comment" : "필라테스 초보들 오세요 !",
    "ex_cycle" : 3,
    "ex_intensity" : "하",
    "group_sport" : "필라테스",
    "group_maker" : "김지현"
}
```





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
    "message": "그룹 생성 성공",
    "data": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619939829808.png"
}
```