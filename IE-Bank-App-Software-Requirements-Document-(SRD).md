# 1.0 Introduction  
## Product Description  
The Bank Account Management System is being developed to enhance the online banking experience for IE Bank Corp. This software upgrade aims to provide a more user-friendly interface and additional features, improving account management and user interaction. The primary objectives of this project are as follows:

<img width="1238" alt="Screenshot 2023-10-15 at 23 50 02" src="https://github.com/beaamoo/ie-bank-be/assets/118908954/78515321-4221-4edb-b49d-bf9814734528">

**Project Objectives**

- **Enhanced User Experience:** Create an intuitive, efficient, and aesthetically pleasing web application that is easy for customers to navigate and interact with.
- **Expanded Functionality:** Extend the existing application with new features, including a home page and account creation with additional parameters such as country selection.

**Key Features and Capabilities**
| Feature                       | Description                                                                                             |
|-------------------------------|---------------------------------------------------------------------------------------------------------|
| Homepage Addition              | The upgrade will include a dedicated homepage that serves as the landing page for users. It will offer an overview of key account information and provide easy access to account-related actions. |
| Account Creation               | The upgrade will enable customers to create new bank accounts through the web application. Customers will be able to specify account details, including account name, currency, and country, providing a more customizable and localized experience. |
| Integration with IE Bank API   | The web application will interface with IE Bank's API on the backend to ensure real-time data retrieval and synchronization with the bank's core systems.    |
| PostgreSQL Database            | The application will store and manage customer account data in a PostgreSQL database, ensuring data integrity and reliability. |

**Technical Debt and Application Improvement**
| Improvement                     | Description                                                                                                                                                                                                                                                                                                                                   |
|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Unit and Functional Testing      | Unit tests and functional tests will be developed for the backend API code to maintain code quality and minimize the risk of regressions. These tests will ensure the correct functioning of new features and facilitate future updates and modifications with confidence.                                                            |
| GitHub Flow                      | The upgrade will adopt the GitHub Flow as the branch-based workflow strategy. This approach promotes collaboration, code review, and robust version control. It enables efficient feature development and bug fixing while maintaining code quality through pull requests and continuous integration.                 |
| Azure Application Insights       | Azure Application Insights will be integrated to proactively monitor the application and identify performance bottlenecks, errors, and user behavior. This monitoring solution will provide valuable insights into the application's usage, performance, and reliability, enabling prompt issue resolution and performance optimization.   |
| User Acceptance Testing (UAT) Environment | A dedicated User Acceptance Testing (UAT) environment will be deployed to thoroughly test the application before releasing it to production. This environment will closely mimic the Production Environment, enabling comprehensive testing of new features and configurations, ensuring that the upgrade meets the highest standards of quality and reliability.  |


## Project Rationale
The decision to develop this software upgrade is rooted in the need to remain competitive and meet the evolving demands of IE Bank Corp's customer base. The addition of a homepage and account creation functionality with extended attributes, such as the country, aligns with the expectations for a modern online banking experience. Furthermore, the strategic approach to technical debt, comprehensive testing, a streamlined development workflow, application monitoring, and meticulous testing environments underscores the commitment to not only improving customer experience but also ensuring the application's robustness, security, and long-term sustainability.

# 2.0 Team Members
- **Performing Organizations and their Responsibilities:** 
**Project Lead:** Beatrice Mossberg, Software Engineer, responsible for overseeing and developing the upgrade to the existing IE Bank Account Management Application.

- **Original Developer:** Alvaro Guadamillas Herranz, Senior Software Engineer, the original developer of the application and an integral member of the team for knowledge transfer and consultation on the existing codebase.

**Technical Management and Control:** 

The project will follow the GitHub Flow, with version control, code review, and pull request-based development. This approach ensures collaboration, code quality, and progress tracking. The project will embrace agile principles, facilitating adaptability to changing requirements and encouraging regular communication between team members. The team will adhere to industry standards and best practices in software development, ensuring code quality, security, and maintainability. Unit and functional testing will be integral to the development process. A detailed project plan will be created, outlining the timeline, milestones, and cost estimates. Regular reviews will be conducted to ensure adherence to these parameters.

