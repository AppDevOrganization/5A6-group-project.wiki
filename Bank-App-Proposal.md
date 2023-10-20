# [CJJ](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#bank-app)

## [Part A: Project Requirements](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#part-a-project-requirements)

Determine and document the requirements for the business logic of your web application for the group project.

### [Introduction and Motivation](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#introduction-and-motivation)

The motivation for our bank mobile application is to make banking more convenient, efficient, and secure for users while also providing a platform for banks to innovate and better serve their customers. The ultimate goal is to enhance the overall banking experience and address the evolving needs and expectations of today's new generation. It provides access to account information, transactions, and various financial services 24/7, making banking more accessible and flexible for users.

### [Business Logic Requirements](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#business-logic-requirements)

Data Needs:

User Data: The application needs user data, including names, contact information, and account details (e.g., account numbers, balances, transaction history).

Transaction Data: It should store details of financial transactions, including transaction type, date, amount, and recipient/payer information.

Security Data: To ensure user authentication and security, the app should store user login credentials (encrypted) and session information.

Location Data: If location-based services are offered (e.g., finding nearby ATMs or branches), the app may require access to the user's location data.

Bill Payment Data: If the app supports bill payments, it should have a database of payee information, bill details, and payment history.

User Interface Requirements:

User Registration and Login: The app must have user-friendly registration and login screens with data validation for email addresses, passwords, and account numbers.

Dashboard: A well-organized dashboard displaying account balances, recent transactions, and personalized financial insights.

Transaction History: Users should be able to view and search their transaction history, with options for filtering by date, type, and amount.

Fund Transfer: A feature for transferring funds between accounts, requiring entry of recipient account details and transfer amounts.

Bill Payment: An interface for setting up and managing bill payments, with validation for payee information.

Profile Management: Users should be able to update their profile details, including contact information, password, and security settings.

Customer Support: An easy way to contact customer support, which may involve submitting queries and attaching documents.

Key Required Operations:

User Authentication: Users should be able to securely log in to their accounts with valid credentials.

View Account Balances: Users must be able to check their account balances.

Transaction Execution: The app should enable users to make various transactions, such as fund transfers, bill payments, and deposits.

Data Encryption: All sensitive data, including login credentials and transaction details, should be encrypted to ensure security.

Notification Handling: The app should provide options for users to enable or disable notifications for account activity and important alerts.

Error Handling: Proper handling of errors, like failed transactions, is essential, with clear error messages and recovery options.

Data Dependencies:

User Profile and Transactions: Transaction data is dependent on user profiles and must be linked to the corresponding user accounts.

Bill Payment Data: Bill payment services depend on stored payee data, including payee names and account numbers.

Validity Constraints:

User Authentication: All user accounts must have a valid email address and password.

Transaction Validation: All financial transactions must include mandatory fields like recipient information and transaction amount.

Bill Payment Validation: Bill payment entries must include complete and accurate payee information.

Data Security: All user data, including login credentials, must be securely encrypted to protect against data breaches.

Rules:

Unique User Identification: User accounts must have unique email addresses or account numbers.

Transaction Consistency: Transactions should not cause negative account balances. Sufficient funds must be available before a transaction is approved.

Billing Frequency: For recurring bill payments, there must be a rule for how frequently the payments are made (e.g., monthly, quarterly).

Session Timeout: Implement a rule for session timeout to ensure security if users are inactive for a specified period.

Note: This is not a set of “features”. This is a description of your acceptance critera, that is, what your application needs to be able to do in order to be considered a success.

## [Part B: Interface Requirements](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#part-b-interface-requirements)

Design and document a proposal for a coherent, consistent application that will meet the business logic requirements defined in Part A, as well as the technical, functional and soft requirements of the project

### [Interface Design](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#interface-design)

