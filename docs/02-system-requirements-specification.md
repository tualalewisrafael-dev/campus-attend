
# CAMPUS ATTEND
# SYSTEM REQUIREMENTS SPECIFICATION (SRS)

**Document ID:** CA-SRS-001  
**Project ID:** CA-001  
**Version:** 1.0  
**Status:** Initial Baseline Draft  
**Prepared by:** Lewis Rafael C. Tuala  
**Date:** December 3, 2026

---

# 1. INTRODUCTION

## 1.1 Purpose

This document defines the functional and non-functional
requirements of Campus Attend, an IoT-based Smart
Student-Faculty Attendance Management System.

It establishes the expected system behavior, performance
criteria, external interfaces, constraints, and verification
methods before detailed system design and implementation.

## 1.2 System Scope

Campus Attend is an educational engineering prototype
that automates classroom attendance using electronic
student identification, classroom schedule validation,
attendance processing, and web-based management.

The system consists of:

- An embedded classroom attendance terminal.
- A student identification mechanism.
- A centralized backend service.
- A database for student, schedule, and attendance records.
- A simulated student portal.
- A faculty attendance management dashboard.
- An administrator dashboard.

## 1.3 Intended Users

| User | Responsibilities |
|---|---|
| Student | Identify themselves and view personal attendance |
| Faculty | Manage classes, activities, and attendance |
| Administrator | Manage users, rooms, schedules, and system records |
| System Operator | Monitor device status and system operation |

## 1.4 Definitions

- RFID: Radio Frequency Identification.
- UID: Unique Identifier associated with an RFID credential.
- IoT: Internet of Things.
- ESP32: Microcontroller platform used in the prototype.
- Attendance Session: A scheduled class occurrence.
- Early Check-in: Attendance recorded before the scheduled start.
- Grace Period: Allowed period after class begins without being late.
- Pending Attendance: A recorded check-in awaiting an activity requirement.
- API: Application Programming Interface.
- SRS: System Requirements Specification.

---

# 2. SYSTEM OVERVIEW

## 2.1 General Description

Campus Attend is intended to reduce manual attendance
procedures and provide a centralized platform for
managing classroom attendance.

A student presents their registered RFID credential
to an attendance terminal.

The system evaluates the credential against the
student's registration, applicable class schedule,
assigned classroom, and attendance session.

If the check-in satisfies the applicable conditions,
the system records the attendance event and determines
the corresponding attendance classification.

Attendance information is made available to authorized
faculty and administrators through the web dashboard.

## 2.2 System Boundaries

The prototype includes:

1. Physical RFID-based identification.
2. Classroom attendance terminals.
3. Student and faculty account management.
4. Simulated student schedules.
5. Simulated classroom schedules.
6. Attendance processing.
7. Activity-based attendance.
8. Attendance reporting and analytics.

Direct integration with actual MyMapua and Cardinal
Edge systems is outside the initial prototype scope.

Their relevant interfaces and workflows will be
simulated using locally developed web applications.

---

# 3. FUNCTIONAL REQUIREMENTS

Functional requirements describe what the system
must accomplish.

## 3.1 Student Identification

### FR-001: RFID Credential Recognition
The system shall recognize RFID credentials presented
to the attendance terminal.

### FR-002: Student Credential Association
The system shall associate each registered RFID
credential with one student account.

### FR-003: Unregistered Credential Handling
The system shall reject unregistered credentials
and display an appropriate error message.

### FR-004: Student Identification Feedback
The system shall display the identification result
to the student after presenting their credential.

Priority: HIGH

## 3.2 Schedule and Classroom Validation

### FR-005: Student Schedule Retrieval
The system shall retrieve the registered student's
class schedule for the applicable attendance date.

### FR-006: Classroom Schedule Retrieval
The system shall retrieve the scheduled class assigned
to the attendance terminal's registered classroom.

### FR-007: Schedule Matching
The system shall verify that the student's scheduled
class corresponds to the class assigned to the
attendance terminal.

### FR-008: Incorrect Classroom Detection
The system shall reject an attendance attempt when
the student's applicable schedule does not match
the classroom's scheduled class.

### FR-009: Early Arrival Detection
The system shall identify attendance attempts made
before the configured early check-in window.

