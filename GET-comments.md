## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `GET` |
| **Endpoint** | `/comments` |

#### 설명
- 댓글 조회

---

## 2. Request

### 🔹 Headers

**n/a**

### 🔹 Path / Query Parameters

1. Query Parameters

| 항목 | 내용 | 필수 |
| :--- | :--- | :--- |
| **eventId** | 작성자 이름 | ✅ |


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
    "comments": [
        {
            "id": 1,
            "content": "comment contents"
            "client": {
                "userName": "user name"
                "email": "user@email.com"
            }
        },
    ], 
    "total": 1
}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `404` | NotFound | 존재하지 않는 일정 고유번호 |

-- END OF DOCUMENTATION --
