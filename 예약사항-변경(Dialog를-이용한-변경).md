| 메소드 | 경로 | 짧은설명 |
| --- | --- | --- |
| PUT | /api/timetable/events | 동방 예약 변경 (Dialog를 이용한 변경) |

---

요청 헤더

```http
PUT /api/timetable/events HTTP/1.1
Content-Type: application/json
```

---

요청 바디

```json
{
    "id": "예약의 MongoDB ObjectId",
    "name": "예약자 이름",
    "detail": "예약 상세 내용",
    "date": "예약 날짜(YYYY-MM-DD)",
    "modifiedStartTime": "변경할 시작 시간(HH:mm)",
    "modifiedEndTime": "변경할 종료 시간(HH:mm)"
}
```

---

- 예약 변경 성공 시

응답 헤더

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

응답 바디

```json
{
    "statusCode": "200",
    "message": "예약이 완료되었습니다."
}
```

---

- 예약 시간이 겹칠 때

응답 헤더

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
```

응답 바디

```json
{
    "statusCode": "409",
    "message": "예약시간이 겹칩니다."
}
```

---

- 서버 오류 발생 시

응답 헤더

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
```

응답 바디

```json
{
    "statusCode": "500",
    "message": "예약 변경을 실패했습니다."
}
```

---

- PUT 메서드 이외의 메서드로 요청 시

응답 헤더

```http
HTTP/1.1 405 Method Not Allowed
Content-Type: application/json
Allow: POST, PUT, PATCH, DELETE
```

응답 바디

```json
{
    "statusCode": "405",
    "message": "Method GET Not Allowed" // 예: GET으로 요청할 경우
}
```
```