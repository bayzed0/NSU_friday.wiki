# Software Requirements Specification for: 
##        Student Management system


Prepared by:
1. Jeaul Haque Bayzed-2013826042
1. Tahnima Tabassum Tanha-2013426642
1. Shadman Sakib Ayan-2014172642
1. Sifat Mahmud-2012915042
1. Maisha Binta Murad-2011071642


***


# 1. Introduction

The name of our project is “Student Management System”. There are 3 roles in this project. 1.HOD. (Head of Department), 2. Student, and 3. Staff. HOD can add staffs, students, courses, subjects, seasons. And, also can see the attendances of students. HOD can accept or reject new student. Again, if any student gives any feedback, that can read the HOD. Staff can take attendance of students, can see attendance, can add result, can apply for new student. Also, can give feedback. Students can see their attendance, results, and can give feedback. 

## 1.1 Purpose

The purpose of the Student Management System is to create a comprehensive and efficient digital solution for educational institutions to manage student-related information, streamline administrative tasks, and enhance communication between stakeholders. This software aims to simplify the processes involved in student enrollment, registration, attendance tracking, grading, communication, and overall management, providing a user-friendly interface for both administrators and students.

## 1.2 Intended Audience

 
There are 3 roles in this project. 
* HOD (Head of Department)
* Student
* Staff

HOD (Head of Department): 
  * There will be a dashboard of HOD. 
  * Here HOD can see the total summery of his work. 
     *  He can see total number of students, staffs, courses, and subjects. 
     *  HOD can add staffs, students, courses, subjects, sessions. 
     *  HOD can add staffs, students, courses, subjects, sessions. 
      * Again, can see all students, staffs, courses, subjects. 
     * 	And, also can see the attendances of students. 
     *HOD can accept or reject new student. 
      *Again, if any student gives any feedback, that can read the HOD.Again, can see all students, staffs, courses, subjects. 
     *And, also can see the attendances of students. 
     *HOD can accept or reject new student. 
     *Again, if any student gives any feedback, that can read the HOD.
      
Student: 
     * 	Can see their attendance, 
     *	Can see results, and 
     *  Can give feedback
Staff: 
      •	Staff can take attendance of students.  
      •	Can view/update attendance. 
      •	Can add results.
      •	Can apply to leave his/her job.
      •	Can give feedback to HOD. 

## 1.3 Intend use
The "Student Management System" is designed to cater to the needs of three distinct user groups: the Head of Department, students, and staff members. Each user group will have specific use cases and functionalities tailored to their roles and responsibilities within the educational institution.

Head of Department:

      •	Access to Overall Data: The Head of Department (HoD) can log into the system to 
       access a comprehensive overview of department-specific data. This includes 
       enrollment statistics, course offerings, faculty assignments, and student 
       performance trends.
      •	Course Management: The HoD can manage course offerings, curriculum updates, and 
       class schedules within their department. They can assign teachers to specific 
       courses, monitor course enrollments, and make adjustments as needed.
      •	Monitoring Performance: The HoD can monitor the academic performance of students 
        within their department, reviewing grades, attendance, and overall progress. 
        This information helps the HoD identify areas of improvement and recognize high- 
        performing students.
      •	Communication: The HoD can use the system to communicate with both staff members 
        and students within their department. This may involve sharing important 
        announcements, notifying students of events, or coordinating with faculty 
        members.
Students:

      •	Access to Personal Information: Students can log into the system to access their 
       personal information, including class schedules, assignments, grades, and 
       attendance records.
      •	Course Enrollment: Students can use the system to enroll in courses, view 
       available electives, and manage their academic schedule.
      •	Assignment Submission: The system allows students to submit assignments 
      digitally and track submission deadlines.
      •	Viewing Grades: Students can view their grades for individual assignments and 
      overall courses, helping them stay informed about their academic performance.
      •	Communication: Students can communicate with teachers and fellow students through the system, asking questions, seeking clarification, or participating in class discussions.
