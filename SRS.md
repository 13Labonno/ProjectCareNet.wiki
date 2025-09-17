# Software Requirement Specification for
## Child & Women Care Management System (v1.0)

**Course Code:** ICE-4102  
**Course Title:** Software Testing and Maintenance Lab  

**Submitted By:**  
- Ameer Sohail Aurnab (2254901011)  
- Sunehra Tabassum (2254901047)  
- Rabeya Islam Rima (2254901055)  
- Nasrat Jahan (2254901061)  
- Mst. Labonno Rahman Oishy (2254901107)  

**Submitted To:**  
- Dr. Md. Musfique Anwar, Professor, CSE, JU  
- Md. Sazzadul Islam Prottasha, Lecturer, ICT, BUP  

**Information and Communication Engineering**  
**Bangladesh University of Professionals**  
**Dhaka, Bangladesh**  
**16 September 2025**

## Contents  

1. Revision History  
2. Introduction  
   1.1 Purpose  
   1.2 Intended Audience  
   1.3 Intended Use  
       - System Administrators  
       - Developers  
       - Project Managers  
       - Women & Children (End Beneficiaries / Indirect Users)  
       - Testers / QA Team  
       - NGO Administrators (Field Workers)  
       - Documentation Writers / Trainers  
   1.4 Product Scope  
   1.5 Risk Definitions  
3. Overall Description  
   2.1 User Classes and Characteristics  
   2.2 User Needs  
   2.3 Operating Environment  
   2.4 Constraints  
   2.5 Assumptions and Dependencies  

# Revision History

| Revision | Date         | Description of Change                         | Author                                |
|----------|-------------|-----------------------------------------------|--------------------------------------|
| 1.0      | 10 Sept 2025 | Initial Draft                                 | Ameer, Labonno                        |
| 1.1      | 12 Sept 2025 | Added Chapter 2 content                       | Sunehra Tabassum                      |
| 1.2      | 14 Sept 2025 | Updated Chapter 3 functional requirements    | Rabeya Islam Rima                      |
| 1.3      | 16 Sept 2025 | Final review                                  | Nasrat, Aurnab, Rima, Sunehra, Labonno |
                                                     

# Chapter 1: Introduction

## 1.1 Purpose
The purpose of the **CARENET: Child & Women Care Management System (v1.0)** is to provide a comprehensive digital platform that monitors and safeguards the health, rights, and overall welfare of children and women across Bangladesh. Managed through district-level NGOs, the system enables structured and localized support for communities.  

- **For children:** CareNet tracks vaccinations, monitors educational progress, supervises nutrition and food intake, detects health issues, and ensures timely treatment.  
- **For women:** The platform promotes safety, works to prevent early marriage, harassment, domestic violence, and dowry practices, and ensures access to education and healthcare services.  

By integrating these functionalities, CareNet empowers NGOs to make informed decisions and implement interventions that improve the well-being and protection of children and women nationwide.

## 1.2 Intended Audience
This document is intended for multiple stakeholders involved in the design, development, deployment, and use of the CareNet System:

1. **System Administrators:** Manage user accounts, system operations, and maintain data security.  
2. **Developers:** Understand functional and non-functional requirements for implementation.  
3. **Project Managers:** Plan resources, allocate tasks, schedule milestones, and align with project goals.  
4. **Testers / QA Team:** Design, execute, and validate test cases for system reliability.  
5. **NGO Administrators (End Users):** Understand workflows and support children’s and women’s welfare effectively.  
6. **Indirect Users / Beneficiaries:** Children & women whose welfare is supported.  
7. **Documentation Writers / Trainers:** Prepare user manuals and training resources.

## 1.3 Intended Use
The CareNet System serves as a centralized platform for monitoring, managing, and improving the health, education, and welfare of children and women. It streamlines NGO operations, supports government policies, and ensures timely interventions.

### 1.3.1 System Administrators
1. Manage user accounts, roles, and permissions.  
2. Ensure data security and compliance.  
3. Monitor performance, backup data, and handle technical issues.

### 1.3.2 Developers
1. Implement modules using PHP, MySQL, HTML, CSS, and JavaScript.  
2. Create modules for child health, women safety, fund management, and reporting.  
3. Integrate external databases for cross-verification.

