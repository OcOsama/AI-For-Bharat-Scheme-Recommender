# System Design Document: AI-Powered Government Scheme Recommender

## 1. System Architecture Overview

### 1.1 High-Level Architecture
```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Web Browser  │  │ Mobile App   │  │ PWA          │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      CDN / Load Balancer                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Authentication │ Rate Limiting │ Request Routing        │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Application Services Layer                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ Scheme   │  │ User     │  │ AI/ML    │  │ Search   │       │
│  │ Service  │  │ Service  │  │ Service  │  │ Service  │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Data Layer                                │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ Primary  │  │ Cache    │  │ Search   │  │ ML Model │       │
│  │ Database │  │ (Redis)  │  │ Index    │  │ Storage  │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Architecture Pattern
- **Pattern**: Microservices Architecture
- **Communication**: RESTful APIs with JSON
- **Deployment**: Containerized (Docker) with Kubernetes orchestration
- **Scalability**: Horizontal scaling with load balancing



## 2. Frontend Architecture

### 2.1 Technology Stack
- **Framework**: React 18+ with TypeScript
- **State Management**: Redux Toolkit / Zustand
- **UI Library**: Material-UI / Tailwind CSS
- **Form Management**: React Hook Form with Zod validation
- **API Client**: Axios with React Query for caching
- **Routing**: React Router v6
- **Internationalization**: i18next
- **Build Tool**: Vite
- **Testing**: Jest + React Testing Library

### 2.2 Component Structure
```
src/
├── components/
│   ├── common/
│   │   ├── Button/
│   │   ├── Input/
│   │   ├── Select/
│   │   ├── Card/
│   │   └── Modal/
│   ├── forms/
│   │   ├── UserProfileForm/
│   │   ├── SchemeSearchForm/
│   │   └── FilterForm/
│   ├── scheme/
│   │   ├── SchemeCard/
│   │   ├── SchemeList/
│   │   ├── SchemeDetails/
│   │   └── SchemeComparison/
│   └── ai/
│       ├── Chatbot/
│       ├── RecommendationPanel/
│       └── NLPSearchBar/
├── pages/
│   ├── Home/
│   ├── SchemeSearch/
│   ├── SchemeDetails/
│   ├── Dashboard/
│   └── About/
├── hooks/
│   ├── useSchemeSearch.ts
│   ├── useUserProfile.ts
│   └── useAIRecommendations.ts
├── services/
│   ├── api/
│   │   ├── schemeApi.ts
│   │   ├── userApi.ts
│   │   └── aiApi.ts
│   └── utils/
├── store/
│   ├── slices/
│   │   ├── userSlice.ts
│   │   ├── schemeSlice.ts
│   │   └── uiSlice.ts
│   └── store.ts
└── types/
    ├── scheme.types.ts
    ├── user.types.ts
    └── api.types.ts
```

### 2.3 Key Features Implementation

#### User Profile Form
```typescript
interface UserProfile {
  age: number;
  income: number;
  state: string;
  occupation: string;
  category: 'SC' | 'ST' | 'OBC' | 'General' | 'EWS';
  gender?: string;
  disability?: boolean;
  education?: string;
  location?: 'rural' | 'urban';
}
```

#### Progressive Form Flow
1. Basic Information (age, state)
2. Economic Details (income, occupation)
3. Category & Demographics
4. Optional Details (conditional rendering)
5. Results Display

### 2.4 State Management Strategy
- **Global State**: User profile, authentication, app settings
- **Server State**: Scheme data, search results (React Query)
- **Local State**: Form inputs, UI toggles
- **URL State**: Search filters, pagination

### 2.5 Performance Optimization
- Code splitting by route
- Lazy loading for heavy components
- Image optimization and lazy loading
- Memoization for expensive computations
- Virtual scrolling for large lists
- Service Worker for offline capability


## 3. Backend Architecture

### 3.1 Technology Stack
- **Runtime**: Node.js 20+ with Express.js / NestJS
- **Language**: TypeScript
- **API Style**: RESTful with OpenAPI/Swagger documentation
- **Authentication**: JWT with refresh tokens
- **Validation**: Joi / Zod
- **ORM**: Prisma / TypeORM
- **Caching**: Redis
- **Message Queue**: Bull (Redis-based)
- **Logging**: Winston / Pino
- **Monitoring**: Prometheus + Grafana

### 3.2 Microservices Architecture

#### Service 1: Scheme Service
**Responsibilities**:
- CRUD operations for schemes
- Scheme search and filtering
- Scheme categorization
- Data synchronization with government sources

**Endpoints**:
```
GET    /api/v1/schemes              - List all schemes
GET    /api/v1/schemes/:id          - Get scheme details
GET    /api/v1/schemes/search       - Search schemes
POST   /api/v1/schemes              - Create scheme (admin)
PUT    /api/v1/schemes/:id          - Update scheme (admin)
DELETE /api/v1/schemes/:id          - Delete scheme (admin)
GET    /api/v1/schemes/categories   - Get scheme categories
GET    /api/v1/schemes/states/:state - Get state-specific schemes
```

#### Service 2: User Service
**Responsibilities**:
- User registration and authentication
- Profile management
- User preferences
- Session management

**Endpoints**:
```
POST   /api/v1/users/register       - User registration
POST   /api/v1/users/login          - User login
POST   /api/v1/users/logout         - User logout
GET    /api/v1/users/profile        - Get user profile
PUT    /api/v1/users/profile        - Update user profile
POST   /api/v1/users/refresh-token  - Refresh access token
```

#### Service 3: AI/ML Service
**Responsibilities**:
- Eligibility matching algorithm
- Scheme recommendations
- NLP query processing
- Similarity scoring

**Endpoints**:
```
POST   /api/v1/ai/match             - Match schemes to user profile
POST   /api/v1/ai/recommend         - Get personalized recommendations
POST   /api/v1/ai/nlp-query         - Process natural language query
POST   /api/v1/ai/compare           - Compare schemes
GET    /api/v1/ai/similar-users     - Find similar user patterns
```

#### Service 4: Search Service
**Responsibilities**:
- Full-text search
- Advanced filtering
- Search indexing
- Query optimization

**Endpoints**:
```
POST   /api/v1/search/schemes       - Advanced scheme search
GET    /api/v1/search/suggestions   - Search autocomplete
POST   /api/v1/search/filters       - Apply complex filters
```

### 3.3 Service Communication
- **Synchronous**: REST APIs for real-time operations
- **Asynchronous**: Message queues for background tasks
- **Service Discovery**: Kubernetes DNS / Consul
- **Circuit Breaker**: Implement fallback mechanisms

### 3.4 Background Jobs
- Scheme data synchronization (daily)
- Cache warming (hourly)
- Analytics aggregation (hourly)
- Email/SMS notifications (real-time queue)
- ML model retraining (weekly)


## 4. Database Design

### 4.1 Database Technology
- **Primary Database**: PostgreSQL 15+
- **Caching Layer**: Redis 7+
- **Search Engine**: Elasticsearch 8+ / Meilisearch
- **File Storage**: AWS S3 / MinIO

### 4.2 Database Schema

#### Schemes Table
```sql
CREATE TABLE schemes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scheme_code VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    name_hi VARCHAR(255),
    description TEXT NOT NULL,
    description_hi TEXT,
    ministry VARCHAR(255),
    scheme_type VARCHAR(20) CHECK (scheme_type IN ('central', 'state')),
    category VARCHAR(50) NOT NULL,
    state VARCHAR(50),
    benefits JSONB,
    eligibility_criteria JSONB NOT NULL,
    required_documents JSONB,
    application_process TEXT,
    official_website VARCHAR(500),
    contact_info JSONB,
    launch_date DATE,
    deadline DATE,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    metadata JSONB
);

