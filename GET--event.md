API DOC TEMPLATE

## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `GET` |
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

```
http://{domain_and_port}/events?author="author name"
```

| 항목 | 내용 | 필수 |
| :--- | :--- | :--- |
| **author** | 작성자 이름 |   |


### 🔹 Request Body

**n/a**

## 3. Response

#### Success<br />Status Code: `200 OK`

### 🔹 Headers

| Key | Value | 설명 |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | 데이터 타입 |

### 🔹 Response Body

1. 최소 하나 이상 조회되는 경우
```json
{
    "eventsList": [
        {
            "id": 1,
            "title": "Event Title", 
            "description": "Event Description", 
            "author": "Name of Author", 
            "date": "20260401",
        }, 
    ],

    "totalEvents": 1
}
```
2. 조회할 데이터가 없는 경우

```json
{
    "eventsList": [],
    "totalEvents": 0
}
```

#### Error

**n/a**

-- END OF DOCUMENTATION --
