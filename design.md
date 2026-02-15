# Design Document

## Overview

The AI-powered code learning platform is designed as a microservices architecture leveraging cloud-native technologies to provide scalable, personalized code learning experiences. The system combines AI/ML capabilities for proficiency assessment and content generation with secure code execution environments and real-time adaptive learning paths.

## Architecture

### High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend Layer                           │
├─────────────────────────────────────────────────────────────────┤
│  React SPA │ Monaco Editor │ Three.js Visualizations │ PWA     │
└─────────────────────────────────────────────────────────────────┘
                                │
                        ┌───────┴───────┐
                        │  API Gateway  │
                        │  (AWS/CloudFront) │
                        └───────┬───────┘
                                │
┌─────────────────────────────────────────────────────────────────┐
│                     Microservices Layer                         │
├─────────────────────────────────────────────────────────────────┤
│ User Service │ Learning │ Codebase │ Execution │ AI/ML │ Analytics│
│   (FastAPI)  │ Service  │ Service  │  Service  │Service│ Service  │
│              │(FastAPI) │(Node.js) │(FastAPI)  │(Python)│(FastAPI)│
└─────────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────────┐
│                      Data Layer                                 │
├─────────────────────────────────────────────────────────────────┤
│PostgreSQL│ Neo4j │ DynamoDB │ OpenSearch │ Redis │ S3 Storage   │
│(User Data)│(Graph)│(Sessions)│ (Vector)   │(Cache)│(Assets)     │
└─────────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────────┐
│                 Infrastructure Layer                            │
├─────────────────────────────────────────────────────────────────┤
│    Kubernetes Cluster │ Docker Containers │ AWS Lambda         │
│    ECS/Fargate        │ Auto Scaling      │ CloudWatch         │
└─────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

**Frontend Layer:**
- React SPA: Main user interface with responsive design
- Monaco Editor: Code editing with syntax highlighting and IntelliSense
- Three.js: 3D visualizations for code structure and execution flow
- PWA capabilities: Offline learning and mobile optimization

**API Gateway:**
- Request routing and load balancing
- Authentication and authorization
- Rate limiting and DDoS protection
- API versioning and documentation

**Microservices:**
- User Service: Authentication, profiles, progress tracking
- Learning Service: Path generation, content delivery, struggle detection
- Codebase Service: Repository analysis, concept extraction, knowledge graphs
- Execution Service: Secure code execution, containerized environments
- AI/ML Service: Proficiency assessment, content personalization, NLP
- Analytics Service: Metrics collection, A/B testing, reporting

## Components and Interfaces

### User Service Interface

```python
class UserService:
    def authenticate_user(self, oauth_token: str) -> UserSession
    def get_user_profile(self, user_id: str) -> UserProfile
    def update_skill_assessment(self, user_id: str, skills: Dict[str, float]) -> bool
    def track_learning_progress(self, user_id: str, progress: LearningProgress) -> bool
    def get_user_preferences(self, user_id: str) -> UserPreferences
```

### Learning Service Interface

```python
class LearningService:
    def generate_learning_path(self, user_id: str, codebase_id: str) -> LearningPath
    def get_next_concept(self, user_id: str, path_id: str) -> ConceptExplanation
    def detect_struggle(self, user_id: str, interaction_data: InteractionData) -> StruggleLevel
    def adapt_content_difficulty(self, user_id: str, concept_id: str, performance: float) -> ContentAdjustment
    def generate_explanation(self, concept_id: str, user_profile: UserProfile) -> Explanation
```

### Codebase Service Interface

```python
class CodebaseService:
    def import_repository(self, repo_url: str) -> ImportJob
    def analyze_codebase(self, codebase_id: str) -> CodebaseAnalysis
    def extract_concepts(self, codebase_id: str) -> List[CodeConcept]
    def build_knowledge_graph(self, codebase_id: str) -> KnowledgeGraph
    def get_code_dependencies(self, codebase_id: str, file_path: str) -> Dependencies
```

### Execution Service Interface

```python
class ExecutionService:
    def create_environment(self, language: str, user_id: str) -> ExecutionEnvironment
    def execute_code(self, env_id: str, code: str) -> ExecutionResult
    def get_execution_trace(self, execution_id: str) -> ExecutionTrace
    def cleanup_environment(self, env_id: str) -> bool
    def validate_code_security(self, code: str) -> SecurityValidation
```

