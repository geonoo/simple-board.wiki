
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

https://mud-shrine-dbe.notion.site/Spring-1ab42003a8c549b89109b34d1c9af2ef