CREATE INDEX idx_schemes_state ON schemes(state);
CREATE INDEX idx_schemes_category ON schemes(category);
CREATE INDEX idx_schemes_status ON schemes(status);
CREATE INDEX idx_schemes_type ON schemes(scheme_type);
CREATE GIN INDEX idx_schemes_eligibility ON schemes USING GIN (eligibility_criteria);
```

#### Eligibility Criteria Structure (JSONB)
```json
{
  "age": {
    "min": 18,
    "max": 60
  },
  "income": {
    "max": 500000,
    "currency": "INR"
  },
  "occupation": ["farmer", "agricultural_worker"],
  "category": ["SC", "ST", "OBC"],
  "gender": ["female"],
  "education": {
    "min": "10th"
  },
  "location": ["rural"],
  "state": ["Maharashtra", "Karnataka"],
  "disability": true,
  "bpl_card": true,
  "conditions": {
    "logic": "AND",
    "rules": []
  }
}
```

#### Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE,
    phone VARCHAR(15) UNIQUE,
    password_hash VARCHAR(255),
    profile JSONB NOT NULL,
    preferences JSONB,
    is_verified BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
```

#### User Profile Structure (JSONB)
```json
{
  "age": 35,
  "income": 300000,
  "state": "Maharashtra",
  "occupation": "farmer",
  "category": "OBC",
  "gender": "male",
  "disability": false,
  "education": "12th",
  "marital_status": "married",
  "dependents": 2,
  "location": "rural",
  "bpl_card": false
}
```

#### User Searches Table
```sql
CREATE TABLE user_searches (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    session_id VARCHAR(255),
    search_query JSONB NOT NULL,
    results_count INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_user_searches_user_id ON user_searches(user_id);
CREATE INDEX idx_user_searches_session ON user_searches(session_id);
```

#### Scheme Applications Table
```sql
CREATE TABLE scheme_applications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    scheme_id UUID REFERENCES schemes(id),
    status VARCHAR(50) DEFAULT 'interested',
    applied_at TIMESTAMP,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_applications_user ON scheme_applications(user_id);
CREATE INDEX idx_applications_scheme ON scheme_applications(scheme_id);
```

#### Analytics Events Table
```sql
CREATE TABLE analytics_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_type VARCHAR(100) NOT NULL,
    user_id UUID REFERENCES users(id),
    session_id VARCHAR(255),
    event_data JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_analytics_type ON analytics_events(event_type);
CREATE INDEX idx_analytics_created ON analytics_events(created_at);
```

### 4.3 Caching Strategy

#### Redis Cache Keys
```
scheme:{id}                          - TTL: 1 hour
schemes:list:{filters_hash}          - TTL: 15 minutes
user:{id}:profile                    - TTL: 30 minutes
search:results:{query_hash}          - TTL: 10 minutes
ai:recommendations:{profile_hash}    - TTL: 1 hour
scheme:categories                    - TTL: 24 hours
states:list                          - TTL: 24 hours
```

#### Cache Invalidation
- On scheme update: Invalidate scheme:{id} and related lists
- On user profile update: Invalidate user:{id}:* keys
- Scheduled: Clear stale caches every 6 hours


## 5. API Flow and Request Lifecycle

### 5.1 Scheme Matching Flow

```
User Input → Frontend Validation → API Request → API Gateway
                                                      ↓
                                            Authentication/Rate Limiting
                                                      ↓
                                              Scheme Service
                                                      ↓
                                    ┌─────────────────┴─────────────────┐
                                    ↓                                   ↓
                            Check Cache                         AI/ML Service
                                    ↓                                   ↓
                            Cache Hit?                    Eligibility Matching
                                    ↓                                   ↓
                        Yes ←──────┴──────→ No              Calculate Scores
                         ↓                   ↓                          ↓
                    Return Cached      Query Database            Rank Results
                         ↓                   ↓                          ↓
                         └───────────────────┴──────────────────────────┘
                                             ↓
                                    Format Response
                                             ↓
                                    Update Cache
                                             ↓
                                    Log Analytics
                                             ↓
                                    Return to Client
```

### 5.2 Detailed API Request Example

#### Request: POST /api/v1/ai/match
```json
{
  "profile": {
    "age": 28,
    "income": 250000,
    "state": "Karnataka",
    "occupation": "self_employed",
    "category": "OBC",
    "gender": "female",
    "education": "graduate",
    "location": "urban"
  },
  "filters": {
    "categories": ["education", "employment"],
    "maxResults": 20
  }
}
```

#### Response: 200 OK
```json
{
  "success": true,
  "data": {
    "matches": [
      {
        "scheme": {
          "id": "uuid-1",
          "name": "Stand-Up India Scheme",
          "category": "employment",
          "ministry": "Ministry of Finance",
          "benefits": {
            "loan_amount": "10 lakh to 1 crore",
            "interest_rate": "Base rate + 3%"
          },
          "officialWebsite": "https://www.standupmitra.in"
        },
        "matchScore": 95,
        "eligibilityStatus": "eligible",
        "matchedCriteria": [
          "age_range",
          "gender",
          "category",
          "occupation"
        ],
        "missingCriteria": [],
        "recommendations": "You are highly eligible for this scheme"
      }
    ],
    "totalMatches": 15,
    "processingTime": 245
  },
  "metadata": {
    "timestamp": "2026-02-15T10:30:00Z",
    "version": "1.0"
  }
}
```

