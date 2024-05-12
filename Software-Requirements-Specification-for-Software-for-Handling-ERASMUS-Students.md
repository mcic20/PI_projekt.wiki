# Software Requirements Specification for Software for Handling ERASMUS Students
Course: Software Engineering

Academic Year: 2023

Author: Mateo Čić

Date: March 21, 2023.
## 1. Introduction
### 1.1. Purpose
The purpose of this document is to specify the requirements of a software solution for handling ERASMUS students. It is intended for individuals involved in the development and testing of the software solution, such as software architects, programmers, testers, and other persons involved in the development.
### 1.2 Extent
The European Office of Student Mobility organizes ERASMUS trips within the EU. Currently, it is a job with a lot of paperwork and unnecessarily time-consuming. The process starts with the application of the Faculty Program Administrator, which is then confirmed by the EOSM Administrator (FADF-0). This allows students from that faculty to apply for ERASMUS. After that, the student sends a motivational letter with personal information to the Program Administrator (MLSM-1). The FPA supplements the student's information related to his studies and confirms it (UVEPAR-2). Once the student is confirmed by the FPA of his faculty, the EOSM Admin sends the student the countries and faculties he can choose from (CPUF-3). Based on the EOSM Admin's proposal, the student chooses the countries and enrolls in the universities and faculties he wants. The selected countries must be prioritized (PLPUF-4). This is then sent to the EOSM Admin who decides which country the student will go to based on the student's ECTS points. When the EOSM Admin makes the selection, he sends it to the student, who must accept it (MPAD-5).
This process is quite complex because it requires a lot of paperwork and involves many people just to send one student to study abroad. The EOSM Admin would like to digitize this process and thus reduce its duration and complexity. The current problems with the process are that the student has to submit documents to different people who confirm them, which affects the complexity and duration of the process, the status of the document cannot be known until it is confirmed in physical form, and due to the circulation of a larger number of documents and people involved, the process takes quite a long time. Considering the purpose and functionality, the name of this software solution is Student Mobility Handler. Before, there was no system with this function, documents were submitted physically and approved physically. This system cannot be upgraded to an existing system. The system must not do anything outside of its domain. The system will not automatically fulfill requests; the user will do it, and the system will not automatically approve submitted documents, which must be approved by an authorized person. Additionally, this software will enable faster document flow, ultimately reducing the time required for processing and approving student requests. Users will have an easier process for sending and tracking the status of their documents, and authorized individuals will have faster and simpler access to the documents they need to approve. The software will also improve the security and protection of data because all documents will be stored in electronic form and protected from unauthorized access. Finally, this software will improve the efficiency and productivity of all involved in the student mobility process.
### 1.3 Definitions, acronyms and abbreviations
Below are listed and explained some terms that are not commonly used and may therefore be unfamiliar.

EOSM - European Office of Student Mobility. It deals with the organization of the ERASMUS program.

ERASMUS - A program that enables students to study abroad for a limited time.

FPA - Faculty Program Administrator. It deals with the organization of the ERASMUS program at the student's own faculty.

ECTS - European Credit Transfer and Accumulation System. Credits that a student accumulates during their studies.

DBSM - Database Management System

FADF-0 - Faculty Affiliation and Designation Form

MLSM-1 - Motivation Letter for Student Mobility

UVEPAR-2 - University Verification of ECTS Points and Academic Records

CPUF-3 - Catalogue of Partner Universities and Faculties

PLPUF-4 - Preference List of Partner Universities and Faculties

MPAD-5 - Mobility Program Acceptance Document
### 1.4 References 
The documents used in this requirement specification are:

* IEEE SRS template - it served as a template for the structure of this document.

* The document '[User Requirements - Handling ERASMUS Students](https://github.com/mcic20/PI_projekt/blob/master/User%20Requirements%20-%20Handling%20ERASMUS%20Students.pdf)' - it served as a basis for software requirements.

### 1.5 The structure of the document
In Chapter 2, we describe the relationship of the software with its users and its functions, as well as its relationship with other systems on the computer, i.e. the context in which this software solution exists.

Chapter 3 lists the functional requirements. They describe what the software solution should do and serve as guidelines for programmers and testers to design code and test cases.

Chapter 4 lists the non-functional requirements. Non-functional requirements are used by programmers/designers to choose an appropriate approach, architecture, and implementation technologies.

