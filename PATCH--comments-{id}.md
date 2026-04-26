## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `PATCH` |
| **Endpoint** | `/comments/{id}` |

#### 설명
- 특정 댓글 수정

---

## 2. Request

### 🔹 Headers
| Key | Value | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `Content-Type` | `application/json` | ✅ | 데이터 타입 |

### 🔹 Path / Query Parameters

1. Path Variable

| 항목 | 내용 | 필수 |
| :--- | :--- | :--- |
| **id** | 댓글 고유번호 | ✅ |


### 🔹 Request Body
```json
{
    "content": "bla bla bla..."
}, 

```
## 3. Response
#### Success<br />Status Code: `200 OK`

### 🔹 Headers

| Key | Value | 설명 |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | 데이터 타입 |

### 🔹 Response Body
```json
{
    "id": 1,
    "content": "bla bla bla...",
    "client": 1
}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `400` | Forbidden | Request 바디의 값이 유효하지 않는 경우 |
| `404` | NotFound | 유효한 댓글 고유변호가 아닌경우 |
| `403` | Forbidden | 댓글 주인 고유번호와 세션 고유번호가 다를 경우 |
| `401` | Unauthorized | 세션 정보 없음 혹은 유효하지 않음 |

-- END OF DOCUMENTATION --