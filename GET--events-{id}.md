## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `GET` |
| **Endpoint** | `/events/{id}` |

#### 설명
- 일정 단건 조회

---

## 2. Request

### 🔹 Headers

**n/a**

### 🔹 Path / Query Parameters

1. Path Variable

| 항목 | 내용 | 필수 |
| :--- | :--- | :--- |
| **id** | 일정 고유번호 | ✅ |


### 🔹 Request Body

**n/a**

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
| `403` | Forbidden | Request 바디의 값이 하나라도 비어 있는 경우 |

-- END OF DOCUMENTATION --
