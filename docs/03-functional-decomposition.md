
# CAMPUS ATTEND
# FUNCTIONAL DECOMPOSITION AND SYSTEM ARCHITECTURE

**Document ID:** CA-FD-001  
**Project ID:** CA-001  
**Version:** 1.0  
**Status:** Initial Design Draft  
**Prepared by:** Lewis Rafael C. Tuala  
**Date:** December 3, 2026

---

# 1. INTRODUCTION

## 1.1 Purpose

This document establishes the functional decomposition
and preliminary system architecture of Campus Attend.

It identifies the major functions, subsystems, interfaces,
and information flows required to implement the
Smart Student-Faculty Attendance Management System.

It serves as the foundation for subsequent system
architecture, hardware design, software design,
and integration activities.

## 1.2 Scope

The functional decomposition covers the following:

1. Student identification.
2. Embedded attendance terminal operation.
3. Attendance processing and classification.
4. Student and classroom schedule management.
5. Backend services and database management.
6. Web application interfaces.
7. Communication and synchronization.

## 1.3 Architectural Approach

Campus Attend will follow a modular architecture
that separates embedded hardware operations,
application processing, data persistence,
and user-facing interfaces.

The system will initially use a centralized
backend service to coordinate attendance
processing and data management.

---

# 2. BLACK BOX MODEL

## 2.1 System Definition

Campus Attend receives student identification
credentials, schedule information, classroom
information, faculty commands, and activity
submission data.

It processes these inputs to determine attendance
eligibility, classify attendance events, maintain
records, and provide information to authorized users.

## 2.2 System Inputs

| Input | Description |
|---|---|
| RFID Credential | Identification credential presented by a student |
| Student Schedule | Registered weekly class schedule |
| Classroom Schedule | Class assigned to a particular room |
| Terminal Identity | Identification of the attendance terminal |
| Current Timestamp | Date and time of an attendance attempt |
| Faculty Commands | Attendance and activity management requests |
| Activity Submission | Student submission information |
| Network Status | Availability of communication services |

## 2.3 System Outputs

| Output | Description |
|---|---|
| Identification Result | Successful or unsuccessful credential recognition |
| Attendance Classification | Present, Late, Absent, or Failed to Submit |
| Schedule Validation Result | Valid or invalid classroom assignment |
| Terminal Notification | Student-facing attendance feedback |
| Attendance Records | Stored attendance transactions |
| Faculty Reports | Attendance summaries and individual records |
| Analytics | Attendance statistics and rankings |
| Device Status | Operational and connectivity information |

## 2.4 Black Box Representation

```mermaid
flowchart TB
    A[RFID Credentials]
    B[Student Schedules]
    C[Room Schedules]
    D[Faculty Commands]
    E[Activity Submissions]

    F[Campus Attend System]

    G[Attendance Results]
    H[Student Notifications]
    I[Faculty Reports]
    J[Attendance Analytics]
    K[Device Status]

    A --> F
    B --> F
    C --> F
    D --> F
    E --> F

    F --> G
    F --> H
    F --> I
    F --> J
    F --> K
```

---

# 3. TRANSPARENT BOX MODEL

## 3.1 Functional Decomposition

Campus Attend is divided into seven major subsystems.

| Subsystem ID | Subsystem Name | Primary Function |
|---|---|---|
| SS-01 | Identification Subsystem | Recognize student RFID credentials |
| SS-02 | Embedded Terminal Subsystem | Operate physical attendance hardware |
| SS-03 | Attendance Processing Subsystem | Validate and classify attendance |
| SS-04 | Schedule Management Subsystem | Manage student and classroom schedules |
| SS-05 | Backend and Database Subsystem | Process requests and maintain records |
| SS-06 | Web Application Subsystem | Provide student, faculty, and admin interfaces |
| SS-07 | Communication and Synchronization Subsystem | Exchange and synchronize system data |

## 3.2 Functional Architecture

```mermaid
flowchart TB
    A[Student RFID Credential]
    B[SS-01 Identification]
    C[SS-02 Embedded Terminal]
    D[SS-07 Communication]
    E[SS-05 Backend and Database]
    F[SS-04 Schedule Management]
    G[SS-03 Attendance Processing]
    H[SS-06 Web Application]

    A --> B
    B --> C
    C <--> D
    D <--> E
    E <--> F
    E <--> G
    H <--> E

    C --> I[OLED / LED / Buzzer]
    H --> J[Student Portal]
    H --> K[Faculty Dashboard]
    H --> L[Admin Dashboard]
```

