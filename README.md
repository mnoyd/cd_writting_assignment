# Photo Annotation Service: Design Document

This document provides a comprehensive overview of the Photo Annotation Service, including requirements, data models, system architecture, and API design.

---

# 1. Project Requirements

This document outlines the functional requirements, non-functional requirements, and key assumptions for the photo annotation service.

## 1.1. Functional Requirements

These requirements define the specific behaviors and functions of the system.

*   **User Management**:
    *   Users must be able to log in and out of the system.
*   **Photo Handling**:
    *   Users must be able to upload photos (PNG and JPEG formats).
    *   Users must be able to view uploaded photos within the application.
*   **Annotation & Communication**:
    *   Users must be able to draw a circle on a specific area of a photo to create an annotation.
    *   Users must be able to attach an initial text message to an annotation, starting a message thread.
    *   Users must be able to view all existing annotations on a photo.
    *   Multiple users must be able to post text replies within an annotation's message thread.

## 1.2. Non-Functional Requirements

These requirements define the quality attributes and operational characteristics of the system.

*   **Security**: The system must ensure secure user authentication and authorization. All data, both in transit and at rest, must be encrypted.
*   **Usability**: The user interface must be intuitive and easy to use, particularly for non-technical users in a factory setting.
*   **Performance**: The application must be highly responsive. Core user actions (viewing photos, adding comments) should complete in under 500ms. Photo uploads should be processed asynchronously to avoid blocking the user interface.
*   **Scalability**: The architecture must be designed to scale horizontally to support a growing number of users (from 500+ per company) and a large volume of data without performance degradation.
*   **Availability**: The service must be highly available (e.g., 99.9% uptime) during primary business hours, as it is intended for operational communication.
*   **Testing**: The codebase must have a high level of automated test coverage, including unit, integration, and end-to-end tests, to ensure reliability and facilitate CI/CD.
*   **Monitoring**: The system must have comprehensive monitoring and logging to track application health, performance metrics, and errors. This will enable proactive issue detection and faster troubleshooting.
*   **Cost**: The system must be designed to be cost-effective, with minimal ongoing expenses and easy scalability.

## 1.3. Assumptions

These assumptions clarify the scope and scale for which the system is being designed.

*   **Photo File Formats**: The system will primarily support `JPEG` and `PNG` formats, which are common for digital photography.
*   **Photo File Size**: The system will support photos up to **30 MB**.
*   **Upload Behavior**: We assume a "bursty" usage pattern. An active user might upload a batch of **10-20 photos** related to a single inspection or issue. On average, we'll design for an individual active user uploading **5-10 photos per day** rather than massive infrequent bulk uploads.
*   **Storage Projections**: Based on 500 users with 20% daily activity, we project approximately **750 photo uploads per day**. At a maximum size of 30 MB per photo, this translates to roughly **675 GB of new storage per month**.
*   **Peak Concurrent Users**: We assume **10-15% of total users (50-75)** may be active simultaneously during peak hours (e.g., shift changes), influencing real-time performance and resource allocation.
*   **Data Retention Policy**: Data (photos) will be **retained indefinitely** by default. Future work may introduce archiving policies for cost management.
*   **Network Conditions**: The system should be designed for potentially **unreliable or low-bandwidth network conditions** typical of a factory floor, suggesting the need for resilient client-side behavior (e.g., offline support).
*   **Permission Granularity**: We assume a role-based access control model where specific roles (e.g., "Manager") have elevated privileges, such as resolving or deleting annotation threads, while others have more limited access.
*   **Flat Message Reply System**: Based on the time pressure to deliver a viable product quickly, we will implement a flat message reply system. All messages will reply to the main annotation thread directly, rather than to other messages. This approach simplifies the UI/UX design and avoids the complexity of handling nested/recursive message structures, which would require more development and testing effort.
*   **Architectural Flexibility**: The architecture should be designed to support deployment on both cloud environments and on-premise (bare metal) servers with minimal to no changes in the core application logic. This ensures portability and avoids vendor lock-in.

---

# 2. Data Entities (ER Diagram)

