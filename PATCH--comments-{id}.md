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
    client: 1
}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `403` | Forbidden | Request 바디의 값이 하나라도 비어 있는 경우 |
| `403` | Forbidden | Request 바디의 값이 하나라도 비어 있는 경우 |

-- END OF DOCUMENTATION --