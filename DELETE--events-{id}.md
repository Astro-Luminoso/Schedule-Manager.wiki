## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `DELETE` |
| **Endpoint** | `/events/{id}` |

#### 설명

- 일정 삭제

---

## 2. Request

### 🔹 Headers

**n/a**

### 🔹 Path / Query Parameters

1. Path Variable

| 항목 | 내용 | 필수 |
| :--- | :--- | :--- |
| **id** | 일정고유번호 | ✅ |


### 🔹 Request Body

**n/a**

## 3. Response
#### Success<br />Status Code: `204 No Content`

### 🔹 Headers

**n/a**

### 🔹 Response Body

**n/a**

#### Error

| Status | Description | 설명 |
| :--- | :--- | :--- |
| `404` | Not Found | Request 바디의 값이 하나라도 비어 있는 경우 |
| `401` | Unauthorized | session key가 존재하지 않는 경우 |
| `400` | Bad Request | request body내 데이터가 유효성 검증에 통과하지 않는 경우 |
| `403` | Forbidden | 이벤트 작성자와 session 이용자가 다른 경우 |

-- END OF DOCUMENTATION --