### 1.3.3 Project Managers
1. Plan timelines, allocate resources, and monitor progress.  
2. Ensure stakeholder needs are met.  
3. Oversee risk management and alignment with welfare goals.

### 1.3.4 Women & Children (End Beneficiaries / Indirect Users)
1. Primary recipients of system benefits.  
2. Children gain healthcare and education opportunities.  
3. Women receive safety, healthcare, and empowerment resources.

### 1.3.5 Testers / QA Team
1. Verify module functionality.  
2. Conduct usability testing for NGO staff.  
3. Perform security, performance, and reliability tests.

### 1.3.6 NGO Administrators (End Users / Field Workers)
1. Record and update child vaccination, nutrition, education, and shelter information.  
2. Track women’s health, education, safety, and welfare cases.  
3. Generate real-time reports and analytics.  
4. Respond to alerts and emergency notifications.

### 1.3.7 Documentation Writers / Trainers
1. Prepare manuals, quick guides, and training materials.  
2. Support onboarding with step-by-step instructions.  
3. Facilitate workshops to improve digital literacy.

## 1.4 Product Scope

### 1.4.1 Purpose
The system centralizes NGO, administrator, and government supervisor operations for monitoring and improving child and women welfare. It ensures timely interventions and transparency.

### 1.4.2 Benefits and Objectives
1. **Child Welfare:** Monitor vaccinations, nutrition, education, and shelter.  
2. **Women’s Safety & Empowerment:** Track harassment, domestic violence, early marriage, and dowry.  
3. **Centralized Data Management:** Unified digital platform.  
4. **Real-Time Alerts:** Instant updates on emergencies and schedules.  
5. **Efficient Fund Management:** Track donations and resource allocation.  
6. **Analytics & Reporting:** Generate progress reports and insights.

### 1.4.3 Alignment with National & Global Goals
Supports Bangladesh’s child protection, women empowerment, and welfare strategies and global SDGs:

- **SDG 3:** Ensure healthy lives.  
- **SDG 4:** Inclusive and equitable education.  
- **SDG 5:** Gender equality.  
- **SDG 10:** Reduce inequalities.

### 1.4.4 Relation to NGO and Government Strategies
1. **Digital Transformation:** Encourage technology adoption.  
2. **Community Engagement:** Strengthen trust between NGOs and communities.  
3. **Scalability:** Expand from district-level to national coverage.  
4. **Policy Support:** Provide actionable insights for decision-making.

## 1.5 Risk Definitions

### 1.5.1 Data Security Risk
Sensitive data on children’s health and women’s safety requires strong access control, encryption, HTTPS, audits, and role-based access.

### 1.5.2 System Downtime
Server outages, network failures, or bugs may disrupt operations. Mitigation includes backups, redundancy, monitoring, and scheduled maintenance.

### 1.5.3 User Adoption Risk
Low adoption by NGO staff may reduce effectiveness. Mitigation: training sessions, manuals, guides, on-site support, and feedback mechanisms.

### 1.5.4 Data Accuracy Risk
Incorrect or incomplete data undermines reliability. Mitigation: validation checks, mandatory fields, audit trails, and periodic reviews.

### 1.5.5 Regulatory Compliance Risk
CareNet must comply with national laws on child protection, women’s safety, healthcare, and data privacy. Mitigation: align updates with regulations and train staff on legal and ethical handling.

# Chapter 2: Overall Description

## 2.1 User Classes and Characteristics
The CareNet system is designed for multiple user classes, each with specific roles, responsibilities, and access levels. All interactions are dynamic, using MySQL to store, retrieve, and update records in real time.

### 2.1.1 Administrators
1. Oversee system operations and maintain data integrity.  
2. Manage user accounts, assign roles, and control access privileges.  
3. Generate real-time reports on child and women welfare directly from the database.  
4. Track NGO activities and monitor progress across districts through dynamic dashboards.  
5. **Technical proficiency:** medium to high; **Access level:** full system control.

### 2.1.2 NGO Workers / Field Workers
1. Record and update child and women data, including health, education, and nutrition.  
2. Report incidents and monitor local programs using dynamic forms connected to MySQL.  
3. Access and update only assigned districts’ data; system enforces role-based access.  
4. **Technical proficiency:** basic to medium; **Access level:** limited.