## Data Models

### User Profile Model

```python
@dataclass
class UserProfile:
    user_id: str
    github_username: Optional[str]
    skill_levels: Dict[str, SkillLevel]  # language/framework -> proficiency
    learning_preferences: LearningPreferences
    contribution_history: List[ContributionRecord]
    created_at: datetime
    updated_at: datetime

@dataclass
class SkillLevel:
    proficiency: float  # 0.0 to 1.0
    confidence: float   # 0.0 to 1.0
    last_assessed: datetime
    evidence_sources: List[str]  # GitHub commits, exercises, etc.
```

### Learning Path Model

```python
@dataclass
class LearningPath:
    path_id: str
    user_id: str
    codebase_id: str
    concepts: List[ConceptNode]
    current_position: int
    estimated_completion_time: timedelta
    difficulty_level: float
    created_at: datetime

@dataclass
class ConceptNode:
    concept_id: str
    name: str
    description: str
    prerequisites: List[str]
    difficulty: float
    estimated_time: timedelta
    content_variations: List[ContentVariation]
```

### Codebase Analysis Model

```python
@dataclass
class CodebaseAnalysis:
    codebase_id: str
    repository_url: str
    languages: Dict[str, float]  # language -> percentage
    frameworks: List[str]
    architecture_patterns: List[str]
    complexity_metrics: ComplexityMetrics
    knowledge_graph: KnowledgeGraph
    analysis_timestamp: datetime

@dataclass
class KnowledgeGraph:
    nodes: List[ConceptNode]
    edges: List[ConceptRelation]
    entry_points: List[str]  # Recommended starting concepts
```

### Execution Environment Model

```python
@dataclass
class ExecutionEnvironment:
    env_id: str
    user_id: str
    language: str
    container_id: str
    resource_limits: ResourceLimits
    created_at: datetime
    expires_at: datetime
    status: EnvironmentStatus

@dataclass
class ExecutionResult:
    execution_id: str
    stdout: str
    stderr: str
    exit_code: int
    execution_time: float
    memory_usage: int
    trace_data: Optional[ExecutionTrace]
```

## Database Schema Design

### PostgreSQL Schema (User Data)

```sql
-- Users table
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    github_username VARCHAR(255) UNIQUE,
    email VARCHAR(255) UNIQUE,
    subscription_tier VARCHAR(50) DEFAULT 'free',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- User skills table
CREATE TABLE user_skills (
    user_id UUID REFERENCES users(user_id),
    skill_name VARCHAR(100),
    proficiency DECIMAL(3,2),
    confidence DECIMAL(3,2),
    last_assessed TIMESTAMP,
    PRIMARY KEY (user_id, skill_name)
);

-- Learning sessions table
CREATE TABLE learning_sessions (
    session_id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(user_id),
    codebase_id UUID,
    path_id UUID,
    started_at TIMESTAMP,
    ended_at TIMESTAMP,
    concepts_completed INTEGER DEFAULT 0
);
```

### Neo4j Schema (Knowledge Graph)

```cypher
// Concept nodes
CREATE CONSTRAINT concept_id FOR (c:Concept) REQUIRE c.id IS UNIQUE;

// Codebase nodes
CREATE CONSTRAINT codebase_id FOR (cb:Codebase) REQUIRE cb.id IS UNIQUE;

// Relationships
(:Concept)-[:DEPENDS_ON]->(:Concept)
(:Concept)-[:BELONGS_TO]->(:Codebase)
(:Concept)-[:SIMILAR_TO]->(:Concept)
(:User)-[:MASTERED]->(:Concept)
(:User)-[:STRUGGLING_WITH]->(:Concept)
```

### DynamoDB Schema (Session Data)

```json
{
  "TableName": "UserSessions",
  "KeySchema": [
    {"AttributeName": "user_id", "KeyType": "HASH"},
    {"AttributeName": "session_timestamp", "KeyType": "RANGE"}
  ],
  "AttributeDefinitions": [
    {"AttributeName": "user_id", "AttributeType": "S"},
    {"AttributeName": "session_timestamp", "AttributeType": "N"}
  ]
}
```

## API Endpoint Specifications

### Authentication Endpoints