### 5.3 Error Handling

#### Standard Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid user profile data",
    "details": [
      {
        "field": "age",
        "message": "Age must be between 0 and 120"
      }
    ]
  },
  "metadata": {
    "timestamp": "2026-02-15T10:30:00Z",
    "requestId": "req-uuid"
  }
}
```

#### Error Codes
- `400` - Bad Request (validation errors)
- `401` - Unauthorized (authentication required)
- `403` - Forbidden (insufficient permissions)
- `404` - Not Found
- `429` - Too Many Requests (rate limit exceeded)
- `500` - Internal Server Error
- `503` - Service Unavailable

### 5.4 Rate Limiting Strategy
```
Anonymous Users:
  - 100 requests per hour
  - 10 AI matching requests per hour

Registered Users:
  - 1000 requests per hour
  - 50 AI matching requests per hour

Premium Users:
  - 5000 requests per hour
  - 200 AI matching requests per hour
```


## 6. AI/ML Integration

### 6.1 AI Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    AI/ML Service Layer                       │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Eligibility  │  │ NLP Engine   │  │ Recommendation│     │
│  │ Matcher      │  │              │  │ Engine        │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│         ↓                  ↓                  ↓             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Rule Engine  │  │ LLM API      │  │ Collaborative│     │
│  │              │  │ (OpenAI/     │  │ Filtering    │     │
│  │              │  │  Gemini)     │  │              │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    ML Model Storage                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Scoring      │  │ Embeddings   │  │ User         │     │
│  │ Models       │  │ Database     │  │ Patterns     │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 Eligibility Matching Algorithm

#### Phase 1: Rule-Based Matching
```python
def calculate_eligibility_score(user_profile, scheme_criteria):
    score = 0
    max_score = 100
    weights = {
        'age': 15,
        'income': 20,
        'state': 10,
        'occupation': 15,
        'category': 15,
        'gender': 10,
        'education': 10,
        'location': 5
    }
    
    # Age matching
    if 'age' in scheme_criteria:
        if scheme_criteria['age']['min'] <= user_profile['age'] <= scheme_criteria['age']['max']:
            score += weights['age']
    
    # Income matching
    if 'income' in scheme_criteria:
        if user_profile['income'] <= scheme_criteria['income']['max']:
            score += weights['income']
    
    # Exact matches
    for field in ['state', 'occupation', 'category', 'gender', 'location']:
        if field in scheme_criteria:
            if user_profile[field] in scheme_criteria[field]:
                score += weights[field]
    
    return (score / max_score) * 100
```

#### Phase 2: ML-Enhanced Scoring
```python
def ml_enhanced_score(base_score, user_profile, scheme, historical_data):
    # Feature engineering
    features = extract_features(user_profile, scheme)
    
    # ML model prediction (success probability)
    ml_score = trained_model.predict(features)
    
    # Combine scores
    final_score = (base_score * 0.7) + (ml_score * 0.3)
    
    return final_score
```

### 6.3 Natural Language Processing

#### NLP Query Processing Flow
```
User Query → Tokenization → Intent Classification → Entity Extraction
                                                            ↓
                                                    Query Expansion
                                                            ↓
                                            Convert to Structured Query
                                                            ↓
                                                Execute Search
```

#### Example Implementation
```python
def process_nlp_query(query: str):
    # Use LLM API for intent understanding
    prompt = f"""
    Extract structured information from this query about government schemes:
    Query: "{query}"
    
    Extract:
    - Intent (search/compare/apply/info)
    - Scheme category
    - User demographics mentioned
    - Specific requirements
    
    Return as JSON.
    """
    
    response = llm_api.complete(prompt)
    structured_query = parse_json(response)
    
    # Convert to database query
    db_query = build_query_from_intent(structured_query)
    
    return db_query
```

### 6.4 Recommendation Engine

#### Collaborative Filtering
```python
def get_recommendations(user_profile):
    # Find similar users
    similar_users = find_similar_users(user_profile, top_k=100)
    
    # Get schemes they applied to
    popular_schemes = get_popular_schemes_for_users(similar_users)
    
    # Filter by eligibility
    eligible_schemes = filter_by_eligibility(popular_schemes, user_profile)
    
    # Rank by relevance
    ranked_schemes = rank_by_relevance(eligible_schemes, user_profile)
    
    return ranked_schemes[:10]
```

#### Content-Based Filtering
```python
def content_based_recommendations(user_profile, user_history):
    # Get user's interaction history
    viewed_schemes = get_user_viewed_schemes(user_history)
    
    # Extract scheme features
    scheme_embeddings = get_scheme_embeddings(viewed_schemes)
    
    # Find similar schemes
    similar_schemes = find_similar_by_embedding(
        scheme_embeddings,
        all_schemes,
        top_k=20
    )
    
    return similar_schemes
```

### 6.5 ML Models and Training

#### Model 1: Eligibility Predictor
- **Type**: Gradient Boosting (XGBoost/LightGBM)
- **Input Features**: User profile + Scheme criteria (50+ features)
- **Output**: Eligibility probability (0-1)
- **Training Data**: Historical application success/failure data
- **Retraining**: Weekly with new data

#### Model 2: Scheme Embeddings
- **Type**: Sentence Transformers / BERT
- **Purpose**: Semantic similarity between schemes
- **Training**: Pre-trained model fine-tuned on scheme descriptions
- **Update Frequency**: Monthly

#### Model 3: User Clustering
- **Type**: K-Means / DBSCAN
- **Purpose**: Group similar users for collaborative filtering
- **Features**: Demographics + behavior patterns
- **Update Frequency**: Daily

### 6.6 LLM Integration

#### Use Cases
1. **Chatbot Conversations**: Natural dialogue about schemes
2. **Query Understanding**: Parse complex user questions
3. **Content Generation**: Summarize scheme details
4. **Personalized Explanations**: Why a scheme matches

#### Implementation
```typescript
interface LLMConfig {
  provider: 'openai' | 'gemini' | 'anthropic';
  model: string;
  temperature: number;
  maxTokens: number;
}