---

# 4. SUBSYSTEM RESPONSIBILITIES

## 4.1 SS-01: Identification Subsystem

### Purpose

Recognize RFID credentials presented by students
and provide identification data for verification.

### Functions

- Detect RFID credential presentation.
- Read credential identifiers.
- Detect unreadable credentials.
- Forward identification data.
- Handle unsuccessful credential recognition.

### Inputs

- RFID card.
- RFID keychain.

### Outputs

- Credential identifier.
- Credential reading status.

### Proposed Hardware

- RFID reader module from the available RFID kit.
- RFID white card.
- RFID keychain.

### Design Considerations

The exact RFID reader model and communication
interface must be confirmed through physical
inspection before hardware integration.

Credential identifiers shall be treated as
identification references rather than secure
proof of a person's identity.

## 4.2 SS-02: Embedded Terminal Subsystem

### Purpose

Control the physical attendance terminal and
provide feedback to students.

### Functions

- Initialize the embedded controller.
- Control the RFID reader.
- Display attendance notifications.
- Operate visual and audible indicators.
- Communicate with backend services.
- Maintain a temporary offline event queue.

### Inputs

- RFID reader data.
- Backend responses.
- Network connectivity status.

### Outputs

- Attendance request.
- Display notifications.
- LED indicators.
- Buzzer signals.
- Stored offline events.

### Proposed Hardware

- ESP32 Development Board.
- 0.96-inch OLED Display.
- LEDs.
- Active and passive buzzers.
- Breadboard and jumper wires.

### Design Considerations

The embedded terminal shall handle physical
input/output and communication.

Attendance classification and schedule validation
shall remain centralized in the backend.

## 4.3 SS-03: Attendance Processing Subsystem

### Purpose

Determine the validity and classification of
student attendance transactions.

### Functions

- Validate student eligibility.
- Validate the applicable attendance session.
- Determine early, present, and late status.
- Prevent duplicate finalized records.
- Create pending attendance records.
- Finalize activity-based attendance.
- Preserve original check-in timestamps.

### Inputs

- Student identity.
- Class session.
- Attendance timestamp.
- Activity submission status.
- Faculty attendance configuration.

### Outputs

- Attendance classification.
- Attendance transaction.
- Processing result.

### Proposed Implementation

Python backend application.

### Attendance Timing Policy

For a class scheduled to begin at 8:00 AM:

| Time | Expected Behavior |
|---|---|
| Before 7:45 AM | Check-in not yet open |
| 7:45 AM to before 8:00 AM | Early check-in |
| 8:00 AM to 8:10 AM inclusive | Present |
| After 8:10 AM | Late |

The attendance cutoff shall be configurable.

All timestamps shall be processed consistently
using the configured institutional timezone.

### Activity-Based Attendance

When faculty enables activity-based attendance:

1. The student's valid check-in is recorded.
2. The attendance transaction remains pending.
3. The system checks activity submission.
4. The attendance record is finalized according
   to the applicable activity policy.
5. Faculty may resolve eligible unresolved records.

The original check-in timestamp shall be retained.

## 4.4 SS-04: Schedule Management Subsystem

### Purpose

Maintain the schedules needed to validate
student attendance eligibility.

### Functions

- Store student weekly schedules.
- Store classroom schedules.
- Associate students with scheduled classes.
- Associate attendance terminals with classrooms.
- Determine applicable attendance sessions.
- Detect schedule mismatches.

### Inputs

- Student records.
- Student schedules.
- Classroom records.
- Classroom schedules.

### Outputs

- Student schedule information.
- Classroom schedule information.
- Schedule validation result.

### Proposed Implementation

Simulated MyMapua student portal and
backend schedule management services.

### Design Considerations

The prototype shall not depend on direct
integration with actual MyMapua infrastructure.

Schedules will be managed using prototype
accounts and database records.

## 4.5 SS-05: Backend and Database Subsystem

### Purpose

Coordinate system operations and provide
centralized data management.

### Functions

