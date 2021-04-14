# 인증게시물 업로드하기

```
    POST /certi/:userName
```
ex) http://15.164.186.213:3000/certi/김지현


## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Body

|     name     |  type  |                    description                     | required |
| :----------: | :----: | :------------------------------------------------: | :------: |
|   ex_time    | String |                    운동한 시간                     |    O     |
| ex_intensity | String |              운동 강도 (ex. 상 중 하)              |    O     |
|   ex_evalu   | String |    운동 코멘트 선택 (ex. 시원하게 땀 흘렸어요)     |    O     |
|  ex_comment  | String | 운동 자유 코멘트 (ex. 아 오늘따라 운동이 잘 됐다!) |    O     |
|  certi_sport  | String | 인증 게시 운동 종목 (ex. 헬스,수영) |    O     |
|    images    |  File  |                   ex 인증 사진 1                   |    O     |
|    images    |  File  |                   ex 인증 사진 2                   |    O     |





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
    "message": "인증 게시물 올리기 성공"
}
```