### 포스트 조회 (지역검색)
```
GET /api/auth/post/{location}

Host: localhost

```

### 포스트 등록
```
POST /api/auth/post

Host: localhost

body : {
    "timelineid" : 1,
    "post_id" : 1,
    "address" : "${address}",
    "text" : "test",
    "voice_length" : 3.5,
    "nation" : [
        {
        "nation_id" : 1,
        "name" : "대한민국"
        "nation_url" : "${nation_url}"
        }
    ],
    "photo" : [
        {
        "photo_id" : 1,
        "is_live" : false,
        "lat" : 100.1,
        "lng" : 100.2,
        "photo_url" : "${S3-IMAGE}",
        }...
    ]
}
```

### 포스트 삭제
```
DELETE /api/auth/post/{postid}

Host: localhost

```