# 3.0 Assumptions, Constraints, Schedule and Design 
## 3.1 Assumptions  
The success of the IE Bank Account Management System software upgrade is contingent upon several key assumptions that need to be met. These assumptions encompass various aspects, including technology, personnel, and resources. Should any of these assumptions change, the project requirements may also be affected. The following assumptions have been identified:

- **Availability of Required Hardware and Software Platform:** The hardware and software platforms necessary for the development, testing, and deployment of the upgraded software will remain accessible and compatible throughout the project's lifecycle.

- **Stability in Technological Developments:** The current technological stack and dependencies will remain relatively stable during the project's development. There will be no significant, disruptive changes in the technologies or tools used.

- **Availability of Skilled Personnel:** The team members, including student developers and the original developer, will remain available throughout the project timeline and will possess the required technical skills and expertise.

- **Availability of Specific Equipment and Tools:** Specialized equipment or tools necessary for the development and testing processes will remain accessible and operational.

- **Consistency in Regulatory and Compliance Requirements:** The legal and regulatory landscape applicable to the banking industry and software development will remain consistent, and there will be no unexpected changes that require adjustments to the application.

## 3.2 Constraints  
The IE Bank Account Management System software upgrade faces several high-level constraints that shape the design and development process. These constraints are essential considerations for the project and may influence the design and implementation of the software. The identified constraints include:

### Standards Imposed on Solution
- **Backend:** The backend system is developed using Flask and relies on SQLAlchemy for database operations. It also uses CORS for handling cross-origin requests.

- **Frontend:** The frontend is constructed usingVue.js, with BootstrapVue integrated for UI components, serving as the framework for creating various webpages for end-users and managing interactions with the backend.

- **Infrastructure:** To provision the necessary resources on Azure, we utilize Bicep technologies, streamlining resource deployment.

- Furthermore, GitHub serves as our version control repository, housing all application code. GitHub Actions automates resource creation and deployment to Azure. Azure remains our chosen cloud platform for hosting and managing the mentioned resources.

### Preferred Software Programming Language(s)
 
The project is required to utilize JavaScript (Vue.js framework) for the front end and Python (Flask framework) for the backend.

### Time Constraints
The project's delivery deadline is set for October 15th at 11:59 pm. Additionally, resource allocation is restricted to the predefined resource group assigned to the developers.

### Budget
As a student project the upgrade is subject to budgetary limitations, and cost control is essential throughout the development cycle.

### Required Development Tools
- Backend: Flask, SQLAlchemy
- Frontend: Vue.js, BootstrapVue
- Infrastructure: Bicep for Azure deployment

### Handling of Security Requirements
- The backend system uses environment variables for configuration, which can include sensitive information like database credentials.
- The infrastructure files indicate the use of secure parameters, especially for database-related configurations.

### Potential Risks
- Database Security: Ensuring the security of the database, considering the handling of sensitive bank account information.
- Deployment: Potential issues during deployment to Azure, especially in the case of incorrect configurations.

### Policy and Compliance
The system is required to comply with banking regulations and data protection policies, with a particular emphasis on the handling of user data and transactions.

In essence, these requirements establish the boundaries within which the banking system functions. It is imperative that developers, DevOps personnel, and Software Engineers possess a thorough understanding of these requirements to guarantee the system's successful development, deployment, and operation.

## 3.3 Schedule  

| Task                                     | Schedule                               |
|------------------------------------------|----------------------------------------|
| 1. Requirements Analysis and Refinement   | September 10th to September 20th      |
| 2. Technical Debt Assessment and Refactoring | September 21st to September 30th   |
| 3. Homepage Design and Implementation    | October 1st to October 7th            |
| 4. Account Creation Feature Development  | October 8th to October 15th           |
| 5. Unit and Functional Testing            | September 26th to October 8th         |
| 6. Integration with IE Bank API           | October 10th to October 15th          |
| 7. Deployment of User Acceptance Testing (UAT) Environment | October 11th to October 15th |

<img width="865" alt="Screenshot 2023-10-15 at 15 52 44" src="https://github.com/beaamoo/ie-bank-be/assets/118908954/c9f011f4-84d6-4341-aa22-041e23535854">

