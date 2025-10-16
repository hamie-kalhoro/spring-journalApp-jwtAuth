# 🗂️ Spring Journal App with JWT Authentication

A secure, feature-rich journal management backend built with Spring Boot 3. This application demonstrates modern backend development practices including JWT-based authentication, role-based authorization, caching strategies, external API integration, and scheduled tasks.

## 🚀 Features

### Core Functionality
- **🔐 JWT Authentication** - Secure, stateless authentication with JSON Web Tokens
- **👤 Role-Based Authorization** - USER and ADMIN roles with Spring Security
- **📓 Journal CRUD Operations** - Create, read, update, and delete personal journal entries
- **🔒 User Management** - Complete user registration, login, profile update, and deletion

### Advanced Features
- **📧 Email Service** - Scheduled email notifications for users with sentiment analysis enabled
- **🌤️ Weather Integration** - Real-time weather data integration with external API
- **🎭 Sentiment Analysis** - Analyze journal entry sentiments (placeholder implementation)
- **💾 Redis Caching** - Performance optimization with Redis cache for weather data and app configuration
- **⏰ Scheduled Tasks** - Automated background jobs for email notifications and data processing
- **🔄 MongoDB Transactions** - ACID transaction support for data integrity
- **🐳 Docker Support** - Container-ready with Dockerfile for easy deployment

## 🏗️ Tech Stack

- **Framework**: Spring Boot 3.3.4
- **Language**: Java 21
- **Security**: Spring Security 6.3.3 + JWT (JJWT 0.12.6)
- **Database**: MongoDB with Spring Data MongoDB
- **Caching**: Redis with Spring Data Redis
- **Testing**: JUnit 5.11.1, Mockito, Spring Boot Test
- **Email**: Spring Boot Starter Mail
- **Build Tool**: Maven 3
- **Other**: Lombok, RestTemplate for API calls

## 🔐 Authentication Flow

1. **User Registration** (`POST /journal/public/sign-up`)
   - User creates account with username and password
   - Password is encrypted using BCrypt
   - User is saved to MongoDB

2. **User Login** (`POST /journal/public/log-in`)
   - User submits credentials
   - Spring Security validates credentials
   - JWT token is generated and returned
   - Token contains username and expiration time

3. **Accessing Protected Endpoints**
   - Client includes JWT in Authorization header: `Bearer <token>`
   - JwtFilter validates token on each request
   - SecurityContext is populated with user details
   - Request proceeds if token is valid and user has required role

## 🧭 API Endpoints

### Public Endpoints (No Authentication Required)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/journal/public/check` | Health check endpoint |
| POST | `/journal/public/sign-up` | Register new user |
| POST | `/journal/public/log-in` | Login and receive JWT token |

### User Endpoints (Authentication Required)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/journal/user` | Get greeting with weather info |
| PUT | `/journal/user` | Update user profile |
| DELETE | `/journal/user` | Delete user account |

### Journal Endpoints (Authentication Required)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/journal/journal` | Get all journal entries for logged-in user |
| POST | `/journal/journal` | Create new journal entry |
| GET | `/journal/journal/id/{entryId}` | Get specific journal entry by ID |
| PUT | `/journal/journal/id/{id}` | Update existing journal entry |
| DELETE | `/journal/journal/id/{id}` | Delete journal entry |

### Admin Endpoints (ADMIN Role Required)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/journal/admin/all-users` | Get all users |
| POST | `/journal/admin/create-admin-user` | Create new admin user |
| GET | `/journal/admin/clear-app-cache` | Clear application cache |

## 🛠️ Getting Started

### Prerequisites
- Java 21 or higher
- Maven 3.8+
- MongoDB Atlas account (or local MongoDB instance)
- Redis instance (optional, for caching)
- Docker (optional, for containerized deployment)

### Configuration

1. **Clone the repository**
   ```bash
   git clone https://github.com/hamie-kalhoro/spring-journalApp-jwtAuth.git
   cd spring-journalApp-jwtAuth
   ```

2. **Configure application.yml**
   
   Update `src/main/resources/application.yml` with your credentials:
   ```yaml
   spring:
     data:
       mongodb:
         uri: your_mongodb_connection_string
       redis:
         uri: your_redis_connection_string
     mail:
       host: smtp.gmail.com
       username: your_email@gmail.com
       password: your_app_password
   
   weather:
     api:
       key: your_weather_api_key
   ```

