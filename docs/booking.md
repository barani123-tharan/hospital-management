# First integration · proposed contract

React calls Django. Django reads and writes MySQL. These examples are fixtures for development.

1. GET `/api/v1/slots/?doctor_id=7&date=2027-01-06` returns available slots in hospital time.
2. POST `/api/v1/appointments/` with the signed-in patient's session, CSRF token and body `{"slot_id":42}`.
3. Respond 201 with `{"id":301,"slot_id":42,"status":"booked"}`. Show the booking ID. Reception issues the queue token at check-in.
4. A competing request gets 409 with `{"code":"slot_taken","message":"Choose another time."}`. Refresh slots and keep the selected doctor and date.

Example slot list

```json
[{"id":42,"doctor_id":7,"starts_at":"2027-01-06T10:00:00+05:30"}]
```

BE 2 owns slot locking and the appointment migration. FE 2 owns retry behavior. QA verifies that only one active appointment is saved. Agree on the final schema before integration.