- Authenticate system users.
- Manage application requests.
- Process attendance transactions.
- Retrieve schedule information.
- Store attendance records.
- Manage student and faculty records.
- Manage classroom information.
- Provide data through application interfaces.
- Maintain audit records.

### Proposed Software

- Python.
- Flask.
- SQLite for initial development.

### Primary Data Entities

- Students.
- Faculty.
- Administrators.
- RFID Credentials.
- Classrooms.
- Courses.
- Student Schedules.
- Classroom Schedules.
- Attendance Sessions.
- Attendance Events.
- Attendance Records.
- Activities.
- Activity Submissions.
- Attendance Terminals.

The database structure will be established
during the subsequent database design phase.

## 4.6 SS-06: Web Application Subsystem

### Purpose

Provide user-facing interfaces for students,
faculty, and administrators.

### Student Portal

Functions:

- View personal class schedules.
- View attendance history.
- View attendance classifications.
- View activity submission requirements.

### Faculty Dashboard

Functions:

- View assigned class schedules.
- View student attendance.
- Manage attendance activities.
- Configure activity-based attendance.
- Resolve eligible pending records.
- Generate attendance reports.
- View attendance analytics.

### Administrator Dashboard

Functions:

- Manage student accounts.
- Manage faculty accounts.
- Register RFID credentials.
- Manage classroom information.
- Manage schedules.
- Monitor attendance terminals.

### Proposed Software

- HTML.
- CSS.
- JavaScript.
- Flask integration.

The interfaces will simulate selected MyMapua
and Cardinal Edge workflows without accessing
actual institutional systems.

## 4.7 SS-07: Communication and Synchronization Subsystem

### Purpose

Maintain communication between the embedded
terminal and centralized application services.

### Functions

- Transmit attendance requests.
- Receive attendance processing results.
- Monitor network availability.
- Store accepted offline events.
- Synchronize retained events.
- Prevent duplicate event processing.

### Proposed Communication

- ESP32 Wi-Fi connectivity.
- HTTP-based API.
- JSON-formatted messages.

### Offline Operation

When network communication is unavailable:

1. The terminal retains the attendance event.
2. The event receives a unique identifier.
3. The terminal indicates that synchronization
   is pending.
4. After connectivity is restored, the terminal
   transmits retained events.
5. The backend checks event uniqueness.
6. Successfully processed events are acknowledged.

The terminal shall distinguish locally accepted
events from attendance records finalized by
the central backend.

---

# 5. INPUT-PROCESS-OUTPUT ANALYSIS

| Input | Processing Function | Expected Output |
|---|---|---|
| RFID Credential | Credential Recognition | Credential Identifier |
| Credential Identifier | Student Verification | Student Identity |
| Student Schedule | Schedule Validation | Schedule Result |
| Room Assignment | Classroom Validation | Room Validation Result |
| Current Timestamp | Attendance Classification | Present or Late |
| Activity Submission | Activity Verification | Submission Result |
| Faculty Configuration | Attendance Resolution | Final Classification |
| Network Status | Synchronization Management | Connection Status |
| Attendance Records | Analytics Processing | Attendance Reports |

---

# 6. SYSTEM DATA FLOW

## 6.1 Normal Attendance Transaction

```mermaid
sequenceDiagram
    actor Student
    participant RFID as RFID Reader
    participant ESP as ESP32 Terminal
    participant API as Flask Backend
    participant DB as Database

    Student->>RFID: Present RFID card
    RFID->>ESP: Credential identifier
    ESP->>API: Submit attendance request
    API->>DB: Verify credential and student
    DB-->>API: Student information
    API->>DB: Retrieve schedules and room
    DB-->>API: Schedule information
    API->>API: Validate session and classify
    API->>DB: Save attendance transaction
    DB-->>API: Save confirmation
    API-->>ESP: Attendance result
    ESP-->>Student: Display result
```

## 6.2 Activity-Based Attendance Transaction

```mermaid
sequenceDiagram
    actor Student
    actor Faculty
    participant Portal as Web Application
    participant API as Backend
    participant DB as Database

    Faculty->>Portal: Enable activity attendance
    Portal->>API: Save attendance configuration
    API->>DB: Store activity configuration

    Student->>Portal: Check in using terminal
    API->>DB: Store pending attendance

    Student->>Portal: Submit required activity
    Portal->>API: Submit activity result
    API->>DB: Verify submission
    API->>DB: Finalize attendance
    API-->>Portal: Updated attendance result
    Portal-->>Student: Display finalized status
```

