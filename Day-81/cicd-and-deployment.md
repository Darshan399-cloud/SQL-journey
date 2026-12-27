# Database CI/CD and Deployment

## 1. What is CI/CD?

CI/CD is a software development practice that automates code integration, testing, and delivery.

CI means Continuous Integration.

CD can mean Continuous Delivery or Continuous Deployment.

## 2. Continuous Integration (CI)

Continuous Integration means frequently integrating code changes into a shared repository and validating them automatically.

Example:

1. Developer writes SQL migration scripts.
2. Developer pushes files to GitHub.
3. GitHub Actions starts a workflow.
4. SQL files are checked.
5. Automated tests run.
6. Results are reported.

## 3. Continuous Delivery

Continuous Delivery means validated changes are prepared for release.

A production deployment may require manual approval.

## 4. Continuous Deployment

Continuous Deployment means every change that passes the required pipeline checks can be automatically deployed to production.

## 5. Database CI/CD Pipeline

A typical database pipeline:

Developer
   |
Git Repository
   |
Continuous Integration
   |
SQL Validation
   |
Database Testing
   |
Migration
   |
Staging Database
   |
Approval
   |
Production Database

## 6. What is GitHub Actions?

GitHub Actions is an automation platform provided by GitHub.

It can execute workflows when events occur in a repository.

Examples:
- Push event.
- Pull request.
- Scheduled workflow.
- Manual workflow trigger.

Workflow files are stored in:

.github/workflows/

## 7. Example GitHub Actions Workflow

File:

.github/workflows/database-check.yml

Example:

name: Database SQL Check

on:
  push:
    branches: [main]
  pull_request:

jobs:
  sql-check:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Check SQL Files
        run: |
          find . -name "*.sql" -type f

This workflow lists SQL files whenever code is pushed or a pull request is created.

Important:
This is a basic file-discovery workflow. It does not connect to MySQL or execute migration scripts.
