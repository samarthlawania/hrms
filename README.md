# Human Resource Management System (HRMS) API

## Project Description

This HRMS (Human Resource Management System) is a robust, production-ready web service application built on **Spring Boot**. It is designed for managing the end-to-end process of job recruitment, including the administration of job postings, applications, employer accounts, and job seeker (candidate) profiles.

The architecture strictly follows the REST API paradigm and incorporates modern enterprise development practices:
* **DTO (Data Transfer Objects):** Clean separation of data models for API responses.
* **Request-Response Pattern:** Dedicated classes for API input validation and output formatting.
* **Validation:** Robust input checks using Jakarta Bean Validation.
* **Global Exception Handling:** Centralized error management using `@ControllerAdvice`.

---

## Features

The system supports the following core functionalities:
* **User Management:** Register and retrieve data for Employers, Job Seekers, and internal System Employees.
* **Core Data Management:** CRUD operations for Cities and Job Positions.
* **Job Advertisement Management:** Create, list, and filter active job postings by various criteria (e.g., employer, deadline).
* **Job Application Management:** Allows candidates to apply for jobs and administrators to update application status (`PENDING`, `ACCEPTED`, `REJECTED`).

---

## Technologies Used

This project is built using a modern Java stack:

* **Java 17**
* **Spring Boot (3.3.x Recommended)**
* **Spring Data JPA (Hibernate)** for data persistence.
* **PostgreSQL** as the primary database.
* **Lombok** for boilerplate reduction.
* **Validation API (Jakarta Validation)** for business rule enforcement.
* **Spring Security Crypto** for password hashing (BCrypt).

---

## Getting Started

### Prerequisites

* JDK 17 or higher.
* PostgreSQL database instance running locally (configured in `application.properties`).

### Running the Application

1.  **Database:** Ensure your PostgreSQL database is running and the credentials in `src/main/resources/application.properties` are correct.
2.  **Build:** In the terminal, navigate to the project root and build the application:
    ```bash
    ./mvnw clean install -DskipTests
    ```
3.  **Run:** Execute the compiled JAR file:
    ```bash
    java -jar target/hrms-0.0.1-SNAPSHOT.jar
    ```

The API will be accessible at `http://localhost:8080`.

---

## Sample API Endpoints

| HTTP | Endpoint | Description |
| :--- | :--- | :--- |
| **POST** | `/api/employers/register` | Register a new employer |
| **GET** | `/api/jobPost/active` | Get all currently active job advertisements |
| **POST** | `/api/candidateController/register` | Register a new job seeker/candidate |
| **GET** | `/api/cities/getAll` | Get a list of all cities |
| **POST** | `/api/jobPost/add` | Add a new job advertisement |
| **POST** | `/api/applications/apply` | Apply for a job advertisement |

---

## Sample JSON Requests

Go on postman click File->import and paste this json