### 2.1.3 General Users (Community Members)
1. Access district-specific child and women welfare information dynamically from the database.  
2. View alerts, notifications, and statistics updated in real time.  
3. Submit reports or feedback, stored in MySQL for administrators and NGOs.  
4. **Technical proficiency:** basic; **Access level:** read-only or limited reporting.

### 2.1.4 Government Supervisors
1. Monitor district-level reports, statistics, and NGO progress using dynamic dashboards.  
2. Read-only access; cannot modify data but can generate filtered reports from MySQL.  
3. **Technical proficiency:** medium; **Access level:** read-only.

### 2.1.5 Emergency Responders (Police / Army / RAB / Other NGOs)
1. Receive real-time emergency alerts via the system.  
2. Respond to incidents and update case statuses dynamically in MySQL.  
3. Access limited to emergency-related records and notifications only.  
4. **Technical proficiency:** medium; **Access level:** emergency data only.

## 2.2 User Needs

### 2.2.1 Administrators
1. **User Management:** Create, update, delete accounts, assign roles, and control permissions.  
2. **Monitoring and Reporting:** Real-time dashboards and reports on welfare, NGO activities, and district-level statistics.  
3. **Data Security:** Enforce secure access and protect sensitive information.  
4. **Fund Management:** Track funds received and allocated for welfare programs.  
5. **Mobile/Responsive Access:** Interface usable on desktop and mobile devices.

### 2.2.2 NGO Workers / Field Workers
1. **Data Entry and Updates:** Record and update child and women data, including health, education, nutrition, and incidents.  
2. **Monitoring Tools:** Track vaccination schedules, treatments, education progress, and welfare interventions.  
3. **Incident Reporting:** Report harassment, domestic violence, early marriage, or other emergencies.  
4. **Alerts and Notifications:** Timely alerts for health issues, vaccination reminders, and emergencies.  
5. **Role-Based Access:** Access only data relevant to assigned districts or responsibilities.

### 2.2.3 General Users (Community Members)
1. **Information Access:** View district-specific child and women welfare information, alerts, and notifications.  
2. **Reporting and Feedback:** Submit issues or feedback on services.  
3. **Ease of Use:** Simple and intuitive interface for users with basic technical skills.  
4. **Mobile Accessibility:** Responsive design for smartphones, tablets, and desktops.

### 2.2.4 Government Supervisors
1. **View Reports:** Dashboards and reports to monitor NGO operations and welfare program progress.  
2. **Read-Only Access:** Can access data but cannot modify records.  
3. **Statistical Analysis:** Summarized analytics for planning and compliance purposes.  
4. **Notifications:** Receive alerts about critical incidents or welfare issues.

### 2.2.5 Emergency Responders (Police / Army / RAB / Other NGOs)
1. **Emergency Alerts:** Instant notifications for incidents requiring immediate attention.  
2. **Limited Data Access:** Access only emergency-related records and updates.  
3. **Incident Updates:** Update the status of emergency responses dynamically.  
4. **Mobile Accessibility:** Efficient interface for field use on mobile devices.

## 2.3 Operating Environment

### 2.3.1 Hardware Platform
1. **Desktop Computers:** Intel Core i5, 8GB RAM, 256GB SSD or higher.  
2. **Laptops:** Intel Core i3, 4GB RAM, 128GB SSD or higher.

### 2.3.2 Operating System
1. Windows 10 / 11 (64-bit)  
2. macOS Catalina (10.15) and above  
3. Linux Ubuntu 20.04 LTS and above, Fedora 33 and above

### 2.3.3 Software Components
1. XAMPP (Apache + PHP + MySQL) as local server environment.  
2. Modern web browsers: Chrome, Firefox, Edge, Safari.  
3. Development Tools: VS Code, Sublime, PHPStorm, or similar.

### 2.3.4 Database Compatibility
1. MySQL 8.0: stores user data, child/women records, reports, alerts, and feedback.

### 2.3.5 Mobile Access
1. Mobile devices cannot run XAMPP directly.  
2. Testing on mobile requires local network access via PC IP (e.g., `http://192.168.1.100/caren`).  
3. Full mobile access requires deployment on an online server.

