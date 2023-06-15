### 내가 좋아요한 포스트 조회

```
GET /api/auth/like

Host: localhost

body : {
    "user_uid":1,
    "postId":1
}
```

### 포스트 좋아요

```
POST /api/auth/like

Host: localhost

body : {
    "user_uid":1,
}
```