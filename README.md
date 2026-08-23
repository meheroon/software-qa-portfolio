# Software QA Engineering Portfolio

Welcome to my Software Quality Assurance portfolio.

This repository demonstrates my practical QA approach across web applications,
APIs, restaurant management systems, online ordering platforms, and
Flutter-based POS applications.

The repository focuses on test design, functional testing, API validation,
regression testing, defect reporting, debugging, data consistency analysis,
and structured QA documentation.

---

## QA Skills Demonstrated

- Manual Testing
- Functional Testing
- Regression Testing
- Retesting
- Exploratory Testing
- API Testing
- Negative Testing
- UI Validation
- Cross-browser Testing
- Data Validation
- Database Verification
- Network Request Analysis
- Console Analysis
- Log Analysis
- Defect Reporting
- Test Case Design
- Test Scenario Design

---

## Tools & Technologies

- Jira
- Postman
- Chrome Developer Tools
- Firefox Developer Tools
- Git
- GitHub
- SQL / Database Inspection
- Flutter Debug Logs
- Android Emulator
- VS Code

---

## Testing Areas

### Web Application Testing

Testing of restaurant management and online ordering workflows including:

- Settings
- Menu Management
- Categories
- Recipes
- Customer Management
- Booking Management
- Checkout
- Order Management

### API Testing

API validation includes:

- HTTP status code validation
- Request and response validation
- Authentication testing
- Authorization testing
- Negative testing
- Missing parameter validation
- Invalid input testing
- Duplicate request scenarios
- Error response validation
- Frontend/API consistency testing

### POS Application Testing

Testing areas include:

- Offline/online behaviour
- Order synchronization
- Table status
- Billing state
- Data synchronization
- UI state consistency
- Application logs
- Network-related failures

---

## QA Workflow

Requirement Analysis  
↓  
Risk Identification  
↓  
Test Scenario Design  
↓  
Test Case Design  
↓  
Test Execution  
↓  
Defect Investigation  
↓  
Bug Reporting  
↓  
Developer Fix  
↓  
Retesting  
↓  
Regression Testing  
↓  
Verification / Closure  

---

## Repository Structure

### 01-test-strategy

Contains QA strategy, regression approach, testing scope and risk analysis.

### 02-test-cases

Contains functional, API and POS test cases.

### 03-bug-reports

Contains sanitized sample defect reports categorized by defect type.

### 04-api-testing

Contains API test cases, request/response examples and negative testing scenarios.

### 05-regression-testing

Contains regression suites and retest reports.

### 06-exploratory-testing

Contains exploratory testing sessions and observations.

### 07-debugging-analysis

Contains examples of network, console, log and database investigation.

### 08-project-case-studies

Contains structured QA case studies from different application types.

### 09-test-reports

Contains sample daily, weekly and release-level QA reports.

### 10-templates

Contains reusable QA documentation templates.

---

## Featured QA Case Studies

### Category Search API Failure

An existing resource could not be retrieved from the category search workflow.

Network inspection showed an HTTP 404 response, while the UI incorrectly
reported that no existing category was available.

Testing involved:

- Functional testing
- API verification
- Network analysis
- Duplicate-data risk analysis

---

### Offline-to-Online POS Synchronization

POS application behaviour was tested while orders were created offline and
later synchronized after internet connectivity was restored.

Testing involved:

- Offline testing
- Reconnection testing
- State validation
- Synchronization testing
- Log investigation
- Regression testing

---

### Settings Data Persistence Failure

A restaurant settings workflow accepted uploaded data through the UI but the
saved data was not persisted or displayed correctly.

Testing involved:

- Functional testing
- File upload testing
- Persistence validation
- Retesting

---

## API Testing Coverage

API testing examples in this repository cover:

- Successful requests
- Invalid requests
- Missing authentication
- Invalid tokens
- Expired authentication
- Missing parameters
- Incorrect data types
- Empty values
- Duplicate data
- Unexpected server responses
- Frontend/API consistency
- Data persistence

---

## Privacy & Data Sanitization

All examples in this repository are prepared for portfolio demonstration.

Sensitive or proprietary information is removed or anonymized.

This repository does not intentionally contain:

- Production credentials
- API secrets
- Authentication tokens
- Customer personal information
- Private source code
- Internal company URLs
- Payment information
- Production database credentials

---

## Current Focus

I am continuing to strengthen my skills in:

- API Testing
- Advanced Regression Testing
- Test Automation
- Security-focused API Validation
- CI-based QA workflows
- Playwright / Cypress
- Postman / Newman

---

## Disclaimer

The materials in this repository are sanitized QA portfolio examples created
to demonstrate software testing methodology and documentation practices.

Confidential company, customer and production information is excluded.