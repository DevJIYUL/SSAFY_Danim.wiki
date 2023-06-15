- ***/api/auth/ 요청에 포함되어야하는 headers***
```
headers: {
    ‘Authorization’: ‘Bearer ${token.accessToken}’
}
```

### 사용자 조회
```
GET /api/auth/user?search={search}

Host: localhost
```

### 사용자 프로필 이미지 url 조회
```
GET /api/auth/user/info

Host: localhost
```

### accessToken 재발급
```
POST /api/login/reissuance

Host: localhost

body: {
    ”userUid”: “5L”
}
```