```mermaid
erDiagram
    %% User Management Entities
    User {
        UUID user_id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        UUID role_id FK
        boolean is_active
        timestamp created_at
        timestamp updated_at
        timestamp last_login_at
    }

    Role {
        UUID role_id PK
        string name
        text description
        json permissions
        boolean is_system_role
        timestamp created_at
    }

    %% Photo Management Entities
    UploadBatch {
        UUID batch_id PK
        UUID uploaded_by FK
        string name
        text description
        integer photo_count
        bigint total_size_bytes
        string status
        timestamp created_at
        timestamp completed_at
    }

    Photo {
        UUID photo_id PK
        UUID uploaded_by FK
        string original_filename
        string title
        text description
        bigint file_size_bytes
        string mime_type
        integer width_pixels
        integer height_pixels
        UUID upload_batch_id FK
        json metadata
        boolean is_processed
        boolean is_deleted
        timestamp uploaded_at
        timestamp processed_at
    }

    PhotoFile {
        UUID file_id PK
        UUID photo_id FK
        string storage_provider
        string storage_path
        string storage_bucket
        string file_hash_md5
        string file_hash_sha256
        string thumbnail_path
        string compressed_path
        string processing_status
        text processing_error
        timestamp created_at
        timestamp updated_at
    }

    %% Annotation System Entities
    Annotation {
        UUID annotation_id PK
        UUID photo_id FK
        UUID created_by FK
        UUID assigned_to FK
        decimal center_x
        decimal center_y
        decimal radius
        string color
        string title
        string priority
        string status
        boolean is_deleted
        timestamp created_at
        timestamp updated_at
        timestamp resolved_at
        UUID resolved_by FK
    }

    MessageThread {
        UUID thread_id PK
        UUID annotation_id FK
        integer message_count
        timestamp last_message_at
        UUID last_message_by FK
        boolean is_locked
        timestamp created_at
        timestamp updated_at
    }

    Message {
        UUID message_id PK
        UUID thread_id FK
        UUID author_id FK
        text content
        boolean is_system_message
        boolean is_edited
        boolean is_deleted
        timestamp created_at
        timestamp updated_at
        timestamp edited_at
    }

    %% System Entities
    FileProcessingJob {
        UUID job_id PK
        UUID photo_id FK
        string job_type
        string status
        integer priority
        integer attempts
        integer max_attempts
        text error_message
        timestamp started_at
        timestamp completed_at
        timestamp created_at
    }

    SystemSettings {
        string setting_key PK
        text setting_value
        string data_type
        text description
        boolean is_public
        UUID updated_by FK
        timestamp updated_at
    }

    %% Relationships
    Role ||--o{ User : "assigned_to"
    
    User ||--o{ Photo : "uploads"
    User ||--o{ UploadBatch : "creates"
    User ||--o{ Annotation : "creates"
    User ||--o{ Annotation : "assigned"
    User ||--o{ Annotation : "resolves"
    User ||--o{ Message : "authors"
    User ||--o{ MessageThread : "last_message_by"
    User ||--o{ SystemSettings : "updates"

    UploadBatch ||--o{ Photo : "contains"

    Photo ||--|| PhotoFile : "has_file"
    Photo ||--o{ Annotation : "annotated_with"
    Photo ||--o{ FileProcessingJob : "processed_by"

    Annotation ||--|| MessageThread : "has_thread"
    MessageThread ||--o{ Message : "contains"
```

---

# 3. System Architecture

## 3.1. Overview
Two deployment architectures designed for factory floor photo annotation with 500+ users, 750 photos/day, and <500ms response times.

## 3.2. Version 1: Self-Hosted Architecture

### 3.2.1. Architecture Components

#### Frontend Tier
```
Web Browser (Factory Floor Devices)
├── React/Vue.js SPA
├── JWT Token Storage
├── Image Upload with Progress
├── Real-time Annotation Drawing
└── Offline-capable PWA
```

#### Application Tier
```
Load Balancer (HAProxy/Nginx)
├── App Server 1 (Node.js/Golang)
├── App Server 2 (Node.js/Golang)
└── App Server N (Horizontal scaling)

API Features:
├── JWT Authentication
├── RESTful Photo API
├── WebSocket for Real-time Updates
├── File Upload Processing
└── Background Job Processing
```

#### Data Tier
```
Primary Database (PostgreSQL)
├── User Management Tables
├── Photo Metadata Tables
├── Annotation & Message Tables
└── Read Replicas (for scaling)

File Storage
├── Local File System
├── Network Attached Storage (NAS)
└── Backup Storage
```