### 2.3.6 Interoperability
1. Web-based system accessible from any modern browser on supported PCs and laptops.

## 2.4 Constraints

### 2.4.1 Data Privacy Compliance
Comply with Bangladesh’s laws and regulations for data privacy, especially for sensitive child and women information.

### 2.4.2 Local Server Environment
Operate efficiently on XAMPP (PHP + MySQL) while supporting future migration to a live server.

### 2.4.3 Limited Connectivity
Support offline data entry with later synchronization in areas with unstable internet.

### 2.4.4 Resource Constraints
Field devices may have limited storage/memory; the system must be lightweight and optimized.

### 2.4.5 Scalability
Support additional districts, NGOs, and users as the project expands.

### 2.4.6 Notifications and Emergency Alerts
Alerts, notifications, and emergency contacts (police, army, RAB, NGOs) must be reliable, timely, and logged.

### 2.4.7 Technology Stack Constraint
Implementation limited to PHP, HTML, CSS, JavaScript, and MySQL on XAMPP, which may restrict advanced functionalities.

## 2.5 Assumptions and Dependencies

### 2.5.1 Access to Devices
NGOs and field workers are assumed to have computers capable of running the web application.

### 2.5.2 User Competency
Users are assumed to possess basic digital literacy and will receive training.

### 2.5.3 External Data Sources
May rely on external health and education databases for cross-verification if accessible.

### 2.5.4 Regulatory Stability
Government policies regarding child and women welfare are assumed stable during deployment.

### 2.5.5 Timely Data Updates
Field workers are expected to provide accurate and timely updates on welfare information.

### 2.5.6 Infrastructure Availability
Adequate local server resources (XAMPP) and periodic internet connectivity are assumed for synchronization, notifications, and reporting.

---
# Chapter 3: Functional Requirements and User Stories

## 3.1 Admin Panel Features

### 3.1.1 Access Management

#### Sign-Up / Registration
**User Story:** As a registered user, I want to log in securely so I can access features based on my role.

**Success:**
1. Credentials are verified.
2. User is redirected to the correct dashboard.
3. Access is limited to assigned modules.
4. Session tokens are generated for secure authentication.

**Failure:**
1. Invalid credentials show an error message.
2. Multiple failed attempts temporarily lock the account.
3. Unapproved accounts cannot log in.

#### Password Recovery
**User Story:** As a user, I want to reset my password securely if I forget it.

**Success:**
1. Password reset link sent to registered email.
2. User updates password securely.
3. Database reflects new password.

**Failure:**
1. Unregistered emails cannot request password recovery.
2. Expired or invalid links require a new request.

#### Access Management (Administrator) - Login
**User Story:** As an admin, I want to log in securely to manage users and oversee system operations.

**Success:**
1. Admin enters credentials → Verified → Full control panel access.
2. Can assign roles, reset passwords, deactivate accounts.

**Failure:**
1. Invalid login details trigger an error message.
2. Unauthorized access attempts are logged.

#### System Maintenance & Audit
**User Story:** As an admin or auditor, I want to back up data, restore it, and track user activity for compliance.

**Success:**
1. Scheduled backups → Restore points created.
2. User actions logged → Audit reports generated.

**Failure:**
1. Backup fails if server/database offline.
2. Unauthorized users cannot access logs.

---

##3.2 Child Welfare & Other Properties Monitoring

### Education Enrollment & Progress
**User Story:** As a worker, I want to log school enrollment, attendance, and progress for children.

**Success:**
1. Enrollment and progress recorded in the system.
2. Alerts generated for irregular attendance.
3. Reports available for admin and supervisors.

**Failure:**
1. Missing or inconsistent data triggers validation errors.

### Nutrition & Food Monitoring
**User Story:** As a worker, I want to track diet patterns and provide suggestions for nutrition improvements.

**Success:**
1. Nutrition records saved → Alerts for deficiencies.
2. Reports on diet compliance generated.

**Failure:**
1. Invalid diet logs rejected.
2. Alerts not sent until valid data is recorded.

### General Welfare (Clothing, Shelter, Rights)
**User Story:** As a worker, I want to monitor clothing, shelter, and rights to ensure overall child well-being.

