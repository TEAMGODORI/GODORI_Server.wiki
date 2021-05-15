# 그룹 생성하기

```
    POST /user
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Body

|    name     |  type  |           description            | required |
| :---------: | :----: | :------------------------------: | :------: |
|    name     | String |           사용자 이름            |    O     |
|  nickname   | String |          사용자 닉네임           |    O     |
| profile_img | String |       사용자 프로필 이미지       |    O     |
|  kakao_id   |  Int   |          카카오 회원 id          |    O     |
| user_sport  | String | 유저 운동 취향 [ex) "등산,헬스"] |    O     |



### Sample


```js
{
    "name" : "카카오",
    "nickname" : "카톡",
    "profile_img" : "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1613716524480.jpeg",
    "kakao_id" : 1234567890,
    "user_sport" : "등산,헬스"
}
```





## Response

|  name   |  type   | description |
| :-----: | :-----: | :---------: |
| status  |   Int   |             |
| success | Boolean |             |
| message | String  |             |
|  data   | String  | 유저 닉네임 |

### Sample

```javascript
{
    "status": 200,
    "success": true,
    "message": "로그인 성공",
    "data": "카톡"
}
```