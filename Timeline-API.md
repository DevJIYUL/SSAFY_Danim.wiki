### 메인 최신순 조회
```
GET /api/auth/timeline/main/{pageNum} 

Host: localhost
```
### 마이페이지 타임라인 조회
```
GET /api/auth/timeline/mine/{pageNum}

Host: localhost
```
### 다른 유저 타임라인 조회
```
GET /api/auth/timeline/other/{useruid}/{page}

Host: localhost
```

### 타임라인 상세 조회
```
GET /api/auth/timeline/{timelineid}

Host: localhost
```

### 여행시작
```
POST /api/auth/timeline

Host: localhost
```

### 여행 끝
```
PUT /api/auth/timeline/{timelineid}/{title}

Host: localhost
```

### 타임라인 비공개 설정
```
PUT /api/auth/timeline/switch/{timelineid}

Host: localhost
```

### 타임라인 삭제
```
DELETE /api/auth/timeline/{timelineid}

Host: localhost
```