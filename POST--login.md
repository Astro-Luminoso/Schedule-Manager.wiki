## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `POST` |
| **Endpoint** | `/login` |

#### 설명

- 유저 로그인

---

## 2. Request

### 🔹 Headers
| Key | Value | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `Content-Type` | `application/json` | ✅ | 데이터 타입 |

### 🔹 Path / Query Parameters

#### n/a

### 🔹 Request Body
```json

{
    "email": "user.email@domain.com", 
    "password": "user_password_min_size_8", 
}

```
## 3. Response
#### Success<br />Status Code: `200 OK`

### 🔹 Headers

| Key | Value | 설명 |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | 데이터 타입 |

### 🔹 Response Body

#### TBA

#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `400` | Forbidden | 요청값 유효성 검증 실패 |
| `401` | Unauthorized | 이메일, 비밀번호 불일치 |

-- END OF DOCUMENTATION --
