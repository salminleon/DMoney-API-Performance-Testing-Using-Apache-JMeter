# DMoney API Performance Testing Using Apache JMeter

## Project Overview

This project demonstrates API Performance Testing for the DMoney transaction system using Apache JMeter.

The objective of this testing is to evaluate the stability, reliability, and response behavior of core financial transactions under simulated load conditions.

The test suite covers three critical business operations:

- Deposit Money
- Send Money
- Make Payment

All test data is managed through CSV files to ensure data-driven execution and maintainability.

---

## Technology Stack

- Apache JMeter
- CSV Data Set Config
- HTTP Request Sampler
- Assertion Components
- HTML Dashboard Report
- Git & GitHub

---

## Project Structure

```text
.
├── Resources
│   ├── deposit.csv
│   ├── sendMoney.csv
│   └── payment.csv
│
├── screenshots
│   ├── request-summary.png
│   └── statistics.png
│
├── dmoney.jmx
├── README.md
└── .gitignore
```

---

## Test Scenarios

### 1. Deposit Money

**Objective:** Verify successful money deposit transactions.

**Validation Points**

- API responds successfully
- Transaction completes without error
- Response message is validated through assertions
- Performance metrics are captured

### 2. Send Money

**Objective:** Verify successful fund transfer between users.

**Validation Points**

- Transaction executes successfully
- Response status is validated
- Transaction message is verified
- Performance behavior is recorded

### 3. Make Payment

**Objective:** Verify successful payment transactions.

**Validation Points**

- Payment request completes successfully
- Expected response is returned
- Assertions validate transaction success
- Response time is monitored

---

## Test Data Management

The project uses CSV Data Set Config to support parameterized execution.

**Files Used**

- deposit.csv
- sendMoney.csv
- payment.csv

This approach improves scalability and enables execution with multiple datasets.

---

## Assertions Used

To ensure test accuracy, assertions have been implemented for transaction validation.

**Example Validations**

- Response contains success message
- Expected HTTP response received
- Transaction executed successfully

---

## Execution Steps

1. Open Apache JMeter
2. Load `dmoney.jmx`
3. Execute the Test Plan
4. Generate HTML Dashboard Report

### Command

```bash
jmeter -n -t dmoney.jmx -l result.csv -e -o reports
```

---

## HTML Dashboard Report

### Request Summary

![Request Summary](screenshots/dmoney_requests_summary.png)

### Statistics

![Statistics](screenshots/dmoney_statistics.png)

---

## Key Highlights

- Data-driven testing using CSV files
- Automated transaction validation through assertions
- Performance metrics collection using JMeter Dashboard
- Clean repository structure
- GitHub version control integration

---

## Repository Notes

The following files are excluded using `.gitignore`:

```text
reports/
logs/
jmeter.log
```

HTML reports and log files are intentionally excluded to keep the repository clean and lightweight.

---

## Author

**Salmin Leon**

Aspiring SDET | Software Quality Assurance Engineer