---

# 7. SUBSYSTEM INTERFACES

| Interface ID | Source | Destination | Information Exchanged |
|---|---|---|---|
| IF-001 | RFID Reader | ESP32 | Credential data |
| IF-002 | ESP32 | Backend | Attendance request |
| IF-003 | Backend | ESP32 | Processing result |
| IF-004 | Backend | Database | Data queries and updates |
| IF-005 | Backend | Student Portal | Student schedules and attendance |
| IF-006 | Backend | Faculty Dashboard | Attendance and activity information |
| IF-007 | Backend | Admin Dashboard | Administrative information |
| IF-008 | ESP32 | Local Event Queue | Offline attendance events |

Detailed interface specifications will be
developed during software and hardware design.

---

# 8. PROPOSED TECHNOLOGY ALLOCATION

| System Layer | Proposed Technology |
|---|---|
| Embedded Controller | ESP32 Development Board |
| RFID Identification | Available RFID Reader Module |
| Display | 0.96-inch OLED |
| Notifications | LEDs and Buzzer |
| Embedded Programming | Arduino C++ |
| Wireless Communication | ESP32 Wi-Fi |
| Backend | Python and Flask |
| Database | SQLite initially |
| Frontend | HTML, CSS, JavaScript |
| Version Control | Git and GitHub |
| Documentation | Markdown |

These technologies represent the initial
proposed implementation and may be revised
after technical evaluation.

---

# 9. ENGINEERING CONSTRAINTS AND DESIGN CONSIDERATIONS

## 9.1 Hardware Constraints

- Limited availability of embedded components.
- Electrical compatibility between the ESP32
  and peripheral modules.
- Power supply stability.
- RFID reader operating range.
- Physical terminal enclosure requirements.

## 9.2 Software Constraints

- Limited development resources.
- Need for modular and maintainable software.
- Database consistency.
- Secure user authentication.
- Communication reliability.
- Offline event synchronization.

## 9.3 Security Considerations

RFID UID recognition does not establish
the physical identity of the cardholder.

The system shall not treat RFID recognition
as protection against card cloning or sharing.

Sensitive student information and authentication
credentials shall be protected through appropriate
software access controls.

## 9.4 Integration Considerations

The prototype will use simulated institutional
portals and locally managed schedules.

Direct MyMapua and Cardinal Edge integration
is outside the current development scope.

---

# 10. VERIFICATION PLAN

| Test ID | Subsystem | Verification Objective |
|---|---|---|
| FD-TC-001 | SS-01 | Verify RFID credential recognition |
| FD-TC-002 | SS-02 | Verify OLED and indicator operation |
| FD-TC-003 | SS-03 | Verify attendance classification |
| FD-TC-004 | SS-04 | Verify schedule matching |
| FD-TC-005 | SS-05 | Verify database operations |
| FD-TC-006 | SS-06 | Verify role-based dashboard access |
| FD-TC-007 | SS-07 | Verify communication and synchronization |
| FD-TC-008 | System Integration | Verify end-to-end attendance transaction |

Each test shall include documented procedures,
expected results, actual results, and supporting
evidence.

---

# 11. OPEN DESIGN DECISIONS

The following decisions require further
investigation before detailed implementation:

1. Exact RFID reader model and electrical interface.
2. RFID credential security and identification strategy.
3. Embedded terminal power supply.
4. Backend communication protocol and API structure.
5. Offline event storage capacity.
6. Database schema and relationship design.
7. Attendance session closure policy.
8. Activity submission verification mechanism.
9. Terminal registration and authentication.
10. Deployment and network architecture.

These decisions shall be evaluated and documented
during subsequent design activities.

---

# 12. DOCUMENT STATUS

**Document ID:** CA-FD-001  
**Version:** 1.0  
**Status:** Initial Design Draft

This document establishes the preliminary
functional architecture of Campus Attend.

The identified subsystems, interfaces, and
technology allocations shall guide the next
system design and implementation milestones.

Changes to the architecture shall be documented
and maintained through version control.

**END OF DOCUMENT**
