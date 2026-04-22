## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `PUT` |
| **Endpoint** | `/users/{id}` |

#### 설명

- 유저 정보 일괄 변경 - 변경되지 아니한 정보들은 이전 정보를 request body에 포함해야함
- 단 newPassword의 경우 nullable임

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
| **id** | 사용자 id | ✅ |


### 🔹 Request Body
```json
{
    "userName": "user name min size 4", 
    "email": "user@domain.com", 
    "oldPassword": "user current password", 
    "newPassword": "user new password min size 8 or null"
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
    "title": "Event Title", 
    "description": "Event Description", 
    "author": "Name of Author", 
}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `403` | Forbidden | Request 바디의 값이 하나라도 비어 있는 경우 |
| `403` | Forbidden | Request 바디의 값이 하나라도 비어 있는 경우 |
| `403` | Forbidden | Request 바디의 값이 하나라도 비어 있는 경우 |

-- END OF DOCUMENTATION --