### FR-010: Early Check-in Notification
The system shall inform students when their
attendance check-in window has not yet opened.

Priority: HIGH

## 3.3 Attendance Recording and Classification

### FR-011: Automatic Attendance Recording
The system shall record a valid student check-in
without requiring manual attendance entry by faculty.

### FR-012: Early Check-in Window
The system shall permit attendance check-ins beginning
15 minutes before the scheduled class start time.

### FR-013: Attendance Grace Period
The system shall classify valid check-ins made within
the first 10 minutes after the scheduled class start
time as PRESENT.

### FR-014: Late Attendance Classification
The system shall classify valid check-ins made after
the 10-minute grace period as LATE.

### FR-015: Attendance Timestamp
The system shall record the date and time associated
with every accepted attendance event.

### FR-016: Duplicate Attendance Prevention
The system shall prevent repeated credential scans
from creating multiple finalized attendance records
for the same student and attendance session.

### FR-017: Attendance Result Notification
The system shall communicate the resulting attendance
classification to the student after processing.

### FR-018: Attendance Session Closure
The system shall stop accepting new attendance
check-ins after the configured attendance cutoff.

Priority: HIGH

## 3.4 Activity-Based Attendance

### FR-019: Activity-Based Attendance Configuration
The system shall allow authorized faculty to enable
activity-based attendance for a class session.

### FR-020: Pending Attendance Recording
When activity-based attendance is enabled, the system
shall record a valid student check-in as pending
until the required activity submission is verified.

### FR-021: Activity Submission Verification
The system shall determine whether the student has
submitted the required attendance activity.

### FR-022: Activity-Based Attendance Finalization
The system shall update pending attendance after
the required activity submission is verified.

### FR-023: Failed Activity Submission Classification
The system shall allow faculty to configure the
treatment of students who fail to submit the
required activity.

### FR-024: Faculty Attendance Resolution
The system shall allow authorized faculty to finalize
unresolved activity-based attendance records as
FAILED TO SUBMIT or ABSENT.

### FR-025: Activity Attendance Record
The system shall retain the student's check-in time,
activity submission result, and final attendance
classification.

Priority: HIGH

## 3.5 Faculty Management

### FR-026: Faculty Authentication
The system shall authenticate faculty before
providing access to faculty management functions.

### FR-027: Class Schedule Management
The system shall allow authorized faculty to view
their assigned class schedules.

### FR-028: Attendance Record Viewing
The system shall allow faculty to view attendance
records for their assigned classes.

### FR-029: Attendance Record Management
The system shall allow authorized faculty to resolve
eligible attendance records according to system
attendance policies.

### FR-030: Attendance Activity Management
The system shall allow faculty to create and manage
attendance-related activities.

### FR-031: Attendance Report Generation
The system shall allow faculty to generate attendance
reports for their assigned class sessions.

Priority: HIGH

## 3.6 Administrator Management

### FR-032: Student Account Management
The system shall allow authorized administrators
to register, update, and deactivate student accounts.

### FR-033: RFID Registration Management
The system shall allow authorized administrators
to associate and revoke RFID credentials.

### FR-034: Classroom Management
The system shall allow administrators to register
and manage classroom information.

### FR-035: Schedule Management
The system shall allow administrators to manage
classroom schedules and student schedules.

### FR-036: Attendance Terminal Management
The system shall allow administrators to view
registered attendance terminals and their operational
status.

Priority: MEDIUM

## 3.7 Attendance Analytics

### FR-037: Attendance Summary
The system shall display attendance summaries
including present, late, absent, and failed-to-submit
records.

### FR-038: Student Attendance History
The system shall allow authorized users to retrieve
attendance history according to their access level.

### FR-039: Attendance Ranking
The system shall generate attendance rankings based
on students' attendance performance.

### FR-040: Attendance Performance Comparison
The system shall allow faculty and administrators
to compare attendance performance across selected
students or class sessions.

Priority: MEDIUM

## 3.8 Device and Network Operation

### FR-041: Device Status Monitoring
The system shall communicate the operational status
of registered attendance terminals.

### FR-042: Network Failure Notification
The system shall notify users when the attendance
terminal cannot communicate with the central service.

### FR-043: Offline Attendance Event Storage
The system shall retain accepted attendance events
during temporary network interruptions.

