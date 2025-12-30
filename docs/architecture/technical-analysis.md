# Analisi Tecnica BeyondSeason

## Executive Summary

Questo documento fornisce un'analisi tecnica approfondita dell'architettura BeyondSeason, valutando scelte tecnologiche, trade-off, scalabilità e best practices. L'analisi copre frontend (Angular), backend (Spring Boot), servizi AI (Python), database (MySQL) e infrastruttura cloud.

---

## 1. Architettura di Sistema

### 1.1 Architettura ad Alto Livello

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                              │
├─────────────────────────────────────────────────────────────────┤
│  Angular SPA (TypeScript)                                        │
│  • Progressive Web App (PWA)                                     │
│  • Responsive Design (Mobile-First)                              │
│  • State Management (NgRx/Akita)                                 │
│  • Service Workers per offline-first                             │
└────────────────────┬────────────────────────────────────────────┘
                     │ HTTPS/REST + WebSocket
                     │
┌────────────────────▼────────────────────────────────────────────┐
│                     API Gateway Layer                            │
├─────────────────────────────────────────────────────────────────┤
│  Spring Cloud Gateway / Kong                                     │
│  • Rate Limiting                                                 │
│  • Authentication (JWT)                                          │
│  • Request Routing                                               │
│  • API Versioning                                                │
└────────────────────┬────────────────────────────────────────────┘
                     │
        ┌────────────┴────────────┬────────────────┐
        │                         │                 │
┌───────▼──────────┐   ┌─────────▼─────────┐   ┌──▼──────────┐
│  Backend Layer   │   │  AI/ML Services   │   │  Cache      │
│  (Spring Boot)   │   │  (Python)         │   │  (Redis)    │
├──────────────────┤   ├───────────────────┤   ├─────────────┤
│ • User Service   │   │ • Recommendation  │   │ • Sessions  │
│ • Activity Svc   │   │ • Clustering      │   │ • Hot Data  │
│ • Booking Svc    │   │ • Seasonal Anal.  │   │ • Rate Lim. │
│ • Event Service  │   │ • Scoring Engine  │   └─────────────┘
│ • Route Service  │   └─────────┬─────────┘
└────────┬─────────┘             │
         │                       │
         └───────────┬───────────┘
                     │
┌────────────────────▼────────────────────────────────────────────┐
│                    Data Layer                                    │
├─────────────────────────────────────────────────────────────────┤
│  MySQL (Primary)           │  MongoDB (Optional)                │
│  • Relational Data         │  • User Activity Logs              │
│  • Transactional           │  • Events & Analytics              │
│  • ACID Compliance         │  • Unstructured Data               │
└─────────────────────────────────────────────────────────────────┘
         │                               │
         └───────────┬───────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────────┐
│              Object Storage (S3/MinIO)                           │
│  • Immagini attività                                             │
│  • Media eventi                                                  │
│  • ML Model Artifacts                                            │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Comunicazione tra Componenti

- **Frontend ↔ Backend**: REST API (JSON over HTTPS)
- **Backend ↔ AI Services**: REST API (JSON) + gRPC per performance critiche
- **Backend ↔ Database**: JDBC (HikariCP connection pool)
- **AI Services ↔ Database**: SQLAlchemy (Python ORM)
- **Real-time Updates**: WebSocket (STOMP over WebSocket)

---

## 2. Frontend - Angular

### 2.1 Stack Tecnologico

```typescript
// Core
- Angular 18+ (Ivy renderer, Standalone Components)
- TypeScript 5.x
- RxJS 7.x (reactive programming)

// State Management
- NgRx (Redux pattern) o Akita
- Opzione: Signals API (Angular 16+)

// UI Framework
- Angular Material o PrimeNG
- TailwindCSS per custom styling
- Chart.js / D3.js per visualizzazioni dati

// Forms & Validation
- Reactive Forms
- Custom validators per business rules

// Build & Tooling
- Angular CLI
- Webpack 5 (module federation per micro-frontend)
- ESLint + Prettier
```

### 2.2 Architettura Frontend

```
src/
├── app/
│   ├── core/                    # Singleton services, guards, interceptors
│   │   ├── auth/
│   │   ├── http/
│   │   └── services/
│   ├── shared/                  # Shared components, pipes, directives
│   │   ├── components/
│   │   ├── pipes/
│   │   └── directives/
│   ├── features/                # Feature modules (lazy loaded)
│   │   ├── tourist/
│   │   │   ├── profile/
│   │   │   ├── recommendations/
│   │   │   └── bookings/
│   │   ├── operator/
│   │   │   ├── dashboard/
│   │   │   ├── activities/
│   │   │   └── analytics/
│   │   └── admin/
│   ├── store/                   # NgRx store (state management)
│   │   ├── actions/
│   │   ├── reducers/
│   │   ├── effects/
│   │   └── selectors/
│   └── app.routes.ts
├── assets/
├── environments/
└── styles/
```

### 2.3 Design Patterns Frontend

**1. Smart/Dumb Components**:
- **Smart** (Container): Gestiscono stato, business logic, comunicano con store
- **Dumb** (Presentational): Solo presentazione, input/output, reusable

**2. Lazy Loading**:
```typescript
const routes: Routes = [
  {
    path: 'tourist',
    loadChildren: () => import('./features/tourist/tourist.module')
      .then(m => m.TouristModule)
  },
  // ...
];
```

**3. Progressive Web App (PWA)**:
- Service Worker per caching strategico
- Offline-first per visualizzazione profilo e itinerari salvati
- Push notifications per offerte last-minute off-season

### 2.4 Performance Optimization

- **OnPush Change Detection Strategy**: Riduce cicli change detection
- **Virtual Scrolling**: Per liste lunghe (attività, eventi)
- **Image Lazy Loading**: `loading="lazy"` su immagini
- **Tree Shaking**: Rimozione codice non utilizzato
- **Bundle Budgets**: Limite dimensioni bundle (main.js < 500KB)
- **Server-Side Rendering (SSR)**: Angular Universal per SEO e first load

