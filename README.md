# HOSPITAL MANAGEMENT AND APPOINTMENT BOOKING SYSTEM

## Project Overview

The **Hospital Management and Appointment Booking System** is a web-based application designed to simplify hospital operations and improve communication between patients, doctors, and hospital administrators.

The system allows patients to register, book doctor appointments, view their medical reports, and receive prescriptions digitally. Doctors can manage their profiles, schedules, appointments, and patient medical records.

An important feature of this application is the automatic sharing of patient reports, prescriptions, and medication details through WhatsApp and email, making medical information easier to access.

The main goal is to reduce manual hospital work, avoid appointment scheduling conflicts, improve patient experience, and provide faster access to medical information.

---

## 1. Project Details

| Details | Information |
|---|---|
| Project Name | Hospital Management and Appointment Booking System |
| Project Type | Web-Based Application |
| Department | Computer Science and Engineering |
| Institution | SIMATS Engineering |
| University | Saveetha Institute of Medical and Technical Sciences |
| Academic Year | 2026 |

## 2. Developed By

**K. Nikhil (192525307)**

Department of Computer Science and Engineering

SIMATS Engineering  
Saveetha Institute of Medical and Technical Sciences  
Chennai – 602105

**Academic Year: 2026**

---

## 3. Problem Statement

Hospitals and clinics often face difficulties managing patient appointments, doctor schedules, prescriptions, and medical reports through manual processes.

Patients may experience long waiting times, appointment confusion, and delays in receiving prescriptions or medical reports.

Doctors and hospital staff also spend considerable time managing patient records and appointment schedules.

This project provides a centralized digital platform to automate these activities and improve communication between patients, doctors, and hospital staff.

## 4. Project Objectives

- Develop an online patient registration system.
- Allow patients to book doctor appointments.
- Manage doctor profiles and specializations.
- Maintain doctor availability and schedules.
- Prevent duplicate appointment bookings.
- Allow doctors to generate digital prescriptions.
- Maintain patient medical reports and medication history.
- Share prescriptions and reports through WhatsApp and email.
- Send automatic appointment reminders through SMS and email.
- Provide a centralized hospital management dashboard.

## 5. Main Features

### 5.1 Patient Registration and Appointment Booking

- Patient registration and secure login.
- Maintain personal and contact information.
- Search doctors by department and specialization.
- View available appointment slots.
- Book, reschedule, and cancel appointments.
- View appointment history and status.
- Receive appointment confirmation and reminders.

### 5.2 Doctor Management and Scheduling

- Add, update, and delete doctor profiles.
- Maintain doctor names, departments, and specializations.
- Manage doctor availability.
- Create and update appointment schedules.
- View daily and upcoming appointments.
- Access assigned patient information.

### 5.3 Digital Prescription Management

- Doctors can create digital prescriptions.
- Add prescribed medicines and dosage instructions.
- Include frequency and duration of medication.
- Add diagnosis and treatment instructions.
- Generate downloadable prescription reports in PDF format.
- Share prescriptions directly through WhatsApp and email.

### 5.4 Patient Medical Reports

Patients can access their medical information through their personal dashboard.

Features include:
- View previous consultation reports.
- Access prescriptions provided by doctors.
- View medication names and dosage instructions.
- Check diagnosis and treatment details.
- Download medical reports in PDF format.
- Receive medical reports through WhatsApp and email.

### 5.5 WhatsApp and Email Integration

The system provides digital communication between hospitals and patients.

**WhatsApp Features**
- Share digital prescriptions.
- Send patient medical reports.
- Share appointment confirmations.
- Send appointment reminders.
- Provide medication instructions.

**Email Features**
- Appointment confirmation emails.
- Appointment reminder emails.
- Digital prescription delivery.
- Patient report delivery.
- Appointment cancellation notifications.

WhatsApp Business Platform or an approved messaging integration can be used for automated WhatsApp notifications. Email can be implemented using an SMTP service.

### 5.6 Automated SMS Notifications

- Appointment booking confirmation.
- Appointment reminder before consultation.
- Appointment rescheduling notification.
- Appointment cancellation notification.

SMS integration can be implemented using a supported SMS gateway.

---

## 6. User Roles

| User | Responsibilities |
|---|---|
| Admin | Manage doctors, patients, departments, schedules, and hospital activities |
| Doctor | Manage appointments, view patient records, create prescriptions, and upload reports |
| Patient | Register, book appointments, view prescriptions, and download reports |

## 7. System Architecture

The application follows a three-tier architecture.

**1. Frontend Layer**

HTML, CSS, and JavaScript provide a responsive interface for patients, doctors, and administrators.

**2. Backend Layer**

Java handles authentication, appointment booking, doctor scheduling, prescription generation, and notification processing.