### FR-044: Attendance Synchronization
The system shall synchronize retained attendance
events with the central service after network
connectivity is restored.

### FR-045: Synchronization Duplicate Prevention
The system shall prevent synchronized offline events
from creating duplicate finalized attendance records.

Priority: HIGH

---

# 4. NON-FUNCTIONAL REQUIREMENTS

Non-functional requirements specify measurable
quality attributes and operational constraints.

## 4.1 Performance

### NFR-001: RFID Processing Time
The system shall provide identification feedback
within 2 seconds of a successfully read credential
under normal operating conditions.

### NFR-002: Attendance Processing Time
The system shall complete normal attendance processing
within 3 seconds after successful credential recognition
under normal network conditions.

### NFR-003: Dashboard Loading Time
The dashboard shall display requested attendance
summaries within 3 seconds under the defined test
environment and normal operating conditions.

Priority: HIGH

## 4.2 Reliability

### NFR-004: Duplicate Transaction Reliability
The system shall maintain one finalized attendance
record per student per attendance session despite
repeated credential scans.

### NFR-005: Offline Data Preservation
The system shall preserve accepted offline attendance
events across a temporary network interruption
and device restart.

### NFR-006: Data Consistency
The system shall maintain consistent attendance
classifications between the embedded terminal,
backend, and database.

Priority: HIGH

## 4.3 Security

### NFR-007: Role-Based Access
The system shall restrict management functions
according to the user's assigned role.

### NFR-008: Account Authentication
The system shall require authentication before
granting access to protected faculty and
administrator functions.

### NFR-009: Credential Protection
The system shall not expose sensitive authentication
credentials in user-facing responses or logs.

### NFR-010: Attendance Auditability
The system shall maintain records of attendance
changes made by authorized users.

### NFR-011: Student Data Protection
The system shall restrict student personal and
attendance information to authorized users.

Priority: HIGH

## 4.4 Usability

### NFR-012: Clear User Feedback
The system shall display understandable feedback
for successful, rejected, early, late, and pending
attendance attempts.

### NFR-013: Dashboard Navigation
The system shall provide clearly organized navigation
for student, faculty, and administrator functions.

### NFR-014: Display Readability
The attendance terminal shall present identification
and attendance messages in a readable format.

Priority: MEDIUM

## 4.5 Maintainability

### NFR-015: Modular Software Structure
The software shall organize identification,
attendance processing, schedule validation,
data management, and interface functions into
separate maintainable modules.

### NFR-016: Engineering Documentation
The project shall maintain documented hardware,
firmware, software architecture, interfaces,
and verification procedures.

### NFR-017: Version Control
The project source code and documentation shall
be maintained in a Git-based version-controlled
repository.

Priority: MEDIUM

---

# 5. EXTERNAL INTERFACE REQUIREMENTS

## 5.1 Hardware Interfaces

The attendance terminal shall provide interfaces
for the following external devices:

- RFID reader and credentials.
- Embedded processing unit.
- Student feedback display.
- Visual and audible notification devices.
- Network connectivity.

The exact electrical specifications and pin
assignments will be established in the hardware
design specification.

## 5.2 Software Interfaces

The system shall provide communication interfaces
between:

- Embedded firmware and backend service.
- Backend service and database.
- Student portal and backend service.
- Faculty dashboard and backend service.
- Administrator dashboard and backend service.

## 5.3 User Interfaces

### Student Interface
Students shall be able to view their personal
attendance records and relevant class schedules.

### Faculty Interface
Faculty shall be able to manage attendance,
class sessions, and attendance activities.

### Administrator Interface
Administrators shall be able to manage system
accounts, schedules, rooms, and attendance terminals.

### Embedded Terminal Interface
The terminal shall provide identification feedback,
attendance status, and error notifications.

---

# 6. SYSTEM CONSTRAINTS AND ASSUMPTIONS

## 6.1 Project Constraints

1. The initial prototype will use an ESP32
   development board.
2. RFID identification will use the available
   RFID reader and compatible credentials.
3. Actual MyMapua integration is excluded.
4. Actual Cardinal Edge integration is excluded.
5. Student and faculty records will be simulated.
6. The initial system will be developed and tested
   in a controlled educational environment.