**Success:**
1. Data stored → Alerts if standards not met.
2. Admin receives welfare summary reports.

**Failure:**
1. Incomplete or inconsistent data is rejected.

---

##3.3 Health Specialist Features

###3.3.1 Child Health Profile & Medical History
**User Story:** Parent/guardian will create and update child’s health profile so that doctors and NGO workers can view medical history before giving treatment.

**Success:**
1. Parents can input details (blood group, allergies, chronic illnesses).
2. Doctors can append diagnoses or prescriptions.
3. Records are stored securely with timestamps.

**Failure:**
1. Invalid or incomplete inputs are rejected.
2. Unauthorized users cannot access detailed health records.
3. Database errors prevent saving records.

###3.3.2 Vaccination Scheduling & Tracking
**User Story:** Parent will be able to see their child’s vaccination schedule and get reminders so that no dose is missed.

**Success:**
1. App auto-generates vaccination timeline based on child’s age.
2. Sends notifications before each due date.
3 Doctors can mark doses as “Completed.”

**Failure:**
1. Incorrect child age prevents timeline generation.
2. Notifications fail if rules are missing.
3. Unauthorized users cannot update vaccination status.

###3.3.3 Illness & Treatment Logging (Follow-ups)
**User Story:** As a doctor/health worker, I want to log illnesses and treatments so that follow-ups can be planned.

**Success:**
1. Records diagnosis, prescribed medicine, and recovery notes.
2. Parents receive alerts for follow-up visits.
3. Historical data is accessible for analysis.

**Failure:**
1. Invalid entries are rejected.
2. Alerts fail if notification rules are missing.
3. Unauthorized access to treatment logs is blocked.

###3.3.4 Sensitive Data Handling & Audit
**User Story:** As a system admin, I want health data access to be role-based so that privacy is maintained.

**Success:**
1. Only parents & doctors see detailed records.
2. NGO/teachers see anonymized data.
3. Audit logs track access with timestamps.

**Failure:**
1. Unauthorized access attempts are blocked.
2. Incomplete audit logs prevent tracking.
3. Data corruption prevents record retrieval.

###3.3.5 Reporting (Health Metrics & Exports)
**User Story:** As a Health specialist, I want to generate reports of vaccination/health status so that neglected cases can be detected.

**Success:**
1. Generates district-wise reports.
2. Supports export to PDF/Excel.
3. Data visualizations (charts, graphs) are accurate.

**Failure:**
1. Invalid filters trigger error messages.
2. Offline database prevents report generation.
3. Attempts to access other districts’ reports are denied.

---

##3.4 Nutrition & Maternal Health Monitoring

###3.4.1 Child Nutrition & Growth Monitoring
**User Story:** Parents will log their child’s height, weight, and nutrition so that growth can be tracked over time.

**Success:**
1. Growth charts auto-generated.
2. Alerts if weight/height is below WHO standards.
3. Parents receive nutrition recommendations.

**Failure:**
1. Invalid or incomplete entries are rejected.
2. Alerts fail if rules are missing.
3. Unauthorized users cannot access growth data.

###3.4.2 Maternal Health (Pregnancy Self-Logging & Worker Support)
**User Story:** Pregnant women will log their checkups and pregnancy details so that risks can be detected early.

**Success:**
1. Self-logging of visits, BP, and symptoms is allowed.
2. Health workers can flag high-risk cases.
3. Alerts are sent when risk indicators exceed thresholds.

**Failure:**
1. Invalid or incomplete entries are rejected.
2. Alerts fail if rules are missing.
3. Unauthorized users cannot access maternal data.

###3.4.3 Diet Recommendations & Intervention Plans
**User Story:** As a health specialist, I want to provide nutrition/diet plans so that children and mothers receive balanced food.

**Success:**
1. Doctors can upload diet charts.
2. Parents receive recommendations in local language.
3. NGO can plan food distribution.

**Failure:**
1 Invalid or incomplete diet data is rejected.
2. Notifications fail if rules are missing.
3. Unauthorized access to diet plans is blocked.

###3.4.4 Reports & Analytics (Nutrition + Maternal)
**User Story:** As an admin, I want to see nutrition and maternal health reports so that resource allocation can be planned.

