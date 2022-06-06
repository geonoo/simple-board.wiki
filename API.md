
### 명세

| 기능        | Method | URL     | 요청   | 반환                    |
|-----------|------|---------|------|-----------------------|
| 전체 글 목록 조회 | GET  | `/api/post` | -    | List&#60;Post&#62;    |
| 게시글 작성    | POST | `/api/post` | Post | Post                  |
| 게시글 조회    | GET  | `/api/post/{post-id}` | -    | Post                  |
| 게시글 수정    | PUT  | `/api/post/{post-id}` | Post | Post                  |
| 게시글 삭제    | DELETE | `/api/post/{post-id}` | -    | id                    |
| 댓글 목록 조회  | GET  | `/api/comment/{post-id}` | -    | List&#60;Comment&#62; |
| 댓글 작성     | POST | `/api/comment` | Comment | Comment               |
| 댓글 수정     | PUT  | `/api/comment/{comment-id}` | Comment | Comment               |
| 댓글 삭제     | DELETE | `/api/comment/{comment-id}` | -    | id                    |


### 응답 데이터 형식(JSON)

전체 글 목록 조회
```
[
    {
        "createdDate": "2022-06-04T01:09:42.908",
        "id": 21,
        "title": "adad",
        "name": "gg",
        "contents": "aaa"
    },
    {
        "createdDate": "2022-06-03T18:00:03.282",
        "id": 15,
        "title": "제목이지롱~",
        "name": "이름이지롱~",
        "contents": "내용이지롱~"
    }
]
```
댓글 목록 조회
```
[
    {
        "createdDate": "2022-06-04T19:21:00.038",
        "id": 5,
        "comment": "댓글댓글1",
        "postId": 15
    },
    {
        "createdDate": "2022-06-04T19:21:02.051",
        "id": 6,
        "comment": "댓글댓글2",
        "postId": 15
    }
]
```