#### Infrastructure Services
```
Background Jobs
├── Redis Queue
├── Image Processing Workers
└── Thumbnail Generation

Monitoring
├── Application Logs
├── Performance Metrics
└── Health Checks

Backup System
├── Database Backups
├── File System Backups
└── Disaster Recovery
```

### 3.2.2. Self-Hosted Technology Stack

#### Enterprise Self-Hosted Stack

**Container Orchestration**
- **Kubernetes** - Enterprise-grade orchestration, auto-healing, rolling updates
- **Helm Charts** - Package management for consistent deployments

**Service Mesh & Load Balancing**
- **Traefik** - Dynamic service discovery, automatic SSL, built-in Kubernetes integration
- **Nginx** - Reverse proxy for external traffic, rate limiting, static file serving

**Application Stack**
- **Frontend**: React.js + TypeScript + Vite (fast builds for factory deployment cycles)
- **Backend**: Go + Gin Framework (compiled binaries, superior performance for <500ms requirement)
- **API Gateway**: Kong Gateway - Rate limiting, JWT validation, API versioning

**Data Layer**
- **PostgreSQL 15** with **Patroni** (HA clustering) + **PgBouncer** (connection pooling)
- **MinIO** - S3-compatible object storage, perfect for photo files with built-in CDN
- **Redis Cluster** - Distributed caching + message queuing with failover

**Monitoring & Observability**
- **Prometheus** + **Grafana** - Metrics collection and visualization
- **Jaeger** - Distributed tracing for performance debugging
- **Loki** - Log aggregation (lightweight alternative to ELK)
- **AlertManager** - Intelligent alerting with factory-specific rules

**DevOps & CI/CD**
- **Jenkins** - Self-hosted CI/CD with pipeline-as-code (Jenkinsfile)
- **Ansible** - Infrastructure automation and application deployment
- **GitLab CE** - Self-hosted Git with integrated CI/CD runners
- **Harbor** - Private Docker registry with vulnerability scanning
- **ArgoCD** - GitOps continuous deployment for Kubernetes
- **Sealed Secrets** - Encrypted Kubernetes secrets management

**Why This CI/CD Stack?**

**Jenkins over Cloud CI/CD**: 
- Runs on your infrastructure (no external dependencies)
- Full control over build agents and deployment timing
- Perfect for factory networks with limited internet access
- Integrates with Ansible for infrastructure automation

**Ansible for Infrastructure**: 
- Idempotent server configuration management
- Automates Kubernetes cluster setup and maintenance
- Handles rolling updates across multiple factory locations
- YAML-based playbooks for infrastructure as code

**ArgoCD for Deployments**: 
- GitOps workflow (Git is source of truth)
- Automatic sync between Git and Kubernetes state
- Rollback capabilities for failed factory deployments
- Visual deployment status for operations teams

**Infrastructure**
- **MetalLB** - Load balancer for bare metal Kubernetes
- **Longhorn** - Distributed storage for persistent volumes
- **cert-manager** - Automatic SSL certificate management

### 3.2.3. Why These Choices?

**Kubernetes over Docker Compose**: 
- Auto-healing for factory floor reliability
- Zero-downtime deployments during shift changes
- Built-in service discovery and load balancing

**Traefik over pure Nginx**: 
- Automatic service discovery (no manual config updates)
- Built-in Let's Encrypt integration
- Dynamic routing based on Kubernetes annotations

**Patroni PostgreSQL**: 
- Automatic failover for high availability
- Zero-downtime maintenance windows
- Streaming replication for read scaling

### 3.2.4. Infrastructure Requirements
```
Minimum Production Setup:
├── App Servers: 2x 8GB RAM, 4 CPU cores
├── Database Server: 16GB RAM, 8 CPU cores, SSD
├── File Storage: 2TB+ NFS/SAN with backup
├── Load Balancer: 4GB RAM, 2 CPU cores
└── Network: Gigabit LAN, redundant internet
```