async function generateSchemeExplanation(
  scheme: Scheme,
  userProfile: UserProfile
): Promise<string> {
  const prompt = `
    Explain why this government scheme is suitable for the user:
    
    Scheme: ${scheme.name}
    Benefits: ${JSON.stringify(scheme.benefits)}
    
    User Profile:
    - Age: ${userProfile.age}
    - Occupation: ${userProfile.occupation}
    - Income: ${userProfile.income}
    
    Provide a personalized, concise explanation in 2-3 sentences.
  `;
  
  const response = await llmClient.complete({
    prompt,
    temperature: 0.7,
    maxTokens: 150
  });
  
  return response.text;
}
```

### 6.7 AI Performance Optimization

#### Caching Strategy
- Cache LLM responses for common queries (24 hours)
- Cache ML model predictions (1 hour)
- Pre-compute embeddings for all schemes

#### Batch Processing
- Process multiple eligibility checks in parallel
- Batch LLM API calls to reduce latency
- Use async processing for non-critical AI features

#### Fallback Mechanisms
- If LLM API fails, use rule-based responses
- If ML model unavailable, use rule-based scoring
- Graceful degradation for all AI features


## 7. Security Architecture

### 7.1 Authentication & Authorization

#### JWT Token Structure
```json
{
  "header": {
    "alg": "RS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user-uuid",
    "email": "user@example.com",
    "role": "user",
    "iat": 1708000000,
    "exp": 1708003600
  }
}
```

#### Token Management
- **Access Token**: 1 hour expiry, stored in memory
- **Refresh Token**: 7 days expiry, stored in httpOnly cookie
- **Token Rotation**: New refresh token on each refresh
- **Revocation**: Maintain blacklist in Redis

#### Role-Based Access Control (RBAC)
```typescript
enum Role {
  ADMIN = 'admin',
  MODERATOR = 'moderator',
  USER = 'user',
  GUEST = 'guest'
}

const permissions = {
  admin: ['*'],
  moderator: ['schemes:read', 'schemes:write', 'users:read'],
  user: ['schemes:read', 'profile:write', 'profile:read'],
  guest: ['schemes:read']
};
```

### 7.2 Data Security

#### Encryption
- **In Transit**: TLS 1.3 for all communications
- **At Rest**: AES-256 encryption for sensitive data
- **Database**: Encrypted columns for PII (email, phone)
- **Backups**: Encrypted database backups

#### Data Privacy
- **PII Handling**: Minimal collection, explicit consent
- **Data Retention**: Auto-delete inactive accounts after 2 years
- **Right to Erasure**: User data deletion API
- **Anonymization**: Analytics data anonymized after 90 days

#### Input Validation
```typescript
const userProfileSchema = z.object({
  age: z.number().min(0).max(120),
  income: z.number().min(0).max(100000000),
  state: z.enum(INDIAN_STATES),
  occupation: z.enum(OCCUPATIONS),
  category: z.enum(['SC', 'ST', 'OBC', 'General', 'EWS']),
  email: z.string().email().optional(),
  phone: z.string().regex(/^[6-9]\d{9}$/).optional()
});
```

### 7.3 API Security

#### Rate Limiting (Token Bucket Algorithm)
```typescript
interface RateLimitConfig {
  windowMs: number;
  maxRequests: number;
  skipSuccessfulRequests: boolean;
}

const rateLimits = {
  '/api/v1/ai/*': { windowMs: 3600000, maxRequests: 50 },
  '/api/v1/schemes/*': { windowMs: 3600000, maxRequests: 1000 },
  '/api/v1/users/login': { windowMs: 900000, maxRequests: 5 }
};
```

#### CORS Configuration
```typescript
const corsOptions = {
  origin: [
    'https://schemefinder.gov.in',
    'https://www.schemefinder.gov.in'
  ],
  credentials: true,
  maxAge: 86400
};
```

#### Security Headers
```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Content-Security-Policy: default-src 'self'
Referrer-Policy: strict-origin-when-cross-origin
```

### 7.4 Infrastructure Security

#### Network Security
- VPC with private subnets for databases
- Security groups with least privilege
- WAF (Web Application Firewall) rules
- DDoS protection (CloudFlare/AWS Shield)

#### Container Security
- Scan images for vulnerabilities (Trivy/Snyk)
- Run containers as non-root user
- Read-only file systems where possible
- Resource limits (CPU, memory)

#### Secrets Management
- Use environment variables for configuration
- Store secrets in AWS Secrets Manager / HashiCorp Vault
- Rotate secrets regularly (90 days)
- Never commit secrets to version control


## 8. Deployment Architecture

### 8.1 Infrastructure Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      Cloud Provider (AWS/GCP/Azure)          │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                    CDN (CloudFlare)                     │ │
│  └────────────────────────────────────────────────────────┘ │
│                            ↓                                 │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              Load Balancer (ALB/NLB)                    │ │
│  └────────────────────────────────────────────────────────┘ │
│                            ↓                                 │
│  ┌────────────────────────────────────────────────────────┐ │
│  │           Kubernetes Cluster (EKS/GKE/AKS)             │ │
│  │                                                         │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐            │ │
│  │  │ Frontend │  │ Backend  │  │ AI/ML    │            │ │
│  │  │ Pods     │  │ Pods     │  │ Pods     │            │ │
│  │  └──────────┘  └──────────┘  └──────────┘            │ │
│  │                                                         │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐            │ │
│  │  │ Redis    │  │ RabbitMQ │  │ Monitoring│           │ │
│  │  │ Cluster  │  │ Cluster  │  │ Stack     │           │ │
│  │  └──────────┘  └──────────┘  └──────────┘            │ │
│  └────────────────────────────────────────────────────────┘ │
│                            ↓                                 │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              Managed Services                           │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐            │ │
│  │  │ RDS      │  │ S3       │  │ Elastic- │            │ │
│  │  │ Postgres │  │ Storage  │  │ search   │            │ │
│  │  └──────────┘  └──────────┘  └──────────┘            │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Kubernetes Configuration

#### Deployment Example (Backend Service)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scheme-service
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: scheme-service
  template:
    metadata:
      labels:
        app: scheme-service
    spec:
      containers:
      - name: scheme-service
        image: registry.example.com/scheme-service:v1.0.0
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: scheme-service
  namespace: production
spec:
  selector:
    app: scheme-service
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: ClusterIP
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: scheme-service-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: scheme-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### 8.3 CI/CD Pipeline

#### Pipeline Stages
```
┌─────────────┐
│ Code Commit │
└──────┬──────┘
       ↓
┌─────────────┐
│ Run Tests   │ ← Unit, Integration, E2E
└──────┬──────┘
       ↓
┌─────────────┐
│ Code Quality│ ← Linting, Security Scan
└──────┬──────┘
       ↓
┌─────────────┐
│ Build Image │ ← Docker Build
└──────┬──────┘
       ↓
┌─────────────┐
│ Push to     │ ← Container Registry
│ Registry    │
└──────┬──────┘
       ↓
┌─────────────┐
│ Deploy to   │ ← Staging Environment
│ Staging     │
└──────┬──────┘
       ↓
