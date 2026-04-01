# Self Healing Engine
An AI-powered Self-Healing platform that automatically detects issues from logs, performs Root Cause Analysis (RCA) using GenAI, applies auto-remediation, validates recovery, and auto-closes incidents — with fallback escalation to Service Desk when automation fails.

A production-ready **GenAI-driven AIOps engine** that automatically:

* Detects issues from logs
* Performs Root Cause Analysis (RCA) using GenAI
* Creates incidents automatically
* Validates Windows services
* Performs auto-remediation
* Re-validates application health
* Auto-closes incidents
* Escalates to Service Desk if automation fails

* * *

Architecture Overview

Logs → Correlation → GenAI RCA → Incident → Validate Service→ Auto Fix → Revalidate → App Health Check→ Close Ticket OR Escalate

This project implements **Closed-Loop Self-Healing Automation**.

* * *

Key Features

### Intelligent Log Processing

* Log ingestion from file/API
* Log normalization
* Noise removal

### Correlation Engine

* Time window grouping
* Service dependency grouping
* Duplicate detection

### GenAI Root Cause Analysis

* AI-based log analysis
* Root cause detection
* Impact identification
* Confidence scoring

### Incident Management

* Automatic incident creation
* Incident update
* Incident auto closure

### Self-Healing Automation

* Windows Service Validation
* Auto remediation
* Service restart
* Application validation

### Failure Handling

* Retry logic
* Escalation workflow
* Service desk assignment

* * *

Complete Workflow

1. Scheduler triggers job
2. Logs collected
3. Correlation engine groups logs
4. Duplicate detection performed
5. GenAI performs RCA
6. Incident created
7. Windows service validation
8. Auto remediation
9. Service revalidation
10. Application health check
11. Auto close OR escalation

* * *

Architecture Diagram


* * *

Project Structure

ai-self-healing-engine
│
├── logs/
│   └── sample_logs.txt
│
├── src/
│   ├── scheduler.py
│   ├── log_reader.py
│   ├── correlation_engine.py
│   ├── fingerprint_engine.py
│   ├── rca_engine.py
│   ├── incident_creator.py
│   ├── service_validator.py
│   ├── self_healing.py
│   ├── escalation_engine.py
│
├── config/
│   └── config.yaml
│
├── requirements.txt
├── README.md

* * *

Sample Use Case

Scenario

Website is down due to Windows service stopped.

Logs detected:

payment-api timeoutdatabase connection refusedwebsite unreachable

AI RCA:

Root Cause: Payment Windows Service Stopped

Automation:

Restart Windows Service

Validation:

Service RunningApplication Healthy

Incident:

Status: Auto Resolved

* * *

Technology Stack

* Python
* OpenAI / GenAI
* Scheduler (Cron / Python schedule)
* JSON / SQLite Storage
* Windows Service Automation

* * *

Installation

Clone repository

git clone https://github.com/yourusername/ai-self-healing-engine.git

Install dependencies

pip install -r requirements.txt

Run

python src/scheduler.py

* * *

Configuration

config.yaml

schedule_minutes: 5log_file: logs/sample_logs.txtmodel: gpt-4.1retry_count: 3

* * *

Future Enhancements

* ServiceNow Integration
* Slack Notifications
* Dashboard UI
* Kubernetes Support
* Vector DB Memory
* ML-based correlation

* * *

Enterprise Use Cases

* Windows Service Monitoring
* Application Health Monitoring
* Infrastructure Self Healing
* Auto Incident Resolution
* AIOps Automation

* * *

Why This Project Matters

This project demonstrates:

* GenAI Engineering
* AIOps Architecture
* Self-Healing Automation
* Incident Lifecycle Automation
* Production-Level Design

* * *

License

MIT License
