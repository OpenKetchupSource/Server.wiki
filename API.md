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

</details>

---

## 2. AI와 대화하기 + AI 일기 생성

### 🔹 `/api/chat/start?character=앙글이`

| 항목       | 내용                                                                    |
|------------|-------------------------------------------------------------------------|
| Method     | POST                                                                    |
| 설명       | 대화 시작 버튼 → 여기로 POST → 해당 대화 `chatId`와 캐릭터의 첫 멘트 반환 |

---

### 🔹 `/api/chat/{chatId}/reply?character=앙글이`

| 항목       | 내용                                                                      |
|------------|---------------------------------------------------------------------------|
| Method     | POST                                                                      |
| 설명       | 위에서 받은 `chatId`를 넣어 사용자의 응답을 요청으로 보냄                  |

---

### 🔹 `/api/chat/{chatId}`

| 항목       | 내용                                       |
|------------|--------------------------------------------|
| Method     | GET                                        |
| 설명       | 해당 `chatId`의 전체 대화 내용을 보여줌     |

---

### 🔹 `/api/diary/generate`

| 항목       | 내용                                           |
|------------|------------------------------------------------|
| Method     | POST                                           |
| 설명       | 대화 내용을 보고 AI가 일기를 생성          |