---

## 3. Backend - Spring Boot

### 3.1 Stack Tecnologico

```java
// Core
- Java 21 (LTS) con Virtual Threads (Project Loom)
- Spring Boot 3.2+
- Spring Framework 6.x

// Modules
- Spring Web (REST APIs)
- Spring Data JPA (ORM)
- Spring Security (Auth & AuthZ)
- Spring Cloud Gateway (API Gateway)
- Spring Cache (Caching abstraction)

// Database
- MySQL 8.0+ (Primary)
- Flyway (Database Migrations)
- HikariCP (Connection Pooling)

// Messaging (Optional)
- Spring AMQP + RabbitMQ (async processing)
- Apache Kafka (event streaming)

// Observability
- Spring Actuator (health checks, metrics)
- Micrometer (metrics collection)
- Sleuth + Zipkin (distributed tracing)

// Testing
- JUnit 5
- Mockito
- Testcontainers (integration tests)
```

### 3.2 Architettura Backend (Clean Architecture)

```
backend/
├── src/main/java/com/beyondseason/
│   ├── api/                     # REST Controllers
│   │   ├── v1/
│   │   │   ├── TouristController.java
│   │   │   ├── ActivityController.java
│   │   │   ├── BookingController.java
│   │   │   └── RecommendationController.java
│   │   └── v2/                  # Future API version
│   ├── application/             # Use Cases / Application Services
│   │   ├── usecases/
│   │   │   ├── CreateBookingUseCase.java
│   │   │   ├── GetRecommendationsUseCase.java
│   │   │   └── ...
│   │   └── dto/                 # Data Transfer Objects
│   ├── domain/                  # Domain Entities & Business Logic
│   │   ├── model/
│   │   │   ├── Tourist.java
│   │   │   ├── Activity.java
│   │   │   ├── Booking.java
│   │   │   └── ...
│   │   ├── repository/          # Repository Interfaces
│   │   └── service/             # Domain Services
│   ├── infrastructure/          # Implementation Details
│   │   ├── persistence/         # JPA Repositories Implementation
│   │   ├── external/            # External APIs (AI Service Client)
│   │   ├── config/              # Configuration
│   │   └── security/            # Security Implementation
│   └── BeyondSeasonApplication.java
├── src/main/resources/
│   ├── application.yml
│   ├── application-dev.yml
│   ├── application-prod.yml
│   └── db/migration/            # Flyway migrations
└── pom.xml
```

### 3.3 Design Patterns Backend

**1. Hexagonal Architecture (Ports & Adapters)**:
- **Domain**: Business logic puro, indipendente da framework
- **Ports**: Interfacce (repository, external services)
- **Adapters**: Implementazioni concrete (JPA, REST clients)

**2. CQRS (Command Query Responsibility Segregation)** - Opzionale:
- **Commands**: Operazioni di scrittura (create, update, delete)
- **Queries**: Operazioni di lettura (get, list)
- Separazione consente ottimizzazioni indipendenti

**3. Event-Driven Architecture**:
```java
// Domain Events
@DomainEvent
public class BookingCreatedEvent {
    private Long bookingId;
    private Long touristId;
    private LocalDateTime createdAt;
}

// Event Listener
@EventListener
public void onBookingCreated(BookingCreatedEvent event) {
    // Trigger email notification
    // Update analytics
    // Call AI service for feedback learning
}
```

### 3.4 API Design

**RESTful Conventions**:
```
GET    /api/v1/activities                 # List activities
GET    /api/v1/activities/{id}            # Get activity detail
POST   /api/v1/activities                 # Create activity (operator)
PUT    /api/v1/activities/{id}            # Update activity
DELETE /api/v1/activities/{id}            # Delete activity

GET    /api/v1/tourists/{id}/recommendations  # Get personalized recommendations
POST   /api/v1/bookings                       # Create booking
GET    /api/v1/bookings/{id}                  # Get booking detail
```

**Pagination & Filtering**:
```
GET /api/v1/activities?page=0&size=20&sort=name,asc
GET /api/v1/activities?region=Tuscany&season=winter&category=food
```

**Response Format**:
```json
{
  "data": { ... },
  "meta": {
    "timestamp": "2025-12-30T10:00:00Z",
    "version": "v1"
  },
  "errors": []
}
```

### 3.5 Security

**Authentication**:
- JWT (JSON Web Tokens) con RS256 (asymmetric)
- Refresh Token rotation
- Token storage: HttpOnly cookies (XSS protection)

**Authorization**:
- Role-Based Access Control (RBAC)
- Roles: `TOURIST`, `OPERATOR`, `ADMIN`
- Method-level security: `@PreAuthorize("hasRole('OPERATOR')")`

**Best Practices**:
- HTTPS enforced (HSTS headers)
- CORS configuration restrictive
- Rate Limiting per endpoint
- SQL Injection protection (PreparedStatements)
- Input validation (Bean Validation)
- Output encoding (XSS prevention)

---

## 4. AI/ML Services - Python

### 4.1 Stack Tecnologico

```python
# Core ML
- Python 3.11+
- Pandas 2.x (data manipulation)
- NumPy 1.x (numerical computing)
- Scikit-learn 1.x (ML algorithms)

# Deep Learning (Optional)
- TensorFlow 2.x o PyTorch 2.x
- Keras (high-level API)

# API Framework
- FastAPI (modern, async, auto-docs)
- Pydantic (data validation)
- Uvicorn (ASGI server)

# Data Storage
- SQLAlchemy (ORM)
- Redis (caching, feature store)

# ML Operations
- MLflow (experiment tracking, model registry)
- DVC (Data Version Control)
- Great Expectations (data validation)

# Deployment
- Docker
- Kubernetes (orchestration)
- Prometheus + Grafana (monitoring)
```

### 4.2 Architettura AI Services

