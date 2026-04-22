## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `POST` |
| **Endpoint** | `/comments` |

#### 설명

- 신규 댓글 등록

---

## 2. Request

### 🔹 Headers
| Key | Value | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `Content-Type` | `application/json` | ✅ | 데이터 타입 |

### 🔹 Path / Query Parameters

**n/a**

### 🔹 Request Body
```json
{
    "content": "comment content", 
    "eventId": 1, 
}, 

```
## 3. Response
#### Success<br />Status Code: `201 CREATED`

### 🔹 Headers

| Key | Value | 설명 |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | 데이터 타입 |

### 🔹 Response Body
```json
{
    "id": 1,
    "content": "comment content", 
    "eventId": 1,
    "author": {
        "id": 1,
        "userName": "user name",
        "email": "author@email.com",
    }
}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `400` | Bad Request | body 내 값들이 하나 이상 유효하지 않는 경우 |
| `401` | Unauthorised | session이 없는경우 |
| `403` | Forbidden | 현재 session 유저와 Event의 author 유저가 다른 경우 |
| `404` | Not Found | Event 혹은 Client를 찾을 수 없을 때 |



-- END OF DOCUMENTATION --