7. Hardware and software costs will be constrained
   by available components and student resources.

## 6.2 Assumptions

1. Every registered student has an associated
   RFID credential.
2. Student schedules are available in the
   prototype database.
3. Each attendance terminal is associated with
   a specific classroom.
4. Class schedules have defined start and end times.
5. Faculty members are authorized to manage
   their assigned class sessions.
6. Network connectivity is available during
   normal online operation.

## 6.3 Security Limitations

RFID UID recognition identifies a registered
credential, not necessarily the individual
physically presenting it.

The prototype shall not claim protection against
credential cloning or unauthorized card sharing.

These limitations will be considered during
security evaluation and future design improvements.

---

# 7. VERIFICATION AND VALIDATION

Each requirement shall be verified using one
or more of the following methods:

- Inspection: Examination of documentation,
  configuration, or physical construction.
- Analysis: Evaluation using calculations or
  technical reasoning.
- Demonstration: Observation of system behavior.
- Test: Execution of controlled test procedures
  with recorded results.

## 7.1 Initial Acceptance Tests

| Test ID | Test Description | Expected Result |
|---|---|---|
| TC-001 | Scan registered RFID card | Correct student identified |
| TC-002 | Scan unregistered card | Access rejected |
| TC-003 | Scan card in correct room | Schedule validated |
| TC-004 | Scan card in wrong room | Attendance rejected |
| TC-005 | Scan 15 minutes before class | Check-in accepted |
| TC-006 | Scan before early window | Early arrival notification |
| TC-007 | Scan within 10-minute grace period | Present |
| TC-008 | Scan after grace period | Late |
| TC-009 | Scan the same card repeatedly | No duplicate finalized record |
| TC-010 | Enable activity-based attendance | Check-in remains pending |
| TC-011 | Submit required activity | Attendance finalized |
| TC-012 | Fail to submit activity | Configured outcome applied |
| TC-013 | Disconnect network temporarily | Accepted events retained |
| TC-014 | Restore network connection | Events synchronized |
| TC-015 | Open faculty dashboard | Authorized attendance data displayed |
| TC-016 | Access protected faculty function as student | Access denied |

## 7.2 Verification Record

Each test shall document:

- Test case identification.
- Requirement identification.
- Test environment.
- Preconditions.
- Test procedure.
- Expected result.
- Actual result.
- Pass/fail status.
- Supporting evidence.

---

# 8. REQUIREMENTS TRACEABILITY MATRIX

The following matrix establishes the relationship
between major requirements and their initial
verification cases.

| Requirement | Verification |
|---|---|
| FR-001 to FR-004 | TC-001, TC-002 |
| FR-005 to FR-010 | TC-003, TC-004, TC-005, TC-006 |
| FR-011 to FR-018 | TC-005 to TC-009 |
| FR-019 to FR-025 | TC-010, TC-011, TC-012 |
| FR-026 to FR-031 | TC-015, TC-016 |
| FR-032 to FR-036 | Administrator functional tests |
| FR-037 to FR-040 | Dashboard and analytics tests |
| FR-041 to FR-045 | TC-013, TC-014 |
| NFR-001 to NFR-003 | Performance measurement tests |
| NFR-004 to NFR-006 | Reliability and recovery tests |
| NFR-007 to NFR-011 | Security tests |
| NFR-012 to NFR-014 | Usability evaluation |
| NFR-015 to NFR-017 | Documentation and repository inspection |

---

# 9. REQUIREMENTS PRIORITY SUMMARY

| Priority | Meaning |
|---|---|
| HIGH | Essential for the core system to operate correctly |
| MEDIUM | Important supporting functionality |
| LOW | Optional enhancement that does not prevent core operation |

The initial release shall prioritize student
identification, schedule validation, attendance
processing, reliable data storage, and access control.

Advanced analytics and additional administrative
functions may be developed after core functionality
has been verified.

---

# 10. APPROVAL AND BASELINE STATUS

**Document:** CA-SRS-001  
**Version:** 1.0  
**Status:** Initial Baseline Draft

Prepared by:

Lewis Rafael C. Tuala

The requirements in this document shall be reviewed
before detailed system architecture and hardware
implementation begin.

Any subsequent requirement modification shall be
documented and version-controlled.

**END OF DOCUMENT**