| Milestones                                  | Completion Date  |
|--------------------------------------------|------------------|
| Requirements Document Refinement Completed  | September 20th   |
| Technical Debt Assessment and Refactoring Complete | September 30th |
| Homepage and Account Creation Features Developed | October 7th   |
| Unit and Functional Testing Completed      | October 8th      |
| Integration with IE Bank API Successfully Achieved | October 14th |
| User Acceptance Testing (UAT) Environment Deployed | October 14th |


# 4.0 General System Description  
## 4.1 System Context  
The application comprises three primary components:

- **Back End (ie-bank-be):** This component handles the server-side operations, including API functionalities, database management, and business logic. It interacts with the Front End and interfaces with the Infrastructure components through APIs.

- **Front End (ie-bank-fe):** The front end provides the user interface and user experience for customers. It interfaces with the Back End using HTTP requests and presents information to users through a web browser.

- **Infrastructure (ie-bank-infra):** The infrastructure component is responsible for deployment and cloud resources. It plays a pivotal role in ensuring the availability, scalability, and reliability of the application.

These components work together to provide a complete banking management system. Interfaces between the Back End and Front End, as well as between the application and the Infrastructure, are maintained through HTTP API calls.

## 4.2 System Environments  
- **Local Environment:** Where the app is developed and tested locally.

- **Development Environment:** Where the application is designed, coded, and tested by developers.

- **User Acceptance Testing (UAT) Environment:** Mimics the production environment for pre-release testing.

- **Local Environment:** The live environment where customers access the application for their banking needs, is a possible future integration not primarily part of the update described here.

## 4.3 User Characteristics  

- **Input Display and User Interface:** The software provides an intuitive, straight forward and user-friendly interface, using Vue.js, intended for users responsible for managing bank accounts. It must be possible to navigate from the Home page to the Accounts page. At the Accounts page it must be possible to  display all accounts and their account balance as well as add a new account with name, currency, and country. 

**- Operator Control Requirements:** The backend offers a range of API endpoints for performing CRUD operations on bank accounts, guaranteeing that operators possess complete authority over data administration.

- **User Operations and Practices**: Users are capable of creating, viewing, modifying, and erasing bank accounts. Their operations and practices guide the software's design and functionality, ensuring efficient and secure account management. 

## 4.4 Operational Scenarios 
 
| **Operational Scenario**              | **Description**                                                                                                                                                                                                                        |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Normal Operation                    | Application operates under typical day-to-day conditions, users interact with the front end, and the system interfaces seamlessly with the infrastructure component.                                                          |
| Disaster Recovery                   | Ensures rapid system restoration in the event of a catastrophic incident, leveraging infrastructure components for data protection and recovery, reducing downtime, and maintaining business continuity. |
| System Standby During Maintenance   | Allows for system updates and maintenance, temporarily transitioning to standby mode to prevent disruptions. Customer-facing operations continue, while administrative tasks are paused.                 |
| Debugging Sessions                  | Provides development and test environments for troubleshooting and issue identification. Front end and back end components offer tools and interfaces for maintaining code quality.              |


## 4.5 Standards, Procedures, and Processes Used in this Project  
- **Documentation and Guidance:**
  - The repository provides developers with README files and inline comments for assistance.

- **Software Coding Standards:**
  - The backend, developed in Python, adheres to PEP 8 coding standards.
  - The frontend, developed in JavaScript, follows ES6 standards.

- **Reports:**
  - The system generates error logs and performance reports for continuous monitoring.

- **Review Standards & Git Branching Strategy:**
  - Prior to merging changes into the main branch, it's mandatory to have pull requests accompanied by code reviews to ensure code quality and functionality.
  - There's also a requirement for successful deployments in other branches before merging them into the main branch.
  - Additionally, signed commits are necessary when submitting pull requests to the main branch.

# 5.0 Functional Requirements

## Business Functions
  - **Account Management:** Users have the ability to create, read, update, and delete bank accounts.
  - **Transaction Management:** Users can access transaction histories and conduct fund transfers between accounts.

