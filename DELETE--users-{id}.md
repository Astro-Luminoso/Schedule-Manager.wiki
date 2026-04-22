## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `DELETE` |
| **Endpoint** | `/users/{id}` |

#### 설명

- 사용자 정보 삭제, SOFT DELETE

---

## 2. Request

### 🔹 Headers

**n/a**

### 🔹 Path / Query Parameters

1. Path Variable

| 항목 | 내용 | 필수 |
| :--- | :--- | :--- |
| **id** | 사용자고유번호 | ✅ |


### 🔹 Request Body

**n/a**

## 3. Response
#### Success<br />Status Code: `200 OK`

### 🔹 Headers

**n/a**

### 🔹 Response Body

**n/a**

#### Error

| Status | Description | 설명 |
| :--- | :--- | :--- |
| `404` | Not Found | Request 바디의 값이 하나라도 비어 있는 경우 |
| `401` | Unauthorized | session key가 존재하지 않는 경우 |
| `403` | Forbidden | 이벤트 작성자와 session 이용자가 다른 경우 |

-- END OF DOCUMENTATION --
