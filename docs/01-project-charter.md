
# CAMPUS ATTEND
## Project Charter

**Project ID:** CA-001  
**Version:** 1.0  
**Status:** Initial Draft  
**Date:** November 26, 2026  
**Developer:** Lewis Rafael C. Tuala

---

## 1. Project Overview

Campus Attend is an IoT-based Smart Student-Faculty
Attendance Management System designed to automate
classroom attendance through electronic identification,
schedule verification, and centralized attendance
management.

The project integrates embedded hardware, firmware,
backend development, database management, and
web-based interfaces.

## 2. Problem Statement

Traditional classroom attendance procedures often
require instructors to manually identify students
and record their attendance.

This process consumes instructional time, introduces
opportunities for recording errors, and provides
limited real-time visibility into attendance records.

Campus Attend aims to address these problems through
an integrated automated attendance management system.

## 3. General Objective

To design, develop, and evaluate an integrated
embedded and web-based attendance management system
capable of identifying students, validating classroom
attendance, recording attendance statuses, and
providing attendance analytics.

## 4. Specific Objectives

1. Develop an ESP32-based attendance terminal.
2. Implement RFID-based student identification.
3. Verify student enrollment and classroom schedules.
4. Automatically record valid attendance events.
5. Implement configurable attendance grace periods.
6. Support activity-based attendance.
7. Develop a simulated student schedule portal.
8. Develop a simulated faculty dashboard.
9. Implement attendance reporting and analytics.
10. Evaluate system performance and reliability.

## 5. Project Scope

### 5.1 Included Features

- RFID student identification
- ESP32-based attendance terminal
- Classroom schedule verification
- Attendance classification
- Duplicate attendance prevention
- Student attendance history
- Faculty attendance dashboard
- Activity-based attendance
- Administrator analytics
- Database management
- Offline attendance event storage

### 5.2 Excluded Features

- Direct integration with actual MyMapua
- Direct integration with actual Cardinal Edge
- Production deployment across Mapúa University
- Access to actual university student records
- Commercial-grade identity verification

## 6. Intended Stakeholders

- Students
- Faculty and instructors
- Academic administrators
- IT administrators
- University management

## 7. Technology Stack

### Hardware
- ESP32 Development Board
- MFRC522 RFID Reader
- RFID Cards and Keychains
- 0.96-inch OLED Display
- LEDs and Buzzer

### Firmware
- Arduino C++
- ESP32 Arduino Core

### Backend
- Python
- Flask
- REST API

### Database
- SQLite (initial development)
- PostgreSQL (future deployment)

### Frontend
- HTML
- CSS
- JavaScript

### Development Tools
- Visual Studio Code
- Git
- GitHub

## 8. Development Methodology

The project follows the five-stage systematic
engineering design process:

1. Requirements
2. Product Concept
3. Solution Concept
4. Embodiment Design
5. Detail Design

Each stage will produce documented deliverables
and undergo review before proceeding.

## 9. Initial Success Criteria

The prototype will be considered functionally
successful when it can:

- Identify registered RFID credentials.
- Validate student and classroom schedules.
- Classify attendance correctly.
- Prevent duplicate finalized attendance records.
- Persist attendance records.
- Display attendance results.
- Provide faculty access to attendance records.

Quantitative performance targets will be defined
and verified in the requirements specification
and test documentation.

## 10. Project Limitations

The initial implementation is an educational
engineering prototype.

It will use simulated student information,
class schedules, and university portal interfaces.

RFID UID-based identification is not considered
sufficient authentication for production deployment.

## 11. Project Status

Current Stage: Stage 1 - Requirements Engineering

Next Milestone: Requirements Specification
and System Functional Decomposition.