Staff Members:

      •	Attendance Tracking: Staff members can use the system to take and record student attendance for their classes.
      •	Grading and Assessment: Teachers can enter grades, evaluate assignments, and maintain accurate records of student performance.
      •	Communication: Staff members can communicate with other staff, students, and the HoD through the system. This includes sharing announcements, sending messages, and providing updates.
      •	Class Management: Staff can manage class schedules, room assignments, and curriculum materials within the system.
      •	Reporting: The system allows staff to generate reports on attendance, grades, and student progress, facilitating data-driven decision-making.

The "Student Management System" project serves as a centralized platform that caters to the specific needs of different user groups. It empowers the Head of Department, students, and staff members by providing them with tools to manage courses, track performance, communicate effectively, and streamline administrative tasks within their respective roles in the educational institution.

## 1.4 Product Scope

1.  User Authentication and Authorization:
   - Implement secure user authentication and role-based access control to ensure that users can access only the features relevant to their roles.

2.  Dashboard and Overview:
   - Provide a dashboard for each user group that displays relevant information and quick access to essential functionalities.

3.  Head of Department Module:
   - Course Management: Allow the HoD to manage course offerings, assign teachers to courses, and update curriculum details.
   - Faculty Assignment: Enable the HoD to assign teachers to specific courses and monitor teaching assignments.
   - Student Performance Monitoring: Provide tools to analyze student performance data, including grades and attendance, to identify trends and areas for improvement.
   - Communication: Facilitate communication between the HoD, staff members, and students through announcements and messages.

4.  Student Module:
   - Personal Information: Allow students to view and update their personal details, contact information, and profile picture.
   - Course Enrollment: Provide the ability to search for and enroll in courses, view available electives, and manage their course schedule.
   - Assignment Submission: Enable students to submit assignments digitally and receive notifications about submission deadlines.
   - Grades and Progress: Display grades for assignments and overall courses, along with insights into their academic progress.

- Communication: Allow students to interact with teachers and peers, ask questions, and participate in class discussions.

5.  Staff Module:
   - Attendance Tracking: Provide staff members with tools to record student attendance, track absences, and manage attendance records.
   - Grading and Assessment: Allow staff to enter grades, evaluate assignments, and maintain accurate grade records.
   - Communication: Enable staff to communicate with other staff, students, and the HoD through announcements, messages, and notifications.
   - Class Management: Provide features for managing class schedules, room assignments, and curriculum materials.
   - Reporting: Allow staff to generate reports on attendance, grades, and student progress for analysis and decision-making.

6.  Common Features:
   - Secure Data Storage: Store sensitive student information, course details, grades, and other relevant data securely.
   - Notifications: Provide notification capabilities for announcements, assignments, upcoming events, and important dates.
   - Search and Filters: Enable users to search for courses, students, staff members, and other information using filters.
   - User Profiles: Allow users to create and manage their profiles, including updating personal information and preferences.


## Chapter 2

### 2.1 Overall Description


The "Student Management System" is a comprehensive digital solution designed to streamline and enhance the management of academic processes within educational institutions. Tailored to serve the needs of three primary user groups—Head of Department (HoD), students, and staff—the system provides an integrated platform for efficient administration, communication, and academic record keeping.

Objectives:
The primary objective of the "Student Management System" is to create a centralized and user-friendly environment that supports the unique requirements of each user group. By automating administrative tasks, improving communication, and enhancing data accuracy, the project aims to enhance the overall effectiveness and efficiency of educational institutions.

Features and Functionalities:

User Authentication and Role-based Access:
Users log in with secure credentials and are granted role-specific access to the system's features.
Administrators (HoD and staff) gain access to administrative tools, while students access their academic information.

Head of Department (HoD) Module:

Course Management: HoDs can oversee course offerings, assign instructors, and update curriculum details.

Faculty Assignment: HoDs assign teachers to specific courses and monitor teaching assignments.

Performance Monitoring: Analyze student grades, attendance, and trends to make informed decisions.

Communication: Communicate with staff members and students through announcements and messages.

Student Module:

