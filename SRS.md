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

Contents
Revision History 1
1 Introduction 2
1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2 \\
1.2 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.3 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.3.1 System Administrators . . . . . . . . . . . . . . . . . . . . . 3
1.3.2 Developers . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
1.3.3 Project Managers . . . . . . . . . . . . . . . . . . . . . . . . 3
1.3.4 Women & Children (End Beneficiaries / Indirect Users) . . . 4
1.3.5 Testers/Quality Assurance (QA) Team . . . . . . . . . . . . 4
1.3.6 NGO Administrators (End Users / Field Workers) . . . . . . 4
1.3.7 Documentation Writers/Trainers . . . . . . . . . . . . . . . 4
1.4 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
1.4.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
1.4.2 Benefits and Objectives . . . . . . . . . . . . . . . . . . . . 5
1.4.3 Alignment with National & Global Goals . . . . . . . . . . . 5
1.4.4 Relation to NGO and Government Strategies . . . . . . . . . 6
1.5 Risk Definitions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
1.5.1 Data Security Risk . . . . . . . . . . . . . . . . . . . . . . . 6
1.5.2 System Downtime . . . . . . . . . . . . . . . . . . . . . . . . 6
1.5.3 User Adoption Risk . . . . . . . . . . . . . . . . . . . . . . . 6
1.5.4 Data Accuracy Risk . . . . . . . . . . . . . . . . . . . . . . 7
1.5.5 Regulatory Compliance Risk . . . . . . . . . . . . . . . . . . 7
2 Overall Description 8
2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . 8
2.1.1 Administrators . . . . . . . . . . . . . . . . . . . . . . . . . 8
2.1.2 NGO Workers / Field Workers . . . . . . . . . . . . . . . . . 8
2.1.3 General Users (Community Members) . . . . . . . . . . . . 8
2.1.4 Government Supervisors . . . . . . . . . . . . . . . . . . . . 9
2.1.5 Emergency Responders (Police / Army / RAB / Other NGOs) 9
2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.2.1 Administrators . . . . . . . . . . . . . . . . . . . . . . . . . 9
2.2.2 NGO Workers / Field Workers . . . . . . . . . . . . . . . . . 10
2.2.3 General Users (Community Members) . . . . . . . . . . . . 10
2.2.4 Government Supervisors . . . . . . . . . . . . . . . . . . . . 10
2.2.5 Emergency Responders (Police / Army / RAB / Other NGOs) 10
i
2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . 11
2.3.1 Hardware Platform . . . . . . . . . . . . . . . . . . . . . . . 11
2.3.2 Operating System . . . . . . . . . . . . . . . . . . . . . . . . 11
2.3.3 Software Components . . . . . . . . . . . . . . . . . . . . . . 11
2.3.4 Database Compatibility . . . . . . . . . . . . . . . . . . . . 11
2.3.5 Mobile Access . . . . . . . . . . . . . . . . . . . . . . . . . . 11
2.3.6 Interoperability . . . . . . . . . . . . . . . . . . . . . . . . . 11
2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
2.4.1 Data Privacy Compliance . . . . . . . . . . . . . . . . . . . 11
2.4.2 Local Server Environment . . . . . . . . . . . . . . . . . . . 12
2.4.3 Limited Connectivity . . . . . . . . . . . . . . . . . . . . . . 12
2.4.4 Resource Constraints . . . . . . . . . . . . . . . . . . . . . . 12
2.4.5 Scalability . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
2.4.6 Notifications and Emergency Alerts . . . . . . . . . . . . . . 12
2.4.7 Technology Stack Constraint . . . . . . . . . . . . . . . . . . 12
2.5 Assumptions and Dependencies . . . . . . . . . . . . . . . . . . . . 12
2.5.1 Access to Devices . . . . . . . . . . . . . . . . . . . . . . . . 12
2.5.2 User Competency . . . . . . . . . . . . . . . . . . . . . . . . 12
2.5.3 External Data Sources . . . . . . . . . . . . . . . . . . . . . 12
2.5.4 Regulatory Stability . . . . . . . . . . . . . . . . . . . . . . 12
2.5.5 Timely Data Updates . . . . . . . . . . . . . . . . . . . . . . 13
2.5.6 Infrastructure Availability . . . . . . . . . . . . . . . . . . . 13
3 Functional Requirements and User Stories 14
3.1 Admin Panel Features . . . . . . . . . . . . . . . . . . . . . . . . . 14
3.1.1 Access Management . . . . . . . . . . . . . . . . . . . . . . 14
3.2 Child Welfare & Other Properties Monitoring . . . . . . . . . . . . 15
3.3 Health Specialist Features . . . . . . . . . . . . . . . . . . . . . . . 16
3.3.1 Nutrition & Maternal Health Monitoring . . . . . . . . . . . 18
3.4 Women’s Safety, Health, and Education Monitoring . . . . . . . . . 19
3.4.1 Feature 7: Women’s Safety & Incident Reporting . . . . . . 19
3.4.2 Feature 8: Women’s Health & Education Monitoring . . . . 20
3.5 NGO Worker Data & Monitoring . . . . . . . . . . . . . . . . . . . 22
3.5.1 NGO Worker Data & Monitoring Management . . . . . . . . 22
3.5.2 Feature 6: NGO Worker Incident & Communication Man-
agement . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23