```
ai-services/
├── recommendation_service/
│   ├── api/
│   │   └── main.py              # FastAPI app
│   ├── models/
│   │   ├── collaborative_filtering.py
│   │   ├── content_based.py
│   │   └── hybrid_recommender.py
│   ├── training/
│   │   └── train_pipeline.py
│   ├── inference/
│   │   └── predict.py
│   └── utils/
├── clustering_service/
│   ├── api/
│   ├── models/
│   │   ├── kmeans_segmentation.py
│   │   └── dbscan_clustering.py
│   └── training/
├── seasonal_analysis_service/
│   ├── api/
│   ├── models/
│   │   ├── time_series_forecast.py
│   │   └── anomaly_detection.py
│   └── training/
├── scoring_service/
│   ├── api/
│   ├── models/
│   │   └── destination_scorer.py
│   └── training/
├── shared/
│   ├── data_access/             # Database connections
│   ├── feature_engineering/     # Feature extraction
│   └── preprocessing/           # Data cleaning
└── requirements.txt
```

### 4.3 Modelli di Machine Learning

#### **1. Sistema di Raccomandazione**

**A. Collaborative Filtering (User-Based)**:
```python
from sklearn.metrics.pairwise import cosine_similarity

# User-Item Matrix
# Rows: Tourists, Columns: Activities, Values: Ratings/Interactions

# Formula:
# similarity(user_a, user_b) = cosine_similarity(vector_a, vector_b)
# prediction(user, item) = weighted_avg(ratings of similar users)

# Pros: Scopre pattern nascosti, no feature engineering
# Cons: Cold start problem, sparsity
```

**B. Content-Based Filtering**:
```python
from sklearn.feature_extraction.text import TfidfVectorizer

# Features: Activity category, location, season, price range, tags
# TF-IDF su descrizioni testuali
# Cosine similarity tra profilo turista e attività

# Pros: No cold start per items, explainable
# Cons: Limited serendipity, over-specialization
```

**C. Hybrid Recommender** (Combinazione A+B):
```python
final_score = α * collaborative_score + β * content_score + γ * popularity_score

# α, β, γ: hyperparameters (sum = 1)
# Esempio: α=0.5, β=0.3, γ=0.2
```

