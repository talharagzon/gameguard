# GameGuard
### MVP Architecture Document
> **Team:** Talha Zahoor · **Duration:** 32 weeks · **Stack:** React Native, Artificial Intelligence, API Integration

---

## 1. Executive Summary
GameGuard is a mobile application designed to assist gaming communities in moderating and managing toxic behavior. The core problem it solves is the difficulty in identifying and addressing toxic behavior in real-time, which leads to a poor gaming experience. GameGuard delivers value by providing a user-friendly interface and integrating with popular gaming platforms to detect and prevent toxic behavior. The end-user experience involves reporting toxic behavior, which is then analyzed by AI-powered moderation tools to determine the best course of action.

The AI-powered moderation system is a key feature of GameGuard, allowing for real-time analysis of user reports and automated action against toxic behavior. This feature is made possible through the integration of natural language processing (NLP) and machine learning (ML) algorithms, which are trained on a dataset of toxic behavior examples. The AI model is able to identify patterns and anomalies in user behavior, allowing for accurate detection and prevention of toxic behavior.

GameGuard's user-friendly interface is designed to be easy to use, with a simple and intuitive reporting system that allows users to quickly and easily report toxic behavior. The application also includes a dashboard for community managers, which provides real-time analytics and insights into toxic behavior trends and patterns.

## 2. System Architecture Overview

### 2.1 High-Level Architecture Diagram
```
┌─────────────────────────────────┐
│         React Native         │  ← actual frontend tech
└────────────┬────────────────────┘
             │ HTTPS / REST
┌────────────▼────────────────────┐
│      Express.js API Server      │
│  ┌──────────┐  ┌─────────────┐  │
│  │  Routes  │  │  Middleware │  │
│  └──────────┘  └─────────────┘  │
│  ┌──────────────────────────┐   │
│  │     Service Layer        │   │
│  └──────────────────────────┘   │
└───┬──────────────┬──────────────┘
    │              │
┌───▼───┐    ┌─────▼──────┐
│MongoDB│    │ External   │
│ Atlas │    │ APIs (AI)  │
└───────┘    └────────────┘
```

### 2.2 Request Flow Diagram (Mermaid)
```mermaid
sequenceDiagram
    participant U as User (Mobile App)
    participant F as Frontend (React Native)
    participant A as API Server (Express.js)
    participant DB as Database (MongoDB)
    participant AI as AI Service (NLP/ML)

    U->>F: Reports toxic behavior
    F->>A: POST /api/reports
    A->>DB: Insert report
    DB-->>A: Report inserted
    A->>AI: AI API call (analyze report)
    AI-->>A: Analysis result
    A->>DB: Update report with analysis result
    DB-->>A: Report updated
    A-->>F: JSON response
    F-->>U: UI update
```

### 2.3 Architecture Pattern
The architecture pattern used in GameGuard is a layered architecture, consisting of a frontend layer (React Native), an API layer (Express.js), a service layer, and a database layer (MongoDB). This pattern is suitable for this team size and timeline because it allows for a clear separation of concerns and makes it easier to maintain and scale the application.

### 2.4 Component Responsibilities
The frontend layer is responsible for handling user input and rendering the user interface. It does not own the business logic or database interactions, which are handled by the API layer and service layer, respectively. The API layer is responsible for handling incoming requests, validating data, and interacting with the service layer. The service layer is responsible for implementing the business logic and interacting with the database layer. The database layer is responsible for storing and retrieving data.

## 3. Tech Stack & Justification

| Layer | Technology | Why chosen |
|-------|-----------|------------|
| Frontend | React Native | Cross-platform compatibility, ease of development |
| API Layer | Express.js | Lightweight, flexible, and easy to use |
| Service Layer | Node.js | Allows for easy interaction with database and AI services |
| Database | MongoDB | NoSQL database, easy to scale and flexible schema |
| AI Service | NLP/ML | Allows for accurate analysis of toxic behavior |

## 4. Database Design

### 4.1 Entity-Relationship Diagram
```mermaid
erDiagram
    REPORT {
        string id PK
        string userId FK
        string reportType
        string reportText
        datetime createdAt
    }
    USER {
        string id PK
        string username
        string email
        string passwordHash
        boolean isVerified
        datetime createdAt
    }
    COMMUNITY {
        string id PK
        string name
        string description
        string ownerId FK
        datetime createdAt
    }
    REPORT ||--o{ COMMUNITY : "belongs to"
    REPORT ||--o{ USER : "reported by"
```

### 4.2 Relationship & Association Details
The relationship between Report and Community is driven by the business rule that a report must belong to a community. The cardinality is one-to-one, and it is enforced at the database level. The join strategy is to populate the community ID in the report document. The cascade behavior on delete is to delete all reports belonging to a community when the community is deleted.

### 4.3 Schema Definitions (Code)
```typescript
const reportSchema = new Schema({
  userId: { type: String, required: true, ref: 'User' },
  reportType: { type: String, required: true },
  reportText: { type: String, required: true },
  createdAt: { type: Date, default: Date.now },
}, { timestamps: true });

const userSchema = new Schema({
  username: { type: String, required: true, unique: true },
  email: { type: String, required: true, unique: true },
  passwordHash: { type: String, required: true },
  isVerified: { type: Boolean, default: false },
}, { timestamps: true });

const communitySchema = new Schema({
  name: { type: String, required: true },
  description: { type: String, required: true },
  ownerId: { type: String, required: true, ref: 'User' },
}, { timestamps: true });
```

### 4.4 Indexing Strategy
For the reports collection, we will create a compound index on the community ID and user ID fields. This will optimize queries that filter reports by community and user.