Chapter 5 shows a prototype of the user interface design. This demonstrates the user's interaction with the software.
## 2. General description
### 2.1 Product perspective
The Student Mobility Handler does not need to be a part of a larger system. All requests are focused on one observed process, and therefore this is a standalone solution. Currently, documentation was submitted physically and document solutions were physical, so this is not a replacement for an existing system because such a system does not exist. This software solution will contain a client application that users will use. Due to the need for multiple users who interact with each other, data needs to be stored, and interaction with the DBMS is required for that. One of the user requirements is to receive notifications via email when a document needs to be processed, so interaction with email web services is required.

The Student Mobility Handler will not need to directly use hardware or communication technologies.
### 2.2 Product Features
This software solution is expected to have the following functions:
* System login - login is required, as well as login as a person with different functions and authorization
* Data entry - data entry is one of the most important functions, it is necessary to enter the required data for the possibility of studying in the ERASMUS program
* Data display - it is necessary to display the entered data in order to decide on the continuation of the process
* Acceptance or rejection of submitted documents - it is necessary to be able to make a decision on submitted documents
* Sending notifications by email - it is necessary to be able to receive a notification when further work with documents in the system is required
* Creation of reports - it is necessary to be able to create reports such as reports on the number of students from a certain faculty.

### 2.3 User characteristics
The expected users of this software would be EOSM administrators, FPAs, and students applying for the ERASMUS program. Their level of education and computer literacy varies, but the complexity of the software should not be so great as to pose a problem for its use. The software would be used by students when applying for the ERASMUS program, entering additional information required for the process, selecting preferred universities and faculties, and approving the EOSM administrator's country selection. FPAs would use it during the application process as an FPA and when verifying and confirming student information. EOSM administrators would use it to confirm FPA, propose possible universities and faculties to students, and suggest a final country selection to the student. Not all users will have the same functions. 

EOSM administrators will have the ability to approve FPAs, propose possible countries and universities, and suggest a final country selection, as well as the ability to create reports. EOSM administrators will have the ability to view information about all users in the system.

FPAs will have the ability to register as an FPA and enter information about the student's study program, and will only have information about students from their faculty who have applied for the ERASMUS program.

Students will have the ability to log in to the system, enter necessary information, and have the ability to approve the EOSM administrator's final decision on the country of study. Students will only be able to see their own information.
### 2.4 Limitations
Student Mobility Handler is a software solution that serves to speed up and simplify the exchange of data between users. The data is stored in a database and any changes made to it are reflected in the database. There is one hardware-level limitation, the system must have internet access when working with the software. Due to the handling of students' private data, the software is expected to comply with GDPR regulations. Other characteristics should be suitable for working with the software. The client did not specify how the software should be developed.
### 2.5 Assumptions and dependencies
Documents used in this process (FADF-0, MLSM-1, UVEPAR-2, CPUF-3, PLPUF-4, MPAD-5) are predefined and based on a physical form. If there were any changes to their items, the documents prior to the change would remain valid, and the form for the following documents would be modified. The software components that Student Mobility Handler depends on are not subject to sudden and radical changes, so there should be no problem working with them.
### 2.6 The rest
All important and necessary aspects have already been mentioned, so there is no need for further explanation.
## 3. Functional requirements

|Identifier| FR-1|
|----------|-----|
| **Claim**|The system will only allow access to authorized personnel.|
| **Explanation**|The requirement exists because it is necessary to distinguish between users. Authorized users are only those who have registered in the system and have their own password and username. Login is required to identify who has logged in and what their permissions are, as there are different levels of permissions. Users will log in using email and password they provided during registration. If email adress or password, or both, are wrong, system will display ambiguous message "Your email adress or password is not correct.". This could prevent unauthorized access to users account. |
| **Method of verification**|Let's log in as a user with a student role. The user should only have student functions. Let's log in as a user with an FPA role. The user should only have FPA functions. Let's log in as an EOSM administrator user. The user should only have EOSM administrator functions.|
| **Priority [1-5]**|1|
| **Source/Origin**|EOSM Administrator,  User requirements|
| **Screen mockup**|![Prijava u sustav](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi1.png)|