┌─────────────┐
│ Smoke Tests │
└──────┬──────┘
       ↓
┌─────────────┐
│ Manual      │ ← Approval Gate
│ Approval    │
└──────┬──────┘
       ↓
┌─────────────┐
│ Deploy to   │ ← Production (Blue-Green)
│ Production  │
└─────────────┘
```

#### GitHub Actions Workflow
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run test
      - run: npm run test:e2e

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: docker/build-push-action@v4
        with:
          push: true
          tags: registry.example.com/app:${{ github.sha }}

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/develop'
    steps:
      - uses: azure/k8s-set-context@v3
        with:
          kubeconfig: ${{ secrets.KUBE_CONFIG }}
      - run: |
          kubectl set image deployment/app \
            app=registry.example.com/app:${{ github.sha }} \
            -n staging

  deploy-production:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: production
    steps:
      - uses: azure/k8s-set-context@v3
        with:
          kubeconfig: ${{ secrets.KUBE_CONFIG }}
      - run: |
          kubectl set image deployment/app \
            app=registry.example.com/app:${{ github.sha }} \
            -n production
```

### 8.4 Environment Configuration

#### Development
- Local Docker Compose setup
- Mock external services
- Hot reload enabled
- Debug logging

#### Staging
- Mirrors production architecture
- Smaller resource allocation
- Test data
- Integration with test payment gateways

#### Production
- High availability (multi-AZ)
- Auto-scaling enabled
- Production data
- Full monitoring and alerting
- Backup and disaster recovery

### 8.5 Monitoring and Observability

#### Metrics Collection (Prometheus)
```yaml
# Key Metrics
- http_requests_total
- http_request_duration_seconds
- database_query_duration_seconds
- cache_hit_rate
- ai_model_inference_time
- scheme_match_success_rate
- active_users_count
- error_rate
```

#### Logging Stack
- **Collection**: Fluentd/Fluent Bit
- **Storage**: Elasticsearch
- **Visualization**: Kibana
- **Log Levels**: ERROR, WARN, INFO, DEBUG

#### Distributed Tracing
- **Tool**: Jaeger / OpenTelemetry
- **Trace**: Request flow across microservices
- **Spans**: Individual operation timing

#### Alerting Rules
```yaml
groups:
  - name: application_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        annotations:
          summary: "High error rate detected"
      
      - alert: HighResponseTime
        expr: histogram_quantile(0.95, http_request_duration_seconds) > 2
        for: 5m
        annotations:
          summary: "95th percentile response time > 2s"
      
      - alert: DatabaseConnectionPoolExhausted
        expr: database_connections_active / database_connections_max > 0.9
        for: 2m
        annotations:
          summary: "Database connection pool nearly exhausted"
```

### 8.6 Backup and Disaster Recovery

#### Backup Strategy
- **Database**: Automated daily backups, 30-day retention
- **Point-in-Time Recovery**: 7 days
- **Cross-Region Replication**: Enabled
- **Backup Testing**: Monthly restore drills

#### Disaster Recovery Plan
- **RTO (Recovery Time Objective)**: 4 hours
- **RPO (Recovery Point Objective)**: 1 hour
- **Failover**: Automated to secondary region
- **Data Replication**: Continuous async replication


## 9. Performance Optimization

### 9.1 Frontend Performance

#### Code Splitting Strategy
```typescript
// Route-based splitting
const Home = lazy(() => import('./pages/Home'));
const SchemeSearch = lazy(() => import('./pages/SchemeSearch'));
const SchemeDetails = lazy(() => import('./pages/SchemeDetails'));

// Component-based splitting
const Chatbot = lazy(() => import('./components/ai/Chatbot'));
const SchemeComparison = lazy(() => import('./components/scheme/SchemeComparison'));
```

#### Asset Optimization
- Image compression (WebP format with fallbacks)
- Lazy loading for images below the fold
- SVG for icons and illustrations
- Font subsetting for regional languages
- Minification and tree-shaking

#### Caching Strategy
```typescript
// Service Worker Cache Strategy
const cacheStrategy = {
  '/api/v1/schemes/categories': 'CacheFirst', // Static data
  '/api/v1/schemes/*': 'NetworkFirst',        // Dynamic data
  '/static/*': 'CacheFirst',                  // Static assets
  '/api/v1/ai/*': 'NetworkOnly'               // AI requests
};
```

#### Performance Budgets
```json
{
  "budgets": [
    {
      "type": "bundle",
      "name": "main",
      "baseline": "500kb",
      "maximum": "750kb"
    },
    {
      "type": "initial",
      "baseline": "300kb",
      "maximum": "500kb"
    }
  ]
}
```

### 9.2 Backend Performance

#### Database Query Optimization
```sql
-- Use covering indexes
CREATE INDEX idx_schemes_search 
ON schemes(state, category, status) 
INCLUDE (name, description, benefits);

-- Materialized views for complex queries
CREATE MATERIALIZED VIEW scheme_statistics AS
SELECT 
  category,
  state,
  COUNT(*) as total_schemes,
  AVG(CAST(eligibility_criteria->>'income'->>'max' AS INTEGER)) as avg_income_limit
FROM schemes
WHERE status = 'active'
GROUP BY category, state;

-- Refresh strategy
REFRESH MATERIALIZED VIEW CONCURRENTLY scheme_statistics;
```

#### Connection Pooling
```typescript
const poolConfig = {
  max: 20,                    // Maximum connections
  min: 5,                     // Minimum connections
  idle: 10000,                // Idle timeout (10s)
  acquire: 30000,             // Acquire timeout (30s)
  evict: 1000,                // Eviction interval (1s)
  connectionTimeoutMillis: 5000
};
```

#### Query Caching
```typescript
// Multi-level caching
async function getScheme(id: string): Promise<Scheme> {
  // L1: In-memory cache (Node.js)
  const memCached = memoryCache.get(`scheme:${id}`);
  if (memCached) return memCached;
  
  // L2: Redis cache
  const redisCached = await redis.get(`scheme:${id}`);
  if (redisCached) {
    const scheme = JSON.parse(redisCached);
    memoryCache.set(`scheme:${id}`, scheme, 300); // 5 min
    return scheme;
  }
  
  // L3: Database
  const scheme = await db.schemes.findUnique({ where: { id } });
  
  // Populate caches
  await redis.setex(`scheme:${id}`, 3600, JSON.stringify(scheme));
  memoryCache.set(`scheme:${id}`, scheme, 300);
  
  return scheme;
}
```