### 3.2.5. Self-Hosted Deployment Architecture
```
┌─────────────────────────────────────────┐
│           Factory Floor Network         │
├─────────────────────────────────────────┤
│  [Tablets/Devices] → [WiFi/Ethernet]    │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│         Load Balancer (Nginx)           │
├─────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────────────┐ │
│ │   App-01    │ │      App-02         │ │
│ │ Node.js API │ │   Node.js API       │ │
│ │   + JWT     │ │     + JWT           │ │
│ └─────────────┘ └─────────────────────┘ │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│           Data Layer                    │
├─────────────────────────────────────────┤
│ ┌──────────────┐ ┌─────────────────────┐│
│ │ PostgreSQL   │ │   File Storage      ││
│ │   Primary    │ │   (NAS/Local FS)    ││
│ │              │ │                     ││
│ │ ┌──────────┐ │ │ ┌─────────────────┐ ││
│ │ │ Read     │ │ │ │ Image Files     │ ││
│ │ │ Replica  │ │ │ │ Thumbnails      │ ││
│ │ └──────────┘ │ │ │ Temp Processing │ ││
│ └──────────────┘ │ └─────────────────────┘│
│                  │                       │
│ ┌──────────────┐ │                       │
│ │    Redis     │ │                       │
│ │ Job Queue    │ │                       │
│ │ + Cache      │ │                       │
│ └──────────────┘ │                       │
└─────────────────────────────────────────┘
```

## 3.3. Version 2: Cloud-Based Architecture

### 3.3.1. Architecture Components

#### Frontend Tier
```
CDN (CloudFlare/AWS CloudFront)
├── Static React App
├── Global Edge Caching
├── DDoS Protection
└── SSL Termination
```

#### Application Tier
```
Container Orchestration (Kubernetes/ECS)
├── API Gateway
├── Authentication Service
├── Photo Processing Service
├── Annotation Service
├── Message Service
└── File Upload Service

Auto-scaling Features:
├── Horizontal Pod Autoscaling
├── Load-based Scaling
└── Traffic-based Routing
```

#### Data Tier
```
Managed Database (RDS PostgreSQL/Cloud SQL)
├── Multi-AZ Deployment
├── Automated Backups
├── Read Replicas
└── Connection Pooling

Cloud Storage
├── Object Storage (S3/Cloud Storage)
├── CDN Integration
├── Automated Backup
└── Lifecycle Management
```

#### Cloud Services
```
Managed Services
├── Message Queue (SQS/Cloud Tasks)
├── Cache (ElastiCache/Memorystore)
├── Monitoring (CloudWatch/Cloud Monitoring)
├── Logging (CloudTrail/Cloud Logging)
└── Security (WAF/Cloud Armor)
```

### 3.3.2. Cloud Technology Stack

#### AWS Cloud Stack

**Frontend Delivery**
- **CloudFront CDN** - Global edge locations, 99.99% availability SLA
- **S3 Static Hosting** - React app with versioned deployments

**Container Platform**
- **Amazon EKS** - Managed Kubernetes (vs ECS) for workload portability and advanced scaling
- **Fargate** - Serverless containers, pay-per-use, automatic scaling
- **Application Load Balancer** - Layer 7 routing with health checks

**Application Stack**
- **API Gateway v2** - HTTP API for lower latency than REST API (30% faster)
- **Lambda@Edge** - JWT validation at CDN edge for global performance
- **Node.js on Fargate** - Containerized APIs with auto-scaling

**Data & Storage**
- **RDS PostgreSQL** with Multi-AZ + **Aurora Serverless v2** for read replicas
- **S3** for photo storage with **Intelligent Tiering** (cost optimization)
- **ElastiCache Redis Cluster** - Managed caching with automatic failover

**Background Processing**
- **SQS FIFO Queues** - Guaranteed message ordering for photo processing
- **Lambda Functions** - Serverless image processing (thumbnail generation)
- **EventBridge** - Event-driven architecture for system integration

**Monitoring & Security**
- **CloudWatch** + **X-Ray** - Comprehensive monitoring and tracing
- **WAF** - DDoS protection and bot filtering for factory security
- **Secrets Manager** - Encrypted credential management
- **VPC Flow Logs** - Network security monitoring

**DevOps & CI/CD (Option A: AWS-Native)**
- **CodePipeline** + **CodeBuild** - Managed CI/CD with automatic scaling
- **ECR** - Private container registry with vulnerability scanning
- **Systems Manager** - Configuration and secrets management
- **ArgoCD on EKS** - GitOps deployment for Kubernetes workloads

