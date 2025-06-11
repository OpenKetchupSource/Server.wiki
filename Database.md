# 📅 Database
## 📑 ERD
### Hashtag
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| name | String | NOT NULL | 해시태그명 - UNIQUE 설정 |
- 일기(Diary)에 달리는 해시태그

---

### DiaryToHashtag
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| diaryId | long | NOT NULL | FK → Diary(id) |
| hashtagId | long | NOT NULL | FK → Hashtag(id) |
- 일기(Diary)와 해시태그(Hashtag)의 다대다 매핑 테이블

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
- 사용자, 또는 AI 친구가 작성하는 일기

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
- 사용자가 직접 작성한 일기(Diary)에 달리는 AI 친구의 코멘트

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
- 사용자 정보

---

### Chat
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| memberId | long | NOT NULL | FK → Member(id) |
| characterId | long | NOT NULL | FK → Character(id) |
- 사용자와 AI 친구의 대화

---

### ChatMessage
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| chatId | long | NOT NULL | FK → Chat(id) |
| role | String | NOT NULL | 역할 |
| content | text | NULL | 메시지 내용 |
- 사용자와 AI 친구의 대화 내용

---

### Character
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | long | NOT NULL | PK |
| name | String | NOT NULL | 캐릭터 이름 |
| personality | TEXT | NOT NULL | 캐릭터 설명 |
- 일기(Diary)에 코멘트(Comment)를 달거나, 대화(Chat)할 수 있는 AI 친구

### ☁️ ERD cloud
[Click!](https://www.erdcloud.com/d/gNW3fDKdHyzK8Pace)

