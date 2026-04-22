API DOC TEMPLATE

## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `POST` |
| **Endpoint** | `/events` |

#### 설명
- 신규 일정 등록

---

## 2. Request

### 🔹 Headers
| Key | Value | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `Content-Type` | `application/json` | ✅ | 데이터 타입 |

### 🔹 Path / Query Parameters

1. Query Parameters

| 항목 | 내용 | 필수 |
| :--- | :--- | :--- |
| **author** | 작성자 이름 |   |


### 🔹 Request Body
```json
{
    "title": "Event Title", 
    "description": "Event Description", 
    "author": "Name of Author", 
    "password": "password"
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
    "title": "Event Title", 
    "description": "Event Description", 
    "author": "Name of Author", 
}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `403` | Forbidden | Request 바디의 값이 하나라도 비어 있는 경우 |

-- END OF DOCUMENTATION --
