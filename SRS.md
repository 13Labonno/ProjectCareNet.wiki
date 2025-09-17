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

9.2 Vaccination Scheduling & Tracking
User Story: Parent will be able to see their child’s vaccination schedule and get
reminders so that no dose is missed.
Success:
1. App auto-generates vaccination timeline based on child’s age.
2. Sends notifications before each due date.
3. Doctors can mark doses as “Completed.”
Failure:
1. Incorrect child age prevents timeline generation.
2. Notifications fail if rules are missing.
3. Unauthorized users cannot update vaccination status.
9.3 Illness & Treatment Logging (Follow-ups)
User Story: As a doctor/health worker, I want to log illnesses and treatments
so that follow-ups can be planned.
Success:
1. Records diagnosis, prescribed medicine, and recovery notes.
2. Parents receive alerts for follow-up visits.
3. Historical data is accessible for analysis.
Failure:
1. Invalid entries are rejected.
2. Alerts fail if notification rules are missing.
3. Unauthorized access to treatment logs is blocked.
9.4 Sensitive Data Handling & Audit
User Story: As a system admin, I want health data access to be role-based so
that privacy is maintained.
Success:
1. Only parents & doctors see detailed records.
2. NGO/teachers see anonymized data.
3. Audit logs track access with timestamps.
Failure:
1. Unauthorized access attempts are blocked.
2. Incomplete audit logs prevent tracking.
3. Data corruption prevents record retrieval.
17
9.5 Reporting (Health Metrics & Exports)
User Story: As an Health sp, I want to generate reports of vaccination/health
status so that neglected cases can be detected.
Success:
1. Generates district-wise reports.
2. Supports export to PDF/Excel.
3. Data visualizations (charts, graphs) are accurate.
Failure:
1. Invalid filters trigger error messages.
2. Offline database prevents report generation.
3. Attempts to access other districts’ reports are denied.
3.3.1 Nutrition & Maternal Health Monitoring
10.1 Child Nutrition & Growth Monitoring
User Story: Parents will log their child’s height, weight, and nutrition so that
growth can be tracked over time.
Success:
1. Growth charts auto-generated.
2. Alerts if weight/height is below WHO standards.
3. Parents receive nutrition recommendations.
Failure:
1. Invalid or incomplete entries are rejected.
2. Alerts fail if rules are missing.
3. Unauthorized users cannot access growth data.
10.2 Maternal Health (Pregnancy Self-Logging & Worker Support)
User Story: Pregnant woman, will log their checkups and pregnancy details so
that risks can be detected early.
Success:
1. Self-logging of visits, BP, and symptoms is allowed.
2. Health workers can flag high-risk cases.
3. Alerts are sent when risk indicators exceed thresholds.
Failure:
1. Invalid or incomplete entries are rejected.
2. Alerts fail if rules are missing.
3. Unauthorized users cannot access maternal data.
18
10.3 Diet Recommendations & Intervention Plans
User Story: As a health specialist, I want to provide nutrition/diet plans so that
children and mothers receive balanced food.
Success:
1. Doctors can upload diet charts.
2. Parents receive recommendations in local language.
3. NGO can plan food distribution.
Failure:
1. Invalid or incomplete diet data is rejected.
2. Notifications fail if rules are missing.
3. Unauthorized access to diet plans is blocked.
10.4 Reports & Analytics (Nutrition + Maternal)
User Story: As an admin, I want to see nutrition and maternal health reports
so that resource allocation can be planned.
Success:
1. Generates charts for malnutrition rates and high-risk pregnancies.
2. Filters data by district/region.
3. Supports export to PDF/Excel.
Failure:
1. Invalid filters trigger errors.
2. Offline database prevents report generation.
3. Unauthorized access to reports is blocked.
3.4 Women’s Safety, Health, and Education Mon-
itoring
3.4.1 Feature 7: Women’s Safety & Incident Reporting
7.8.1 Report Harassment, Violence, or Abuse
User Story: As a worker, I want to report harassment, domestic violence, or
abuse cases so that timely action can be taken.
Success:
1. Reports validated and stored securely.
2. Alerts sent to authorities/admin.
19
3. Severity level recorded.
4. Case follow-up tracked.
Failure:
1. If Missing fields then “Incomplete report.”
2. If Invalid data then “Invalid submission.”
3. If Unauthorized access then “Not authorized.”
7.8.2 Report Early Marriage & Dowry Cases
User Story: As a worker, I want to report early marriage and dowry cases so
that preventive measures can be taken.
Success:
1. Case details logged with location/date.
2. Alerts sent to local authorities.
3. Follow-up reminders generated.
Failure:
1. If Missing details then “Case details required.”
2. If System failure then “Unable to submit report.”
3.4.2 Feature 8: Women’s Health & Education Monitoring
8.9.1 Log Medical Checkups & Vaccinations
User Story: As a worker, I want to record women’s medical checkups and vacci-
nation details so that health progress can be tracked.
Success:
1. Records saved with date & health provider details.
2. Alerts for missed vaccinations.
3. Admin can view consolidated health reports.
Failure:
1. If Missing fields then “Please fill health details.”
2. If Save failure then “Unable to log record.”
20
8.9.2 Maternal Health Tracking
User Story: As a worker, I want to track maternal health (pregnancy status,
complications, safe delivery) so that risks can be minimized.
Success:
1. Pregnancy details saved with risk indicators.
2. Alerts for required checkups or emergencies.
3. Reports exportable by admin.
Failure:
1. If Missing fields then “Incomplete maternal record.”
2. If Data fetch failure then “Error loading maternal health.”
8.9.3 Record School Enrollment
User Story: As a worker, I want to log women’s school enrollment so that
education access can be measured.
Success:
1. Enrollment details stored with student profile.
2. Alerts for new registrations.
3. Data viewable by location/school.
Failure:
1. If Missing data then “Enrollment details required.”
2. If Save error then “Unable to record enrollment.”
8.9.4 Track Attendance & Dropouts
User Story: As a worker, I want to track attendance and dropout cases so that
intervention can be planned.
Success:
1. Daily/weekly attendance recorded.
2. Alerts for repeated absences/dropouts.
3. Dropout statistics shown on reports.
Failure:
1. If Missing fields then “Attendance data incomplete.”
2. If Fetch error then “Unable to load attendance.”
21
3.5 NGO Worker Data & Monitoring
While handling the NGO worker portion, the system enables workers to effi-
ciently manage and monitor welfare programs for children and women. It provides
tools for data entry, incident reporting, emergency response, communication, and
progress tracking, ensuring accurate records and timely actions.
3.5.1 NGO Worker Data & Monitoring Management
5.6.1 NGO Worker Dashboard
User Story: As an NGO worker, I want to see a dashboard with child/women
data and alerts so that I can quickly understand the welfare situation in my
assigned district.
Success:
1. Dashboard loads with real-time statistics (vaccinated children, pending in-
cidents, alerts).
2. Notifications and alerts are clearly displayed.
3. The worker can filter data by district, age group, or program type.
Failure:
1. If the database is offline, the dashboard fails to load.
2. Alerts are not displayed if notification rules are missing.
3. Unauthorized users cannot access the dashboard.
5.6.2 Child & Women Data Entry
User Story: As an NGO worker, I want to record and update children’s and
women’s welfare data so that accurate records are maintained for my district.
Success:
1. Data entry forms validate inputs before submission.
2. Records are saved in the database, and a confirmation message is displayed.
3. Workers can update only their assigned district’s data.
Failure:
1. Missing or invalid fields trigger error messages.
2. Attempts to update other districts’ data are denied.
3. Database errors prevent data saving.
22
5.6.3 Reports & Monitoring (NGO Level)
User Story: As an NGO worker, I want to generate district-specific reports and
charts so that I can monitor the progress of child and women welfare programs.
Success:
1. Reports display correct health, education, and welfare data.
2. Charts visualize trends in vaccination, school attendance, or incident reports.
3. Reports can be exported to PDF or Excel format.
Failure:
1. Invalid filters trigger error messages.
2. Reports fail if the database is offline.
3. Attempts to view other districts’ data are blocked.
3.5.2 Feature 6: NGO Worker Incident & Communication
Management
6.7.1 Incident Reporting
User Story: As an NGO worker, I want to report harassment, domestic violence,
dowry, or early marriage cases so that authorities can be alerted quickly.
Success:
1. Incident reports are validated and saved in the database.
2. Alerts are sent to the admin and relevant responders.
3. Case status can be updated later by authorized users.
Failure:
1. Incomplete or invalid incident data is rejected.
2. Unauthorized users are blocked from submitting reports.
3. Alerts are not sent if notification rules are missing.
6.7.2 Emergency Contacts & Alerts
User Story: As an NGO worker, I want to access emergency contacts and receive
alerts so that I can respond quickly to urgent cases.
Success:
1. Emergency contact list loads with quick call/email options.
2. System generates alerts for emergencies.
3. All emergency actions are logged for tracking.
23
Failure:
1. Contacts are unavailable if the database is offline.
2. Alerts fail if rules are not configured.
3. Unauthorized users cannot access emergency contacts.
6.7.3 Communication with Admin
User Story: As an NGO worker, I want to send messages and feedback to Admin
so that I can share field updates or request support.
Success:
1. Messages are saved in the database.
2. Admin is notified, and responses are visible to the NGO worker.
3. Workers can track the status of their messages.
Failure:
1. Invalid or empty messages are rejected.
2. Unauthorized access is blocked.
3. Database failure prevents message delivery.
24
Appendix A: Glossary
CareNet The proposed system for monitoring child and women welfare, including
health, education, nutrition, safety, and emergency response management.
NGO Non-Governmental Organization; organizations working in child and women
welfare.
Administrator A user with full system access, responsible for managing ac-
counts, monitoring data, and generating reports.
NGO Worker / Field Worker Personnel who collect and update welfare-related
data, report incidents, and monitor local programs in assigned districts.
General Users / Community Members Local residents who access informa-
tion on welfare programs, alerts, and submit feedback.
Government Supervisors Officials who monitor district-level reports and NGO
progress with read-only access to the system.
Emergency Responders Personnel from police, army, RAB, or other NGOs
who receive real-time alerts and respond to emergencies.
XAMPP Cross-platform web server solution including Apache, PHP, and MySQL
used for local deployment.
MySQL Database management system used to store, retrieve, and manage data
dynamically.
Dashboard Interactive web interface showing dynamic reports, statistics, and
alerts for different user roles.
Role-Based Access Control (RBAC) Security mechanism where system ac-
cess is granted according to user roles.
Incident Reporting Feature allowing NGO workers or users to report harass-
ment, domestic violence, early marriage, or other emergencies.
Notification / Alert System-generated message sent to users to notify about
upcoming vaccinations, incidents, health issues, or education schedules.
Medical History Collection of individual child or women health records, includ-
ing past illnesses, treatments, and vaccinations.
Fund Management Module to record, allocate, and track funds received for
welfare programs.
25
Audit Log System record of all user actions, including login, data updates, and
administrative operations.
Backup & Restore Feature to automatically save system data and recover it in
case of data loss.
Responsive Web Interface Web pages that adapt layout and elements accord-
ing to device screen size, including desktops, laptops, and tablets.
HTTPS Secure communication protocol used to encrypt data between client and
server.
Dashboard Analytics Graphs, charts, and tables generated dynamically from
real-time data to support monitoring and decision-making.
Sensitive Data Confidential information, such as child health records, incident
reports, and personal user data.
