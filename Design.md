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