3. **Build and Run**
   ```bash
   # Build the project
   mvn clean install
   
   # Run the application
   mvn spring-boot:run
   ```

4. **Access the application**
   ```
   http://localhost:8080/journal
   ```

### 🐳 Docker Deployment

```bash
# Build Docker image
docker build -t spring-journal-app .

# Run container
docker run -p 8080:8080 spring-journal-app
```

## 📁 Project Structure

```
src/main/java/net/oceandepth/journalApp/
├── JournalApplication.java          # Main Spring Boot application
├── api/
│   └── response/                    # API response models
├── cache/
│   └── AppCache.java                # Application-level caching
├── config/
│   ├── SpringSecurity.java          # Security configuration
│   └── RedisConfig.java             # Redis configuration
├── constants/
│   └── PlaceHolders.java            # Application constants
├── controller/
│   ├── AdminController.java         # Admin endpoints
│   ├── JournalEntryController.java  # Journal CRUD endpoints
│   ├── PublicController.java        # Public auth endpoints
│   └── UserController.java          # User management endpoints
├── entity/
│   ├── JournalEntry.java            # Journal entry model
│   ├── User.java                    # User model
│   └── ConfigJournalAppEntity.java  # Configuration entity
├── filter/
│   └── JwtFilter.java               # JWT validation filter
├── repository/
│   ├── JournalEntryRepository.java  # Journal data access
│   ├── UserRepository.java          # User data access
│   ├── UserRepositoryImpl.java      # Custom user repository
│   └── ConfigJournalAppRepository.java
├── scheduler/
│   └── UserScheduler.java           # Scheduled background tasks
├── service/
│   ├── EmailService.java            # Email sending service
│   ├── JournalEntryService.java     # Journal business logic
│   ├── RedisService.java            # Redis operations
│   ├── SentimentAnalysisService.java # Sentiment analysis
│   ├── UserDetailsServiceImp.java   # Spring Security user details
│   ├── UserService.java             # User business logic
│   └── WeatherService.java          # Weather API integration
└── utils/
    └── JwtUtil.java                 # JWT token utilities
```

## 🧪 Testing

Run tests with Maven:
```bash
mvn test
```

The project includes unit tests for:
- Repository layer (UserRepositoryImplTests)
- Service layer (EmailServiceTests, SentimentAnalysisServiceTests)
- Application context loading (JournalAppApplicationTests)

## 🔑 Key Design Patterns & Principles

- **MVC Architecture** - Clear separation of controllers, services, and repositories
- **Dependency Injection** - Constructor-based injection with Spring
- **JWT Stateless Authentication** - No server-side session management
- **Filter Chain Pattern** - JWT validation before security filter
- **Repository Pattern** - Data access abstraction with Spring Data
- **Builder Pattern** - Used in entity classes with Lombok
- **Scheduled Tasks** - Background jobs with @Scheduled annotation
- **Caching Strategy** - Multi-level caching with Redis and in-memory cache
- **Transaction Management** - MongoDB transactions for data consistency

## 🔒 Security Features

- **Password Encryption** - BCrypt hashing for user passwords
- **JWT Token Validation** - Signature verification and expiration check
- **Role-Based Access Control** - Method-level security with Spring Security
- **CSRF Protection** - Disabled for stateless API (JWT-based)
- **Authentication Manager** - Centralized authentication handling

## 📊 Features in Detail

### Caching Strategy
- **AppCache**: In-memory cache for API URLs and configuration
- **Redis Cache**: Distributed cache for weather data (5-minute TTL)
- **Cache Initialization**: Loads configuration from MongoDB on startup

### Email Notifications
- Scheduled task runs periodically to send emails
- Sends sentiment analysis reports to users with feature enabled
- Configurable SMTP settings

### Weather Integration
- Fetches real-time weather data from external API
- Caches results in Redis to reduce API calls
- Personalized greetings with weather information

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## 📜 License

This project is licensed under the MIT License - feel free to use, modify, and distribute this code.

## 👨‍💻 Author

**Hamid Kalhoro**
- GitHub: [@hamie-kalhoro](https://github.com/hamie-kalhoro)

---

⭐ If you find this project helpful, please consider giving it a star!
