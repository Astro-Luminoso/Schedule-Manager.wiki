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

#n/a

### 🔹 Request Body
```json
{
    "title": "Event Title", 
    "description": "Event Description", 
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
    "id": 1
    "title": "Event Title", 
    "description": "Event Description", 
    "date": "260422",
    "authorName": "author name" 
}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `401` | Unauthorized | Session key가 없는경우 |
| `400` | Unauthorized | request body 내 값이 유효하지 않는 경우 |

-- END OF DOCUMENTATION --
