Use Case: User Login

**Actors:** Administrator, Staff, Student

**Preconditions:**
- The system is running and accessible.
- The user has a valid account (email and password).

**Postconditions:**
- The user is logged into the system and can access their respective dashboard.

**Steps:**
1. The user opens the web browser and navigates to the Student Management System login page.
2. The system presents a login form requesting the user's email and password.
3. The user enters their email and password.
4. The system verifies the user's credentials against the database.
5. If the credentials are correct, the system logs the user in and redirects them to their respective dashboard.
6. If the credentials are incorrect, the system displays an error message, and the user can retry the login.

Use Case: Change Password

**Actors:** Administrator, Staff, Student

**Preconditions:**
- The user is logged into the system.
- The user wants to change their password.

**Postconditions:**
- The user's password is updated.

**Steps:**
1. The user navigates to the "Change Password" section within their profile settings.
2. The system displays a form where the user can enter their current password and the new password.
3. The user enters their current password and the new desired password.
4. The system validates the current password to ensure it matches the user's account.
5. If the current password is correct, the system updates the password to the new one.
6. The system confirms the password change and logs the user out, requiring them to log in with the new password.

Use Case: Update Student Attendance

**Actors:** Administrator (HOD), Staff

**Preconditions:**
- The administrator is logged into the system.
- The administrator wants to update student attendance.

**Postconditions:**
- Student attendance records are updated.

**Steps:**
1. The administrator navigates to the "Update Student Attendance" section in the dashboard.
2. The system presents a list of courses or classes where attendance needs to be updated.
3. The administrator selects the course or class for which attendance should be updated.
4. The system displays a list of enrolled students for the selected course.
5. The administrator marks the attendance for each student (e.g., present, absent, late).
6. The system updates the attendance records in the database.
7. The administrator can review and save the attendance changes.

Use Case: Enroll New Students

**Actors:** Administrator (HOD)

**Preconditions:**
- The administrator is logged into the system.
- The administrator wants to enroll new students in courses.

**Postconditions:**
- New students are enrolled in selected courses.

**Steps:**
1. The administrator navigates to the "Enroll New Students" section in the dashboard.
2. The system presents a list of available courses and subjects.
3. The administrator selects the course or subject to which new students will be enrolled.
4. The system displays a list of prospective students who have applied or meet the enrollment criteria for the selected course.
5. The administrator selects the new students to be enrolled.
6. The system updates the enrollment records in the database, assigning the selected students to the chosen course.
7. The administrator can review and confirm the enrollments.

Certainly, let's expand on a few more use cases and their specifications from your Student Management System (SRS):

Use Case: Apply for Leave of Absence

**Actors:** Staff

**Preconditions:**
- The staff member is logged into the system.
- The staff member wishes to apply for a leave of absence.

**Postconditions:**
- A leave of absence application is submitted for approval.

**Steps:**
1. The staff member navigates to the "Apply for Leave" section in their dashboard.
2. The system displays a leave application form where the staff member can enter details.
3. The staff member provides information such as the leave start date, end date, reason for leave, and any additional comments.
4. After completing the form, the staff member submits the leave application.
5. The system records the leave application and sends a notification to the Head of Department (HoD) for approval.
6. The staff member can view the status of their leave application and any comments or decisions made by the HoD.

Use Case: View Attendance

**Actors:** Student

**Preconditions:**
- The student is logged into the system.
- The student wants to view their attendance records.

**Postconditions:**
- The student can see their attendance records.

**Steps:**
1. The student accesses the "View Attendance" section in their dashboard.
2. The system displays a list of courses or classes in which the student is enrolled.
3. The student selects the course or class for which they want to view attendance.
4. The system shows the attendance records for that course, including dates, status (present, absent, late), and any remarks.
5. The student can review their attendance history and see patterns or trends.

Use Case: Update Student Results

**Actors:** Staff

**Preconditions:**
- The staff member is logged into the system.
- The staff member wants to update student results.

**Postconditions:**
- Student results are updated in the system.

**Steps:**
1. The staff member goes to the "Update Student Results" section in their dashboard.
2. The system presents a list of courses or subjects for which results need to be updated.
3. The staff member selects the course or subject for which they want to enter results.
4. The system displays a list of enrolled students in the selected course or subject.
5. The staff member enters grades, marks, or assessment results for each student.
6. The system updates the student result records in the database.
7. The staff member can review and save the result changes.

Use Case: Communication (Messaging)

**Actors:** Administrator (HOD), Staff, Student

**Preconditions:**
- The user is logged into the system.
- The user wants to send or receive messages within the system.

**Postconditions:**
- Messages are sent and received within the system, and users can communicate effectively.

**Steps:**
1. The user accesses the "Communication" or "Messaging" section in their dashboard.
2. The system provides options to compose a new message or view incoming messages.
3. The user selects "Compose New Message" to send a message.
4. The user selects the recipient(s) from a list (e.g., other staff members, students, HOD).
5. The user writes the message and clicks "Send."
6. The system delivers the message to the recipient(s) and updates the message history.
7. Users can also view incoming messages, reply, and delete messages as needed.

Certainly, here are a few more expanded use cases and their specifications for your Student Management System:

Use Case: Generate Attendance Report

**Actors:** Administrator (HOD), Staff

**Preconditions:**
- The user is logged into the system.
- The user wants to generate an attendance report for a specific course or class.

**Postconditions:**
- An attendance report is generated and can be viewed or downloaded.

**Steps:**
1. The user navigates to the "Generate Attendance Report" section in their dashboard.
2. The system presents options to select the course or class for which the report is needed.
3. The user selects the desired course or class.
4. The system generates an attendance report, including details such as student names, dates, and attendance status.
5. The user can choose to view the report on the screen or download it as a PDF or Excel file.

Use Case: Update Course Information

**Actors:** Administrator (HOD)

**Preconditions:**
- The administrator is logged into the system.
- The administrator wants to update course information.

**Postconditions:**
- Course information is updated in the system.

**Steps:**
1. The administrator goes to the "Update Course Information" section in their dashboard.
2. The system displays a list of existing courses and their details.
3. The administrator selects the course they wish to update.
4. The system allows the administrator to modify course details such as course name, description, prerequisites, or schedule.
5. The administrator saves the changes, and the updated course information is reflected in the system.

Use Case: Submit Assignment

**Actors:** Student

**Preconditions:**
- The student is logged into the system.
- The student wants to submit an assignment for a specific course.

**Postconditions:**
- The assignment is successfully submitted to the instructor.

**Steps:**
1. The student accesses the "Submit Assignment" section in their dashboard.
2. The system displays a list of courses in which the student is enrolled.
3. The student selects the course for which they want to submit an assignment.
4. The system presents a list of assignments or tasks for that course.
5. The student selects the assignment they wish to submit.
6. The system allows the student to upload their assignment file or enter text.
7. The student submits the assignment.
8. The system confirms the submission and notifies the instructor.

Use Case: View Academic Progress

**Actors:** Student

**Preconditions:**
- The student is logged into the system.
- The student wants to view their academic progress.

**Postconditions:**
- The student can see an overview of their academic performance.

**Steps:**
1. The student goes to the "View Academic Progress" or "My Grades" section in their dashboard.
2. The system displays a list of courses the student is enrolled in.
3. The student selects a course to view their grades and progress.
4. The system shows the student's grades for assignments and assessments within that course.
5. The student can see their overall grade and any feedback provided by the instructor.