#### API Response Compression
```typescript
app.use(compression({
  level: 6,
  threshold: 1024,
  filter: (req, res) => {
    if (req.headers['x-no-compression']) return false;
    return compression.filter(req, res);
  }
}));
```

### 9.3 Search Performance

#### Elasticsearch Index Configuration
```json
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 2,
    "analysis": {
      "analyzer": {
        "hindi_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "hindi_stop", "hindi_stemmer"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "analyzer": "standard",
        "fields": {
          "hindi": {
            "type": "text",
            "analyzer": "hindi_analyzer"
          },
          "keyword": {
            "type": "keyword"
          }
        }
      },
      "description": {
        "type": "text",
        "analyzer": "standard"
      },
      "category": {
        "type": "keyword"
      },
      "state": {
        "type": "keyword"
      },
      "eligibility_criteria": {
        "type": "nested"
      }
    }
  }
}
```

#### Search Query Optimization
```typescript
// Use filters instead of queries when possible
const searchQuery = {
  bool: {
    must: [
      { match: { description: searchTerm } }
    ],
    filter: [
      { term: { status: 'active' } },
      { term: { state: userState } },
      { range: { 'eligibility_criteria.age.min': { lte: userAge } } },
      { range: { 'eligibility_criteria.age.max': { gte: userAge } } }
    ]
  }
};
```

### 9.4 AI/ML Performance

#### Model Optimization
- Use quantized models (INT8) for faster inference
- Batch predictions when possible
- Cache embeddings for schemes
- Use GPU acceleration for heavy models

#### Async Processing
```typescript
// Queue AI tasks for non-critical operations
async function queueRecommendationUpdate(userId: string) {
  await queue.add('update-recommendations', {
    userId,
    timestamp: Date.now()
  }, {
    priority: 2,
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 2000
    }
  });
}
```

#### LLM API Optimization
```typescript
// Implement request batching
class LLMBatcher {
  private batch: Array<{prompt: string, resolve: Function}> = [];
  private timeout: NodeJS.Timeout | null = null;
  
  async complete(prompt: string): Promise<string> {
    return new Promise((resolve) => {
      this.batch.push({ prompt, resolve });
      
      if (!this.timeout) {
        this.timeout = setTimeout(() => this.flush(), 100);
      }
      
      if (this.batch.length >= 10) {
        this.flush();
      }
    });
  }
  
  private async flush() {
    const currentBatch = [...this.batch];
    this.batch = [];
    this.timeout = null;
    
    const results = await llmAPI.batchComplete(
      currentBatch.map(item => item.prompt)
    );
    
    currentBatch.forEach((item, index) => {
      item.resolve(results[index]);
    });
  }
}
```

### 9.5 CDN and Edge Optimization

#### CDN Configuration
```typescript
const cdnConfig = {
  staticAssets: {
    path: '/static/*',
    cacheControl: 'public, max-age=31536000, immutable'
  },
  apiResponses: {
    path: '/api/v1/schemes/categories',
    cacheControl: 'public, max-age=3600, s-maxage=7200'
  },
  htmlPages: {
    path: '/*',
    cacheControl: 'public, max-age=300, must-revalidate'
  }
};
```

#### Edge Functions
```typescript
// Cloudflare Worker for edge caching
addEventListener('fetch', event => {
  event.respondWith(handleRequest(event.request));
});

async function handleRequest(request: Request) {
  const cache = caches.default;
  const cacheKey = new Request(request.url, request);
  
  // Check cache
  let response = await cache.match(cacheKey);
  
  if (!response) {
    // Fetch from origin
    response = await fetch(request);
    
    // Cache if successful
    if (response.ok) {
      response = new Response(response.body, response);
      response.headers.set('Cache-Control', 'max-age=3600');
      event.waitUntil(cache.put(cacheKey, response.clone()));
    }
  }
  
  return response;
}
```

### 9.6 Performance Monitoring

#### Key Performance Indicators
```typescript
const performanceMetrics = {
  // Frontend
  'FCP': 1.8,              // First Contentful Paint (seconds)
  'LCP': 2.5,              // Largest Contentful Paint (seconds)
  'FID': 100,              // First Input Delay (milliseconds)
  'CLS': 0.1,              // Cumulative Layout Shift
  'TTI': 3.8,              // Time to Interactive (seconds)
  
  // Backend
  'API_P50': 200,          // 50th percentile response time (ms)
  'API_P95': 500,          // 95th percentile response time (ms)
  'API_P99': 1000,         // 99th percentile response time (ms)
  
  // Database
  'DB_QUERY_P95': 100,     // 95th percentile query time (ms)
  'DB_CONNECTION_POOL': 0.7, // Pool utilization (70%)
  
  // AI/ML
  'ML_INFERENCE_P95': 300, // 95th percentile inference time (ms)
  'LLM_API_P95': 2000      // 95th percentile LLM response (ms)
};
```

#### Real User Monitoring (RUM)
```typescript
// Track Core Web Vitals
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

function sendToAnalytics(metric: Metric) {
  const body = JSON.stringify({
    name: metric.name,
    value: metric.value,
    id: metric.id,
    url: window.location.href
  });
  
  navigator.sendBeacon('/api/v1/analytics/vitals', body);
}

getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getFCP(sendToAnalytics);
getLCP(sendToAnalytics);
getTTFB(sendToAnalytics);
```


## 10. Internationalization (i18n)

### 10.1 Language Support

#### Supported Languages (Phase 1)
- English (en)
- Hindi (hi)

#### Supported Languages (Phase 2)
- Bengali (bn)
- Telugu (te)
- Marathi (mr)
- Tamil (ta)
- Gujarati (gu)
- Kannada (kn)
- Malayalam (ml)
- Punjabi (pa)

### 10.2 Implementation Strategy

#### Frontend i18n Configuration
```typescript
// i18n.config.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import LanguageDetector from 'i18next-browser-languagedetector';

i18n
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    resources: {
      en: {
        translation: require('./locales/en/translation.json'),
        schemes: require('./locales/en/schemes.json')
      },
      hi: {
        translation: require('./locales/hi/translation.json'),
        schemes: require('./locales/hi/schemes.json')
      }
    },
    fallbackLng: 'en',
    interpolation: {
      escapeValue: false
    },
    detection: {
      order: ['localStorage', 'navigator', 'htmlTag'],
      caches: ['localStorage']
    }
  });
```