**DevOps & CI/CD (Option B: Jenkins + AWS)**
- **Jenkins on EC2** - Self-managed CI with AWS integrations
- **ECR** - Container registry (Jenkins pushes images here)
- **ArgoCD on EKS** - GitOps deployment pulling from ECR
- **AWS CLI/SDK** - Jenkins plugins for S3, RDS, and other AWS services

### 3.3.3. Why Jenkins + AWS Works Well:

**Jenkins Benefits on AWS**:
- **Consistent tooling** - Same Jenkins setup as self-hosted (team familiarity)
- **Hybrid workflows** - Can deploy to both self-hosted and AWS from same pipeline
- **AWS integrations** - Rich plugin ecosystem for S3, ECR, RDS, etc.
- **Cost control** - Run Jenkins on Spot instances for 70% cost savings

**AWS-Specific Jenkins Advantages**:
- **ECR integration** - Native Docker registry with security scanning
- **IAM roles** - Secure service-to-service authentication
- **CloudWatch logs** - Centralized build and deployment logging
- **Auto-scaling agents** - Jenkins agents on EC2 Auto Scaling Groups

**Jenkins vs CodePipeline**:
```
Jenkins:                        CodePipeline:
├── Full pipeline flexibility  ├── AWS-native integration
├── Rich plugin ecosystem      ├── Serverless (no management)
├── Complex build logic        ├── Simple linear pipelines
├── Multi-cloud capable        ├── AWS service optimized
└── Team familiarity           └── Pay-per-execution model
```

### 3.3.4. Why These Choices?

**EKS over ECS**: 
- Kubernetes portability (can migrate to self-hosted later)
- Better ecosystem for complex microservices
- More granular resource control for cost optimization

**API Gateway v2 over v1**: 
- 70% cost reduction for high-volume traffic
- 30% lower latency (critical for <500ms target)
- Native JWT authorizer support

**Aurora Serverless v2**: 
- Auto-scaling from 0.5 to 128 ACUs based on traffic
- Perfect for factory "bursty" usage patterns
- 90% cost savings during off-hours

**S3 Intelligent Tiering**: 
- Automatic cost optimization for photo archives
- 68% cost reduction for infrequently accessed photos
- No retrieval fees (unlike Glacier)

**Lambda@Edge for Auth**: 
- JWT validation at 400+ edge locations globally
- Reduces API Gateway load by 60%
- Sub-50ms authentication response times

### 3.3.5. Cloud Deployment Architecture
```
┌─────────────────────────────────────────┐
│        Factory Floor Devices            │
├─────────────────────────────────────────┤
│     [Tablets/Devices] → [Internet]      │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│              Cloud CDN                  │
│         (Static Assets)                 │
├─────────────────────────────────────────┤
│ ┌─────────────────────────────────────┐ │
│ │          API Gateway                │ │
│ │      (Rate Limiting + SSL)          │ │
│ └─────────────────┬───────────────────┘ │
└─────────────────────────────────────────┘
                    │
┌─────────────────▼───────────────────────┐
│        Container Platform               │
│         (Kubernetes/ECS)                │
├─────────────────────────────────────────┤
│ ┌─────────┐ ┌─────────┐ ┌─────────────┐ │
│ │Auth API │ │Photo API│ │Annotation   │ │
│ │Service  │ │Service  │ │API Service  │ │
│ └─────────┘ └─────────┘ └─────────────┘ │
│                                         │
│ ┌─────────┐ ┌─────────┐ ┌─────────────┐ │
│ │Message  │ │File     │ │Background   │ │
│ │Service  │ │Service  │ │Workers      │ │
│ └─────────┘ └─────────┘ └─────────────┘ │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│           Managed Services              │
├─────────────────────────────────────────┤
│ ┌──────────────┐ ┌─────────────────────┐│
│ │  PostgreSQL  │ │   Object Storage    ││
│ │   (Managed)  │ │   (S3/Cloud Store)  ││
│ │              │ │                     ││
│ │ Multi-AZ     │ │ ┌─────────────────┐ ││
│ │ Auto-backup  │ │ │ Images + Files  │ ││
│ │ Read Replica │ │ │ Auto-CDN        │ ││
│ └──────────────┘ │ │ Lifecycle Mgmt  │ ││
│                  │ └─────────────────────┘│
│ ┌──────────────┐ │                       │
│ │    Redis     │ │                       │
│ │  (Managed)   │ │                       │
│ │ Auto-scaling │ │                       │
│ └──────────────┘ │                       │
└─────────────────────────────────────────┘
```