```
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/auth/refresh
GET  /api/v1/auth/profile
```

### Learning Endpoints

```
GET    /api/v1/learning/paths/{user_id}
POST   /api/v1/learning/paths
GET    /api/v1/learning/concepts/{concept_id}
POST   /api/v1/learning/progress
GET    /api/v1/learning/recommendations/{user_id}
```

### Codebase Endpoints

```
POST   /api/v1/codebases/import
GET    /api/v1/codebases/{codebase_id}
GET    /api/v1/codebases/{codebase_id}/analysis
GET    /api/v1/codebases/{codebase_id}/concepts
GET    /api/v1/codebases/search
```

### Execution Endpoints

```
POST   /api/v1/execution/environments
POST   /api/v1/execution/run
GET    /api/v1/execution/trace/{execution_id}
DELETE /api/v1/execution/environments/{env_id}
```

## Frontend Component Hierarchy

```
App
├── AuthProvider
├── Router
│   ├── Dashboard
│   │   ├── SkillAssessment
│   │   ├── LearningPathOverview
│   │   └── ProgressTracker
│   ├── CodebaseExplorer
│   │   ├── RepositorySearch
│   │   ├── CodebaseViewer
│   │   └── ConceptMap
│   ├── LearningInterface
│   │   ├── ConceptExplanation
│   │   ├── CodeEditor (Monaco)
│   │   ├── ExecutionPanel
│   │   └── ProgressIndicator
│   ├── ExperimentationLab
│   │   ├── CodeEditor
│   │   ├── ExecutionEnvironment
│   │   ├── VisualizationPanel (Three.js)
│   │   └── TraceViewer
│   └── ContributionHub
│       ├── IssueRecommendations
│       ├── PreparationChecklist
│       └── PRTemplates
└── GlobalComponents
    ├── Navigation
    ├── NotificationSystem
    └── ErrorBoundary
```

## State Management Approach

### Redux Store Structure

```javascript
{
  auth: {
    user: UserProfile,
    token: string,
    isAuthenticated: boolean
  },
  learning: {
    currentPath: LearningPath,
    currentConcept: ConceptNode,
    progress: ProgressState,
    strugglingConcepts: string[]
  },
  codebase: {
    currentCodebase: CodebaseAnalysis,
    knowledgeGraph: KnowledgeGraph,
    searchResults: SearchResult[]
  },
  execution: {
    environments: ExecutionEnvironment[],
    currentExecution: ExecutionResult,
    traces: ExecutionTrace[]
  },
  ui: {
    loading: LoadingState,
    notifications: Notification[],
    modals: ModalState
  }
}
```

### State Management Patterns

- **Redux Toolkit** for predictable state updates
- **RTK Query** for API data fetching and caching
- **Immer** for immutable state updates
- **Reselect** for memoized state selectors
- **Redux Persist** for offline capability

## Security and Authentication Design

### Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API_Gateway
    participant Auth_Service
    participant GitHub

    User->>Frontend: Login Request
    Frontend->>API_Gateway: OAuth Redirect
    API_Gateway->>GitHub: OAuth Authorization
    GitHub->>User: Authorization Page
    User->>GitHub: Grant Permission
    GitHub->>API_Gateway: Authorization Code
    API_Gateway->>Auth_Service: Exchange Code for Token
    Auth_Service->>GitHub: Validate Token
    GitHub->>Auth_Service: User Profile
    Auth_Service->>API_Gateway: JWT Token
    API_Gateway->>Frontend: JWT + User Profile
    Frontend->>User: Authenticated Session
