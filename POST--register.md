## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `POST` |
| **Endpoint** | `/register` |

#### 설명

- 유저 회원가입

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
        "userName": "user name_min_size_4",
        "email": "user.email@domain.com",
        "password": "user_password_min_size_8"
    }, 
```
## 3. Response
#### Success<br />Status Code: `201 Created`

### 🔹 Headers

#### TBA

### 🔹 Response Body

#### TBA

#### Error


| Status | Status Detail | 설명 |
| :--- | :--- | :--- |
| `400` | Bad Request | 입력값 검증 오류, 이메일 중복 |


-- END OF DOCUMENTATION --
