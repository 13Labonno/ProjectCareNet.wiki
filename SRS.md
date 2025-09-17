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
4. Functional Requirements and User Stories  

| Revision | Date          | Description of Change          | Author                   |
|----------|---------------|-------------------------------|--------------------------|
| 1.0      | 10 Sept 2025  | Initial Draft                 | Ameer, Labo              |
| 1.1      | 12 Sept 2025  | Added Chapter 2 content       | Sunehra Tabas            |
| 1.2      | 14 Sept 2025  | Updated Chapter 3 functional  |
                           |requirements | Rabeya Islam R  |
| 1.3      | 16 Sept 2025  | Final review                  | Nasrat, Aurnab, Rima,
      |                                                      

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

           