|Identifier| FR-2|
|----------|-----|
| **Claim**|The system will allow entering data into the form.|
| **Explanation**|The requirement exists because one of the main tasks of the program is data entry. The user must be able to enter data into forms that will be further processed. The data entry will be manual. Data users will be entering is the same as on physical forms, execept data entered during registration will be autofilled on future forms. Users that will be entering data are: students, FPA and EOSM Admins. |
| **Method of verification**|The user enters data into the form. The entered data must be saved in the database and the data in the database must match the data entered through the form|
| **Priority [1-5]**|1|
| **Source/Origin**|EOSM Administrator,  User requirements|
| **Screen mockup**|![Unos podataka u sustav](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi2.png)|

|Identifier| FR-3|
|----------|-----|
| **Claim**|The system will allow users to view submitted forms.|
| **Explanation**|The requirement is necessary for the user to know what they have submitted. Upon confirming the form, the user cannot know its status if they do not see the form. Students will only see their own submitted forms. FPA will see submitted forms for students from his faculty. EOSM administrator will see all submitted forms. Submitted forms should have some indicator about its status. |
| **Method of verification**|The user submits the form. The submitted form should be visible to the user.|
| **Priority [1-5]**|1|
| **Source/Origin**|EOSM Administrator,  User requirements|
| **Screen mockup**|![Pregled predavnih obrazaca](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi3.png)|

|Identifier| FR-4|
|----------|-----|
| **Claim**|The system will allow the user to approve or reject submitted forms.|
| **Explanation**|This requirement is necessary in order to continue the process at all. Without confirmation or rejection of the form, the request would stop only at submission and the process could not be completed. To approve or reject form, users should have three buttons: one to approve form, one to reject and one to cancel if they don't want to do it at the moment. Users who can evaluate forms are: students (EOSM administrators final decision), FPA (Students sign up form) and EOSM administrators (Every other form).|
| **Method of verification**|The user confirms the submitted form. The confirmed form should be saved in the database as confirmed, and the next form should be displayed to another user. The user rejects the form. The rejected form should be saved in the database as such, and it should be displayed to another user that the form was rejected.|
| **Priority [1-5]**|1|
| **Source/Origin**|EOSM Administrator,  User requirements|
| **Screen mockup**|![Prihvaćanje predanih zahtjeva](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi4.png)|

|Identifier| FR-5|
|----------|-----|
| **Claim**| The system will allow the display of statistical data.|
| **Explanation**|The requirement is necessary for the user to see statistical data that is needed and important for them. The statistical data includes which countries, universities, and faculties draw the most interest from students, what university has the most faculties in the system, and what faculty has the most students registered in the system. Statistical data could be useful for future improvements of process. Users who can see statistical data are: FPA who can only view data concerning his faculty and EOSM administrator who can see all data.|
| **Method of verification**|The statistical data must be accurately displayed from the data in the database.|
| **Priority [1-5]**|3|
| **Source/Origin**|EOSM Administrator,  User requirements|
| **Screen mockup**|![Prikaz stat podataka](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi5.png)|