```json {
	"info": {
		"_postman_id": "228e9327-0e9e-4a6c-9477-94d805002d41",
		"name": "HRMS Application (Localhost)",
		"description": "API endpoints for the HRMS Spring Boot application, covering Employers, Job Seekers, Job Posts, and general data management. Base URL should be set to http://localhost:8080.",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "01. Authentication & Users (Registration)",
			"item": [
				{
					"name": "Register Employer (/api/employers/register)",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"companyName\": \"ABCD Solutions\",\n  \"companyWebPage\": \"http://www.techcorp.com\",\n  \"email\": \"contact@techcorp.com\",\n  \"phoneNumber\": \"555-1234567\",\n  \"password\": \"password123\",\n  \"confirmPassword\": \"password123\"\n}"
						},
						"url": {
							"raw": "{{baseURL}}/api/employers/register",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"employers",
								"register"
							]
						},
						"description": "Registers a new employer (EmployerRegisterRequest)."
					}
				},
				{
					"name": "Register Job Seeker (/api/candidateController/register)",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"name\": \"Jane\",\n  \"lastName\": \"Doe\",\n  \"nationalId\": \"12345678901\",\n  \"birthDate\": \"1995-10-25\",\n  \"email\": \"jane.doe@email.com\",\n  \"password\": \"password123\",\n  \"confirmPassword\": \"password123\"\n}"
						},
						"url": {
							"raw": "{{baseURL}}/api/candidateController/register",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"candidateController",
								"register"
							]
						},
						"description": "Registers a new job seeker (JobSeekerRegisterRequest)."
					}
				},
				{
					"name": "Add System Employee (/api/hrController/add)",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"name\": \"System\",\n  \"lastName\": \"Employee\"\n}"
						},
						"url": {
							"raw": "{{baseURL}}/api/hrController/add",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"hrController",
								"add"
							]
						},
						"description": "Adds a new system employee (SystemEmployee entity)."
					}
				}
			]
		},
		{
			"name": "02. Core Data (Cities & Positions)",
			"item": [
				{
					"name": "Add City (/api/cities/add)",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"cityName\": \"Istanbul\"\n}"
						},
						"url": {
							"raw": "{{baseURL}}/api/cities/add",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"cities",
								"add"
							]
						},
						"description": "Adds a new city (CreateCityRequest)."
					}
				},
				{
					"name": "Get All Cities (/api/cities/getAll)",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{baseURL}}/api/cities/getAll",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"cities",
								"getAll"
							]
						},
						"description": "Lists all cities."
					}
				},
				{
					"name": "Add Job Position (/api/jobPosition/add)",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"title\": \"Backend Developer\"\n}"
						},
						"url": {
							"raw": "{{baseURL}}/api/jobPosition/add",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"jobPosition",
								"add"
							]
						},
						"description": "Adds a new job position (CreateJobPositionRequest)."
					}
				},
				{
					"name": "Get All Job Positions (/api/jobPosition/getAll)",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{baseURL}}/api/jobPosition/getAll",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"jobPosition",
								"getAll"
							]
						},
						"description": "Lists all job positions."
					}
				}
			]
		},
		{
			"name": "03. Job Advertisements",
			"item": [
				{
					"name": "Add Job Advertisement (/api/jobPost/add)",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"jobPositionId\": 1, \n  \"cityId\": 1, \n  \"employerId\": 1, \n  \"description\": \"We are looking for a skilled developer to join our team. Must have experience with Spring Boot.\",\n  \"openPositionCount\": 2,\n  \"minSalary\": 5000,\n  \"maxSalary\": 10000,\n  \"applicationDeadline\": \"2026-12-31\"\n}"
						},
						"url": {
							"raw": "{{baseURL}}/api/jobPost/add",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"jobPost",
								"add"
							]
						},
						"description": "Adds a new job advertisement (CreateJobAdvertisementRequest). **Requires existing JobPositionId, CityId, and EmployerId (e.g., 1).**"
					}
				},
				{
					"name": "Get All Active Ads (/api/jobPost/active)",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{baseURL}}/api/jobPost/active",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"jobPost",
								"active"
							]
						},
						"description": "Lists all active job advertisements."
					}
				},
				{
					"name": "Get Active Ads by Employer (/api/jobPost/active/by-employer)",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{baseURL}}/api/jobPost/active/by-employer?employerId=1",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"jobPost",
								"active",
								"by-employer"
							],
							"query": [
								{
									"key": "employerId",
									"value": "1"
								}
							]
						},
						"description": "Lists active job advertisements for a specific employer ID."
					}
				}
			]
		},
		{
			"name": "04. Job Applications",
			"item": [
				{
					"name": "Apply for Job (/api/applications/apply)",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"jobAdvertisementId\": 1, \n  \"jobSeekerId\": 1\n}"
						},
						"url": {
							"raw": "{{baseURL}}/api/applications/apply",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"applications",
								"apply"
							]
						},
						"description": "Submits an application (ApplyJobRequest). **Requires existing Job Advertisement ID and Job Seeker ID.**"
					}
				},
				{
					"name": "Update Application Status (/api/applications/update-status)",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"applicationId\": 1,\n  \"status\": \"ACCEPTED\" \n  // Available statuses: PENDING, ACCEPTED, REJECTED\n}"
						},
						"url": {
							"raw": "{{baseURL}}/api/applications/update-status",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"applications",
								"update-status"
							]
						},
						"description": "Updates the status of a job application (UpdateApplicationStatusRequest). **Requires existing Application ID.**"
					}
				},
				{
					"name": "Get Applications by Advertisement (/api/applications/by-advertisement/1)",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{baseURL}}/api/applications/by-advertisement/1",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"applications",
								"by-advertisement",
								"1"
							]
						},
						"description": "Gets all applications for a specific Job Advertisement ID. Replace '1' with the ID."
					}
				}
			]
		},
		{
			"name": "05. Utility (Get All)",
			"item": [
				{
					"name": "Get All Employers (/api/employers/getAll)",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{baseURL}}/api/employers/getAll",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"employers",
								"getAll"
							]
						},
						"description": "Lists all registered employers."
					}
				},
				{
					"name": "Get All Job Seekers (/api/candidateController/getAll)",
					"request": {
						"method": "GET",
						"header": [],
						"url": {
							"raw": "{{baseURL}}/api/candidateController/getAll",
							"host": [
								"{{baseURL}}"
							],
							"path": [
								"api",
								"candidateController",
								"getAll"
							]
						},
						"description": "Lists all registered job seekers (candidates)."
					}
				}
			]
		}
	]
}```

