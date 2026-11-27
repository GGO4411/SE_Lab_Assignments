# Lab 5 — Static Code Analysis

**Name:** Gandhar Gokhale  
**SRN:** PES1UG24CS167  
**Application:** Vehicle Service Management System  
**Tools:** Pylint, Bandit and Flake8

## Objective

To improve Python code quality, security and coding style by identifying and rectifying issues using static analysis tools.

## Identified Issues and Fixes

The line numbers refer to the original Python program. Bandit severity levels are taken directly from the generated analysis report. Pylint warnings are assigned medium practical priority, while convention and formatting issues are assigned low priority.

| Issue ID | Tool | Severity / Priority | Original Line(s) | Description | Fix Applied |
|---|---|---|---|---|---|
| B602 | Bandit | High | 61 | Subprocess execution with shell=True creates a command injection risk. | Replaced subprocess execution with pathlib and shutil.copy2(). |
| B324 | Bandit | High | 39 | Weak MD5 hashing algorithm used for job card IDs. | Replaced MD5 with SHA-256. |
| W0102 | Pylint | Medium | 12 | Mutable default argument causes unintended sharing of list contents. | Changed default argument to None and initialized the list inside the function. |
| W0718 | Pylint | Medium | 23 | Broad exception handling may hide unexpected errors. | Replaced the exception handler with an explicit missing-record check. |
| B105 | Bandit | Low | 8 | Hard-coded password in source code. | Removed the unused password constant. |
| B404 | Bandit | Low | 3 | Importing subprocess introduces potential security concerns. | Removed the subprocess import and used shutil instead. |
| W1514 | Pylint | Medium | 50 | File opened without explicitly specifying encoding. | Specified UTF-8 encoding. |
| C0114 | Pylint | Low | 1 | Missing module docstring. | Added a module-level docstring. |
| C0116 | Pylint | Low | Multiple | Missing function docstrings. | Added descriptive docstrings to all functions. |
| C0103 | Pylint | Low | Multiple | Function, variable and argument names violate naming conventions. | Renamed identifiers using snake_case. |
| E231 | Flake8 | Low | 7 | Missing whitespace after comma. | Corrected dictionary formatting. |
| E225 | Flake8 | Low | 43 | Missing whitespace around operator. | Added appropriate whitespace. |
| E302 | Flake8 | Low | 49 | Insufficient blank lines between functions. | Added the required blank lines. |
| E501 | Flake8 | Low | 77 | Line exceeds the maximum length of 79 characters. | Split long statements and shortened docstrings. |

## Additional Improvements

- Added validation for unknown service types.
- Added a main guard to prevent unintended execution when importing the module.
- Simplified total-cost calculation using sum().
- Improved backup file handling and directory creation.

## Static Analysis Results

| Tool | Before Fixes | After Fixes |
|---|---|---|
| Pylint | 4.66/10 | 10.00/10 |
| Bandit | 4 security findings | 0 findings |
| Flake8 | 4 style violations | 0 violations |

### Bandit Severity Comparison

| Severity | Before | After |
|---|---:|---:|
| High | 2 | 0 |
| Medium | 0 | 0 |
| Low | 2 | 0 |
| Total | 4 | 0 |

## Functional Verification

Both the original and corrected programs were executed successfully.

| Parameter | Original | Corrected |
|---|---|---|
| Total for KA01AB1234 | 2300 | 2300 |
| Total for KA05XY9876 | 2500 | 2500 |
| Job card ID | 353ee89f | bd2cd41f |
| Vehicles on file | 3 | 3 |
| Busiest vehicle | KA01AB1234 | KA01AB1234 |

The change in the job card identifier is expected because MD5 was replaced with SHA-256. All other demonstrated functional outputs remain unchanged.

## Evidence

The reports directory contains the before-and-after static analysis reports. The screenshots directory contains terminal screenshots demonstrating the analysis and verification results.

## Conclusion

The static analysis exercise successfully identified and resolved 14 distinct rule categories across Pylint, Bandit and Flake8. The corrected program achieved a Pylint score of 10.00/10, zero Bandit findings and zero Flake8 violations. The demonstration was executed successfully after the corrections, confirming that its expected functional behaviour was preserved.