Personal Information: Students access their profiles, update details, and manage contact information.
Course Enrollment: Enroll in courses, view electives, and manage their academic schedule.
Assignment Submission: Submit assignments digitally, receive notifications, and manage deadlines.
Grades and Progress: Monitor grades for assignments and courses to track academic progress.
Communication: Interact with teachers and peers, participate in discussions, and ask questions.

Staff Module:

      •	Attendance Tracking: Record student attendance, track absences, and maintain attendance records.
      •	Grading and Assessment: Enter grades, evaluate assignments, and manage grade records.
      •	Communication: Engage in announcements, messages, and notifications with other staff and students.
      •	Class Management: Manage class schedules, room assignments, and curriculum materials.
      •	Reporting: Generate reports on attendance, grades, and student performance for analysis.

Common Features:

      •	Secure Data Storage: Store sensitive student information, course details, and grades securely.
      •	Notifications: Provide notifications for announcements, assignments, and important dates.
      •	Search and Filters: Users can search for courses, students, and staff members using filters.
      •	User Profiles: Users can create and manage profiles, update information, and preferences.

Benefits:

The "Student Management System" offers numerous benefits, including:

      •	Efficiency: Streamlined administrative processes reduce manual work and enhance productivity.
      •	Accuracy: Centralized data management minimizes errors and ensures accurate records.
      •	Communication: Enhanced communication tools foster better interactions among users.
      •	Convenience: Students can access academic information and submit assignments online.
      •	Transparency: Users gain insight into student progress, attendance, and performance.
      •	Compliance: The system aligns with data protection regulations and privacy standards.

The "Student Management System" addresses the unique needs of HoDs, students, and staff members within educational institutions. By providing an integrated platform for academic management, communication, and record-keeping, the project contributes to a more efficient, organized, and effective educational environment.


 ## 2.2User Needs

Head of Department (HoD) User Needs:

      •	Course Management: HoDs require a system that allows them to efficiently manage course offerings, assign instructors, and update curriculum details according to academic requirements.
     •	Performance Insights: HoDs need access to real-time performance data to monitor student grades, attendance, and overall progress within their department.
     •	Faculty Assignment: They should be able to assign qualified instructors to specific courses and ensure balanced teaching assignments.
     •	Communication: HoDs need a platform to communicate important announcements, policies, and messages to staff members and students within their department.
     •	Data Analysis: Tools for analyzing student performance data help HoDs identify trends, areas for improvement, and make informed decisions.

Student User Needs:

      •	Course Information: Students require access to detailed course information, schedules, and prerequisites to make informed decisions during course selection.
      •	Assignment Submission: They need a system where they can submit assignments digitally, view submission deadlines, and track their progress.
      •	Grades and Progress: Students need a way to view their grades, assignment feedback, and overall academic progress.
      •	Communication: A platform for communication with teachers and peers, including discussion forums, helps clarify doubts and engage in collaborative learning.

      •	Personal Information: Access to personal profiles to update contact details, view academic history, and manage preferences is essential.

Staff User Needs:

      •	Attendance Tracking: Staff members need a tool to efficiently record student attendance, manage absences, and maintain accurate attendance records.
      •	Grading and Assessment: They require a system to manage and evaluate assignments, enter grades, and provide feedback to students.
      •	Communication: A platform for communicating with other staff members, students, and the HoD through announcements, messages, and notifications is crucial.
      •	Class Management: Staff members need tools to manage class schedules, assign rooms, and organize course materials.

Common Needs: 
Personal Email and password to register as a HOD or Staff or Student.

## 2.3 Operating Environment

The system will be web-based, accessible through modern web browsers on desktop computers and mobile devices. It will utilize a database management system to store and retrieve data, ensuring data integrity and security. The system will be developed using appropriate programming languages, frameworks, and technologies.

