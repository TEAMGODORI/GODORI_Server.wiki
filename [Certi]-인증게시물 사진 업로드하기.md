# 인증게시물 업로드하기

```
    POST /certi/image/:certiId
```
ex) http://15.164.186.213:3000/certi/image/96


## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |



## Request Body

|     name     |  type  |                    description                     | required |
| :----------: | :----: | :------------------------------------------------: | :------: |
|    image    |  File  |                   인증 사진                   |    O     |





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
    "message": "인증 게시물 사진 올리기 성공"
}
```