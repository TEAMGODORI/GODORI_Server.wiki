# 그룹 목록 가져오기

```
    GET /group/before/list
```



## Request Header 

| name | type | description | required |
| :--: | :--: | :---------: | :------: |
|      |      |             |          |

EX) localhost:3000/group/before/list





## Response

|  name   |  type   | description |
| :-----: | :-----: | :---------: |
| status  |   Int   |             |
| success | Boolean |             |
| message | String  |             |
|  data   |   []    |             |



### Sample (데이터 있을 때)


```js
{
    "status": 200,
    "success": true,
    "message": "그룹 목록 불러오기 성공",
    "data": [
        {
            "id": 5,
            "group_sport": "자전거",
            "group_name": "테스트",
            "group_image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619941028235.png",
            "intro_comment": "요가",
            "ex_cycle": 4,
            "ex_intensity": "상",
            "created_at": "2021-05-05T08:55:28.000Z",
            "recruit_num": 15
        },
        {
            "id": 4,
            "group_sport": "러닝",
            "group_name": "2030 러닝크루fn",
            "group_image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619939829808.png",
            "intro_comment": "일주일에 3번 러닝인증해요!",
            "ex_cycle": 3,
            "ex_intensity": "상",
            "created_at": "2021-05-05T05:26:52.000Z",
            "recruit_num": 5
        },
        {
            "id": 3,
            "group_sport": "러닝",
            "group_name": "2030 러닝크루",
            "group_image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619939829808.png",
            "intro_comment": "일주일에 3번 러닝인증해요!",
            "ex_cycle": 3,
            "ex_intensity": "상",
            "created_at": "2021-05-02T08:00:38.000Z",
            "recruit_num": 5
        },
        {
            "id": 2,
            "group_sport": "요가/필테",
            "group_name": "필라테스/요가",
            "group_image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619939737828.png",
            "intro_comment": "주 4회 필라테스 인증해요! 초보환영",
            "ex_cycle": 4,
            "ex_intensity": "중",
            "created_at": "2021-05-02T07:59:17.000Z",
            "recruit_num": 7
        },
        {
            "id": 1,
            "group_sport": "헬스",
            "group_name": "고도리팀 건강하자",
            "group_image": "https://beme-bucket.s3.ap-northeast-2.amazonaws.com/images/origin/1619939886604.png",
            "intro_comment": "고도리들 주3회 운동하기",
            "ex_cycle": 3,
            "ex_intensity": "중",
            "created_at": "2021-05-02T07:53:05.000Z",
            "recruit_num": 4
        }
    ]
}
```