## 2.4 Constraints

      •	Security and Privacy: The system must adhere to strict security standards to protect sensitive student information. Encryption, user authentication, and authorization mechanisms must be implemented.
      •	Scalability: The system should be able to accommodate a growing number of students, staff members, and departments without compromising performance.
      •	Compatibility: The system should be compatible with various web browsers and devices to ensure widespread accessibility.
      •	Budget and Resources: The project must be developed within a specified budget and allocated resources, which may impact the scope and timeline.
      •	User Training: The system should be intuitive enough to require minimal training for users to navigate and perform tasks effectively.


## 2.5 Assumptions

      •	Hardware Infrastructure: It is assumed that the educational institution will provide the necessary hardware and network infrastructure to host and access the system.
      •	Internet Connectivity: Users will have reliable internet connectivity to access the system and perform necessary tasks.

      •	Data Accuracy: It is assumed that the data entered into the system is accurate and up-to-date. Data validation mechanisms will be in place to minimize errors.
      •	User Roles: The system will have three primary user roles: HoD, students, and staff. Additional roles or exceptions are not considered in this scope.
      •	Maintenance: Routine maintenance and updates will be conducted to ensure the system's smooth operation and to address any bugs or security vulnerabilities.

## Chapter 3

## 3.1 Functional Requirements
1.	As an administrator
I want to log in to the system with my own email and password.
So that, no one can enter into my account.
Confirmation:
•	Administrator needs to login with their email and password.
•	If wrong password is entered a notification will be sent to the administrator.
•	when the administrator clicks login the username and password will be verified by the database and then they will be able to see the system.

2.	As an administrator
I want to change my password whenever I want.
So that, I can make sure that my account is secured. 
Confirmation:
       • After successful login, user can be able to access the system. 
       • User can easily maintain and update the profile such as changing personal details and                                                           password.

3.	As an administrator
I want to update the attendance of the students.
So that, students can get their proper attendance.
Confirmation:
•	I can view the student attendance.
•	I can update the attendance of the student.

4.	As an administrator
I want to enroll new students to the course
So that, all students get their desired course
Confirmation:
•	I can view student’s enrollment
•	I can add students to the desired courses

5.	As an administrator
I want to add new staff, view new staff.
So that, campus can have a proper and clean environment.
Confirmation:
•	I can add new staff.
•	I can remove staffs if needed.
•	I can view staff.

6.	As an administrator
I want to see applications regarding leave of absence of both students and staff.
So that, I can give the leave to the students and staff.
Confirmation:
•	I can view applications regarding leave of absence of both students and staff.
•	I can allow the students and staff to get the leave after proper provided information.

7.	As an administrator
I want to update the payment of the students
So that, the students can check their current balance
Confirmation:
•	I can view the payment of the students
•	I can update the payment when the students clear their dues.



 1.	As a user
I want to login to the system with my personal account and password
So that, no one can enter to my account.
Confirmation:
•	User needs to login with their email and password.
•	If wrong password is entered a notification will be sent.
•	When the user clicks login the username and password will be verified by the database and then they will be able to use the system.
2.	As a user
I want to change my password whenever I want
So that, I can make sure that my account is secured.
Confirmation:
•	After successful login, user can be able to access the system.
•	User can easily maintain and update the profile such as changing personal details and password.
3.	As a user
I want to enroll my courses
So that, I can select my courses for the upcoming semester.
Confirmation:
•	I can enroll to different courses as per my need.
•	I can also delete courses if I feel like not doing that course for the following semester.
•	I can view courses that I have selected
•	I can also select timing of the courses
4.	As a user
I want to see my payment due
So that, I can see how much I need to pay.
Confirmation:
•	I can check my dues and payment history.
•	I can also do online payment.
5.	As a user
I want to check my attendance
So that, I can see how many classes I have missed.
Confirmation:
•	I want to check whether my attendance is missed or not.
•	I want to see my consecutive attendance missing.
6.	As a staff
I want to login to the system with my personal account and password
So that, no one can enter to my account.
Confirmation:
•	User needs to login with their email and password.
•	If wrong password is entered a notification will be sent.
•	When a staff clicks login the username and password will be verified by the database and then they will be able to use the system.
7.	As  a staff 
I want to apply for a leave of absence
So that, I can get leave for any emergency case.
Confirmation:
•	Staff can be able to write a leave of absence to the administrator.
•	Staff can also delete the leave of absence if necessary.
8.	As a staff
I want to take attendace of the students
So that, in absence of administrator I can update attendance.
Confirmation:
•	Staff can update the attendance of the student.
•	Staff can view the attendance of the student.




