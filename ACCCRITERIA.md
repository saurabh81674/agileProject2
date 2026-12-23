
### 1. Role-Based Login & Authentication

* **Scenario: Valid login**
* **Given** a user is on the login page
* **When** they enter a valid email, password, and role
* **Then** they are redirected to their role-specific dashboard (Student, Teacher, Parent, or Admin).


* **Scenario: Invalid login**
* **Given** a user is on the login page
* **When** they enter the wrong password
* **Then** the system shows an error message and keeps them on the login page.



### 2. Class & Timetable Setup

* **Scenario: Create a valid timetable slot**
* **Given** an admin is on the timetable setup page
* **When** they assign a teacher, subject, class, day, and time with no conflicts
* **Then** the slot is saved and appears on the teacher's schedule.


* **Scenario: Duplicate slot clash**
* **Given** a teacher is already assigned to a lecture at 10:00 AM on Monday
* **When** the admin tries to assign the same teacher to another class at the same time
* **Then** the system blocks the save and shows a clash warning.



### 3. Daily Lecture Attendance Entry

* **Scenario: Submit attendance**
* **Given** a teacher opens their scheduled lecture
* **When** they mark students as Present, Absent, or Late and click Submit
* **Then** the attendance is saved for that date and lecture slot.


* **Scenario: Prevent duplicate submission**
* **Given** attendance has already been submitted for a lecture slot
* **When** the teacher tries to submit it again as a new entry
* **Then** the system prevents duplicate creation and prompts them to use Edit instead.



### 4. Edit & Audit Attendance Records

* **Scenario: Edit within allowed window**
* **Given** an attendance record was submitted within the allowed edit window
* **When** a teacher updates a student's status, enters a reason, and saves
* **Then** the record updates and logs the user, timestamp, old value, new value, and reason.


* **Scenario: Edit without reason**
* **Given** a teacher is editing a submitted record
* **When** they leave the reason field blank and click Save
* **Then** the system blocks the update and asks for a reason.



### 5. Student Attendance Dashboard

* **Scenario: View subject-wise attendance**
* **Given** a student is logged into their dashboard
* **When** they open the attendance summary
* **Then** they see total lectures held, attended, and the percentage for each subject.


* **Scenario: Low attendance highlight**
* **Given** a student's attendance in a subject is below 75%
* **When** they view the dashboard
* **Then** that subject is highlighted with an at-risk warning.



### 6. Leave & Medical Duty Requests

* **Scenario: Submit a leave request**
* **Given** a student is on the leave request page
* **When** they select dates, enter a reason, attach proof, and submit
* **Then** the request is saved with status **Pending**.


* **Scenario: Missing required details**
* **Given** a student is filling out a leave form
* **When** they submit without selecting dates or entering a reason
* **Then** the system shows a validation message and does not submit.



### 7. Leave Approval Workflow

* **Scenario: Approve a leave request**
* **Given** a teacher or admin views a **Pending** leave request
* **When** they add remarks and click **Approve**
* **Then** the status changes to **Approved** and the student can see the remarks.


* **Scenario: Reject a leave request**
* **Given** a teacher or admin views a **Pending** leave request
* **When** they add a reason and click **Reject**
* **Then** the status changes to **Rejected** and the student is notified.



### 8. Parent Attendance Alerts

* **Scenario: Absence alert**
* **Given** a parent has notifications enabled
* **When** their ward is marked Absent for the day or a lecture
* **Then** the parent receives one alert without duplicate messages for the same slot.


* **Scenario: Low attendance alert**
* **Given** a student's overall attendance drops below 75%
* **When** attendance is finalized
* **Then** the parent receives a threshold warning notification.



### 9. Defaulter & Exam Eligibility Reports

* **Scenario: Export defaulter list**
* **Given** an admin or HOD selects a class, date range, and 75% threshold
* **When** they click **Generate & Export**
* **Then** a CSV or PDF list of students below the threshold is downloaded.


* **Scenario: No defaulters found**
* **Given** all students meet the threshold for the selected period
* **When** the admin runs the report
* **Then** the system displays a "No defaulters found" message.



### 10. Backup, Data Integrity & Retention

* **Scenario: Successful backup**
* **Given** an admin triggers a manual or scheduled backup
* **When** the backup completes
* **Then** a timestamped backup file is stored and marked as **Successful**.


* **Scenario: Prevent orphan records**
* **Given** a student has existing attendance records
* **When** an admin tries to hard-delete that student
* **Then** the database constraint blocks deletion and suggests archiving instead.
