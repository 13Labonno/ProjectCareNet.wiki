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
1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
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
Appendix A: Glossary 25
ii
Revision History
Revision Date Description of Change Author
1.0 10 Sept 2025 Initial Draft Ameer, Labo
1.1 12 Sept 2025 Added Chapter 2 content Sunehra Tabas
1.2 14 Sept 2025 Updated Chapter 3 functional requirements Rabeya Islam R
1.3 16 Sept 2025 Final review Nasrat,Aurnab,Rima,Sun
1
Chapter 1
Introduction
1.1 Purpose
The purpose of the CARENET: Child & Women Care Management System (v1.0)
is to provide a comprehensive digital platform that monitors and safeguards the
health, rights, and overall welfare of children and women across Bangladesh. Man-
aged through district-level NGOs, the system enables structured and localized
support for communities. For children, CareNet tracks vaccinations, monitors
educational progress, supervises nutrition and food intake, detects health issues,
and ensures timely treatment. For women, the platform promotes safety, works
to prevent early marriage, harassment, domestic violence, and dowry practices,
and ensures access to education and healthcare services. By integrating these
functionalities, CareNet aims to empower NGOs to make informed decisions and
implement interventions that improve the well-being and protection of children
and women nationwide.
1.2 Intended Audience
This document is intended for multiple stakeholders involved in the design, devel-
opment, deployment, and use of the CareNet System. The key audiences are:
1. System Administrators: Responsible for managing user accounts, system
operations, and maintaining data security.
2. Developers: Use this document to understand functional and non-functional
requirements for accurate system implementation.
3. Project Managers: Refer to the specifications for planning resources, al-
locating tasks, scheduling milestones, and ensuring alignment with project
goals.
4. Testers/Quality Assurance (QA) Team: Utilize the requirements to
design, execute, and validate test cases, ensuring system reliability and cor-
rectness.
5. NGO Administrators (End Users): Gain insight into the system’s fea-
tures and workflows to support children’s and women’s welfare effectively.
2
6. Indirect Users / Beneficiaries: Children & women (whose data is col-
lected and whose welfare is supported).
7. Documentation Writers/Trainers: Use the specifications to prepare user
manuals, quick guides, and training resources for effective adoption.
1.3 Intended Use
The CareNet System is intended to act as a centralized digital platform for mon-
itoring, managing, and improving the health, education, and welfare of children
and women across Bangladesh. It is designed to streamline NGO operations, sup-
port government policies, and ensure timely interventions through accurate data
collection and reporting. The intended uses are outlined below:
1.3.1 System Administrators
1. Maintain the integrity of the system by managing user accounts, roles, and
permissions.
2. Ensure data security and compliance with regulations regarding sensitive
health and welfare information.
3. Monitor system performance, backup data, and handle technical issues to
ensure high availability.
1.3.2 Developers
1. Translate the requirements into a functional and scalable platform using
PHP, MySQL, HTML, CSS, and JavaScript.
2. Implement modules for child health monitoring, women safety tracking, fund
management, and reporting.
3. Integrate the system with external health and education databases when
available for cross-verification.
1.3.3 Project Managers
1. Use this system as a reference to plan timelines, allocate resources, and
monitor development progress.
2. Ensure that stakeholder needs (NGOs, administrators, government supervi-
sors) are met within defined constraints.
3. Oversee risk management, compliance, and alignment with the goals of child
and women welfare programs.
3
1.3.4 Women & Children (End Beneficiaries / Indirect
Users)
1. Although they do not directly interact with the system, they are the primary
recipients of its benefits.
2. Children gain improved healthcare (vaccination, treatment, nutrition) and
education opportunities.
3. Women receive safety protection, healthcare support, and empowerment re-
sources through NGO and government interventions powered by CareNet.
1.3.5 Testers/Quality Assurance (QA) Team
1. Verify that each module functions according to the requirements stated in
this document.
2. Conduct usability testing to ensure NGO workers and administrators can
easily navigate the system.
3. Perform security, performance, and reliability tests to ensure that sensitive
data (medical records, safety reports) remain protected and accessible only
to authorized users.
1.3.6 NGO Administrators (End Users / Field Workers)
1. Use CareNet as their daily operational tool for recording and updating child
vaccination, nutrition, education, and shelter information.
2. Track women’s health, education, safety, and welfare cases, including ha-
rassment, domestic violence, early marriage, and dowry incidents.
3. Generate real-time reports and progress analytics to monitor trends at the
village, district, or national level.
4. Respond quickly to alerts and emergency notifications (e.g., missed vaccina-
tions, abuse cases, or urgent health needs).
1.3.7 Documentation Writers/Trainers
1. Prepare user manuals, quick-start guides, and training materials for NGO
staff and administrators.
2. Support onboarding by providing step-by-step instructions for using the sys-
tem’s features such as health data entry, report generation, and fund track-
ing.
3. Facilitate workshops or training sessions to improve digital literacy among
NGO workers and field users.
4
1.4 Product Scope
1.4.1 Purpose
The CareNet system is designed to serve as a centralized platform for NGOs, ad-
ministrators, and government supervisors to monitor, manage, and improve the
welfare of children and women in Bangladesh. Its primary purpose is to stream-
line data collection, health tracking, safety monitoring, and reporting processes,
ensuring that NGOs can intervene in a timely and efficient manner. The platform
also provides transparency and accountability in welfare-related initiatives.
1.4.2 Benefits and Objectives
The system offers multiple benefits and aims to achieve the following objectives:
1. Child Welfare Improvement: Monitor vaccination schedules, detect health
issues, track nutrition and education progress, and ensure safe shelter and
clothing.
2. Women’s Safety & Empowerment: Record incidents of harassment, domestic
violence, early marriage, and dowry, while ensuring women have access to
education and healthcare resources.
3. Centralized Data Management: Replace paper-based or fragmented systems
with a unified digital platform for accurate and consistent records.
4. Real-Time Alerts & Notifications: Provide instant updates on emergencies,
health schedules, and welfare issues.
5. Efficient Fund Management: Track donations, government funds, and NGO
resources with transparent allocation for child and women welfare.
6. Analytics & Reporting: Generate detailed progress reports, statistical data,
and insights to support data-driven decision-making.
1.4.3 Alignment with National & Global Goals
CareNet directly contributes to Bangladesh’s national strategies for child protec-
tion, women empowerment, and welfare development. Additionally, it supports
global Sustainable Development Goals (SDGs), including:
1. SDG 3: Ensure healthy lives and promote well-being for all.
2. SDG 4: Ensure inclusive and equitable quality education.
3. SDG 5: Achieve gender equality and empower women and girls.
4. SDG 10: Reduce inequalities by supporting marginalized communities.
5
1.4.4 Relation to NGO and Government Strategies
CareNet aligns with NGO and government strategies by:
1. Digital Transformation: Encouraging NGOs to adopt technology-driven so-
lutions for efficiency and transparency.
2. Community Engagement: Strengthening trust between NGOs, communities,
and government agencies by providing a reliable welfare platform.
3. Scalability: Allowing expansion from local (district-level NGOs) to national
coverage, ensuring widespread adoption.
4. Policy Support: Providing actionable insights and records that can influence
policy-making and welfare programs.
1.5 Risk Definitions
1.5.1 Data Security Risk
The CareNet system handles sensitive information about children’s health and
welfare, as well as women’s safety and personal details. Unauthorized access,
hacking, or data leaks could compromise this sensitive information, leading to
potential harm for beneficiaries and legal consequences for NGOs. To mitigate
this risk, strong access controls, password encryption, HTTPS communication,
and regular security audits will be implemented. Role-based access will ensure
that only authorized personnel can view or modify data.
1.5.2 System Downtime
Unexpected server outages, network failures, or software bugs could temporarily
disrupt the operations of NGOs using CareNet. This may delay urgent inter-
ventions, prevent report generation, and hinder data entry. To reduce this risk,
the system will include automatic backup mechanisms, redundancy in server ar-
chitecture, and monitoring tools to quickly identify and resolve issues. Scheduled
maintenance will be performed during low-activity periods to minimize disruption.
1.5.3 User Adoption Risk
Low adoption or reluctance to use the CareNet platform by NGO staff and field
workers could limit its effectiveness. Factors such as unfamiliarity with digital
tools, lack of training, or resistance to change may contribute to this risk. Com-
prehensive training sessions, user manuals, quick-start guides, and on-site support
will be provided to encourage smooth adoption. Feedback mechanisms will help
identify user concerns and improve usability.
6
