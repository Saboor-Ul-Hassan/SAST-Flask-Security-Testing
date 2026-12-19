# Flask Application Security Assessment & Secure Development

A Python Flask-based web application security project focused on vulnerability identification, secure coding, Static Application Security Testing (SAST), and automated security testing.

## Project Overview

This project demonstrates the process of identifying security vulnerabilities in a Flask web application, implementing security improvements, and validating the application using automated testing and security analysis tools.

## Objectives

- Identify common web application vulnerabilities.
- Analyze vulnerable and secure Flask applications.
- Implement secure coding practices.
- Perform Static Application Security Testing (SAST).
- Compare security scanning tools.
- Implement role-based access control (RBAC).
- Perform automated security testing.
- Measure code and branch coverage.

## Technologies & Tools

- Python
- Flask
- SQLite
- Pytest
- Pytest-Cov
- Semgrep
- Bandit
- SonarQube / SonarCloud
- Git & GitHub

## Project Structure

```text
ssd-lab/
├── .github/
├── rules/
│   └── ssd.yml
├── tests/
│   ├── test_unit.py
│   ├── test_blackbox.py
│   └── test_whitebox.py
├── app_vulnerable.py
├── app_secure.py
├── conftest.py
├── db.py
├── policy.py
├── requirements.txt
└── sonar-project.properties
```

## Vulnerabilities Analyzed

- SQL Injection (SQLi)
- Broken Access Control
- Insecure Direct Object Reference (IDOR)
- Cross-Site Scripting (XSS)
- Hard-coded Secrets
- Weak Password Hashing
- Flask Debug Mode

## Security Testing

### Static Application Security Testing

**Semgrep**
```bash
semgrep scan --config rules/ssd.yml app_vulnerable.py
semgrep scan --config rules/ssd.yml app_secure.py
```

**Bandit**
```bash
bandit app_vulnerable.py
bandit app_secure.py
```

### Unit Testing
```bash
python -m pytest tests/test_unit.py -v
```

### Black-Box Testing
```bash
python -m pytest tests/test_blackbox.py -v
```

### White-Box Testing & Branch Coverage
```bash
python -m pytest tests -v --cov=policy --cov-branch --cov-report=term
```

## Security Features

- Server-side access control
- Role-based authorization
- Deny-by-default security policy
- Input validation and secure handling
- Protection against common web vulnerabilities

## Key Learning Outcomes

- Secure Python and Flask development
- Vulnerability assessment and remediation
- SAST tool configuration and analysis
- Automated security testing with Pytest
- Access-control verification
- Branch coverage analysis

## Disclaimer

This project is intended for educational and authorized security testing only. The deliberately vulnerable application should only be executed in an isolated local environment.