**Success:**
1. Generates charts for malnutrition rates and high-risk pregnancies.
2. Filters data by district/region.
3. Supports export to PDF/Excel.

**Failure:**
1. Invalid filters trigger errors.
2. Offline database prevents report generation.
3. Unauthorized access to reports is blocked.

---

##3.5 Women’s Safety, Health, and Education Monitoring

### 3.5.1 Women’s Safety & Incident Reporting

#### 3.5.1.1Report Harassment, Violence, or Abuse
**User Story:** As a worker, I want to report harassment, domestic violence, or abuse cases so that timely action can be taken.

**Success:**
1. Reports validated and stored securely.
2. Alerts sent to authorities/admin.
3. Severity level recorded.
4. Case follow-up tracked.

**Failure:**
1. If Missing fields then “Incomplete report.”
2. If Invalid data then “Invalid submission.”
3. If Unauthorized access then “Not authorized.”

####3.5.1.2 Report Early Marriage & Dowry Cases
**User Story:** As a worker, I want to report early marriage and dowry cases so that preventive measures can be taken.

**Success:**
1. Case details logged with location/date.
2. Alerts sent to local authorities.
3. Follow-up reminders generated.

**Failure:**
1. If Missing details then “Case details required.”
2. If System failure then “Unable to submit report.”

###3.5.2 Feature 8: Women’s Health & Education Monitoring

####3.5.2.1 Log Medical Checkups & Vaccinations
**User Story:** As a worker, I want to record women’s medical checkups and vaccination details so that health progress can be tracked.

**Success:**
1. Records saved with date & health provider details.
2. Alerts for missed vaccinations.
3. Admin can view consolidated health reports.

**Failure:**
1. If Missing fields then “Please fill health details.”
2. If Save failure then “Unable to log record.”

####3.5.2.2 Maternal Health Tracking
**User Story:** As a worker, I want to track maternal health (pregnancy status, complications, safe delivery) so that risks can be minimized.

**Success:**
1. Pregnancy details saved with risk indicators.
2. Alerts for required checkups or emergencies.
3. Reports exportable by admin.

**Failure:**
1. If Missing fields then “Incomplete maternal record.”
2. If Data fetch failure then “Error loading maternal health.”

####3.5.2.3 Record School Enrollment
**User Story:** As a worker, I want to log women’s school enrollment so that education access can be measured.

**Success:**
1. Enrollment details stored with student profile.
2. Alerts for new registrations.
3. Data viewable by location/school.

**Failure:**
1. If Missing data then “Enrollment details required.”
2. If Save error then “Unable to record enrollment.”

####3.5.2.4 Track Attendance & Dropouts
**User Story:** As a worker, I want to track attendance and dropout cases so that intervention can be planned.

**Success:**
1. Daily/weekly attendance recorded.
2. Alerts for repeated absences/dropouts.
3. Dropout statistics shown on reports.

**Failure:**
1. If Missing fields then “Attendance data incomplete.”
2. If Fetch error then “Unable to load attendance.”

---

##3.6 NGO Worker Data & Monitoring

The system enables workers to efficiently manage and monitor welfare programs for children and women. It provides tools for data entry, incident reporting, emergency response, communication, and progress tracking, ensuring accurate records and timely actions.

###3.6.1 NGO Worker Data & Monitoring Management

####3.6.1.1 NGO Worker Dashboard
**User Story:** As an NGO worker, I want to see a dashboard with child/women data and alerts so that I can quickly understand the welfare situation in my assigned district.

**Success:**
1. Dashboard loads with real-time statistics (vaccinated children, pending incidents, alerts).
2. Notifications and alerts are clearly displayed.
3. The worker can filter data by district, age group, or program type.

**Failure:**
1. If the database is offline, the dashboard fails to load.
2. Alerts are not displayed if notification rules are missing.
3. Unauthorized users cannot access the dashboard.

####3.6.1.2 Child & Women Data Entry
**User Story:** As an NGO worker, I want to record and update children’s and women’s welfare data so that accurate records are maintained for my district.

**Success:**
1. Data entry forms validate inputs before submission.
2. Records are saved in the database, and a confirmation message is displayed.
3. Workers can update only their assigned district’s data.

**Failure:**
1. Missing or invalid fields trigger error messages.
2. Attempts to update other districts’ data are denied.
3. Database errors prevent data saving.

