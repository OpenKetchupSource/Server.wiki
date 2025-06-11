# 📅 Database
## 📑 ERD
### Hashtag
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| name | String | NOT NULL | 해시태그명 - UNIQUE 설정 |

---

### DiaryToHashtag
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| diaryId | long | NOT NULL | FK → Diary(id) |
| hashtagId | long | NOT NULL | FK → Hashtag(id) |

---

### Diary
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| memberId | long | NOT NULL | FK → Member(id) |
| date | datetime(6) | NOT NULL | 날짜 |
| title | varchar(50) | NOT NULL | 제목 |
| context | TEXT | NOT NULL | 내용 |
| created_at | datetime(6) | NOT NULL | 생성일 |
| updated_at | datetime(6) | NOT NULL | 수정일 |

---

### Comment
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| characterId | long | NOT NULL | FK → Character(id) |
| diaryId | long | NOT NULL | FK → Diary(id) |
| context | TEXT | NOT NULL | 댓글 내용 |
| isStored | int | NOT NULL | 지정되었으면 1, 아니면 0 |
| created_at | datetime(6) | NOT NULL | 생성일 |
| updated_at | datetime(6) | NOT NULL | 수정일 |

---

### Member
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| name | String | NOT NULL | 이름 |
| email | String | NULL | 이메일 |
| sub | long | NULL | kakao 사용자 id |
| created_at | datetime(6) | NULL | 생성일 |
| updated_at | datetime(6) | NULL | 수정일 |

---

### Chat
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| memberId | long | NOT NULL | FK → Member(id) |
| characterId | long | NOT NULL | FK → Character(id) |

---

### ChatMessage
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| chatId | long | NOT NULL | FK → Chat(id) |
| role | String | NOT NULL | 역할 |
| content | text | NULL | 메시지 내용 |

---

### Character
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| name | String | NOT NULL | 캐릭터 이름 |
| personality | TEXT | NOT NULL | 캐릭터 설명 |

### ☁️ ERD cloud
[Click!](https://www.erdcloud.com/d/gNW3fDKdHyzK8Pace)