Describe the inspiration for your interface design. Provide detailed mock-ups of the interface, sufficient to identify the aesthetics and key functionality. This section should clearly inform front-end development.
* A mock-up should be given for each key feature.
* Mockups may be created with computer software or hand-drawn.
### Overview
![Image](https://i.ibb.co/hKfXWFw/overview.png)
### Chequing Account
![Image](https://i.ibb.co/m9GssyC/chequing.png)
### Savings Account
![Image](https://i.ibb.co/QXgdzkh/savings.png)
### Credit Payment
![Image](https://i.ibb.co/9vxM39M/credit.png)
### Payment Transfer
![Image](https://i.ibb.co/ZXQR633/transfer.png)

### [Application Features](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#application-features)

Describe the features of the application. A feature should be discussed in terms of the UI elements, user actions, the back-end functionality and the requirement(s) it is in service of. A feature should be indicated as a “Must-Have” or as a “Nice-to-Have”.

### [Coding Techniques/technologies](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#coding-techniquestechnologies)

The core coding techniques and technologies that will be used should be documented. Document these even if they are largely in line with what we have done in class (i.e., state explicitly that you are using the Jetpack Compose framework). If you are planning to use methods not covered in class, document them in sufficient detail to inform development. Take a look at the [sample compose apps](https://github.com/android/compose-samples/tree/main) we saw in Milestone 1 for inspiration.

The goal of this design section is to be as comprehensive as possible in specifying what you will implement and how. But, you are allowed to adapt things as appropriate as development proceeds. E.g., a technique turns out to be too hard, a 3rd party tool doesn’t meet the need the way you thought it would, you identify a new technique that could add some interesting functionality, etc.

## [Part C: Project Planning](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#part-c-project-planning)

Create a development plan for successfully completing the project. The plan must include a timeline, a tasking plan and a coordination plan

### [Timeline](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#timeline)

Indicate the key milestones of the project. You will find the [course calendar](https://michaelhaaf.github.io/5A6-F23/about/calendar) and particularly the [Project Overview](https://michaelhaaf.github.io/5A6-F23/project/01-outline/) useful. Some key milestones to include in your timeline are:
* Milestone 3a: Nov 3
* Milestone 3b: Nov 17
* Milestone 4a: Dec 1
* Milestone 4b: Dec 7

Take into account Assignment deadlines from the calendar as well. Note: assignments 2-4 are designed to be complementary with project work — you will be honing skills that you can re-use/adapt for your project naturally throughout the semester. Most classes in late October and throughout November will be available for lab time, as we will have covered most course concepts. Take into account the [Academic Calendar](https://johnabbott.qc.ca/wp-content/uploads/2023/05/DAY_Academic-Calendar_2023-2024_Final_March_2023.pdf) in your planning.

### [Tasking plan](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#tasking-plan)

Indicate, as much as possible, all the tasks involved in the project and who those tasks are assigned to. You should break tasks up into subtasks as appropriate. For each task, create an issue on your GitHub Project that corresponds to that task. Each issue should be detailed with a short prose description at least one sentence long. As much as possible, indicate any dependencies between tasks.

Ideally, this section of your proposal can link to a set of issues you have created on GitHub.

All tasks should be assigned their own anticipated deadline. This is not a hard deadline, but should reflect dependencies and should guide your team’s priorities. For instance, “nice-to-Haves” should generally not be given priority over “must-haves”.

### [Coordination plan](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#coordination-plan)

Our team will mostly work on this project asynchronously, but we will discuss the changes we make before and after committing them. For our method of communication, we will be using Discord (text messaging and voice chat). A lot of the work we do will be done during the weekdays, while also dedicating some time on the weekends to work on the project. We will take advantage of class time to work on tasks and issues for the current milestone.

Indicate how your team will work together on this project, including coding coordination (e.g., git), document coordination (e.g., git, google doc, sharepoint, etc) and communication coordination (e.g., discord, in-person meetings, etc.). The coordination plan should include a schedule of planned meetings or shared coding sessions for ensuring the team stays on track.

Note: If the coordination plan does not feel like it will work for you (e.g., teammates want to work on the weekend but you have a part-time job), then this is the time to be up-front and tell them what you can commit to and what you can’t (e.g., willing to stay after class twice a week to meet since you can’t make weekends).