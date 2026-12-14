Application Analysis — ProShop

1.Application Overview

This application is three-tire application based on MERN stack which is e-commerce aplication.

CloudeShieldX uses ProShop as a reference business application to implement and validate infrastructure security, application relability, automate deployment and resource optimization.

This application contain role base authentication,safe payment option, order management, shopping carts.

2.Original Source Repository

Application Name:ProShop V2 Original Developer:Brad Traversy Source Repository:https://github.com/bradtraversy/proshop-v2 License:MIT

This is open-source application. CloudShieldX focuses on building original infrastructure, security, monitoring and automation solution around this application.

3.Application Technology Stack

React.js - Frontend user interface
Redux Toolkit - Frontend state management
Node.js - Backend runtime environment
Express.js - REST API devolopment
MongoDB - Database
JWT - User authentication
bcryptjs - Password hashing
npm - Dependency management
4.Frontend Configuration

The frontend is responsible for diplaying product, managing user interactions, haandling shopping carts and providing access to customer and administrator feature.

Frontend communicates with backend through REST API request.

Planned deployment

Docker container
Kubernetes deployment
Kubernetes service
Nginx wed server
Resource requents and limits
Health monitoring
5.Backend Configuration

Backend handles business logic, authentication, product management, order processing and database communication.

It recives request from the frontend, processes them and returns responses in JSON format.

Planned deployment

Docker container
Kubernetes deployment
Internal kubernetes service
HPA
Liveness and readiness probes Secure enviroment variable management
6.Database Configuration

MongoDB stores application information, including: . User account . Product information . Customer order . Product reviews

The database will run locally to maintain the zero-budget project requirement.

Planned Security and reliablility measures:

Database authentication
President stroage
Restricted network access
Automated backups
Backups restoring testing
No direct public database access
7.Application Ports

React Frontend :- 3000
Express Backend :- 5000
MongoDB :- 27017
Nginx :- 80
8.Required Enviroment Variable

NODE_ENV
PORT
MONGO_URI
JWT_SECRET
PAYPAL_CLIENT_ID
Sensitive ENV variables will not be committed to GitHub.

9.Application API Endpoints

GET :- /api/products

POST :- /api/products/:id

POST :- /api/usGETers/auth

POST :- /api/user

GET :- /api/users/profile

POST :- /api/orders

GET :- /api/oreders/myorders

GET :- /api/orders/:id

Application Dependencies

The application uses npm to manage frontend and backend dependencies.

Important dependencies include:

React

Express

Mongoose

Redux Toolkit

JSON Web Token

bcryptjs

dotenv

concurrently

Application dependencies will be scanned for known security vulnerabilities using Trivy and other suitable security tools.

Dependency versions and lock files will be maintained to support reproducible builds.

Application Communication Flow
A customer accesses the application through a web browser.

The React frontend displays the user interface.

The frontend sends an API request to the Express backend.

The backend validates and processes the request.

The backend communicates with MongoDB using Mongoose.

MongoDB returns the requested information.

The backend returns a JSON response.

The frontend displays the response to the customer.

The planned production architecture will restrict unnecessary communication between application components.

12.Potential Security Risks

Vulnerable application dependencies
Exposed credentials
Exposed credentials
Insecure container images
Excessive container privileges
Unauthorized Kubernetes access
Malicious or unverified images
Unsafe security patches
Insecure Kubernetes configurations
Excessive API requests
13.Potential Performance Bottlenecks

High backend CPU utilization
Excessive memory consumption
Slow API responses
Database query delays
Sudden traffic increases
Large container images
Unnecessary resource allocation
14.Deployment Requirements

. Linux . Docker . Docker compos . Kubernetes . Minikube . Helm . Trraform . GitHub Actions . Argo CD

15.Monitoring Requirements

. CPU utilization . Memory utilization . API responce time . Request throughput . Application error rate . Container restart count . Application restart count . Application availablility . Database health . Resource allocation and utilization

Prometheus, Grafana and Alertmanager will be used to implement monitoring and alerting.

16.CloudShield X Integration

CloudShield X will integrate security, reliability and cost optimization modules with the ProShop application.

The custom decision engine will evaluate proposed infrastructure changes based on:

Security requirements

Application reliability

Performance requirements

Resource utilization

Estimated infrastructure costs

Proposed changes will be validated in an isolated environment before approval and deployment.

Security and reliability will take priority over cost optimization.

17.Project Constraints

Zero-budget implementation

Local-first infrastructure

Limited hardware resources

Open-source technologies

No paid cloud infrastructure

No real customer or payment information

Estimated cloud costs rather than actual cloud billing

18.Expected Outcome

The ProShop application will provide a realistic testing environment for demonstrating CloudShield X capabilities.

The project aims to demonstrate secure deployments, automated vulnerability detection, controlled recovery, application monitoring and evidence-based resource optimization.

All improvements will be measured and documented through practical testing.

19.Current Status

Phase: Application Analysis

Status: Initial design and requirements documented.

Implementation, security validation and performance testing are pending.

Author: Rushikesh Chorge

Project: CloudShield X

Document Version: 1.0