####3.6.1.3 Reports & Monitoring (NGO Level)
**User Story:** As an NGO worker, I want to generate district-specific reports and charts so that I can monitor the progress of child and women welfare programs.

**Success:**
1 Reports display correct health, education, and welfare data.
2. Charts visualize trends in vaccination, school attendance, or incident reports.
3. Reports can be exported to PDF or Excel format.

**Failure:**
1. Invalid filters trigger error messages.
2. Reports fail if the database is offline.
3. Attempts to view other districts’ data are blocked.

###3.6.2 Feature 6: NGO Worker Incident & Communication Management

####3.6.2.1 Incident Reporting
**User Story:** As an NGO worker, I want to report harassment, domestic violence, dowry, or early marriage cases so that authorities can be alerted quickly.

**Success:**
1. Incident reports are validated and saved in the database.
2. Alerts are sent to the admin and relevant responders.
3. Case status can be updated later by authorized users.

**Failure:**
1. Incomplete or invalid incident data is rejected.
2. Unauthorized users are blocked from submitting reports.
3. Alerts are not sent if notification rules are missing.

####3.6.2.2 Emergency Contacts & Alerts
**User Story:** As an NGO worker, I want to access emergency contacts and receive alerts so that I can respond quickly to urgent cases.

**Success:**
1. Emergency contact list loads with quick call/email options.
2. System generates alerts for emergencies.
3. All emergency actions are logged for tracking.

**Failure:**
1. Contacts are unavailable if the database is offline.
2. Alerts fail if rules are not configured.
3. Unauthorized users cannot access emergency contacts.

####3.6.2.3 Communication with Admin
**User Story:** As an NGO worker, I want to send messages and feedback to Admin so that I can share field updates or request support.

**Success:**
1. Messages are saved in the database.
2. Admin is notified, and responses are visible to the NGO worker.
3. Workers can track the status of their messages.

**Failure:**
1. Invalid or empty messages are rejected.
2. Unauthorized access is blocked.
3. Database failure prevents message delivery.



---

# Appendix A: Glossary

| Term | Definition |
|------|-----------|
| CareNet | The proposed system for monitoring child and women welfare, including health, education, nutrition, safety, and emergency response management. |
| NGO | Non-Governmental Organization; organizations working in child and women welfare. |
| Administrator | A user with full system access, responsible for managing accounts, monitoring data, and generating reports. |
| NGO Worker / Field Worker | Personnel who collect and update welfare-related data, report incidents, and monitor local programs in assigned districts. |
| General Users / Community Members | Local residents who access information on welfare programs, alerts, and submit feedback. |
| Government Supervisors | Officials who monitor district-level reports and NGO progress with read-only access to the system. |
| Emergency Responders | Personnel from police, army, RAB, or other NGOs who receive real-time alerts and respond to emergencies. |
| XAMPP | Cross-platform web server solution including Apache, PHP, and MySQL used for local deployment. |
| MySQL | Database management system used to store, retrieve, and manage data dynamically. |
| Dashboard | Interactive web interface showing dynamic reports, statistics, and alerts for different user roles. |
| Role-Based Access Control (RBAC) | Security mechanism where system access is granted according to user roles. |
| Incident Reporting | Feature allowing NGO workers or users to report harassment, domestic violence, early marriage, or other emergencies. |
| Notification / Alert | System-generated message sent to users to notify about upcoming vaccinations, incidents, health issues, or education schedules. |
| Medical History | Collection of individual child or women health records, including past illnesses, treatments, and vaccinations. |
| Fund Management | Module to record, allocate, and track funds received for welfare programs. |
| Audit Log | System record of all user actions, including login, data updates, and administrative operations. |
| Backup & Restore | Feature to automatically save system data and recover it in case of data loss. |
| Responsive Web Interface | Web pages that adapt layout and elements according to device screen size, including desktops, laptops, and tablets. |
| HTTPS | Secure communication protocol used to encrypt data between client and server. |
| Dashboard Analytics | Graphs, charts, and tables generated dynamically from real-time data to support monitoring and decision-making. |
| Sensitive Data | Confidential information, such as child health records, incident reports, and personal user data. |


           




