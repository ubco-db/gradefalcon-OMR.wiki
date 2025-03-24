# System Architecture

This page provides an overview of the GradeFalcon OMR system architecture.

## High-Level Architecture

GradeFalcon OMR is built as a microservices architecture with several key components that work together to provide a complete exam management solution.

```mermaid
flowchart TD
    subgraph Client Layer
        A[Web Frontend]
        B[PDF Viewer]
    end
    
    subgraph API Layer
        C[Backend API]
    end
    
    subgraph Service Layer
        D[Authentication Service]
        E[Exam Management Service]
        F[Template Generation Service]
        G[OMR Processing Service]
    end
    
    subgraph Storage Layer
        H[(PostgreSQL Database)]
        I[File Storage]
    end
    
    A <--> C
    B <--> C
    C <--> D
    C <--> E
    C <--> F
    C <--> G
    D <--> H
    E <--> H
    E <--> I
    F <--> I
    G <--> H
    G <--> I
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#bbf,stroke:#333,stroke-width:2px
    style G fill:#fbb,stroke:#333,stroke-width:2px
    style H fill:#bfb,stroke:#333,stroke-width:2px
```

## Component Description

### Client Layer

- **Web Frontend**: React-based user interface for instructors and students
- **PDF Viewer**: Component for viewing and interacting with PDFs of exams and bubble sheets

### API Layer

- **Backend API**: Express.js-based RESTful API that coordinates communication between the client and service layers

### Service Layer

- **Authentication Service**: Manages user authentication and authorization
- **Exam Management Service**: Handles CRUD operations for exams, classes, and student results
- **Template Generation Service**: Generates custom bubble sheet templates using LaTeX and converts them to PDFs
- **OMR Processing Service**: Processes scanned exams using computer vision techniques to extract and grade student answers

### Storage Layer

- **PostgreSQL Database**: Stores all structured data including:
  - User accounts
  - Courses and classes
  - Exam metadata
  - Answer keys
  - Student results
  - JSON templates
- **File Storage**: Stores binary files such as:
  - Generated PDFs
  - Scanned exam images
  - Temporary cache files

## Key Technologies

- **Frontend**: React, Material-UI
- **Backend**: Node.js, Express
- **Database**: PostgreSQL with JSONB support
- **OMR Processing**: Python, OpenCV, NumPy
- **Template Generation**: LaTeX, Node.js
- **Authentication**: Auth0
- **Containerization**: Docker, Docker Compose

## Data Flow

The system has several key data flows:

1. **Exam Creation Flow**:
   - Custom bubble sheet generation
   - Answer key creation
   - Storage in database

2. **Exam Processing Flow**:
   - Upload of scanned exams
   - OMR processing
   - Grading and result storage

For detailed information on these flows, see:
- [Exam Creation Data Flow](Exam-Creation-Data-Flow)
- [Exam Processing Flow](Exam-Processing-Flow)

## Deployment Architecture

```mermaid
flowchart TD
    A[Web Browser] <--> B[NGINX Reverse Proxy]
    B <--> C[Frontend Container]
    B <--> D[Backend Container]
    D <--> E[PostgreSQL Container]
    D <--> F[OMR Service Container]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style F fill:#fbb,stroke:#333,stroke-width:2px
    style E fill:#bfb,stroke:#333,stroke-width:2px
```

The system is containerized using Docker and can be deployed with Docker Compose. The main components are:

- **Frontend Container**: Serves the React application
- **Backend Container**: Runs the Node.js/Express API server
- **PostgreSQL Container**: Houses the database
- **OMR Service Container**: Runs the Python-based OMR processing service
- **NGINX Reverse Proxy**: Handles routing and SSL termination

## Security Considerations

- Authentication using Auth0 with JWT tokens
- Role-based access control (instructor vs. student)
- Data encryption in transit (HTTPS)
- Secure file storage with sanitized file paths
- Input validation and sanitization
- Rate limiting for APIs 