## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `GET` |
| **Endpoint** | `/users` |

#### 설명

- 유저 조회

---

## 2. Request

### 🔹 Headers

**n/a**

### 🔹 Path / Query Parameters

**n/a**

### 🔹 Request Body

**n/a**

## 3. Response
#### Success<br />Status Code: `200 OK`

### 🔹 Headers

| Key | Value | 설명 |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | 데이터 타입 |

### 🔹 Response Body

1. If any data found
```json
{
    "clientsList": [
        {
            "id": 1,
            "userName": "user name min size 4"
            "email": "user@domain.com", 
            "date": "250421", 
        },
        {
            "id": 2,
            "userName": "user name2 min size 4"
            "email": "user2@domain.com", 
            "date": "250421", 
        }
    ],
    "total": 2
}

```

2. If none found

```json
{
    "clientList": [],
    "total": 0
}

```

#### Error

**n/a**

-- END OF DOCUMENTATION --
