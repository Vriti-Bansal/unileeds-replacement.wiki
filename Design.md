```mermaid
classDiagram
    class ClassSession {
        sessionId: String
        moduleCode: String
        moduleName: String?
        type: String
        date: LocalDate
        start: LocalTime
        end: LocalTime
        room: String
        building: String
        changed: Boolean
    }
    class CheckIn {
        sessionId: String
        studentId: String
        checkedInAt: LocalDateTime
    }
    class TimetableStore {
        sessions: List~ClassSession~
        all() List~ClassSession~
        find(sessionId) ClassSession?
    }
    class AttendanceStore {
        checkIns: List~CheckIn~
        hasCheckedIn(sessionId, studentId) Boolean
        checkIn(sessionId, studentId, time) CheckInResult
    }
    class CheckInResult {
        <<enumeration>>
        SUCCESS
        ALREADY_CHECKED_IN
        NOT_OPEN
        CLOSED
    }
    TimetableStore "1" --> "*" ClassSession : holds
    AttendanceStore "1" --> "*" CheckIn : holds
    CheckIn "*" --> "1" ClassSession : for
    AttendanceStore ..> CheckInResult : returns
```



## Sequence diagram

```mermaid
sequenceDiagram
    actor Student
    participant Page as Timetable page
    participant Route as Check-in route
    participant Store as AttendanceStore
    participant File as attendance.csv

    Student->>Page: Taps "Check in" on a class
    Page->>Route: Sends check-in form (session id)
    Route->>Store: checkIn(sessionId, studentId, now)
    alt Check-in open and not yet checked in
        Store->>File: Add check-in row
        File-->>Store: Saved
        Store-->>Route: SUCCESS
        Route-->>Page: Show timetable again
        Page-->>Student: "Checked in at 14:03"
    else Already checked in
        Store-->>Route: ALREADY_CHECKED_IN
        Route-->>Page: Show timetable with message
        Page-->>Student: "You've already checked in"
    else Before the class starts or after 11 pm
        Store-->>Route: NOT_OPEN or CLOSED
        Route-->>Page: Show timetable with message
        Page-->>Student: "Check-in isn't open" or "closed at 11 pm"
    end
```