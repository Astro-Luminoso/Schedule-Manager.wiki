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
    "id": 1, 
    "userName": "user name", 
    "email": "user@domain.com",
    "date": "260422" 

}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `400` | Bad Request | Request 바디의 값이 하나라도 비어 있는 경우 혹은 기존 비밀번호 불일치 |
| `401` | Unauthorized | 세션 키 없음 |
| `403` | Forbidden | 세션 사용자와 대상 id 불일치 |
| `404` | Not Found | 대상 사용자 없음 |

-- END OF DOCUMENTATION --