## Engineering Algorithms and Business Rules
  - Standard CRUD operations are employed for account management.
  - Transactions are timestamped and recorded in chronological order.
  - Atomic fund transfers between accounts ensure data consistency.

## Sources of Inputs
  - Manual Data Entry: Users input data through the frontend, including tasks like creating accounts or initiating transactions.
  - Backend API: Data is retrieved from the backend using API calls from the frontend.

## Input Validity and Validation
  - Account creation inputs (e.g., account number and user details) undergo validation for format and uniqueness.
  - Transaction amounts are scrutinized for validity to prevent negative balances.

## Processing Requirements
  - Validity Checks: The system verifies sufficient funds and valid account numbers before processing transactions.
  - Sequence of Operations: Transactions are processed in the order of receipt.
  - Error Handling: Appropriate error messages are displayed to users in case of invalid inputs or system errors.
  - Degraded Operations: In the event of system failures, a recovery mode safeguards data integrity and availability.

## Outputs
  - Account Details: Users can access their account details, including balance and transaction history.
  - Transaction Receipts: Users receive detailed receipts after each transaction.


## 5.6 Requirements Traceability Matrix (RTM)

| Requirement ID | Description                   | Source File/Module              | Status       |
| -------------- | ----------------------------- | ------------------------------- | ------------ |
| FR-01          | Account Creation              | backend/iebank_api/routes.py    | Implemented  |
| FR-02          | Transaction Management        | backend/iebank_api/routes.py    | Implemented  |
| FR-03          | Input Validation               | backend/iebank_api/models.py    | Implemented  |
| FR-04          | Error Handling                | backend/iebank_api/routes.py    | Implemented  |
| FR-05          | Display Account Details       | frontend/src/App.vue            | Implemented  |
| FR-06          | Display Transaction Receipts  | frontend/src/App.vue            | Implemented  |

The RTM plays a crucial role in verifying the implementation of every functional requirement and establishing a clear link between each requirement and its source within the software.

# 6.0 Interface Requirements 
The bank system connects with users and potentially external systems or hardware devices. These are the primary interfaces:

## User Interfaces
Frontend Web User Interface: The primary user interaction platform, created with Vue.js, offers an engaging environment for managing bank accounts. Users can perform the following actions:

- Account management: Create, view, update, and delete bank accounts.
- Transaction handling: Initiate and view transactions.
- Access account information: View account details and transaction history.

## External Interfaces
Backend API Interaction: The frontend communicates with the backend through a series of API endpoints, facilitating:

- Retrieving account information.
- Bank account CRUD operations.
- Transaction management.

**Database Interface:** The backend system connects to a database for storing and retrieving bank account and transaction-related data. SQLAlchemy is employed for database operations, ensuring smooth interactions.

**Infrastructure Interface:** The system integrates with Azure for deployment. Bicep-defined infrastructure-as-code files specify the necessary Azure resources and configurations for application deployment.

Although this bank system doesn't involve interactions with external hardware devices or other application systems, these interfaces remain essential for the proper operation and deployment of the bank system.

 
# 7.0 Data Management 

## 7.1 Data Sources and Repositories: 
The IE Corp Bank Management Application relies on specific data sources and repositories to function effectively.

**Data Sources:**
User Inputs: Data is sourced primarily from user inputs through the frontend. These inputs include account information, transactions, and settings.

IE Bank API: The external IE Bank API serves as a vital data source, providing real-time account and transaction data for display and management.

**Data Repositories:**
PostgreSQL Database (ie-bank-be.db): The application's primary data repository, where customer and account data is stored. The database tables house information such as account details, transaction logs, and user profiles.

## 7.2 Data Retention, Archival, and Warehousing: 

Data Retention: The system must retain transaction data for a specified duration, typically as required by regulatory authorities. This data retention policy ensures that historical transactions and account information are accessible when needed.

Data Archival: Archival processes are in place to move historical data to secondary storage for long-term preservation. Archiving ensures that historical data remains accessible for auditing and reporting.

Data Warehousing: While not explicitly mentioned in the structure, the application may include data warehousing capabilities for storing and aggregating historical data, which can be used for analytics, business intelligence, and reporting purposes. 

