# Testing Documentation

## Project: Pet Adoption Platform

This document records the test cases for the main features of the Pet Adoption Platform.

## Testing Approach

The test cases cover registration, login, pet browsing, search, shelter listings, adoption applications, application tracking, and admin functions.

## Test Cases

| Test ID | Module | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC-01 | Registration | Register with valid user details | User account is created successfully | User account created successfully | Pass |
| TC-02 | Registration | Register using an email that already exists | Application displays an appropriate error message | Appropriate error message displayed | Pass |
| TC-03 | Login | Log in with valid credentials | User is logged in and redirected to the appropriate page | User logged in successfully | Pass |
| TC-04 | Login | Log in with incorrect credentials | Application rejects the login and displays an error message | Login rejected and error message displayed | Pass |
| TC-05 | Pet Browsing | Open the page containing available pets | Available pet listings and their details are displayed | Pet listings displayed | Pass |
| TC-06 | Pet Search | Search using a supported search term | Matching pet listings are displayed | Matching results displayed | Pass |
| TC-07 | Shelter | Submit a pet listing with valid details | Pet listing is saved and submitted for review | Pet listing submitted successfully | Pass |
| TC-08 | Adoption | Submit an adoption application for a pet | Adoption application is recorded successfully | Application submitted successfully | Pass |
| TC-09 | Application Tracking | View the status of a submitted application | Current application status is displayed | Application status displayed | Pass |
| TC-10 | Admin | Review a pet listing or adoption application | Admin can perform the available management action | Admin management action completed | Pass |


## Test Summary

- Total test cases: 10
- Passed: 10
- Failed: 0

## Test Environment

- Application URL: `http://localhost:8080`
- Backend: Java
- Database: MySQL
- Connectivity: JDBC
- Frontend: HTML and CSS