**3. Database Layer**

MySQL stores patient records, doctor information, appointments, prescriptions, medical reports, and notification details.

**External Integrations**

- WhatsApp Business Platform – prescription and report sharing.
- Email SMTP Service – appointment and report emails.
- SMS Gateway – appointment reminders.

## 8. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | User interface design |
| JavaScript | Frontend interactions |
| Java | Backend application logic |
| MySQL | Database management |
| JDBC | Java database connectivity |
| Java Servlets / JSP | Backend web application |
| WhatsApp Business API | WhatsApp communication |
| SMTP | Email notifications |
| SMS Gateway | SMS reminders |
| Visual Studio Code / IntelliJ IDEA | Development environment |

## 9. Suggested Project Folder Structure

```text
Hospital-Management-System/
│
├── README.md
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── patient.html
│   ├── doctor.html
│   ├── admin.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
│
├── backend/
│   ├── authentication/
│   ├── patient/
│   ├── doctor/
│   ├── appointment/
│   ├── prescription/
│   ├── reports/
│   └── notifications/
│
├── database/
│   └── hospital.sql
│
├── integrations/
│   ├── whatsapp/
│   ├── email/
│   └── sms/
│
├── reports/
│   └── generated-prescriptions/
│
├── screenshots/
│
└── documentation/
    └── project-report.pdf
```

*This is a suggested folder structure. Modify it according to the actual implementation.*

## 10. Database Design

The MySQL database can contain the following tables:

| Table Name | Purpose |
|---|---|
| Users | Login and authentication information |
| Patients | Patient personal details |
| Doctors | Doctor profiles and specialization |
| Departments | Hospital department information |
| Appointments | Appointment booking and scheduling |
| Prescriptions | Doctor prescriptions |
| Medicines | Prescribed medicine details |
| Medical_Reports | Patient medical reports |
| Notifications | Email, SMS, and WhatsApp notification records |

## 11. Application Workflow

1. Patient creates an account and logs in.
2. Patient searches for a doctor by department or specialization.
3. Patient selects an available date and time.
4. System confirms the appointment.
5. Patient receives an appointment confirmation through email or SMS.
6. Doctor views the scheduled appointments.
7. Doctor examines the patient and creates a digital prescription.
8. Doctor uploads or generates the medical report.
9. Patient receives the prescription and report through WhatsApp or email.
10. Patient can log in anytime to view or download previous medical records.

## 12. Installation and Execution

### Requirements

- Java JDK
- MySQL Server
- Visual Studio Code or IntelliJ IDEA
- Apache Tomcat (if using JSP/Servlets)
- Required API credentials for WhatsApp, email, and SMS integrations

### Execution Steps

1. Download or clone the project.
2. Open the project in Visual Studio Code or IntelliJ IDEA.
3. Install the required Java dependencies.
4. Start MySQL Server.
5. Create a database named `hospital_management`.
6. Import the `hospital.sql` database file.
7. Configure the MySQL connection.
8. Configure the notification service credentials.
9. Start the Java backend application.
10. Open the application in a browser.

**Security Note:** Never upload database passwords, API keys, patient information, or messaging credentials to a public GitHub repository.

## 13. Security and Privacy

- Secure patient and doctor login.
- Role-based access control.
- Password hashing.
- Protected medical records.
- Authorized prescription access.
- Secure communication channels.
- Patient consent before sharing medical information through WhatsApp or email.
- Audit logs for sensitive medical record access.

## 14. Advantages

- Reduces hospital paperwork.
- Simplifies appointment booking.
- Saves time for doctors and patients.
- Prevents appointment scheduling conflicts.
- Provides digital prescriptions.
- Makes patient reports easily accessible.
- Improves communication through WhatsApp and email.
- Reduces manual notification work.
- Maintains centralized medical records.

## 15. Future Enhancements

- Android and iOS mobile applications.
- Online consultation and video calling.
- Online payment integration.
- AI-based appointment recommendations.
- AI-assisted medical report summarization with doctor review.
- Electronic health record integration.
- Pharmacy and laboratory management.
- Automated medicine refill reminders.
- Multi-hospital support.
- Cloud-based medical record storage.

## 16. Expected Project Outcome

The Hospital Management and Appointment Booking System aims to provide a simple, reliable, and efficient digital solution for managing hospital appointments and patient information.

By integrating doctor scheduling, patient registration, digital prescriptions, medical reports, and automated notifications, the application improves hospital workflow and makes important medical information more accessible to patients.

---

## Developed By

**K. Nikhil (192525307)**

Department of Computer Science and Engineering  
SIMATS Engineering  
Saveetha Institute of Medical and Technical Sciences  
Chennai – 602105

**Academic Year: 2026**
