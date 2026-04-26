## 1. INFO
| 항목 | 내용 |
| :--- | :--- |
| **Method** | `DELETE` |
| **Endpoint** | `/comments/{id}` |

#### 설명
- 댓글 삭제

---

## 2. Request

### 🔹 Headers
| Key | Value | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
||||

### 🔹 Path / Query Parameters

1. Query Parameters

| 항목 | 내용 | 필수 |
| :--- | :--- | :--- |
| **id** | 댓글 고유번호 | ✅ |


### 🔹 Request Body
```json
{
}, 

```
## 3. Response
#### Success<br />Status Code: `204 NO CONTENT`

### 🔹 Headers

| Key | Value | 설명 |
| :--- | :--- | :--- |

### 🔹 Response Body
```json
{
}
```


#### Error


| Status | Description | 설명 |
| :--- | :--- | :--- |
| `401` | Unauthorised | 세션정보에 문제 있을 때 |
| `403` | Forbidden | 댓글 작성자가 아닐 때 |
| `404` | Not Found | 댓글 고유번호가 유효하지 않을 때 |

-- END OF DOCUMENTATION --