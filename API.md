# 📶 API 명세서
## 1. 로그인/회원가입

### 🔹 `/api/oauth/login`

| 항목       | 내용              |
|------------|-------------------|
| Method     | POST              |
| 설명       | 카카오 로그인       |

<details>

#### 요청 예시
- 로컬: [http://localhost:5173/api/oauth/login](http://localhost:5173/api/oauth/login)  
- 배포: [https://soulmate.o-r.kr/api/oauth/login](https://soulmate.o-r.kr/api/oauth/login)

#### 카카오 인가 코드 요청 URL
- [로컬](https://kauth.kakao.com/oauth/authorize?response_type=code&client_id=b57e43877ad662a5a26d85d3b6ff834e&redirect_uri=http://localhost:8080/oauth/kakao/callback)
- [배포](https://kauth.kakao.com/oauth/authorize?response_type=code&client_id=b57e43877ad662a5a26d85d3b6ff834e&redirect_uri=https://soulmate.o-r.kr/oauth/kakao/callback)


#### Request Header
`Content-Type: application/json`

#### Request Body
```json
{
  "code": "[인가코드]"
}
```
- `code`: 카카오에서 발급 받은 인가코드

#### Response_Success
```json
{
  "isSuccess": true,
  "code": "COMMON200",
  "message": "성공입니다.",
  "result": {
    "tokens": {
      "accessToken": "ACCESS_TOKEN_STRING",
      "refreshToken": "REFRESH_TOKEN_STRING"
    }
  }
}
```
- `isSuccess` → 성공 여부
- `code` → 커스텀 상태 코드
- `message` → 요청 결과에 대한 메시지
- `result.tokens.accessToken` → JWT access token
- `result.tokens.refreshToken` → JWT refresh token

#### Respone_Error
```json
{
  "isSuccess": false,
  "code": "KAKAO4002",
  "message": "카카오 인가 코드가 유효하지 않습니다.",
  "result": {
    "error": "invalid_grant",
    "error_description": "authorization code not found for code=...",
    "error_code": "KOE320"
  }
}
```
- `code` → 에러 유형 식별을 위한 커스텀 코드
- `error_description` → 상세 에러 메시지
- `error_code` → 카카오 에러 코드

</details>

---

## 2. AI와 대화하기 + AI 일기 생성

### 🔹 `/api/chat/start?character=앙글이`

| 항목       | 내용                                                                    |
|------------|-------------------------------------------------------------------------|
| Method     | POST                                                                    |
| 설명       | 대화 시작 버튼 → 여기로 POST → 해당 대화 `chatId`와 캐릭터의 첫 멘트 반환 |

<details>

#### 요청 예시
- 로컬: [http://localhost:5173/api/chat/start?character=앙글이](http://localhost:5173/api/chat/start?character=앙글이)  
- 배포: [https://soulmate.o-r.kr/api/chat/start?character=앙글이](https://soulmate.o-r.kr/api/chat/start?character=앙글이)

#### Response_Success
```json
{
    "chatId": 3,
    "role": "assistant",
    "content": "오늘 기분 어땠는데! 오늘도 화가 나는 일 있었냐고?!"
}
```
- `chatId` → 해당 대화의 id (앞으로 대화를 진행할 때 사용하게 됩니다)
- `role` → 현재 말하고 있는게 누구인지
    - `user`: 사용자
    - `assistant`: ai 캐릭터
- `content` → 처음 대화 시작해서 대화창에 들어갔을 때, 캐릭터가 말하는 멘트

</details>

---

### 🔹 `/api/chat/{chatId}/reply?character=앙글이`

| 항목       | 내용                                                                      |
|------------|---------------------------------------------------------------------------|
| Method     | POST                                                                      |
| 설명       | 위에서 받은 `chatId`를 넣어 사용자의 응답을 요청으로 보냄                  |

<details>

#### 요청 예시
- 로컬: [http://localhost:5173/api/chat/3/reply?character=앙글이](http://localhost:5173/api/chat/3/reply?character=앙글이)  
- 배포: [https://soulmate.o-r.kr/api/chat/3/reply?character=앙글이](https://soulmate.o-r.kr/api/chat/3/reply?character=앙글이)

#### Request Body
```json
{
  "role": "user",
  "content": "너무 화가나!!!"
}
```
- `role` → 현재 말하고 있는게 누구인지
    - `user`: 사용자
    - `assistant`: ai 캐릭터
- `content` → 사용자의 입력

#### Respone_Success
```json
{
    "role": "assistant",
    "content": "왜 그래? 무슨 일이야? 나한테 털어놔봐, 내가 같이 화내주지!"
}
```
- `role`: 현재 말하고 있는게 누구인지
    - `user`: 사용자
    - `assistant`: ai 캐릭터
- `content` → ai의 응답

</details>

---

### 🔹 `/api/diary/generate`

| 항목       | 내용                                           |
|------------|------------------------------------------------|
| Method     | POST                                           |
| 설명       | 대화 내용을 보고 AI가 일기를 생성          |

<details>

#### 요청 예시
- 로컬: [http://localhost:5173/api/diary/generate](http://localhost:5173/api/diary/generate)  
- 배포: [https://soulmate.o-r.kr/api/diary/generate](https://soulmate.o-r.kr/api/diary/generate)

#### Request Body
```json
{
  "chatId": 3,
  "character": "앙글이",
  "date": "2025-05-16"
}
```
- `chatId` → 일기를 생성할 대화창의 id
- `character` → 무슨 캐릭터와 대화했는지
    - 앙글이
    - 웅이
    - 티바노
- `data` → 일기 작성 날짜

#### Respone_Success
```json
{
    "diaryId": 38,
    "title": "팀플 고민",
    "content": "오늘은 팀플에서 팀원이 적극적으로 참여하지 않아서 짜증이 났다. 팀원들과 소통하고 협력하는 것이 중요하다고 느꼈고, 팀원들을 독려하고 역할을 분담하는 등의 방법을 고민했다. 또한, 미리 계획을 세우고 목표를 분명히 하는 것이 중요하다는 것을 깨달았다.",
    "hashtag": "팀플고민 #협력 #계획",
    "character": "티바노"
}
```
- `diaryId` → 일기의 고유 ID
- `title` → 일기 제목
- `content` → 일기 내용
- `hashtag` → 해시태그
- `character` → 캐릭터

</details>

---

## 3. 일기 직접 작성하기 + AI 캐릭터 코멘트

### 🔹 `/api/diary/create`

| 항목       | 내용              |
|------------|-------------------|
| Method     | POST              |
| 설명       | 사용자가 일기 직접 작성       |

---

### 🔹 `/api/comment/diary?diaryId={diaryId}`

| 항목       | 내용              |
|------------|-------------------|
| Method     | POST              |
| 설명       | 사용자가 선택한 캐릭터가 다이어리에 코멘트 작성       |

--- 

## 4. 사용자의 일기 전체 조회 + 개별 조회

### 🔹 `/api/diary/get`

| 항목       | 내용              |
|------------|-------------------|
| Method     | GET              |
| 설명       | 사용자가 작성한 전체 일기 목록 조회       |

---

### 🔹 `/api/diary/get/{diaryId}`

| 항목       | 내용              |
|------------|-------------------|
| Method     | GET              |
| 설명       | 사용자가 작성한 일기 개별 조회       |

---

## 5. 일기 수정 및 삭제

### 🔹 `/api/diary/update/{diaryId}`

| 항목       | 내용              |
|------------|-------------------|
| Method     | PUT              |
| 설명       | 사용자가 작성한 일기 수정       |

---

### 🔹 `/api/diary/delete/{diaryId}`

| 항목       | 내용              |
|------------|-------------------|
| Method     | DELETE              |
| 설명       | 사용자가 작성한 일기 삭제       |

## 6. 해시태그 조회

### 🔹 `/api/hashtag/names`

| 항목       | 내용              |
|------------|-------------------|
| Method     | GET              |
| 설명       | 사용자가 생성한 해시태그 조회       |

---

### 🔹 `/api/hashtag/name/{hashtagName}`

| 항목       | 내용              |
|------------|-------------------|
| Method     | GET              |
| 설명       | 해당 해시태그가 달린 자신의 일기 목록 조회       |

---

## 7. 코멘트 즐겨찾기

### 🔹 `/api/comment/bookmark?commentId={commentId}`

| 항목       | 내용              |
|------------|-------------------|
| Method     | POST              |
| 설명       | 코멘트 즐겨찾기 또는 즐겨찾기 취소       |

--- 

### 🔹 `/api/hashtag/bookmark/get?character={characterId}`

| 항목       | 내용              |
|------------|-------------------|
| Method     | GET              |
| 설명       | 캐릭터 별 자신이 즐겨찾기 한 코멘트 목록 조회       |