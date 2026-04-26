## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `GET` |
| **Endpoint** | `/comments` |

#### 설명
- 댓글 가져오기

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
| **id** | 일정 아이디 | ✅ |


### 🔹 Request Body
```json
{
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
    "comments": [
        {
            "id": 1,
            "content": "something blarblar bear",
            "client": {
                        "id": 1,
                        "userName": "First Last", 
                        "email": "email@domain.com"
                      }
        }
    ], 
    "total": 1, 
}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `400` | BadRequest | Request Body 내의 값이 유효하지 않는 경우 |
| `404` | NotFound | 이벤트 고유번호 값이 유효하지 않는 경우 |

-- END OF DOCUMENTATION --