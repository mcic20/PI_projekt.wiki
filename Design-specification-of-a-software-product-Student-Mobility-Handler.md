## Description of use cases
![Use Case Digram](https://github.com/mcic20/PI_projekt/blob/master/Documentation/Use%20Case%20Diagram1.jpg)

This use case diagram shows the main functions of the system. The <<include>> relationship for the login function is omitted for the sake of clarity. To perform any function, it is necessary to log in to the system. The "User" represents the parent of all users and contains functions that all other users should have. All users should have access to the display requests function, but the requests displayed differ among students, FPAs, and EOSM administrators. Students only see their own requests, FPAs see all requests at the faculty, and EOSM administrators see all requests. EOSM administrators have common functions such as creating reports and approving/rejecting requests, but there are differences among them. EOSM administrators can create reports relevant to all faculties, while FPA administrators can only create reports relevant to their own faculty. EOSM administrators approve/reject most requests, while FPA approves only the motivational letter and the application for the ERASMUS program.
##  Specification of use case Signing up faculty for ERASMUS program 
### Detailed specification of Signing up faculty for ERASMUS program
| Name | Description |
|------|-------------|
|**Name**|Signing up faculty for ERASMUS program|
|**Brief Description**|Signing up faculty for ERASMUS program means submitting a request by a faculty to apply for the program and selecting the FPA of that faculty. |
|**Participants**|Faculty Programme Administrator|
|**Triggers**|The user opens the sign up form.|
|**Precondition**|The user is logged into the system.|
|**System State after Successful Completion**|The user has submitted a request and is waiting for its approval. The status of the request is "submitted".|
|**Exceptions**|The data has been entered into the request, but the request has not been submitted.|
|**System State after Exception Occurs**|The status of request is "not sent due to error". User can resubmitt it during that session.|
|**Standard Process**|(1) The user requests to create a new request.  <br/> (2) The system displays an empty request form. <br/>(3)The user fills in the information about the faculty.<br/>(4) The user fills in the information about the FPA.<br/>(5) The user selects "submit".<br/>(6) The system saves the request.<br/>(7) The system sends the request to the EOSM administrator for a decision.|
|**Alternative Processes**|Not applicable.|
### Screen sketches involved in Signing up faculty for ERASMUS program
![uc1.1](https://github.com/mcic20/PI_projekt/blob/master/Documentation/uc1.1.png)
![uc1.2](https://github.com/mcic20/PI_projekt/blob/master/Documentation/uc1.2.png)
### Sequence diagram of Signing up faculty for ERASMUS program
![Sequence diagram](https://github.com/mcic20/PI_projekt/blob/master/Documentation/Sequence%20Diagram1.jpg)
### Activity diagram of Signing up faculty for ERASMUS program
![Activity Diagram UC1](https://github.com/mcic20/PI_projekt/blob/master/Documentation/Activity%20Diagram1.jpg)
### Class diagram of Signing up faculty for ERASMUS program
![Class diagram](https://github.com/mcic20/PI_projekt/blob/master/Documentation/Class%20Diagram1.jpg)
## Specification of use case Creating a list of available faculties
### Detailed specification of Creating a list of available faculties
| Name | Description |
|------|-------------|
|**Name**|Creating a list of available faculties|
|**Brief Description**|Creating a list of available faculties means that the EOSM administrator, based on the student's field of study, creates a list of faculties that the student can choose from. The system can recommend faculties, but the EOSM administrator may or may not choose that faculty. |
|**Participants**|EOSM administrator|
|**Triggers**|EOSM administrator presses the "create list of faculties" button.|
|**Precondition**|The user is logged into the system. <br/>Student has submitted previous forms.|
|**System State after Successful Completion**|The list of faculties is saved in the database and sent to the student for selection.|
|**Exceptions**|No faculty has been selected. |
|**System State after Exception Occurs**|The system displays a message that no faculty has been selected and asks the user to select at least one faculty to proceed with the process.|
|**Standard Process**|(1) EOSM administrator opens the interface for creating the list of available faculties.<br/>(2) The system displays a field for entering the student's field of study.<br/>(3) EOSM administrator enters the student's field of study.<br/>(4) The system searches the database of faculties and displays a list of faculties that offer programs in that field.<br/>(5) EOSM administrator reviews the list of faculties and can manually add or delete specific faculties as needed.<br/>(6) EOSM administrator saves the list of faculties.|
|**Alternative Processes**|Not applicable.|
### Screen sketches involved in Creating a list of available faculties
![uc2](https://github.com/mcic20/PI_projekt/blob/master/Documentation/uc2.png)
### Sequence diagram of Creating a list of available faculties
![seqdiagram2](https://github.com/mcic20/PI_projekt/blob/master/Documentation/Sequence%20Diagram2.jpg)
### Activity diagram of Creating a list of available faculties
![ad2](https://github.com/mcic20/PI_projekt/blob/master/Documentation/Activity%20diagram%202.jpg)
### Class diagram of Creating a list of available faculties
![classdiagram2](https://github.com/mcic20/PI_projekt/blob/master/Documentation/Class%20Diagram2.jpg)
## Complete class diagram
![classdigramcomplete](https://github.com/mcic20/PI_projekt/blob/master/Documentation/Class%20DiagramComplete.jpg)
## Complete data model (ER diagram)
![ERAModel](https://github.com/mcic20/PI_projekt/blob/master/Documentation/Entity%20Relationship%20Diagram1.jpg)