### 3.Dashboard
•Requirement: 
User as HOD: After successful log-in, HOD will see the dashboard. 
Confirmation: 
*Here he/she can see the total number of students, staffs, courses, subjects. 
*  In Students section, there will be 2 sections. One is “Add Student”, another is “View Student”. Here he or she can add students, and see total students. 
*  In Staff section, there will be 2 sections. One is “Add Staff”, another is “View Staff”. Here he or she can add Staff, and see total staff. 
* In Course section, there will be 2 sections. One is “Add course”, another is “View course”. Here he or she can add course, and see total course.
* In Subjects section, there will be 2 sections. One is “Add Subjects”, another is “View Subjects”. Here he or she can add subjects, and see total subjects.
* In Session section, there will be 2 sections. One is “Add session”, another is “View session”. Here he or she can add session, and see total session.
* In View Attendance section, HOD can give attendance and also can see all attendance of both students and staffs. 

* In Staff Feedback section, HOD can see the feedback which will give by staffs. 
* Also in dashboard, HOD can log out from log out section. 

User as Staff:After successful log in, Staff will see the dashboard.
Confirmation:
*  In Take Attendance section, staff can take attendance from this section. 
* In View/Update Attendance section, staff can see the total attendance and also can update attendance.
* In Add result section, staff can add students result. 
* In Apply leave section, staff can apply to left his or her job. 
*  In Feedback section, staff can give feedback to the HOD. 
* There will be a section called log out, from here, staff can log out. 

User as Student: After successful log in, Student will see the dashboard.
Confirmation: 
*  In Dashboard, student will see the total number of students, departments. 
* Here will be some section, like subjects, accounts, holiday, departments, Events, library. 
* There will be an Authentication section. Here students can log in, register, forgot password to reset password. 
* There will be sports section, here students can see the cultural programs, or sports events news. 
* In hostel section, student can take hostel, rooms etc. 
* In transport section, students can see the transport route etc. 



## 3.2 Non-Functional Requirement

Performance and Scalability:
• The app should seamlessly handle a substantial number of concurrent users, ensuring a smooth student management system experience.
• User interactions and page loading times should remain below 5-10 seconds, guaranteeing a responsive and efficient user experience.

Security And Data Protection
Ensuring the security and data protection of Student Management System is critical to protecting sensitive student information, maintaining trust and complying with privacy regulations. Here is an outline of the key security and data protection measures that will be implemented:

• User Authentication and Authorization: Implement strong authentication mechanisms such as username-password combinations or multi-factor authentication (MFA) to ensure that only authorized users can access the system.

• Implement role-based access control (RBAC) to grant appropriate permissions based on user roles (HoD, teacher, student, etc.) Regularly review and update user privileges to prevent unauthorized access.

• Secure Coding Practices: Conduct regular code reviews and security assessments to identify and address potential vulnerabilities

• Regular security updates: Keep the Software and all underlying frameworks, libraries and components up to date with the latest security patches. Implement an automated process for patch management to ensure timely updates.

• Data Minimization: Collect and store data necessary for the functioning of the system. Avoid unnecessary data retention to reduce potential risk.

• Data Access Control: Implement strict access controls to limit access to sensitive data to only authorized personnel Use logging and auditing processes to track data access and changes. Back up all data regularly to ensure it can be recovered in the event of data loss, or a security breach. Store backups in a secure location separate from the production environment.

• Privacy Policy and Compliance: Establish clear privacy policies that outline how student data will be collected, processed and used.


User Interface and Responsiveness:

• The user interface should be intuitively designed, prioritizing user-friendliness for users of all levels of expertise.

• The app should exhibit responsive behaviour, adapting to various devices and screen sizes to accommodate a broad user base.