# 8.0 Operational Requirements  

## 8.1 Security, Availability, Reliability, Recoverability and Business Continuity

## Security

At this stage the application is designed to perform the primary functions with loose security requirements. In future upgrades could include meet stringent security requirements such as:

- Authentication: The system should have a secure authentication mechanism to ensure that only authorized users can access their bank accounts.

- Authorization: Once authenticated, users should have specific permissions based on their roles, ensuring they can only perform actions they are authorized to

- Data Encryption: Sensitive data, including passwords and transaction data, must be encrypted both in transit and at rest to protect against unauthorized access.

## Availability

- **Primary Availability:** The application should be available for IE Corp users during normal business hours and extended hours for core services.

- **Scheduled Maintenance:** Maintenance windows are established during off-peak hours to minimize customer disruption. Routine maintenance and updates should be transparent to users.

- **Recovery Time Objective (RTO):** In the event of an outage, the application should aim to recover and be operational within a defined timeframe, minimizing downtime.

## Reliability

**Processing Reliability:** The system is expected to process transactions and operations correctly and completely without unexpected failures or crashes.

**Fault Tolerance:** The application must be able to handle common faults gracefully, such as network issues, without impacting the user experience.

## Recoverability

- **Data Restoration:** Data must be restorable in case of data corruption or loss.

- **System Restoration:** The application should be capable of restoring normal functions in the event of a system failure.

- **Recovery Time:** In the event of a system failure, recovery processes should aim to restore full functionality within a defined time period.

## Business Continuity
- Resumption of Normal Service: The system should be able to resume normal operations as quickly as possible.
- Critical Functionality: Critical functions, such as access to essential account data, must be prioritized and available during recovery.
- Data Protection: Measures should be in place to protect customer and transaction data during catastrophic events, ensuring data integrity.

## Maintenance and Support 

Maintenance and support requirements are integral to the application's ongoing operation and development. These include:

- Regular Updates: The application should receive regular updates to fix bugs, enhance security, and add new features.
- Technical Support: Users and administrators should have access to technical support to address issues and inquiries.
- Documentation: Comprehensive documentation is essential for maintaining the application and providing users with guidance.

## 8.3 Performance, Capacity and Scalability  

## Static and Dynamic Numerical Requirements

- **Number of Simultaneous Users:** The system should support simultaneous users without degrading performance.

- **Size of Tables:** The database should efficiently manage tables with a specific tasks or transactions per unit of time without performance degradation.

## Capacity and Scalability

- **Capacity Requirements:** The system should meet expected volumes and capacities of major business transactions for at least 3-5 years. These volumes should account for current and anticipated growth in business transactions.

- **Scalability:** The application's architecture should allow for easy expansion to accommodate growing workloads, ensuring the ability to handle increased transaction volumes in the future.

## 8.4 Technical Reviews, Audits, and Walk-Through 
In line with the schedule of milestones and deliverables for the IE Corp Bank Management Application, a series of technical reviews, audits, and walk-throughs have been planned to ensure that the software meets quality, security, and compliance standards.

- **Review Meetings:** Review meetings occur at defined intervals during the development and maintenance phases.

- **Pass/Fail Criteria:** Each review or audit has specific pass/fail criteria to ensure that the application meets defined quality standards.

- **Number of Task/Transactions:** The application should handle a certain number of records.  

## Schedule for Review Meetings

### Requirements Document Refinement Review

| Schedule      | Description                                                | Pass/Fail Criteria                                       |
|---------------|------------------------------------------------------------|----------------------------------------------------------|
| September 20th | Review focuses on refining and completing the requirements document to ensure alignment with project goals. | Comprehensive, accurate, and aligned requirements document. Address any missing or ambiguous requirements. |

### Technical Debt Assessment and Refactoring Review

| Schedule      | Description                                                | Pass/Fail Criteria                                       |
|---------------|------------------------------------------------------------|----------------------------------------------------------|
| September 30th | Review centers on assessing and addressing technical debt in the codebase, aiming to improve code quality and efficiency. | Identification and planned resolution of technical debt items. Evident code quality and performance improvements. |

