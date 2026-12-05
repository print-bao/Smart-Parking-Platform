# Smart Parking Platform - Project Management Plan

- **Project:** Smart Parking Platform
- **Organization:** $oftware ¢orp.
- **Course:** CIS 4374
- **Semester:** Fall 2026
- **Version:** 2.0

## Introduction
### 1.1 Purpose
The purpose of the requirements document is to define the functional and non-functional requirements of the Smart Parking Platform. These requirements will guide the development teams on the project and establish the  expectations on the features and behavior of the system.
### 1.2 System Overview
The Smart Parking Platform is a web-based and mobile application that is designed to help drivers be able to locate, reserve, and pay for available parking spaces in real time. The platform will also allow the parking operators to manage the garages, monitor occupancy, and generate reports. The Smart Parking Platform system will include user authentication, account management, garage monitoring, payment processing, and reporting features.
### 1.3 System Users
The Smart Parking Platfor will be used by the following users:
- Drivers and Vehicle Owners
- Parking Facility Operators
- System Administrators
- Finance and Billing Personnel
### 1.4 System Environment 
The Smart Parking Platform will be available through web application and mobile applications. The system will utilize backend services, databases, third-party payment services, and external mapping along with navigation APIs.
### 1.5 Constraints
- Fixed semester timeline.
- Dependence on the third-party services and APIs.
- Compliance with security and privacy requirements.
- Compliance with the applicable city ordinances and the laws.
### 1.6 Assumptions
- Users will have access to an internet connection.
- The parking facility operators will provide the accurate garage information.
- Third-party services are available for the integration.
- The development teams will coordinate appropriately throughout the development process.

## Functional Requirements
The functional requirements define the features and the operations that the Smart Parking Platform is expected to provide.
### 2.1 Authentication
- FR-01: The system will allow drivers to register for an account.
- FR-02: The system will allow parking operators to register for an account.
- FR-03: The system will allow registered users to log in using valid credentials.
- FR-04: The system will manage the authenticated user sessions.
- FR-05: The system will provide a password reset function.
### 2.2 User and Operator Management
- FR-06: The system will allow the drivers to be able to view and update their profiles.
- FR-07: The system will allow the parking operators to view and update their profiles.
- FR-08: The system will allow the users to manage their account information and their settings.
### 2.3 Garage Monitoring
- FR-09: The system will allow the parking operators to manage the garage information.
- FR-10: The system will display parking garage availability to users and operators.
- FR-11: The system will display current garage occupancy.
- FR-12: The system will update the parking availability when occupancy information changes.
- FR-13: The system will allow the drivers to view available parking locations and the garage details.
### 2.4 Reservation and Payments
- FR-14: The system will allow drivers to be able to reserve available parking spaces.
- FR-15: The system will provide a checkout page for parking payments.
- FR-16: The system will calculate the total payment amount.
- FR-17: The system will validate the payment information before processing any transaction.
- FR-18: The system will process payments through an integrated payment service.
- FR-19: The system will store the payment transaction records.
- FR-20: The system will generate a payment receipt after a successful transaction.
### 2.5 Reporting
- FR-21: The system will generate a garage occupancy report.
- FR-22: The system will generate a financial report.
- FR-23: The system will provide a payment history.
- FR-24: The system will provide a reservation history.
- FR-25: The system will provide support daily, weekly, and monthly occupancy reports.
- FR-26: The system will provide daily, weekly, and monthly financial reports.
### 2.6 Mapping and Notifications
- FR-27: The system will display parking locations on the Smart Parking Platform using an interactive map.
- FR-28: The system will integrate with an external mapping or navigation service.
- FR-29: The system will provide notifications or alerts that are related to the parking activities.
## Non-Functional Requirements
The non-functional requirements describe the expected quality, security, reliability, and the usability of the system.
### 3.1 System Quality Requirements
- NFR-01: The system will protect user information and prevent any unauthorized access.
- NFR-02: The system will provide a responsive navigation and update the parking availability in real time.
- NFR-03: The system will handle any errors and failed transactions appropriately.
- NFR-04: The system will provide a user-friendly interface for web and mobile applications.
## User Stories
The following user stories describe the features of the Smart Parking Platform from the perspective of the users.
### 4.1 Authentication

| ID | User Story | Requirement |
|---|---|---|
| US-01 | As a driver, I want to register for an account so that I can access the platform. | FR-01 |
| US-02 | As a parking operator, I want to register for an account so that I can manage my parking facilities. | FR-02 |
| US-03 | As a user, I want to log in so that I can access my account. | FR-03 |
| US-04 | As a user, I want my session to be managed securely so that my account remains protected. | FR-04 |
| US-05 | As a user, I want to reset my password so that I can regain access to my account. | FR-05 |

### 4.2 User and Operator Management

| ID | User Story | Requirement |
|---|---|---|
| US-06 | As a driver, I want to view and update my profile so that my information remains accurate. | FR-06 |
| US-07 | As a parking operator, I want to manage my profile so that my information remains accurate. | FR-07 |
| US-08 | As a user, I want to manage my account settings so that I can update my preferences. | FR-08 |

### 4.3 Garage Monitoring

| ID | User Story | Requirement |
|---|---|---|
| US-09 | As a parking operator, I want to manage garage information so that drivers receive accurate information. | FR-09 |
| US-10 | As a driver, I want to view parking availability so that I can find available parking spaces. | FR-10 |
| US-11 | As a parking operator, I want to monitor garage occupancy so that I can manage parking capacity. | FR-11 |
| US-12 | As a driver, I want parking availability to update in real time so that I can view accurate information. | FR-12 |
| US-13 | As a driver, I want to view garage locations and details so that I can select a parking facility. | FR-13 |

### 4.4 Reservation and Payment

| ID | User Story | Requirement |
|---|---|---|
| US-14 | As a driver, I want to reserve a parking space so that I can secure parking before arriving. | FR-14 |
| US-15 | As a driver, I want to access a checkout page so that I can pay for parking. | FR-15 |
| US-16 | As a driver, I want to view my total payment amount so that I know how much parking will cost. | FR-16 |
| US-17 | As a driver, I want my payment information to be validated so that payment errors can be prevented. | FR-17 |
| US-18 | As a driver, I want to make digital payments so that I can pay for parking conveniently. | FR-18 |
| US-19 | As a finance employee, I want payment transactions to be recorded so that I can review financial activity. | FR-19 |
| US-20 | As a driver, I want to receive a payment receipt so that I have proof of payment. | FR-20 |

### 4.5 Reporting

| ID | User Story | Requirement |
|---|---|---|
| US-21 | As a parking operator, I want to generate occupancy reports so that I can review garage utilization. | FR-21 |
| US-22 | As a finance employee, I want to generate financial reports so that I can review parking revenue. | FR-22 |
| US-23 | As a driver, I want to view my payment history so that I can review previous transactions. | FR-23 |
| US-24 | As a driver, I want to view my reservation history so that I can review previous reservations. | FR-24 |
| US-25 | As a parking operator, I want daily, weekly, and monthly occupancy reports so that I can monitor occupancy trends. | FR-25 |
| US-26 | As a finance employee, I want daily, weekly, and monthly financial reports so that I can monitor revenue trends. | FR-26 |

### 4.6 Mapping and Notifications

| ID | User Story | Requirement |
|---|---|---|
| US-27 | As a driver, I want to view parking locations on an interactive map so that I can locate nearby parking facilities. | FR-27 |
| US-28 | As a driver, I want navigation assistance so that I can reach my selected parking facility. | FR-28 |
| US-29 | As a driver, I want to receive parking notifications so that I can stay informed about my parking activities. | FR-29 |