## 3.4. Architecture Comparison

### 3.4.1. Self-Hosted Advantages
- **Full Control**: Complete infrastructure ownership
- **Data Sovereignty**: All data stays on-premises
- **Cost Predictability**: Fixed infrastructure costs
- **Network Control**: Optimized for factory LAN
- **Compliance**: Easier regulatory compliance
- **Customization**: Full stack customization freedom

### 3.4.2. Self-Hosted Challenges  
- **Higher Complexity**: Manual infrastructure management
- **Backup Responsibility**: DIY disaster recovery
- **Scaling Effort**: Manual capacity planning
- **Security Burden**: Full security stack management
- **Maintenance Overhead**: OS/DB/App updates

### 3.4.3. Cloud-Based Advantages
- **Managed Infrastructure**: Automated scaling and maintenance
- **Global Reliability**: Multi-region redundancy
- **Built-in Security**: Enterprise-grade security services
- **Faster Development**: Focus on application, not infrastructure  
- **Auto-scaling**: Handle traffic spikes automatically
- **Integrated Monitoring**: Rich observability tools

### 3.4.4. Cloud-Based Challenges
- **Ongoing Costs**: Pay-as-you-scale pricing
- **Vendor Lock-in**: Cloud provider dependencies
- **Network Latency**: Internet-dependent performance
- **Data Location**: Less control over data geography
- **Compliance Complexity**: Cloud compliance requirements

## 3.5. Performance Targets Achievement

### 3.5.1. Self-Hosted Performance Strategy
```
Response Time (<500ms):
├── Local Network Advantage (1-5ms latency)
├── Dedicated Hardware Resources
├── Optimized Database Queries + Indexes
├── Redis Caching Layer
└── CDN for Static Assets

Scalability (500+ users):
├── Horizontal App Server Scaling
├── Database Read Replicas  
├── Connection Pooling
└── Load Balancing
```

### 3.5.2. Cloud Performance Strategy  
```
Response Time (<500ms):
├── Global CDN Edge Locations
├── Auto-scaling Compute Resources
├── Managed Database Optimization
├── Redis Caching + Connection Pooling
└── Regional Data Center Selection

Scalability (500+ users):
├── Container Auto-scaling
├── Database Connection Management
├── Object Storage CDN
└── Message Queue Buffering
```
---

# 4. API Design

This document outlines the RESTful API for the Photo Annotation Service. The API is designed to be resource-oriented, with predictable URLs and standard HTTP verbs.

## 4.1. Authentication

```
POST /auth/login - User login with credentials
POST /auth/logout - User logout
POST /auth/refresh - Refresh JWT token
```

## 4.2. Users & Roles

```
GET /users - List all users
GET /users/{id} - Get user details
PUT /users/{id} - Update user profile
GET /roles - List available roles
PUT /users/{id}/role - Assign role to user
```

## 4.3. Photo Management

```
POST /photos - Upload single photo
POST /photos/batch - Upload multiple photos
GET /photos - List photos with filters
GET /photos/{id} - Get photo details
GET /photos/{id}/file - Download photo file
DELETE /photos/{id} - Delete photo
GET /photos/{id}/thumbnail - Get photo thumbnail
```

## 4.4. Upload Batches

```
GET /batches - List upload batches
GET /batches/{id} - Get batch details
GET /batches/{id}/photos - List photos in batch
```

## 4.5. Annotations

```
POST /photos/{id}/annotations - Create annotation on photo
GET /photos/{id}/annotations - List photo annotations
GET /annotations/{id} - Get annotation details
PUT /annotations/{id} - Update annotation
DELETE /annotations/{id} - Delete annotation
PUT /annotations/{id}/status - Update annotation status
PUT /annotations/{id}/assign - Assign annotation to user
```

## 4.6. Messages

```
POST /annotations/{id}/messages - Post message to annotation
GET /annotations/{id}/messages - List annotation messages
PUT /messages/{id} - Edit message
DELETE /messages/{id} - Delete message
```

## 4.7. File Processing

```
GET /jobs - List processing jobs
GET /jobs/{id} - Get job status
POST /jobs/{id}/retry - Retry failed job
```

## 4.8. System

```
GET /health - Health check
GET /settings - Get system settings
PUT /settings - Update system settings
```