### Homepage and Account Creation Features Development Review

| Schedule      | Description                                                | Pass/Fail Criteria                                       |
|---------------|------------------------------------------------------------|----------------------------------------------------------|
| October 7th | Review assesses the development of the homepage and account creation features in the front-end component, focusing on design adherence and functionality. | Development of homepage and account creation features as per specifications, without major functionality gaps or issues. |

# 9.0 Software Modeling

## 9.1 Use Case and Sequential model

| Use Case ID | Use Case Description | User Flow | Backend File/Module | Database Interaction |
|-------------|-----------------------|-----------|----------------------|----------------------|
| UC-001      | **Add Bank Account** | 1. User selects "Add Bank Account" option.<br>2. User provides Currency, Name, Country.<br>3. User submits the information.<br>4. Backend processes the request to create a new account.<br>5. Confirmation message is displayed to the user. | `iebank_api/routes.py` | SQLAlchemy |
| UC-002      | **Delete Bank Account** | 1. User selects "Delete Bank Account" option.<br>2. User selects the account to delete.<br>3. User confirms the deletion.<br>4. Backend processes the request to delete the account.<br>5. Confirmation message is displayed to the user. | `iebank_api/routes.py` | SQLAlchemy |
| UC-003      | **Edit Bank Account** | 1. User selects "Edit Bank Account" option.<br>2. User selects the account to edit.<br>3. User modifies Currency, Name, or Country.<br>4. Backend processes the request to edit the account.<br>5. Confirmation message is displayed to the user. | `iebank_api/routes.py` | SQLAlchemy |
| UC-004      | **View Bank Account Details** | 1. User selects "View Bank Account Details" option.<br>2. User selects the account to view.<br>3. Backend fetches the account details.<br>4. Currency, Name, and Country are displayed to the user. | `iebank_api/routes.py` | SQLAlchemy |

**Alternative Flows:**

- In case a bank account with the provided email already exists, the system will generate an error message, and the use case will revert to step 1.

**Extension Points:** There are no extension points identified for this particular use case.

**Preconditions:** The user does not currently possess a bank account associated with the provided email.

**Postconditions:** Following the successful execution of this use case, the user will have a functional bank account, enabling them to conduct transactions.

Business Rules:

- Users can maintain multiple bank accounts, but each account must be linked to a distinct email address.

- The initial deposit amount is required to exceed a predefined minimum value.

## 9.2 Class Model
**Class Model: Account**

The core data structure in the bank system is centered around the "Account" class. Below is a breakdown of this class model:

**Attributes:**

- `id`: A unique identifier for each account.
- `name`: The account holder's name.
- `account_number`: A unique 20-digit account number assigned to each account.
- `balance`: The current account balance, initialized to 0.0 by default.
- `currency`: The account's currency type, with a default value of "€."
- `country`: The country where the bank account is registered.
- `status`: The account's status, with a default value of "Active."
- `created_at`: A timestamp indicating the account's creation time.

**Methods:**

- `__repr__`: Generates a string representation of the account, primarily displaying the account number.
- `__init__`: Initializes the account with a name and currency. It also generates a random 20-digit account number and sets default values for balance and status.

This class model serves as the fundamental structure for managing bank accounts within the system. It encapsulates the crucial attributes and behaviours associated with a bank account.

<img width="401" alt="Screenshot 2023-10-15 at 23 37 43" src="https://github.com/beaamoo/ie-bank-be/assets/118908954/eeee1ef4-0883-4bcf-b3e5-8e352a4fb6bc">

### Class Diagram

<img width="541" alt="Screenshot 2023-10-15 at 23 59 21" src="https://github.com/beaamoo/ie-bank-be/assets/118908954/75aa2d34-9a4a-4ca4-b73d-3e6dea3f2035">

# 10.0 SQA Requirements 
**8. Software Quality Assurance (SQA) Requirements**

## 10.1 Quality Plan**

While specific procedures may be outlined in an organization's documentation, we can deduce the following from the repository:

- **Change Control:** Modifications to the project scope are managed through GitHub pull requests. Significant changes necessitate approval from lead developers or maintainers.

