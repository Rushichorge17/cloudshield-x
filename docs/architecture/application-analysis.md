Application Analysis — ProShop

1.Application Overview

This application is three-tire application based on MERN stack which is e-commerce aplication.

CloudeShieldX uses ProShop as a reference business application to implement and validate infrastructure security, application relability, automate deployment and resource optimization.

This application contain role base authentication,safe payment option, order management, shopping carts.

2.Original Source Repository

Application Name:ProShop V2
Original Developer:Brad Traversy
Source Repository:https://github.com/bradtraversy/proshop-v2
License:MIT

This is open-source application. CloudShieldX focuses on building original infrastructure, security, monitoring and automation solution around this application.

3.Application Technology Stack

1) React.js - Frontend user interface
2) Redux Toolkit - Frontend state management
3) Node.js - Backend runtime environment
4) Express.js - REST API devolopment
5) MongoDB - Database
6) JWT - User authentication
7) bcryptjs - Password hashing
8) npm - Dependency management

4.Frontend Configuration

The frontend is responsible for diplaying product, managing user interactions, haandling shopping carts and providing access to customer and administrator feature.

Frontend communicates with backend through REST API request.

Planned deployment

1. Docker container
2. Kubernetes deployment
3. Kubernetes service
4. Nginx wed server
5. Resource requents and limits
6. Health monitoring

5.Backend Configuration

Backend handles business logic, authentication, product management, order processing and database communication.

It recives request from the frontend, processes them and returns responses in JSON format.

Planned deployment

1. Docker container
2. Kubernetes deployment
3. Internal kubernetes service
4. HPA
5. Liveness and readiness probes
Secure enviroment variable management


6.Database Configuration

MongoDB stores application information, including:
. User account
. Product information
. Customer order
. Product reviews

The database will run locally to maintain the zero-budget project requirement.

Planned Security and reliablility measures:

1. Database authentication
2. President stroage
3. Restricted network access
4. Automated backups
5. Backups restoring testing
6. No direct public database access

7.Application Ports

1. React Frontend :- 3000
2. Express Backend :- 5000
3. MongoDB :- 27017
4. Nginx :- 80

8.Required Enviroment Variable

1. NODE_ENV
2. PORT
3. MONGO_URI
4. JWT_SECRET
5. PAYPAL_CLIENT_ID

Sensitive ENV variables will not be committed to GitHub.

9.Application API Endpoints

1. GET :- /api/products
2. POST :- /api/products/:id
3. POST :- /api/usGETers/auth
4. POST :- /api/user
5. GET :- /api/users/profile
6. POST :- /api/orders
7. GET :- /api/oreders/myorders
8. GET :- /api/orders/:id
 
10. Application Dependencies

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

11. Application Communication Flow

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

1. Vulnerable application dependencies
2. Exposed credentials
3. Exposed credentials
4. Insecure container images
5. Excessive container privileges
6. Unauthorized Kubernetes access
7. Malicious or unverified images
8. Unsafe security patches
9. Insecure Kubernetes configurations
10. Excessive API requests


13.Potential Performance Bottlenecks

1. High backend CPU utilization
2. Excessive memory consumption
3. Slow API responses
4. Database query delays
5. Sudden traffic increases
6. Large container images
7. Unnecessary resource allocation


14.Deployment Requirements

. Linux
. Docker
. Docker compos
. Kubernetes
. Minikube
. Helm
. Trraform
. GitHub Actions
. Argo CD


15.Monitoring Requirements
 
. CPU utilization
. Memory utilization
. API responce time
. Request throughput
. Application error rate
. Container restart count
. Application restart count
. Application availablility
. Database health
. Resource allocation and utilization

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