```

### Security Measures

**API Security:**
- JWT tokens with 15-minute expiration
- Refresh tokens with 7-day expiration
- Rate limiting: 100 requests/minute per user
- CORS configuration for allowed origins
- Input validation and sanitization

**Code Execution Security:**
- Docker containers with restricted capabilities
- Network isolation (no external access)
- Resource limits: 512MB RAM, 1 CPU core, 30-second timeout
- File system restrictions (read-only base image)
- Code analysis for malicious patterns

**Data Security:**
- AES-256 encryption at rest
- TLS 1.3 for data in transit
- Database connection encryption
- Secrets management with AWS Secrets Manager
- Regular security audits and penetration testing

## Deployment Architecture

### Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: learning-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: learning-service
  template:
    metadata:
      labels:
        app: learning-service
    spec:
      containers:
      - name: learning-service
        image: learning-platform/learning-service:latest
        ports:
        - containerPort: 8000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

### AWS Infrastructure

**Compute:**
- ECS Fargate for microservices
- Lambda functions for event processing
- Auto Scaling Groups for dynamic scaling

**Storage:**
- RDS PostgreSQL with Multi-AZ deployment
- DynamoDB with on-demand scaling
- S3 for static assets and backups
- ElastiCache Redis for session storage

**Networking:**
- Application Load Balancer
- CloudFront CDN for global distribution
- VPC with private subnets for databases
- NAT Gateway for outbound internet access

## Scalability Considerations

### Horizontal Scaling Strategy

**Microservices Scaling:**
- Independent scaling based on service metrics
- Kubernetes Horizontal Pod Autoscaler
- Target: 70% CPU utilization threshold
- Maximum 10 replicas per service

**Database Scaling:**
- PostgreSQL read replicas for query distribution
- DynamoDB auto-scaling for variable workloads
- Neo4j clustering for graph query performance
- Connection pooling with PgBouncer

**Caching Strategy:**
- Redis cluster for session data
- CloudFront for static content delivery
- Application-level caching for API responses
- Database query result caching

### Performance Optimization

**Frontend Optimization:**
- Code splitting and lazy loading
- Service worker for offline functionality
- Bundle optimization with Webpack
- Image optimization and WebP format

**Backend Optimization:**
- Async/await patterns for I/O operations
- Database query optimization and indexing
- API response compression
- Background job processing with Celery

## Error Handling Strategies

### Error Classification

**System Errors:**
- Database connection failures
- External API timeouts
- Resource exhaustion
- Authentication failures

**User Errors:**
- Invalid input validation
- Permission denied
- Resource not found
- Rate limit exceeded

**Business Logic Errors:**
- Skill assessment failures
- Learning path generation errors
- Code execution timeouts
- Content personalization failures

### Error Response Format

```json
{
  "error": {
    "code": "LEARNING_PATH_GENERATION_FAILED",
    "message": "Unable to generate learning path",
    "details": {
      "user_id": "123e4567-e89b-12d3-a456-426614174000",
      "codebase_id": "987fcdeb-51a2-43d1-b789-123456789abc",
      "reason": "Insufficient skill data"
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "request_id": "req_abc123def456"
  }
}
```

### Recovery Mechanisms

**Graceful Degradation:**
- Fallback to basic learning paths when AI fails
- Static explanations when personalization unavailable
- Cached content when real-time generation fails
- Manual skill assessment when automated detection fails

**Retry Logic:**
- Exponential backoff for transient failures
- Circuit breaker pattern for external services
- Dead letter queues for failed background jobs
- Health checks and automatic service recovery

## Monitoring and Logging Approach

### Metrics Collection

**Application Metrics:**
- Request latency and throughput
- Error rates by service and endpoint
- User engagement and learning progress
- Code execution success rates

**Infrastructure Metrics:**
- CPU and memory utilization
- Database connection pool status
- Container resource usage
- Network latency and bandwidth

**Business Metrics:**
- User acquisition and retention
- Learning path completion rates
- Skill improvement measurements
- Contribution pipeline success rates

### Logging Strategy

**Structured Logging:**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "INFO",
  "service": "learning-service",
  "user_id": "123e4567-e89b-12d3-a456-426614174000",
  "action": "generate_learning_path",
  "codebase_id": "987fcdeb-51a2-43d1-b789-123456789abc",
  "duration_ms": 1250,
  "success": true
}
```

**Log Aggregation:**
- Centralized logging with ELK Stack
- Log retention: 30 days for application logs, 90 days for audit logs
- Real-time log analysis and alerting
- Log correlation across microservices

### Alerting Configuration

**Critical Alerts:**
- Service downtime (>1 minute)
- Error rate >5% (5-minute window)
- Response time >5 seconds (95th percentile)
- Database connection failures

**Warning Alerts:**
- High memory usage (>80%)
- Slow database queries (>2 seconds)
- Failed background jobs
- Unusual user behavior patterns

This comprehensive design provides the technical foundation for building a scalable, secure, and maintainable AI-powered code learning platform that addresses all the requirements while supporting future growth and feature expansion.