- **Configuration Management:** Git branches track multiple development builds. Stable versions are merged into the main branch.

- **Release Control:** Software undergoes comprehensive testing before release. Verification ensures functionality, while validation confirms requirements are met.

- **Testing Description:** Testing encompasses various levels, including unit and functional testing. Automated tests ensure code quality and functionality.

- **Defect Tracking:** GitHub issues are used to track defects. Developers can report bugs, and they are addressed based on priority.

## 10.2 Test Plan

- **Testing Approach:** The system undergoes unit tests for individual components and integration tests for overall functionality, employing tools like pytest.

- **Testing Tasks:** Tasks involve testing CRUD operations for accounts, transaction processing, and error handling, with responsibilities shared between developers and QA teams.

## 10.3 Functional Tests

Two additional functional tests are included:

- `test_update_account`(testing_client): Validates account updating in the Flask application. This test checks that the account's name can be successfully updated. Initially, an account is created with certain attributes (name, country, and currency). The test then performs a PUT request to the /accounts/<id> endpoint, aiming to update the name of the account with ID 1. The assertion checks that the response status code is 200, indicating a successful update. This test ensures that:
- The API endpoint for updating an account (PUT /accounts/<id>) is functioning correctly.
- The account data can be updated and is processed successfully by the server.

- `test_delete_account`: Validates account deletion in the Flask application. This test confirms that the deletion functionality of an account in the Flask application succeeds. Similar to the previous test, an account is first created. The test then performs a DELETE request to the /accounts/<id> endpoint, intending to delete the account with ID 1. The assertion checks that the response status code is 200, indicating a successful deletion. This test ensures that:
- The API endpoint for deleting an account (DELETE /accounts/<id>) is functioning correctly.
- The account data can be deleted and is processed successfully by the server.

Both functional tests play a critical role in confirming that the API endpoints for updating and deleting accounts operate as intended, thus ensuring the integrity of data and the dependable functionality of the application.

**Unit Tests**

Two additional unit tests are included:

- `test_update_account_status`: Focuses on the status attribute of the Account model. It ensures that the status can be correctly updated and retrieved. Initially, an account instance is created and the test asserts that its default status is "Active". Subsequently, the status is updated to "Inactive" and the test asserts that this change is accurately reflected in the model. Essentially, this test ensures that:
- The status attribute can be updated correctly.
- The updated status can be retrieved accurately from the model.

- `test_update_account_balance`: Centers around the balance attribute of the Account model, verifying that balance updates are reflected accurately. An account instance is created and the test asserts that its initial balance is 0.0. After updating the account balance to 100.0, the test asserts that this new balance is accurately reflected in the model. In essence, this test verifies that:
- The balance attribute can be updated correctly.
- The updated balance can be retrieved accurately from the model.


Both unit tests are crucial for verifying that the Account model functions as intended when its attributes are modified, offering protection against potential problems in the application's logic.

## 10.4 Testing Schedule

Testing milestones align with development sprints, including unit tests, integration tests, and regression tests.

## 10.5 Documentation Plan

- **Planned Documentation:** The repository includes README files for setup and usage. Additional documentation may cover API, design, and user manuals. The primary documentation source is this Software Requirements Specifications document.

- **Documentation Schedule:** Documentation updates align with feature releases, with developers responsible for relevant updates.

## 10.6 Delivery, Installation, and Acceptance**

- **Installation:** Users can follow README instructions for local setup. Infrastructure-as-code files for Azure are provided for production deployment.

- **Usability:** The frontend is designed for user-friendliness, offering intuitive interfaces for account management and transactions.

- **Acceptance:** The system is ready for production when it passes tests, meets performance benchmarks, and gains stakeholder approval.
 

# 11.0 Appendices  


<img width="857" alt="Screenshot 2023-10-14 at 14 55 17" src="https://github.com/beaamoo/ie-bank-be/assets/118908954/83d1be2b-d070-4cde-af62-a9429f93e1e5">

<img width="658" alt="Screenshot 2023-10-14 at 14 55 30" src="https://github.com/beaamoo/ie-bank-be/assets/118908954/00068185-2847-46ee-bd74-a5c2b4978888">






