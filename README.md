# Agile Development & Scrum – Counter Service Project

This project was developed as part of the **Introduction to Agile Development and Scrum** course (IBM Skills Network / Coursera).  
It demonstrates the use of **Agile methodology**, **Scrum framework**, and **user story-driven development** for building a simple counter service application.

---

## 🧭 Project Overview

The goal of this project is to define and design a **Counter Service** that can:
- Deploy to the cloud  
- Update counter values  
- Reset counters  
- Maintain persistence after restarts  

The focus is on applying **Agile principles** — *incremental delivery, clear user stories, and testable acceptance criteria.*

---

## 🧩 User Stories

| # | User Story | Description |
|---|-------------|-------------|
| 1 | **Deploy service to the cloud** | Enable deployment of the counter service to a cloud platform for scalability |
| 2 | **Counters can be reset** | Allow system administrators to reset counter values to 0 |
| 3 | **Update a counter to a new value** | Provide functionality to update existing counter values for correction |

---

## 🗂️ Details and Acceptance Criteria

### **1. Deploy Service to the Cloud**
#### Details and Assumptions
- The service will be containerized using Docker  
- Deployment will be done on AWS Elastic Beanstalk  
- Environment variables will be securely stored using AWS Secrets Manager  
- Logs and metrics will be monitored using AWS CloudWatch  

#### Acceptance Criteria
```gherkin
Given the application code is pushed to the main branch
When I trigger the CI/CD pipeline
Then the service should be deployed successfully to the cloud
And the application endpoint should return a healthy status