**D. Contextual Bandits** (Advanced):
- Multi-Armed Bandit con context (periodo dell'anno, meteo, eventi)
- Exploration vs Exploitation balance
- Feedback continuo per miglioramento

#### **2. Clustering di Turisti**

**K-Means Segmentation**:
```python
from sklearn.cluster import KMeans

# Features:
# - Budget (low, medium, high)
# - Interessi (outdoor, food, culture, wellness) - one-hot encoded
# - Stile viaggio (adventure, relax, family, solo)
# - Età, provenienza geografica

# K-Means per identificare 5-10 segmenti turistici
# Ogni cluster → profilo archetipico → raccomandazioni ottimizzate

# Metriche: Silhouette score, Elbow method per K ottimale
```

**DBSCAN** (Density-Based):
- Identifica cluster di forma arbitraria
- Rileva outliers (turisti con preferenze uniche)

#### **3. Analisi Stagionale**

**Time Series Forecasting**:
```python
from statsmodels.tsa.seasonal import seasonal_decompose
from sklearn.ensemble import RandomForestRegressor

# Decomposizione serie temporale:
# - Trend (crescita/decrescita long-term)
# - Stagionalità (pattern ricorrenti)
# - Residui (noise)

# Previsione domanda per attività in periodi futuri
# Input: storico prenotazioni, meteo, eventi, festività
# Output: probabilità alta/media/bassa domanda per attività X in periodo Y

# Modelli: ARIMA, SARIMA, Prophet (Facebook), LSTM (Deep Learning)
```

**Peak Detection**:
- Identifica periodi di picco e off-peak
- Soglie dinamiche per classificazione

#### **4. Scoring delle Destinazioni**

**Multi-Criteria Decision Analysis**:
```python
def destination_score(destination, period, tourist_profile):
    score = (
        w1 * attractiveness(destination, period) +      # POI, bellezza
        w2 * (1 - crowding(destination, period)) +      # Inverso affollamento
        w3 * activity_variety(destination, period) +    # Diversità attività
        w4 * match_profile(destination, tourist_profile) + # Match preferenze
        w5 * sustainability_index(destination)          # Sostenibilità
    )
    return score

# w1, w2, w3, w4, w5: pesi (sum = 1)
# Esempio: w2 alto → privilegia destinazioni meno affollate
```

**Features**:
- Attractiveness: numero POI, rating medio, presenza UNESCO
- Crowding: previsione affollamento (da time series)
- Activity Variety: numero categorie attività disponibili
- Match Profile: cosine similarity tra profilo turista e destinazione
- Sustainability Index: certificazioni, trasporti pubblici, policy locale

### 4.4 Data Pipeline

```
┌─────────────────┐
│  Raw Data       │
│  (MySQL)        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ ETL Process     │
│ (Pandas)        │
│ - Cleaning      │
│ - Validation    │
│ - Transformation│
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Feature Store   │
│ (Redis/Parquet) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Model Training  │
│ (Scikit-learn)  │
│ - Train/Val/Test│
│ - Hyperparam    │
│ - Cross-valid   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Model Registry  │
│ (MLflow)        │
│ - Versioning    │
│ - Lineage       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Inference API   │
│ (FastAPI)       │
│ - Low Latency   │
│ - A/B Testing   │
└─────────────────┘
```

### 4.5 API Design AI Services

**Recommendation Endpoint**:
```python
# POST /api/ml/recommendations
{
  "tourist_id": 12345,
  "preferences": {
    "categories": ["food", "outdoor"],
    "budget": "medium",
    "travel_period": {"start": "2026-01-15", "end": "2026-01-22"}
  },
  "context": {
    "current_location": "Rome",
    "weather_preference": "mild"
  },
  "strategy": "hybrid",  # collaborative | content | hybrid
  "top_k": 10
}

# Response:
{
  "recommendations": [
    {
      "activity_id": 789,
      "name": "Truffle Hunting in Umbria",
      "score": 0.92,
      "explanation": "Matches your food interests, off-peak period with 40% less crowding",
      "season_match": "optimal",
      "estimated_price": "€120"
    },
    // ...
  ],
  "model_version": "hybrid_v1.2.3",
  "generated_at": "2025-12-30T10:00:00Z"
}
```

### 4.6 Model Training & Deployment

**Training Pipeline**:
1. **Data Collection**: Batch job giornaliero da MySQL
2. **Feature Engineering**: Calcolo features aggregate
3. **Train/Val/Test Split**: 70/15/15
4. **Hyperparameter Tuning**: Grid Search o Bayesian Optimization
5. **Model Evaluation**: Precision@K, Recall@K, NDCG, MAP
6. **Model Registration**: MLflow con metriche e artifacts
7. **A/B Testing**: Deploy shadow mode, confronto con modello precedente
8. **Production Deployment**: Gradual rollout (canary deployment)

**Retraining Strategy**:
- **Scheduled**: Ogni settimana (dati freschi)
- **Triggered**: Se metric degradation > threshold
- **Online Learning**: Incremental updates per collaborative filtering

---

## 5. Database - MySQL

### 5.1 Schema Design

**Entità Principali**:

```sql
-- Users (Polymorphic)
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    user_type ENUM('TOURIST', 'OPERATOR', 'ADMIN') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_user_type (user_type)
);

-- Tourist Profiles
CREATE TABLE tourist_profiles (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT UNIQUE NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    date_of_birth DATE,
    budget_range ENUM('LOW', 'MEDIUM', 'HIGH'),
    travel_style ENUM('ADVENTURE', 'RELAX', 'FAMILY', 'SOLO', 'COUPLE'),
    interests JSON,  -- ["outdoor", "food", "culture", "wellness"]
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Operator Profiles
CREATE TABLE operator_profiles (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT UNIQUE NOT NULL,
    business_name VARCHAR(255) NOT NULL,
    vat_number VARCHAR(50),
    description TEXT,
    location_region VARCHAR(100),
    location_city VARCHAR(100),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_location (location_region, location_city)
);

-- Activities
CREATE TABLE activities (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    operator_id BIGINT NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category ENUM('OUTDOOR', 'FOOD', 'CULTURE', 'WELLNESS', 'ADVENTURE') NOT NULL,
    location_region VARCHAR(100),
    location_city VARCHAR(100),
    location_coordinates POINT,  -- MySQL spatial data type
    price_min DECIMAL(10, 2),
    price_max DECIMAL(10, 2),
    duration_hours INT,
    capacity_max INT,
    optimal_seasons JSON,  -- ["winter", "spring"]
    tags JSON,  -- ["family-friendly", "eco-certified", "guided"]
    status ENUM('ACTIVE', 'INACTIVE', 'DRAFT') DEFAULT 'DRAFT',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (operator_id) REFERENCES operator_profiles(id) ON DELETE CASCADE,
    INDEX idx_category (category),
    INDEX idx_location (location_region, location_city),
    SPATIAL INDEX idx_coordinates (location_coordinates),
    FULLTEXT INDEX idx_description (name, description)
);

-- Bookings
CREATE TABLE bookings (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    tourist_id BIGINT NOT NULL,
    activity_id BIGINT NOT NULL,
    booking_date DATE NOT NULL,
    participants INT DEFAULT 1,
    total_price DECIMAL(10, 2),
    status ENUM('PENDING', 'CONFIRMED', 'CANCELLED', 'COMPLETED') DEFAULT 'PENDING',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (tourist_id) REFERENCES tourist_profiles(id) ON DELETE CASCADE,
    FOREIGN KEY (activity_id) REFERENCES activities(id) ON DELETE CASCADE,
    INDEX idx_tourist (tourist_id),
    INDEX idx_activity (activity_id),
    INDEX idx_booking_date (booking_date),
    INDEX idx_status (status)
);

-- Reviews
CREATE TABLE reviews (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    booking_id BIGINT UNIQUE NOT NULL,
    rating INT CHECK (rating BETWEEN 1 AND 5),
    comment TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (booking_id) REFERENCES bookings(id) ON DELETE CASCADE
);

-- Events
CREATE TABLE events (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    event_date DATE NOT NULL,
    location_region VARCHAR(100),
    location_city VARCHAR(100),
    category ENUM('FESTIVAL', 'CONCERT', 'EXHIBITION', 'SPORTS', 'OTHER'),
    INDEX idx_event_date (event_date),
    INDEX idx_location (location_region, location_city)
);

-- User Activity Log (for ML training)
CREATE TABLE user_activity_log (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    activity_id BIGINT,
    event_type ENUM('VIEW', 'CLICK', 'BOOKMARK', 'SHARE') NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (activity_id) REFERENCES activities(id) ON DELETE SET NULL,
    INDEX idx_user_activity (user_id, created_at),
    INDEX idx_event_type (event_type)
);
```

### 5.2 Ottimizzazioni Database

**Indexing Strategy**:
- **Primary Keys**: AUTO_INCREMENT per performance insert
- **Foreign Keys**: Indexed automaticamente
- **Composite Indexes**: Per query frequent (location_region + location_city)
- **Spatial Index**: Per geolocation queries
- **Fulltext Index**: Per search testuale

**Partitioning**:
```sql
-- Partition by booking_date (monthly partitions)
ALTER TABLE bookings
PARTITION BY RANGE (YEAR(booking_date) * 100 + MONTH(booking_date)) (
    PARTITION p202501 VALUES LESS THAN (202502),
    PARTITION p202502 VALUES LESS THAN (202503),
    -- ...
    PARTITION pmax VALUES LESS THAN MAXVALUE
);
```

**Query Optimization**:
- **Explain Analyze**: Verifica execution plan
- **Slow Query Log**: Monitoring query lente (> 1s)
- **Connection Pooling**: HikariCP (Spring Boot)
- **Read Replicas**: Per query analytics/ML (separare da transazionale)

### 5.3 Data Consistency & Integrity

- **ACID Transactions**: Spring `@Transactional`
- **Optimistic Locking**: `@Version` per gestire concorrenza
- **Soft Deletes**: Flag `deleted_at` invece di DELETE fisico (per audit)
- **Audit Trail**: Trigger per log modifiche su tabelle critiche

---

## 6. Code Style e Convenzioni

### 6.1 Principi Generali

**SOLID Principles**:
- **S**ingle Responsibility: Ogni classe/modulo ha una sola responsabilità
- **O**pen/Closed: Aperto per estensione, chiuso per modifica
- **L**iskov Substitution: Sottoclassi sostituibili a classi base
- **I**nterface Segregation: Interfacce piccole e specifiche
- **D**ependency Inversion: Dipendenza da astrazioni, non implementazioni

**DRY (Don't Repeat Yourself)**: Evitare duplicazione codice

**KISS (Keep It Simple, Stupid)**: Soluzioni semplici preferite a complesse

**YAGNI (You Aren't Gonna Need It)**: Non implementare feature non necessarie

---

### 6.2 Frontend - Angular Code Style

**TypeScript Style Guide**: [Angular Style Guide](https://angular.io/guide/styleguide)

#### Naming Conventions

```typescript
// Files: kebab-case
user-profile.component.ts
activity-service.ts

// Classes: PascalCase
export class UserProfileComponent { }
export class ActivityService { }

// Interfaces: PascalCase with 'I' prefix (optional)
export interface IUser { }
export interface Activity { }  // Alternative: no prefix

// Constants: UPPER_SNAKE_CASE
export const MAX_RETRIES = 3;
export const API_BASE_URL = 'https://api.beyondseason.com';

// Variables/Functions: camelCase
let userName: string;
function getUserById(id: number) { }
```

#### Component Structure

```typescript
@Component({
  selector: 'bs-user-profile',  // Prefix 'bs-' (BeyondSeason)
  templateUrl: './user-profile.component.html',
  styleUrls: ['./user-profile.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush  // Performance
})
export class UserProfileComponent implements OnInit, OnDestroy {
  // 1. Public properties (template bindings)
  userName$ = new BehaviorSubject<string>('');
  activities: Activity[] = [];

  // 2. Private properties
  private destroy$ = new Subject<void>();

  // 3. Constructor (inject dependencies)
  constructor(
    private userService: UserService,
    private activityService: ActivityService
  ) {}

  // 4. Lifecycle hooks
  ngOnInit(): void {
    this.loadUserData();
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }

  // 5. Public methods
  public loadUserData(): void {
    this.userService.getCurrentUser()
      .pipe(takeUntil(this.destroy$))
      .subscribe(user => this.userName$.next(user.name));
  }

  // 6. Private methods
  private calculateScore(activity: Activity): number {
    // Implementation
  }
}
```

#### RxJS Best Practices

```typescript
// Always unsubscribe
this.userService.getUser()
  .pipe(takeUntil(this.destroy$))
  .subscribe();

// Use async pipe in templates (auto-unsubscribe)
// Template: {{ userName$ | async }}

// Avoid nested subscriptions (use operators)
// Bad:
this.service1.getData().subscribe(data1 => {
  this.service2.getData().subscribe(data2 => { });
});

// Good:
this.service1.getData().pipe(
  switchMap(data1 => this.service2.getData())
).subscribe();
```

---

### 6.3 Backend - Java/Spring Boot Code Style

**Java Style Guide**: [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)

#### Naming Conventions

```java
// Packages: lowercase, dot-separated
package com.beyondseason.backend.service;

// Classes: PascalCase
public class UserService { }
public class ActivityController { }

// Interfaces: PascalCase (no 'I' prefix in Java)
public interface UserRepository { }

// Methods: camelCase
public User getUserById(Long id) { }

// Constants: UPPER_SNAKE_CASE
public static final int MAX_PAGE_SIZE = 100;
public static final String DEFAULT_REGION = "Tuscany";

// Variables: camelCase
private String userName;
private List<Activity> activities;
```

#### Class Structure (Spring Boot)

```java
@RestController
@RequestMapping("/api/v1/users")
@Validated
@RequiredArgsConstructor  // Lombok
public class UserController {

    // 1. Dependencies (final, injected via constructor)
    private final UserService userService;
    private final ActivityService activityService;

    // 2. Constants
    private static final Logger logger = LoggerFactory.getLogger(UserController.class);

    // 3. Endpoints
    @GetMapping("/{id}")
    public ResponseEntity<UserDto> getUserById(
            @PathVariable @Positive Long id) {
        logger.debug("Fetching user with id: {}", id);
        UserDto user = userService.getUserById(id);
        return ResponseEntity.ok(user);
    }

    @PostMapping
    public ResponseEntity<UserDto> createUser(
            @RequestBody @Valid CreateUserRequest request) {
        UserDto created = userService.createUser(request);
        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(created.getId())
            .toUri();
        return ResponseEntity.created(location).body(created);
    }
}
```

#### Service Layer Pattern

```java
@Service
@Transactional
@RequiredArgsConstructor
public class UserService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    @Transactional(readOnly = true)
    public UserDto getUserById(Long id) {
        User user = userRepository.findById(id)
            .orElseThrow(() -> new UserNotFoundException(id));
        return UserMapper.toDto(user);
    }

    public UserDto createUser(CreateUserRequest request) {
        // Validation
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new EmailAlreadyExistsException(request.getEmail());
        }

        // Business logic
        User user = User.builder()
            .email(request.getEmail())
            .password(passwordEncoder.encode(request.getPassword()))
            .userType(UserType.TOURIST)
            .build();

        User saved = userRepository.save(user);
        return UserMapper.toDto(saved);
    }
}
```

#### Exception Handling

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleUserNotFound(
            UserNotFoundException ex) {
        ErrorResponse error = ErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(HttpStatus.NOT_FOUND.value())
            .error("User Not Found")
            .message(ex.getMessage())
            .build();
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }
}
```

---

### 6.4 AI/ML - Python Code Style

**Python Style Guide**: [PEP 8](https://peps.python.org/pep-0008/)

#### Naming Conventions

```python
# Files/Modules: lowercase_with_underscores
user_service.py
recommendation_engine.py

# Classes: PascalCase
class RecommendationEngine:
    pass

class UserSegmentation:
    pass

# Functions/Methods: lowercase_with_underscores
def get_user_recommendations(user_id: int) -> List[Recommendation]:
    pass

# Constants: UPPER_SNAKE_CASE
MAX_RECOMMENDATIONS = 10
DEFAULT_SCORE_THRESHOLD = 0.7

# Variables: lowercase_with_underscores
user_name = "John"
activity_list = []
```

#### Function/Class Structure

```python
from typing import List, Optional
import pandas as pd
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity

class HybridRecommender:
    """
    Hybrid recommendation engine combining collaborative and content-based filtering.

    Attributes:
        alpha: Weight for collaborative filtering score (default: 0.5)
        beta: Weight for content-based filtering score (default: 0.3)
        gamma: Weight for popularity score (default: 0.2)
    """

    def __init__(
        self,
        alpha: float = 0.5,
        beta: float = 0.3,
        gamma: float = 0.2
    ):
        """Initialize hybrid recommender with weights."""
        self.alpha = alpha
        self.beta = beta
        self.gamma = gamma
        self._validate_weights()

    def get_recommendations(
        self,
        user_id: int,
        top_k: int = 10,
        filter_booked: bool = True
    ) -> List[Recommendation]:
        """
        Generate top-K personalized recommendations for a user.

        Args:
            user_id: User identifier
            top_k: Number of recommendations to return
            filter_booked: If True, exclude already booked activities

        Returns:
            List of Recommendation objects sorted by score (descending)

        Raises:
            UserNotFoundException: If user_id not found in database
            ValueError: If top_k < 1 or top_k > MAX_RECOMMENDATIONS
        """
        # Implementation
        pass

    def _validate_weights(self) -> None:
        """Validate that weights sum to 1.0."""
        total = self.alpha + self.beta + self.gamma
        if not np.isclose(total, 1.0):
            raise ValueError(f"Weights must sum to 1.0, got {total}")
```

#### Type Hints (Python 3.11+)

```python
from typing import List, Dict, Optional, Union

def calculate_score(
    user_profile: Dict[str, float],
    activity_features: np.ndarray,
    weights: Optional[List[float]] = None
) -> float:
    """Calculate matching score between user and activity."""
    pass

# Use Pydantic for data validation
from pydantic import BaseModel, Field

class RecommendationRequest(BaseModel):
    user_id: int = Field(..., gt=0, description="User ID")
    top_k: int = Field(10, ge=1, le=100, description="Number of results")
    strategy: str = Field("hybrid", regex="^(collaborative|content|hybrid)$")
```

#### FastAPI Endpoint Structure

```python
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel
import logging

app = FastAPI(title="BeyondSeason AI Service")
logger = logging.getLogger(__name__)

@app.post("/api/ml/recommendations", response_model=RecommendationResponse)
async def get_recommendations(
    request: RecommendationRequest,
    recommender: HybridRecommender = Depends(get_recommender)
) -> RecommendationResponse:
    """
    Generate personalized recommendations for a user.

    - **user_id**: User identifier
    - **top_k**: Number of recommendations (1-100)
    - **strategy**: Algorithm to use (collaborative, content, hybrid)
    """
    try:
        logger.info(f"Generating recommendations for user_id={request.user_id}")
        recommendations = recommender.get_recommendations(
            user_id=request.user_id,
            top_k=request.top_k
        )
        return RecommendationResponse(
            recommendations=recommendations,
            model_version="hybrid_v1.2.3",
            generated_at=datetime.utcnow()
        )
    except UserNotFoundException as e:
        logger.error(f"User not found: {request.user_id}")
        raise HTTPException(status_code=404, detail=str(e))
```

---

### 6.5 Database - SQL Naming Conventions

```sql
-- Tables: plural, lowercase_with_underscores
CREATE TABLE users (...);
CREATE TABLE tourist_profiles (...);
CREATE TABLE activities (...);

-- Columns: lowercase_with_underscores
user_id, first_name, created_at

-- Primary Keys: id (single column) or table_name_id
id BIGINT PRIMARY KEY
user_id BIGINT

-- Foreign Keys: referenced_table_singular_id
user_id (references users.id)
activity_id (references activities.id)

-- Indexes: idx_table_column(s)
INDEX idx_activities_region (location_region)
INDEX idx_bookings_tourist_date (tourist_id, booking_date)

-- Constraints: table_column_constraint_type
CONSTRAINT users_email_unique UNIQUE (email)
CONSTRAINT bookings_rating_check CHECK (rating BETWEEN 1 AND 5)
```

---

### 6.6 Git Workflow e Commit Messages

#### Branch Naming

```
main            # Production-ready code
develop         # Integration branch
feature/BS-123-user-authentication
bugfix/BS-456-fix-recommendation-crash
hotfix/BS-789-critical-security-patch
release/v1.2.0
```

#### Commit Message Convention (Conventional Commits)

```
<type>(<scope>): <subject>

<body>

<footer>

Types:
- feat: New feature
- fix: Bug fix
- docs: Documentation changes
- style: Code style (formatting, no logic change)
- refactor: Code refactoring
- perf: Performance improvement
- test: Add/update tests
- chore: Build/tooling changes

Examples:
feat(auth): implement JWT authentication
fix(recommendation): correct scoring algorithm for off-season boost
docs(api): update endpoint documentation
refactor(user-service): extract validation logic to separate class
```

---

### 6.7 Code Review Guidelines

**Checklist**:
- ✅ Code follows style guide (linter passes)
- ✅ Tests included and passing (coverage > 80%)
- ✅ No hardcoded secrets or credentials
- ✅ Error handling appropriate
- ✅ Logging statements for debugging
- ✅ Documentation updated (README, CLAUDE.md)
- ✅ Performance considerations (no N+1 queries, caching)
- ✅ Security: input validation, SQL injection prevention, XSS protection

**Approval**: Minimum 1 approver before merge to `develop`

---

### 6.8 Linting e Formatting Tools

**Frontend (Angular/TypeScript)**:
- **ESLint**: Linting (airbnb-typescript config)
- **Prettier**: Code formatting
- **Husky**: Git hooks (pre-commit linting)

```json
// .eslintrc.json
{
  "extends": ["airbnb-typescript/base", "plugin:@angular-eslint/recommended"],
  "rules": {
    "max-len": ["error", { "code": 120 }],
    "@typescript-eslint/naming-convention": "error"
  }
}
```

**Backend (Java/Spring Boot)**:
- **Checkstyle**: Google Java Style
- **SpotBugs**: Static analysis
- **SonarQube**: Code quality metrics

```xml
<!-- pom.xml -->
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-checkstyle-plugin</artifactId>
  <configuration>
    <configLocation>google_checks.xml</configLocation>
  </configuration>
</plugin>
```

**AI/ML (Python)**:
- **Black**: Code formatter (opinionated)
- **isort**: Import sorting
- **Flake8**: Linting (PEP 8 compliance)
- **mypy**: Static type checking

```toml
# pyproject.toml
[tool.black]
line-length = 100
target-version = ['py311']

[tool.isort]
profile = "black"
line_length = 100
```

---

## 7. Infrastruttura & DevOps

### 7.1 Containerization

**Docker Compose (Development)**:
```yaml
version: '3.8'
services:
  frontend:
    build: ./frontend
    ports:
      - "4200:80"
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=dev
      - DB_HOST=mysql
      - REDIS_HOST=redis
    depends_on:
      - mysql
      - redis

  ai-service:
    build: ./ai-services
    ports:
      - "8000:8000"
    depends_on:
      - mysql
      - redis

  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: beyondseason
    volumes:
      - mysql-data:/var/lib/mysql

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  mysql-data:
```

### 6.2 Kubernetes (Production)

**Deployment Strategy**:
- **Namespaces**: `dev`, `staging`, `prod`
- **Deployments**: ReplicaSets per ogni servizio
- **Services**: ClusterIP (internal), LoadBalancer (external)
- **Ingress**: NGINX Ingress Controller (routing, SSL termination)
- **ConfigMaps**: Configuration non-sensitive
- **Secrets**: Credentials, API keys (encrypted at rest)

**Scalability**:
- **Horizontal Pod Autoscaler (HPA)**: CPU/Memory-based scaling
- **Vertical Pod Autoscaler (VPA)**: Resource request optimization
- **Cluster Autoscaler**: Node scaling

**Example Deployment**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: prod
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: beyondseason/backend:v1.2.3
        ports:
        - containerPort: 8080
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: "prod"
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 20
          periodSeconds: 5
```

### 6.3 CI/CD Pipeline

**GitHub Actions / GitLab CI**:
```yaml
# .github/workflows/deploy.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 21
        uses: actions/setup-java@v3
        with:
          java-version: '21'
      - name: Run tests
        run: |
          cd backend
          ./mvnw test
      - name: SonarQube Analysis
        run: ./mvnw sonar:sonar

  test-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'
      - name: Install & Test
        run: |
          cd frontend
          npm ci
          npm run test:ci
          npm run lint

  test-ai-services:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - name: Install dependencies
        run: |
          cd ai-services
          pip install -r requirements-dev.txt
      - name: Run tests
        run: pytest --cov=.

  build-and-push:
    needs: [test-backend, test-frontend, test-ai-services]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v3
      - name: Build & Push Docker images
        run: |
          docker build -t beyondseason/backend:${{ github.sha }} ./backend
          docker push beyondseason/backend:${{ github.sha }}
          # ... (frontend, ai-services)

  deploy-staging:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Kubernetes Staging
        run: |
          kubectl set image deployment/backend backend=beyondseason/backend:${{ github.sha }} -n staging
```

### 6.4 Monitoring & Observability

**Metriche**:
- **Prometheus**: Scraping metriche da `/actuator/prometheus` (Spring Boot), FastAPI `/metrics`
- **Grafana**: Dashboard visualizzazione
- **Metrics chiave**:
  - Latency (p50, p95, p99)
  - Throughput (req/s)
  - Error Rate (4xx, 5xx)
  - Database connection pool utilization
  - AI model inference time

**Logging**:
- **ELK Stack**: Elasticsearch + Logstash + Kibana
- **Structured Logging**: JSON format
- **Log Levels**: DEBUG (dev), INFO (staging), WARN/ERROR (prod)
- **Correlation IDs**: Tracing richieste attraverso microservizi

**Tracing**:
- **Zipkin / Jaeger**: Distributed tracing
- **OpenTelemetry**: Standard per instrumentazione

**Alerting**:
- **Prometheus Alertmanager**: Alert rules
- **PagerDuty / Opsgenie**: On-call rotation
- **Slack**: Notifiche non-critiche

---

## 7. Sicurezza

### 7.1 Security Best Practices

**OWASP Top 10 Mitigations**:

1. **Injection**: PreparedStatements, Parameterized Queries, ORM
2. **Broken Authentication**: JWT con scadenza, MFA (future), password hashing (BCrypt)
3. **Sensitive Data Exposure**: HTTPS, encryption at rest (database), masked PII in logs
4. **XML External Entities (XXE)**: Disable external entity processing
5. **Broken Access Control**: RBAC, method-level authorization
6. **Security Misconfiguration**: Hardened configs, security headers (CSP, X-Frame-Options)
7. **XSS**: Output encoding, CSP headers, Angular sanitization
8. **Insecure Deserialization**: Validation input, avoid untrusted deserialization
9. **Using Components with Known Vulnerabilities**: Dependabot, Snyk scans
10. **Insufficient Logging & Monitoring**: Audit logs, anomaly detection

### 7.2 Data Privacy (GDPR Compliance)

- **Consent Management**: Explicit consent per data processing
- **Right to Access**: API per export dati utente
- **Right to Erasure**: Soft delete + hard delete after retention period
- **Data Minimization**: Collect only necessary data
- **Pseudonymization**: User IDs invece di PII in analytics/ML

### 7.3 Secrets Management

- **Vault (HashiCorp)**: Centralized secrets management
- **Kubernetes Secrets**: Encrypted etcd
- **Environment Variables**: Never commit to Git
- **Rotation**: Periodic rotation database passwords, API keys

---

## 8. Scalabilità e Performance

### 8.1 Caching Strategy

**Multi-Level Caching**:

1. **Browser Cache**: Static assets (images, JS, CSS) - max-age 1 year
2. **CDN Cache**: CloudFlare / AWS CloudFront
3. **Application Cache (Redis)**:
   - Session data (TTL: 30 min)
   - Hot data (popular activities) (TTL: 5 min)
   - Recommendation results (TTL: 1 hour)
4. **Database Query Cache**: MySQL query cache (limitato)
5. **HTTP Cache**: ETag, Last-Modified headers

**Cache Invalidation**:
- **Time-based**: TTL expiration
- **Event-based**: Invalidate on update (publish/subscribe)
- **Cache-aside pattern**: Application checks cache, then DB

### 8.2 Database Scaling

**Vertical Scaling**: Upgrade CPU/RAM/Storage (limitato)

**Horizontal Scaling**:
- **Read Replicas**: Routing read queries a replicas
- **Sharding**: Partition data by region (future)
- **Connection Pooling**: Reduce connection overhead

**Query Optimization**:
- **N+1 Query Problem**: Eager loading, JOIN queries
- **Batch Operations**: Bulk insert/update
- **Pagination**: Evitare SELECT * su grandi tabelle

### 8.3 AI Service Scaling

**Model Serving**:
- **Model Caching**: Load model in memory (warm start)
- **Batch Prediction**: Aggregate requests (throughput optimization)
- **GPU Acceleration**: For deep learning models (TensorFlow Serving)
- **Model Compression**: Quantization, pruning (latency optimization)

**Horizontal Scaling**:
- **Load Balancer**: Distribute prediction requests
- **Auto-scaling**: Based on request queue length

---

## 9. Trade-offs e Decisioni Architetturali

### 9.1 Microservizi vs Monolite

**Scelta**: **Modulith iniziale → Microservizi graduali**

**Motivazione**:
- **Fase 1 (MVP)**: Monolite modulare (Spring Boot) per velocità sviluppo
- **Fase 2**: Estrai AI services come microservizi indipendenti (Python)
- **Fase 3**: Se necessario, estrai User Service, Booking Service, etc.

**Pro Modulith**:
- Deployment semplificato
- Testing più facile
- Meno overhead network
- Transazioni ACID native

**Pro Microservizi**:
- Scaling indipendente
- Technology diversity (Java + Python)
- Team autonomy
- Fault isolation

### 9.2 MySQL vs PostgreSQL

**Scelta**: **MySQL** (con opzione migration futura)

**Motivazione**:
- Familiarità team
- Performance read-heavy (turismo è query-intensive)
- Supporto JSON (da MySQL 5.7+)
- Spatial data types per geolocation

**PostgreSQL Vantaggi** (da considerare per futuro):
- JSONB indexing (migliore di MySQL JSON)
- Full-text search avanzato
- Window functions
- Extensibility (PostGIS, pgvector per embeddings)

### 9.3 REST vs GraphQL

**Scelta**: **REST** per MVP, **GraphQL opzionale** per frontend avanzato

**Motivazione**:
- REST: Standard, caching HTTP, semplice
- GraphQL: Riduce over-fetching, flessibilità frontend

### 9.4 Monorepo vs Multi-repo

**Scelta**: **Multi-repo**

**Motivazione**:
- `beyondseason-frontend` (Angular)
- `beyondseason-backend` (Spring Boot)
- `beyondseason-ai` (Python)
- Deployment indipendente
- CI/CD separato
- Access control granulare

---

## 10. Roadmap Tecnica

### Fase 1: MVP (0-6 mesi)
- ✅ Setup repository e structure
- ✅ Backend core (User, Activity, Booking API)
- ✅ Frontend base (Profilo, Catalogo, Prenotazioni)
- ✅ AI: Recommendation MVP (content-based)
- ✅ Database schema iniziale
- ✅ Auth JWT
- ✅ CI/CD base

### Fase 2: Enhanced (6-12 mesi)
- 🔧 AI: Hybrid recommender (collaborative + content)
- 🔧 Clustering turisti
- 🔧 Seasonal analysis base
- 🔧 Analytics dashboard operatori
- 🔧 Review system
- 🔧 Payment integration (Stripe)

### Fase 3: Advanced (12-24 mesi)
- 🚀 AI: Deep learning models (embeddings, LSTM)
- 🚀 Real-time notifications (WebSocket)
- 🚀 Mobile app (Flutter / React Native)
- 🚀 Advanced analytics (predictive, prescriptive)
- 🚀 API marketplace per terze parti
- 🚀 Internazionalizzazione (i18n)

---

## 11. Conclusioni

L'architettura BeyondSeason è progettata per bilanciare:

- **Velocità di sviluppo** (MVP rapido con stack moderno)
- **Scalabilità futura** (modulare, cloud-native)
- **Qualità tecnica** (best practices, clean architecture)
- **Focus sul valore** (AI al centro dell'esperienza utente)

Le scelte tecnologiche (Angular, Spring Boot, Python, MySQL) rappresentano un sweet spot tra:
- Maturità e stabilità
- Ecosistema ricco di librerie
- Talento disponibile sul mercato
- Performance e costi operativi

Il sistema è progettato per **evolvere incrementalmente**, evitando over-engineering iniziale ma mantenendo flessibilità per crescita futura.

---

**Data di redazione**: Dicembre 2025
**Versione**: 1.0
**Autore**: BeyondSeason Technical Team
