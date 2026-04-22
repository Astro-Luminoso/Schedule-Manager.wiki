## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `GET` |
| **Endpoint** | `/events/{id}` |

#### 설명

- 특정 유저 조회

---

## 2. Request

### 🔹 Headers

**n/a**

### 🔹 Path / Query Parameters

1. Path Variable

| 항목 | 내용 |
| :--- | :--- |
| **id** | 유저 id |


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
    "userName": "user name", 
    "email": "user@domain.com",
    "date": "260422" 

}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `404` | Not Found | 유효한 사용자 id가 아님 |

-- END OF DOCUMENTATION --
