| 메소드 | 경로 | 짧은설명 |
| --- | --- | --- |
| PATCH | /api/timetable/events | 동방 예약 변경 (달력 UI의 드래그를 이용한 변경) |

---

요청 헤더

```http
PATCH /api/timetable/events HTTP/1.1
Content-Type: application/json
```

---

요청 바디

```json
{
    "id": "예약의 MongoDB ObjectId",
    "date": "변경할 날짜(YYYY-MM-DD)",
    "startTime": "변경할 시작 시간(HH:mm)",
    "endTime": "변경할 종료 시간(HH:mm)"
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
    "message": "예약을 실패했습니다."
}
```

---

- PATCH 메서드 이외의 메서드로 요청 시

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