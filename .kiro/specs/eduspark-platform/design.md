# EduSpark Platform Design Document

## Overview

EduSpark is built as a full-stack web application using modern technologies to ensure scalability, maintainability, and excellent user experience. The platform follows a microservices-inspired architecture with clear separation between frontend and backend, utilizing React for the user interface and Flask with MongoDB for the backend services.

## Architecture

### System Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        A[React SPA] --> B[React Router]
        A --> C[Component Library]
        A --> D[State Management]
    end
    
    subgraph "API Layer"
        E[Flask Application] --> F[Blueprint Routes]
        E --> G[Authentication Middleware]
        E --> H[File Upload Handler]
    end
    
    subgraph "Data Layer"
        I[MongoDB Database] --> J[Users Collection]
        I --> K[Opportunities Collection]
        I --> L[Projects Collection]
        I --> M[Connections Collection]
    end
    
    subgraph "External Services"
        N[Groq AI API]
        O[File Storage System]
    end
    
    A --> E
    E --> I
    E --> N
    E --> O
```

### Technology Stack

**Frontend:**
- React 19.0.0 with modern hooks and functional components
- React Router DOM for client-side routing
- Tailwind CSS for responsive styling
- Lucide React for consistent iconography
- Axios for HTTP client communication
- React Hot Toast for user notifications

**Backend:**
- Flask 3.1.0 as the web framework
- Flask-PyMongo for MongoDB integration
- Flask-CORS for cross-origin resource sharing
- Werkzeug for security utilities
- Python-dotenv for environment configuration

**Database:**
- MongoDB for document-based data storage
- Collections: students, mentors, entrepreneurs, opportunities, applications, projects, connections

**External Services:**
- Groq AI API for intelligent tech mentoring
- Local file system for document and image storage

## Components and Interfaces

### Frontend Component Architecture

```mermaid
graph TD
    A[App.jsx] --> B[Router Configuration]
    A --> C[Global Navigation]
    A --> D[Authentication Context]
    
    B --> E[Student Routes]
    B --> F[Mentor Routes]
    B --> G[Entrepreneur Routes]
    B --> H[Public Routes]
    
    E --> I[Student Dashboard]
    E --> J[Profile Management]
    E --> K[Project Showcase]
    E --> L[Opportunities Browser]
    
    F --> M[Mentor Dashboard]
    F --> N[Connection Management]
    F --> O[Profile Settings]
    
    G --> P[Entrepreneur Dashboard]
    G --> Q[Hiring Board]
    G --> R[Applicant Management]
```

### Backend API Structure

**Authentication Routes (`/auth`)**
- `POST /auth/login` - User authentication with role-based routing
- `POST /auth/register` - User registration with role validation

**Student Routes (`/student`)**
- `GET /student/profile/<id>` - Retrieve student profile
- `PUT /student/profile/<id>` - Update student profile
- `GET /student/projects/<id>` - Get student projects
- `POST /student/projects` - Create new project
- `PUT /student/projects/<id>` - Update project
- `DELETE /student/projects/<id>` - Delete project
- `POST /student/applications/<id>` - Submit job application
- `GET /student/applications/<id>` - Get student applications
- `POST /student/tech-mentor` - AI-powered tech mentoring

**Mentor Routes (`/mentor`)**
- `GET /mentor/all` - List all mentors
- `GET /mentor/profile/<id>` - Get mentor profile
- `PUT /mentor/profile/<id>` - Update mentor profile
- `POST /mentor/connections/request` - Request mentor connection
- `GET /mentor/connections/<user_id>/<role>` - Get user connections
- `GET /mentor/connections/mentor/<id>` - Get mentor's connections
- `PUT /mentor/connections/<id>/status` - Update connection status

**Entrepreneur Routes (`/entrepreneur`)**
- `GET /entrepreneur/profile/<id>` - Get entrepreneur profile
- `PUT /entrepreneur/profile/<id>` - Update entrepreneur profile
- `POST /entrepreneur/opportunities` - Create job opportunity
- `GET /entrepreneur/opportunities/<id>` - Get 