#### Translation File Structure
```json
// locales/en/translation.json
{
  "common": {
    "search": "Search",
    "filter": "Filter",
    "apply": "Apply",
    "reset": "Reset",
    "loading": "Loading..."
  },
  "profile": {
    "age": "Age",
    "income": "Annual Income",
    "state": "State/UT",
    "occupation": "Occupation",
    "category": "Category"
  },
  "scheme": {
    "eligibility": "Eligibility",
    "benefits": "Benefits",
    "howToApply": "How to Apply",
    "documents": "Required Documents",
    "deadline": "Application Deadline"
  }
}
```

#### Database Schema for Translations
```sql
CREATE TABLE scheme_translations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scheme_id UUID REFERENCES schemes(id) ON DELETE CASCADE,
    language_code VARCHAR(5) NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    benefits JSONB,
    application_process TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(scheme_id, language_code)
);

CREATE INDEX idx_translations_scheme ON scheme_translations(scheme_id);
CREATE INDEX idx_translations_lang ON scheme_translations(language_code);
```

### 10.3 Content Translation Strategy

#### Automated Translation
- Use Google Translate API / Azure Translator for initial translations
- Human review and correction for accuracy
- Context-aware translations for domain-specific terms

#### Translation Workflow
```typescript
async function translateScheme(schemeId: string, targetLanguage: string) {
  const scheme = await getScheme(schemeId);
  
  // Check if translation exists
  const existing = await db.schemeTranslations.findUnique({
    where: { scheme_id_language_code: { schemeId, targetLanguage } }
  });
  
  if (existing) return existing;
  
  // Translate using API
  const translated = await translationAPI.translate({
    text: [scheme.name, scheme.description],
    targetLanguage,
    sourceLanguage: 'en'
  });
  
  // Save translation
  return await db.schemeTranslations.create({
    data: {
      schemeId,
      languageCode: targetLanguage,
      name: translated[0],
      description: translated[1],
      benefits: await translateJSON(scheme.benefits, targetLanguage)
    }
  });
}
```

### 10.4 RTL Support
- CSS logical properties for layout
- Direction-aware components
- Mirrored icons where appropriate

## 11. Analytics and Tracking

### 11.1 Analytics Architecture

```
User Actions → Frontend Tracking → Analytics API → Event Queue
                                                          ↓
                                                    Processing
                                                          ↓
                                        ┌─────────────────┴─────────────────┐
                                        ↓                                   ↓
                                  Time-Series DB                      Data Warehouse
                                  (InfluxDB)                          (BigQuery)
                                        ↓                                   ↓
                                  Real-time                           Historical
                                  Dashboard                           Reports
```

### 11.2 Event Tracking

#### Key Events
```typescript
enum AnalyticsEvent {
  // User Journey
  PAGE_VIEW = 'page_view',
  PROFILE_SUBMITTED = 'profile_submitted',
  SEARCH_PERFORMED = 'search_performed',
  SCHEME_VIEWED = 'scheme_viewed',
  SCHEME_APPLIED = 'scheme_applied',
  
  // Engagement
  FILTER_APPLIED = 'filter_applied',
  SCHEME_COMPARED = 'scheme_compared',
  CHATBOT_USED = 'chatbot_used',
  NLP_QUERY = 'nlp_query',
  
  // Conversion
  REGISTRATION = 'registration',
  LOGIN = 'login',
  SHARE_SCHEME = 'share_scheme',
  
  // Errors
  ERROR_OCCURRED = 'error_occurred',
  API_ERROR = 'api_error'
}
```

#### Event Schema
```typescript
interface AnalyticsEventData {
  eventType: AnalyticsEvent;
  userId?: string;
  sessionId: string;
  timestamp: number;
  properties: {
    [key: string]: any;
  };
  context: {
    page: string;
    referrer: string;
    userAgent: string;
    language: string;
    screenSize: string;
  };
}
```

#### Implementation
```typescript
class Analytics {
  track(event: AnalyticsEvent, properties?: Record<string, any>) {
    const eventData: AnalyticsEventData = {
      eventType: event,
      userId: this.getUserId(),
      sessionId: this.getSessionId(),
      timestamp: Date.now(),
      properties: properties || {},
      context: this.getContext()
    };
    
    // Send to analytics API
    this.sendEvent(eventData);
    
    // Also send to third-party analytics (optional)
    if (window.gtag) {
      window.gtag('event', event, properties);
    }
  }
  
  private async sendEvent(data: AnalyticsEventData) {
    // Use sendBeacon for reliability
    const blob = new Blob([JSON.stringify(data)], {
      type: 'application/json'
    });
    navigator.sendBeacon('/api/v1/analytics/events', blob);
  }
}
```

### 11.3 Key Metrics Dashboard

#### User Metrics
- Daily Active Users (DAU)
- Monthly Active Users (MAU)
- User Retention Rate
- Session Duration
- Bounce Rate

#### Engagement Metrics
- Searches per Session
- Schemes Viewed per Session
- Filter Usage Rate
- Chatbot Engagement Rate
- Return User Rate

#### Conversion Metrics
- Search to View Conversion
- View to Apply Conversion
- Registration Rate
- Scheme Application Rate

#### Performance Metrics
- Average Page Load Time
- API Response Time
- Error Rate
- Availability (Uptime)

### 11.4 A/B Testing Framework

```typescript
interface ABTest {
  id: string;
  name: string;
  variants: Array<{
    id: string;
    name: string;
    weight: number;
  }>;
  startDate: Date;
  endDate: Date;
  targetMetric: string;
}

class ABTestingService {
  getVariant(testId: string, userId: string): string {
    const test = this.getTest(testId);
    const hash = this.hashUserId(userId, testId);
    
    let cumulative = 0;
    for (const variant of test.variants) {
      cumulative += variant.weight;
      if (hash < cumulative) {
        return variant.id;
      }
    }
    
    return test.variants[0].id;
  }
  
  trackConversion(testId: string, userId: string, metric: string, value: number) {
    const variant = this.getVariant(testId, userId);
    
    analytics.track('ab_test_conversion', {
      testId,
      variant,
      metric,
      value
    });
  }
}
```

## 12. Testing Strategy

### 12.1 Testing Pyramid

```
                    ┌─────────────┐
                    │   E2E Tests │  (10%)
                    └─────────────┘
                ┌───────────────────────┐
                │  Integration Tests    │  (30%)
                └───────────────────────┘
        ┌───────────────────────────────────────┐
        │          Unit Tests                   │  (60%)
        └───────────────────────────────────────┘
```

### 12.2 Unit Testing

