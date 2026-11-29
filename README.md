# SE3002 – Software Quality Engineering Assignment 3

## Project Overview

This repository contains Assignment 3 for the SE3002 – Software Quality Engineering course. The assignment evaluates a Student Management System through different software testing techniques, test execution, defect reporting, automation, API testing, and GitHub collaboration.

## Application Under Test

The Student Management System is a web-based application developed using Python Flask and SQLite. It allows users to manage student records through a web interface.

### Main Features
- View student records.
- Add new students.
- Search for students.
- Edit existing student information.
- Delete student records.
- Validate student input.

## Technologies Used

- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript
- Selenium WebDriver
- Postman
- Git and GitHub

## Assignment Tasks

### Task 1 – Black-Box Testing
Black-box testing was performed using multiple testing techniques:

- Equivalence Partitioning (EP)
- Boundary Value Analysis (BVA)
- Decision Table Testing
- State Transition Testing
- Scenario-Based Testing
- Error Guessing

Test scenarios and test cases were documented, and the test cases were executed and recorded.

### Task 2 – White-Box Testing
White-box testing was performed on the `validate_student()` function.

- Control Flow Graph (CFG)
- Cyclomatic Complexity
- Independent Paths
- White-Box Test Cases
- Test Execution

Seven independent paths were identified and tested.

### Task 3 – Test Execution and Defect Reporting
The designed test cases were executed against the application.

- Test execution results were documented.
- Screenshots were captured as evidence.
- Defect reporting was performed.
- The executed test cases passed, and no defects were observed during the documented testing.

### Task 4 – Selenium Testing
Selenium-based testing evidence and execution results are included in the Task 4 directory.

### Task 5 – API Testing
API testing was performed using Postman. The collection and supporting execution screenshots are included in the Task 5 directory.

### Task 6 – Performance Testing
Performance testing evidence and results will be documented here when Task 6 testing is completed.

### Task 7 – GitHub Collaboration
GitHub collaboration was demonstrated through feature branches, pull requests, merging, repository updates, and supporting screenshots.

## Project Structure

```text
SQE-Assignment-3/
├── application/
├── Task-1-Black-Box-Testing/
├── Task-2-White-Box-Testing/
├── Task-3-Test-Execution/
├── Task-4-Selenium-Testing/
├── Task-5-API-Testing/
├── screenshots/
├── SQE_Assignment_3.xlsx
├── 01_Task1_BVA_EP_and_Scenario_Workflow.png
├── 02_Task1_State_Transition_Diagram.png
├── 03_Task1_Decision_Table_Diagram.jpeg
├── 05_Task3_Execution_and_Defect_Summary.png
└── README.md
```

## Running the Application

### 1. Navigate to the application directory

```bash
cd application
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the application

```bash
python app.py
```

The application can then be accessed through the local address displayed in the terminal when Flask starts.

## Testing Documentation

The repository contains the test cases, test scenarios, white-box testing documentation, test execution reports, defect report, API collection, and supporting screenshots.

The Excel workbook `SQE_Assignment_3.xlsx` contains the black-box test cases and testing results.

## Screenshots and Evidence

The `screenshots/` directory contains application testing screenshots, validation evidence, CFG evidence, and GitHub collaboration screenshots.

Task-specific evidence is also available within the relevant task directories.

## Conclusion

This assignment applies different software quality engineering practices to evaluate the Student Management System. It includes black-box and white-box testing, test execution and defect reporting, Selenium testing, API testing, and GitHub collaboration evidence.
