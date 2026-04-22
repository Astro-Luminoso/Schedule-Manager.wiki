## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `PATCH` |
| **Endpoint** | `/events/{id}` |

#### 설명
- 일정 내용 수정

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
| **id** | 일정고유번호 | ✅ |


### 🔹 Request Body
```json
{
    "title": "Event Title_min_size_4", 
    "description": "Event Description", 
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
    "title": "Event Title", 
    "description": "Event Description", 
    "author": "Name of Author", 
    "date": "20260401",
}
```


#### Error

| Status | Description | 설명 |
| :--- | :--- | :--- |
| `404` | Not Found | Request 바디의 값이 하나라도 비어 있는 경우 |
| `401` | Unauthorized | session key가 존재하지 않는 경우 |
| `400` | Bad Request | request body내 데이터가 유효성 검증에 통과하지 않는 경우 |
| `403` | Forbidden | 이벤트 작성자와 session 이용자가 다른 경우 |

-- END OF DOCUMENTATION --