### 4.5 Data Flow Between Entities
When a user reports toxic behavior, a new report document is created in the reports collection. The report document contains a reference to the user who made the report and the community where the report was made. The community document is updated with a reference to the new report. When the AI service analyzes the report, the report document is updated with the analysis result.

## 5. API Design

### 5.1 Authentication & Authorization
GameGuard uses JSON Web Tokens (JWT) for authentication. When a user logs in, a JWT token is generated and sent to the client. The client includes the token in the Authorization header of every request. The API server verifies the token and checks the user's permissions before processing the request.

### 5.2 REST Endpoints
| Method | Path | Auth | Request Body | Response | Description |
|--------|------|------|--------------|----------|-------------|
| POST | /api/reports | Yes | Report data | Report ID | Create a new report |
| GET | /api/reports | Yes |  | Report list | Get a list of reports |
| GET | /api/reports/:id | Yes |  | Report data | Get a report by ID |

### 5.3 Error Handling
GameGuard uses a standard error response format that includes an error code, a message, and a details object. The API server returns a 400 error code for validation errors, a 401 error code for authentication errors, and a 500 error code for internal server errors.

## 6. Frontend Architecture

### 6.1 Folder Structure
```
src/
components/
ReportForm.js
ReportList.js
...
containers/
App.js
...
actions/
reportActions.js
...
reducers/
reportReducer.js
...
...
```

### 6.2 State Management
GameGuard uses Redux for state management. The global state includes the user's authentication data, the list of reports, and the current report being viewed.

### 6.3 Key Pages & Components
The main pages in GameGuard are the report form, the report list, and the community dashboard. The report form component renders a form that allows users to report toxic behavior. The report list component renders a list of reports. The community dashboard component renders a dashboard that shows the community's reports and analytics.

## 7. Core Feature Implementation

### 7.1 AI-Powered Moderation
**User flow:** A user reports toxic behavior, which triggers the AI-powered moderation system.
**Frontend:** The report form component handles the user input and sends the report data to the API server.
**API call:** The API server calls the AI service to analyze the report.
**Backend logic:** The AI service analyzes the report and returns a result. The API server updates the report document with the analysis result.
**Database:** The report document is updated in the reports collection.
**AI integration:** The AI service uses a natural language processing (NLP) algorithm to analyze the report text and determine the severity of the toxic behavior.
**Code snippet:**
```typescript
const analyzeReport = async (reportId) => {
  const report = await Report.findById(reportId);
  const analysisResult = await aiService.analyzeReport(report.reportText);
  report.analysisResult = analysisResult;
  await report.save();
};
```

## 8. Security Considerations
GameGuard takes the following security considerations into account:

* Input validation: GameGuard uses a validation library to validate user input and prevent common web attacks such as SQL injection and cross-site scripting (XSS).
* Authentication token storage: GameGuard stores authentication tokens securely on the client-side using a secure token storage library.
* CORS policy: GameGuard uses a CORS policy to restrict access to the API server from unauthorized domains.
* Rate limiting: GameGuard uses a rate limiting library to prevent brute-force attacks on the API server.
* File upload safety: GameGuard uses a file upload library to validate and sanitize file uploads and prevent common web attacks such as file inclusion and remote code execution.

## 9. MVP Scope Definition

### 9.1 In Scope (MVP)
The following features are in scope for the MVP:

* User registration and authentication
* Report form and report list
* Community dashboard
* AI-powered moderation

### 9.2 Out of Scope (Post-MVP)
The following features are out of scope for the MVP:

* User profiles and profile editing
* Community management and settings
* Report categorization and filtering
* AI model training and customization

### 9.3 Success Criteria
The MVP is considered successful when the following criteria are met:

* Users can register and authenticate successfully
* Users can create and view reports successfully
* The AI-powered moderation system can analyze reports and return accurate results
* The community dashboard can display reports and analytics accurately

## 10. Week-by-Week Implementation Plan

Week 1-2: Set up project structure and dependencies
Week 3-4: Implement user registration and authentication
Week 5-6: Implement report form and report list
Week 7-8: Implement community dashboard
Week 9-10: Implement AI-powered moderation
Week 11-12: Test and debug MVP
Week 13-14: Deploy MVP to production
Week 15-32: Gather feedback and iterate on MVP

## 11. Testing Strategy

| Type | Tool | What is tested | Target coverage |
|------|------|---------------|-----------------|
| Unit | Jest | Individual components | 80% |
| Integration | Jest | API endpoints and integrations | 70% |
| End-to-end | Cypress | User flows and scenarios | 50% |

## 12. Deployment & DevOps

### 12.1 Local Development Setup
To set up the project locally, run the following commands:
```
git clone https://github.com/gameguard/gameguard.git
cd gameguard
npm install
npm start
```

### 12.2 Environment Variables
The following environment variables are required:

* `MONGODB_URI`: MongoDB connection string
* `AI_SERVICE_API_KEY`: AI service API key
* `AUTH_SECRET`: Authentication secret key

### 12.3 Production Deployment
GameGuard is deployed to a VPS using a CI/CD pipeline. The pipeline builds and tests the application, and then deploys it to the VPS.

## 13. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| User adoption | High | Medium | Offer incentives for users to adopt the platform |
| AI model accuracy | Medium | High | Continuously train and improve the AI model |
| Security vulnerabilities | Medium | High | Implement robust security measures and regularly update dependencies |
| Technical debt | Medium | Medium | Prioritize technical debt and allocate time for refactoring |
| Competition | Low | Medium | Differentiate the platform through unique features and user experience |