#### Frontend Unit Tests (Jest + React Testing Library)
```typescript
// SchemeCard.test.tsx
import { render, screen } from '@testing-library/react';
import { SchemeCard } from './SchemeCard';

describe('SchemeCard', () => {
  const mockScheme = {
    id: '1',
    name: 'PM-KISAN',
    category: 'agriculture',
    benefits: { amount: '6000 per year' }
  };
  
  it('renders scheme name', () => {
    render(<SchemeCard scheme={mockScheme} />);
    expect(screen.getByText('PM-KISAN')).toBeInTheDocument();
  });
  
  it('displays benefits', () => {
    render(<SchemeCard scheme={mockScheme} />);
    expect(screen.getByText(/6000 per year/i)).toBeInTheDocument();
  });
});
```

#### Backend Unit Tests (Jest)
```typescript
// eligibilityMatcher.test.ts
import { calculateEligibilityScore } from './eligibilityMatcher';

describe('Eligibility Matcher', () => {
  it('returns 100 for perfect match', () => {
    const profile = {
      age: 30,
      income: 200000,
      state: 'Karnataka',
      occupation: 'farmer',
      category: 'OBC'
    };
    
    const criteria = {
      age: { min: 18, max: 60 },
      income: { max: 500000 },
      state: ['Karnataka'],
      occupation: ['farmer'],
      category: ['OBC']
    };
    
    const score = calculateEligibilityScore(profile, criteria);
    expect(score).toBe(100);
  });
  
  it('returns 0 for no match', () => {
    const profile = { age: 70, income: 1000000 };
    const criteria = { age: { min: 18, max: 60 }, income: { max: 500000 } };
    
    const score = calculateEligibilityScore(profile, criteria);
    expect(score).toBe(0);
  });
});
```

### 12.3 Integration Testing

```typescript
// schemeService.integration.test.ts
import { setupTestDatabase, teardownTestDatabase } from './testUtils';
import { SchemeService } from './schemeService';

describe('Scheme Service Integration', () => {
  beforeAll(async () => {
    await setupTestDatabase();
  });
  
  afterAll(async () => {
    await teardownTestDatabase();
  });
  
  it('creates and retrieves scheme', async () => {
    const service = new SchemeService();
    
    const created = await service.createScheme({
      name: 'Test Scheme',
      category: 'education',
      eligibilityCriteria: { age: { min: 18, max: 25 } }
    });
    
    const retrieved = await service.getScheme(created.id);
    expect(retrieved.name).toBe('Test Scheme');
  });
});
```

### 12.4 End-to-End Testing (Playwright)

```typescript
// schemeSearch.e2e.test.ts
import { test, expect } from '@playwright/test';

test.describe('Scheme Search Flow', () => {
  test('user can search for schemes', async ({ page }) => {
    await page.goto('/');
    
    // Fill profile form
    await page.fill('[name="age"]', '30');
    await page.fill('[name="income"]', '300000');
    await page.selectOption('[name="state"]', 'Maharashtra');
    await page.selectOption('[name="occupation"]', 'farmer');
    await page.selectOption('[name="category"]', 'OBC');
    
    // Submit form
    await page.click('button[type="submit"]');
    
    // Wait for results
    await page.waitForSelector('[data-testid="scheme-card"]');
    
    // Verify results
    const schemes = await page.$$('[data-testid="scheme-card"]');
    expect(schemes.length).toBeGreaterThan(0);
    
    // Click on first scheme
    await schemes[0].click();
    
    // Verify details page
    await expect(page).toHaveURL(/\/schemes\/.+/);
    await expect(page.locator('h1')).toBeVisible();
  });
});
```

### 12.5 Performance Testing

```typescript
// load-test.js (k6)
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 },  // Ramp up
    { duration: '5m', target: 100 },  // Stay at 100 users
    { duration: '2m', target: 200 },  // Ramp to 200 users
    { duration: '5m', target: 200 },  // Stay at 200 users
    { duration: '2m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% of requests under 500ms
    http_req_failed: ['rate<0.01'],    // Error rate under 1%
  },
};

export default function () {
  const payload = JSON.stringify({
    profile: {
      age: 30,
      income: 300000,
      state: 'Karnataka',
      occupation: 'farmer',
      category: 'OBC'
    }
  });
  
  const params = {
    headers: { 'Content-Type': 'application/json' },
  };
  
  const res = http.post('http://api.example.com/api/v1/ai/match', payload, params);
  
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });
  
  sleep(1);
}
```

## 13. Documentation

### 13.1 API Documentation (OpenAPI/Swagger)

```yaml
openapi: 3.0.0
info:
  title: Government Scheme Finder API
  version: 1.0.0
  description: API for finding eligible government schemes

paths:
  /api/v1/ai/match:
    post:
      summary: Match schemes to user profile
      tags:
        - AI
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/MatchRequest'
      responses:
        '200':
          description: Successful match
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/MatchResponse'

components:
  schemas:
    MatchRequest:
      type: object
      required:
        - profile
      properties:
        profile:
          $ref: '#/components/schemas/UserProfile'
        filters:
          type: object
    
    UserProfile:
      type: object
      required:
        - age
        - income
        - state
        - occupation
        - category
      properties:
        age:
          type: integer
          minimum: 0
          maximum: 120
        income:
          type: number
          minimum: 0
        state:
          type: string
        occupation:
          type: string
        category:
          type: string
          enum: [SC, ST, OBC, General, EWS]
```

### 13.2 Developer Documentation

#### Setup Guide
- Prerequisites
- Installation steps
- Environment configuration
- Running locally
- Running tests

#### Architecture Documentation
- System overview
- Component diagrams
- Data flow diagrams
- Deployment architecture

#### API Reference
- Authentication
- Endpoints
- Request/response examples
- Error codes

#### Contributing Guide
- Code style
- Git workflow
- Pull request process
- Testing requirements

## 14. Future Enhancements

### 14.1 Phase 2 Features
- Mobile native apps (React Native)
- Voice search in regional languages
- Document upload and OCR
- Application status tracking
- Push notifications

### 14.2 Phase 3 Features
- Blockchain for application verification
- AI-powered document generation
- Video tutorials for schemes
- Community forum
- Success stories platform

### 14.3 Advanced AI Features
- Predictive analytics for scheme success
- Personalized application assistance
- Automated form filling
- Scheme impact analysis
- Fraud detection

## 15. Conclusion

This system design provides a comprehensive blueprint for building a scalable, performant, and user-friendly AI-powered government scheme recommender application. The architecture emphasizes:

- Microservices for scalability and maintainability
- AI/ML integration for intelligent matching
- Multi-language support for accessibility
- Security and privacy by design
- Performance optimization at every layer
- Comprehensive monitoring and observability

The design is flexible enough to accommodate future enhancements while maintaining a solid foundation for the core functionality.
