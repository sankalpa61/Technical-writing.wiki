# Task 1. Context Diagram 
![CD](https://github.com/sankalpa61/Techical-writing/blob/main/context%20diagram.jpg)
# Task 2.Level 0 Data Flow Diagram (DFD)

# Task 3. Level 1 DFD
![L0](https://github.com/sankalpa61/Techical-writing/blob/main/level%201.jpg)
# Task 4. i) Entities and attributes
The different entities and attributes that can be identified in case of the student enrolment system for ABC University can be listed as follows:
## Enrolment entity:
* Enrolment_ID
* Student_ID
* Course_ID
* Enrolment_type
* Enrolment_fees
## Fees entity:
* Student_ID
* Course_ID
* Enrolment_type
* Student_Name
* Student_email
## Course Entity:
* Course_ID
* Enrolment_fees
* Course_subjects
* Student_ID
## Login entity:
* Student_ID
* Student_Password
* Login Username
* Course_ID
## Student Entity:
* Student_Name
* Student_ID
* Student_contact
* Student_email
* Course_ID
## Timetable entity:
* Course_subjects
* Student_ID
* Course_ID
* Subject_time
## Reports Entity:
* Student_ID
* Course_ID
* Perfromance_Reports
* Announcements 
* Notifications
## Administrators Entity
* User_ID
* User_Name
## Description
Each of the entities under the student enrolment system are to be stored into different tables within the database system. Each of the tables defined within tables include entities and attributes which consist of combination of the Primary and unique keys. Entities are binded with one another through the use of foreign keys which are shown in the following sections explaining the database design. 
# ii) ER diagram
![ER](https://github.com/sankalpa61/Techical-writing/blob/main/ER.jpg)
#
