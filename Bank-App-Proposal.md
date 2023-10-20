# [CJJ](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#bank-app)

## [Part A: Project Requirements](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#part-a-project-requirements)

Determine and document the requirements for the business logic of your web application for the group project.

### [Introduction and Motivation](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#introduction-and-motivation)

The motivation for our bank mobile application is to make banking more convenient, efficient, and secure for users while also providing a platform for banks to innovate and better serve their customers. The ultimate goal is to enhance the overall banking experience and address the evolving needs and expectations of today's new generation. It provides access to account information, transactions, and various financial services 24/7, making banking more accessible and flexible for users.

## [Business Logic Requirements](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#business-logic-requirements)

### Data Needs ###

#### User Data ####
The application needs user data, including names, contact information, and account details (e.g., account numbers, balances, transaction history).

#### Transaction Data ####
It should store details of financial transactions, including transaction type, date, amount, and recipient/payer information.

#### Security Data ####
To ensure user authentication and security, the app should store user login credentials (encrypted) and session information.

#### Bill Payment Data ####
If the app supports bill payments, it should have a database of payee information, bill details, and payment history.

### User Interface Requirements ###

#### User Registration and Login ####
The app must have user-friendly registration and login screens with data validation for email addresses, passwords, and account numbers.

#### Dashboard ####
A well-organized dashboard displaying account balances, recent transactions, and personalized financial insights.

#### Transaction History ####
 Users should be able to view and search their transaction history, with options for filtering by date, type, and amount.

#### Fund Transfer ####
 A feature for transferring funds between accounts, requiring entry of recipient account details and transfer amounts.

#### Bill Payment ####
An interface for setting up and managing bill payments, with validation for payee information.

#### Profile Management ####
Users should be able to update their profile details, including contact information, password, and security settings.


### Key Required Operations ###

- Users should be able to securely log in to their accounts with valid credentials.
- Users must be able to check their account balances.
- The app should enable users to make various transactions, such as fund transfers, bill payments, and deposits.
- All sensitive data, including login credentials and transaction details, should be encrypted to ensure security.
- Error Handling: Proper handling of errors, like failed transactions, is essential, with clear error messages and recovery options.
- The app should provide options for users to enable or disable notifications for account activity and important alerts. (optional)

### Data Dependencies ###

- Transaction data is dependent on user profiles and must be linked to the corresponding user accounts.

- Bill payment services depend on stored payee data, including payee names and account numbers.

### Validity Constraints ###

- All user accounts must have a valid email address and password.
- All financial transactions must include mandatory fields like recipient information and transaction amount.
- Bill payment entries must include complete and accurate payee information.
- All user data, including login credentials, must be securely encrypted to protect against data breaches.

### Rules ###

- User accounts must have unique email addresses or account numbers.
- Transactions should not cause negative account balances. Sufficient funds must be available before a transaction is approved.
- Frequency: For recurring bill payments, there must be a rule for how frequently the payments are made (e.g., monthly, quarterly).
- Implement a rule for session timeout to ensure security if users are inactive for a specified period. (optional)

## [Part B: Interface Requirements](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#part-b-interface-requirements)

### [Interface Design](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#interface-design)

#### Overview

The way customers will get a brief summary of their finances.

![Image](https://i.ibb.co/hKfXWFw/overview.png)

#### Chequing Account

The main way for customers to control their Chequing accounts.

![Image](https://i.ibb.co/m9GssyC/chequing.png)

#### Savings Account

Provides a screen for customers to manage their Savings accounts.

![Image](https://i.ibb.co/QXgdzkh/savings.png)

#### Credit Cards

An overview of the customer's Credit Card information.

![Image](https://i.ibb.co/9vxM39M/credit.png)

#### Payment Transfer

The main way to transfer funds between the Chequing, Savings, and Credit Card accounts.

![Image](https://i.ibb.co/ZXQR633/transfer.png)

### [Application Features](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#application-features)

Describe the features of the application. A feature should be discussed in terms of the UI elements, user actions, the back-end functionality and the requirement(s) it is in service of. A feature should be indicated as a “Must-Have” or as a “Nice-to-Have”.

#### Summaries (Must-Have)

* The customer must have a way of obtaining their information in a quick and brief manner.
* An overview screen will be created for displaying the totals for each account type.
* The totals must be displayed in a way that makes it clear which accounts it is used to summarize.
* A Card featuring large Text elements for the totals and account types will display it in organized fashion.
* The summary information must be continually updated upon any changes to the data.

#### Tab Navigation (Must-Have)

* The customer must have a way of easily switching between the different account types.
* A navigation bar at the top featuring tabs for the individual accounts will be displayed.
* Will require the use of a Scaffold for displaying the tab items at the top of the app.
* The back-end functionality of this feature will require the use of the Compose Navigation dependency and the property set-up of controllers, hosts, maps, and routes.

#### Transfers (Must-Have)

* The customer must have a way to transfer funds between the Chequing, Savings, and Credit Card accounts.
* An individual screen for transfers will be created. It will show two drop-down menus to select which accounts to facilitate an exchange between.
* A TextField will be displayed for retrieving user input over how much the customer wants to transfer
* A 'Transfer' button will, on sufficient funds, activate the exchange.
* Back-end error validation to ensure that there are sufficient funds, so the customer does not overdraw from their accounts.
* On errors, a message must be displayed to indicate what went wrong.

#### Credit Card Payments (Must-Have)

* The customer must have a way of paying off their monthly credit card statements.
* A list of expenses that were made during a specific statement period will be displayed.
* Each individual expense will be listed by using Jetpack Compose's Lazy Column and Lazy Item elements.
* The information for the expenses, including dates, totals, and descriptions will be detailed.
* A 'Pay' button is featured for navigating to the payment transfer screen, allowing them to pay off their balance with funds from either the Chequing or Savings accounts.

#### Switch to Dark Mode (Nice-to-Have)

* Some way of allowing the customer to switch between light and dark modes on the app.
* A button can be displayed on the screen that allows them to toggle between 'Off' and 'On'.
* After a toggle event occurs, enable the settings on the back-end to make the boolean for a specific mode set to true.

### [Coding Techniques/technologies](https://github.com/AppDevOrganization/5A6-group-project/wiki/Bank-App-Proposal#coding-techniquestechnologies)

#### State

* The technique for remembering and changing the state of data.
* Information for the different accounts will be constantly updated, therefore it's necessary to keep track of any changes.
* Will require the use of the _'remember'_ function on a Mutable piece of data, such as an account total.

#### Navigation

* The technology for switching between different screens in the application.
* Will require the use of the Compose Navigation dependency.
* A NavController will be set up to facilitate the transfer between routes.
* Adding a NavHost and creating a navigation graph for the different endpoints of the application.

#### Material Theming

* The technology for handling the aesthetics of the application.
* Indicating the theme we wish to use via the Theme.kt file.
* Creating our own custom colors for the app and detailing them in the Color.kt file.
* Creating our own custom typography to write information through the Typography.kt file.
* Creating our own custom shapes to display the information via the Shape.kt file.
* Indicating the theme we wish to use via the Theme.kt file, allowing us to switch between different aesthetic types.

#### Re-Use of Composables

* A technique of displaying unique information through a set of common Composable elements.
* The more efficient way of creating screens for the application which have similar purposes.
* The Chequing and Savings accounts will be quite similar, and the re-use of their Composable screens will deter pointless code from clogging up memory and make the app faster to run.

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