|Identifier| FR-6|
|----------|-----|
| **Claim**| The system will allow the creation of reports.|
| **Explanation**|This request is necessary to avoid manual creation of reports. The system will generate reports based on the data in the system. Reports may include: individual student report (showing student's data, choices, priorities and location selection), individual faculty report (data on foreign students currently studying there, registered students from that faculty), country report (data on foreign students studying in that country, residents of that country who have applied for the ERASMUS program). This is important function for FPA and EOSM administrators, so only they can use this function. If a specific student needs report about himself, he can contact FPA of his faculty.|
| **Method of verification**|The system generates a report. The data in that report should be in accordance with the actual data, and the data must correspond to those in the database.|
| **Priority [1-5]**|3|
| **Source/Origin**|EOSM Administrator,  User requirements|
| **Screen mockup**|![Report Creation](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi6.png)|


|Identifier| FR-7|
|----------|-----|
| **Claim**| The system will allow the user to change the data in the form up to 12 hours after submitting it.|
| **Explanation**|This requirement is necessary because errors can occur during data entry. We are dealing with official data, so accuracy is important, and if an error occurs, the form is not valid. It takes time to notice an error, so 12 hours is enough time if the form is reviewed some time after submission. Every user can edit their forms. but it must not be approved and must be within 12 hour time frame.|
| **Method of verification**|The submitted form should be reviewed and edited within 12 hours. Changes to the form should be reflected in the database. If the submitted form is attempted to be edited after 12 hours, the system should not allow changes to be made. If the form is confirmed, no changes should be allowed.|
| **Priority [1-5]**|1|
| **Source/Origin**|EOSM Administrator,  User requirements|
| **Screen mockup**|![Editing a submitted form](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi7.png)|



|Identifier| FR-8|
|----------|-----|
| **Claim**| The system will allow sending notifications to users via email when there is a change in the status of a form that is being processed.|
| **Explanation**|This requirement is necessary for the user to know the status of their form without having to be logged into the application. By receiving a notification via email, the user will know the status of their form even if they currently do not have access to the system. Only users who aren't using this software daily or who don't have that many submitted forms. Users that could get notiifications are students and FPA. EOSM administrators get too many submissions and getting email for each and every one is too much.|
| **Method of verification**|User confirms the form. Another user should receive a notification to the email they provided during registration.|
| **Priority [1-5]**|3|
| **Source/Origin**|EOSM Administrator,  User requirements|
| **Screen mockup**|![slanje email obavijesti](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi8.png)|



|Identifier| FR-9|
|----------|-----|
| **Claim**| The system will allow suggesting a list of possible universities based on the student's area of study.|
| **Explanation**|This request is necessary so that the EOSM administrator can more easily provide a list of possible countries, universities, and faculties to the student. Without this request, the EOSM administrator manually selects possible choices. There can be more than 10 choices, and the selection process can be time-consuming. System will generate list from available universities who have faculties in student's area of study. EOSM administrator should still look at that list and correct mistakes made by system. EOSM administrator can edit each item on the list.|
| **Method of verification**|The system generates a list of possible choices. The list must be in accordance with the student's area of study and it must display valid information.|
| **Priority [1-5]**|2|
| **Source/Origin**|EOSM Administrator,  User requirements|
| **Screen mockup**|![State suggestions](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi9.png)|

### 3.1 Apportioning of requirements
The initial version of the software will only contain priority 1 requests, which are:

* FR-1 - The system will only allow access to authorized personnel. 

* FR-2 - The system will allow entering data into the form.

* FR-3 - The system will allow users to view their own submitted forms.

* FR-4 - The system will allow the user to approve or reject submitted forms.

* FR-7 - The system will allow the user to change the data in the form up to 12 hours after submitting it.

The next versions of the software will include the following requests:

* FR-5 - The system will allow the display of statistical data.

* FR-6 - The system will allow the creation of reports.

* FR-8 - The system will allow sending notifications to users via email when there is a change in the status of a form that is being processed.

* FR-9 - The system will allow suggesting a list of possible universities based on the student's area of study.

## 4. Non-functional requirements
### 4.1. Software layout
| Identifier| Request|
| --------------| ------- |
|NFR-1 | The system will have a graphical interface. |

| Identifier| Request |
| --------------| ------- |
|NFR-2 | The system will use a color palette that is in line with the colors of the European Office of Student Mobility (primarily blue and white).|
### 4.2. Usability of software
There are no requests in this domain.
### 4.3. Software performance
There are no requests in this domain.
### 4.4 Software execution and
environment
| Identifier| Request|
| --------------| ------- |
|NFR-3 | The system should be able to run within Windows 10 or later. |
### 4.5 Security and privacy
There are no requests in this domain.
### 4.6 The rest
There are no requests in this domain.
## 5. Screenshots
### 5.1 Sign in to the system - FR-1
![Prijava u sustav](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi1.png)
### 5.2 Entering data into the system - FR-2
![Unos podataka u sustav](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi2.png)
### 5.3 Viewing submitted forms - FR-3
![Pregled predavnih obrazaca](https://github.com/mcic20/PI_projekt/blob/master/Documentation//pi3.png)
### 5.4 Accepting submitted form - FR-4
![Prihvaćanje predanih zahtjeva](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi4.png)
### 5.5 Display of statistical data - FR-5
![Prikaz stat podataka](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi5.png)
### 5.6 Creating a report - FR-6
![Report Creation](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi6.png)
### 5.7 Editing a submitted form - FR-7
![Editing a submitted form](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi7.png)
### 5.8 Sending email notification - FR-8
![slanje email obavijesti](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi8.png)
### 5.9 Generating university suggestions - FR-9
![State suggestions](https://github.com/mcic20/PI_projekt/blob/master/Documentation/pi9.png)