Here's your complete README.md file with your details:

**README.md**
```markdown
# 🚀 Smart Job Portal

A complete full-stack job portal application built with Spring Boot (backend) and HTML/CSS/JavaScript (frontend). This platform connects recruiters and job seekers with features like job posting, applications, resume upload, and saved jobs.

## 👨‍💻 Developer Information

- **Name:** Kathirselvam
- **GitHub:** [kathirselvamv](https://github.com/kathirselvamv)
- **Email:** kathirselvamv82@gmail.com
- **Project:** Smart Job Portal
- **Technologies:** Java, Spring Boot, MySQL, HTML, CSS, JavaScript

## 📋 Project Overview

This job portal application allows:
- **Recruiters** to post jobs, manage listings, and review applications
- **Candidates** to browse jobs, apply with resumes, and save interesting positions

## ✨ Features

### Authentication & Authorization
- ✅ User registration with role selection (CANDIDATE/RECRUITER)
- ✅ JWT-based authentication
- ✅ Password encryption using BCrypt
- ✅ Session management with token storage

### For Recruiters
- ✅ Create, update, and delete job postings
- ✅ View all jobs they've posted
- ✅ View applications received for their jobs
- ✅ Update application status (PENDING, REVIEWED, SHORTLISTED, REJECTED)

### For Candidates
- ✅ Browse all available jobs
- ✅ Search jobs by keyword
- ✅ Apply for jobs with resume upload (PDF/DOC/DOCX only)
- ✅ View application history and status
- ✅ Save jobs for later viewing
- ✅ Remove saved jobs

### Technical Features
- ✅ RESTful API design
- ✅ Global exception handling
- ✅ Input validation
- ✅ File upload handling
- ✅ Unique constraints to prevent duplicate applications
- ✅ Role-based access control
- ✅ CORS configuration

## 🛠️ Tech Stack

### Backend
- **Java 11** - Core programming language
- **Spring Boot 2.7.14** - Application framework
- **Spring Security** - Authentication and authorization
- **JWT (JSON Web Tokens)** - Token-based authentication
- **Spring Data JPA** - Database operations
- **MySQL 8.0** - Relational database
- **Hibernate** - ORM framework
- **Maven** - Build tool and dependency management

### Frontend
- **HTML5** - Structure
- **CSS3** - Styling with modern gradients and animations
- **Vanilla JavaScript** - Client-side logic and API calls
- **Fetch API** - HTTP requests to backend

## 📁 Project Structure

```
job-portal-backend/
├── src/main/java/com/jobportal/
│   ├── config/              # Configuration classes (CORS, Web)
│   ├── controller/           # REST controllers
│   │   ├── AuthController.java
│   │   ├── JobController.java
│   │   ├── ApplicationController.java
│   │   └── SavedJobController.java
│   ├── dto/                  # Data Transfer Objects
│   │   ├── RegisterRequest.java
│   │   ├── LoginRequest.java
│   │   ├── AuthResponse.java
│   │   ├── JobRequest.java
│   │   ├── JobResponse.java
│   │   └── ApplicationResponse.java
│   ├── entity/               # JPA entities
│   │   ├── User.java
│   │   ├── Job.java
│   │   ├── Application.java
│   │   └── SavedJob.java
│   ├── exception/            # Global exception handling
│   │   └── GlobalExceptionHandler.java
│   ├── repository/            # JPA repositories
│   │   ├── UserRepository.java
│   │   ├── JobRepository.java
│   │   ├── ApplicationRepository.java
│   │   └── SavedJobRepository.java
│   ├── security/              # JWT & Spring Security
│   │   ├── WebSecurityConfig.java
│   │   ├── AuthTokenFilter.java
│   │   ├── AuthEntryPointJwt.java
│   │   ├── JwtUtils.java
│   │   ├── UserDetailsImpl.java
│   │   └── UserDetailsServiceImpl.java
│   └── service/               # Business logic
│       ├── AuthService.java
│       ├── JobService.java
│       ├── ApplicationService.java
│       ├── SavedJobService.java
│       └── FileStorageService.java
├── src/main/resources/
│   ├── static/                # Frontend files
│   │   └── index.html         # Main application UI
│   └── application.properties # Configuration
├── uploads/                    # Resume files directory (created at runtime)
├── pom.xml                     # Maven dependencies
└── README.md                   # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- **Java 11** or higher
- **MySQL 8.0** or higher
- **Maven** 3.6+
- **Git** (optional, for cloning)
- **Postman** (optional, for API testing)

### Installation Steps

#### 1. Clone the repository
```bash
git clone https://github.com/kathirselvamv/job-portal-backend.git
cd job-portal-backend
```

#### 2. Create MySQL database
Open MySQL and run:
```sql
CREATE DATABASE job_portal_db;
```

#### 3. Configure database connection

Edit `src/main/resources/application.properties`:
```properties
# Update with your MySQL password
spring.datasource.password=your_mysql_password

# JWT secret (you can change this)
jwt.secret=KathirselvamJobPortalSecretKey2024
```

#### 4. Build the project
```bash
mvn clean install
```

#### 5. Run the application
```bash
mvn spring-boot:run
```

The application will start at `http://localhost:8080`

#### 6. Access the application
Open your browser and navigate to:
```
http://localhost:8080
```

## 📡 API Endpoints

### Authentication Endpoints

| Method | URL | Description | Access |
|--------|-----|-------------|--------|
| POST | `/api/auth/register` | Register new user | Public |
| POST | `/api/auth/login` | Login and get JWT token | Public |

### Job Endpoints

| Method | URL | Description | Access |
|--------|-----|-------------|--------|
| POST | `/api/jobs` | Create new job | RECRUITER |
| PUT | `/api/jobs/{id}` | Update job | RECRUITER |
| DELETE | `/api/jobs/{id}` | Delete job | RECRUITER |
| GET | `/api/jobs` | Get all jobs | Authenticated |
| GET | `/api/jobs/my` | Get recruiter's jobs | RECRUITER |
| GET | `/api/jobs/search?keyword=` | Search jobs | Authenticated |
| GET | `/api/jobs/{id}` | Get job by ID | Authenticated |

### Application Endpoints

| Method | URL | Description | Access |
|--------|-----|-------------|--------|
| POST | `/api/applications/apply/{jobId}` | Apply to job | CANDIDATE |
| GET | `/api/applications/my` | Get candidate's applications | CANDIDATE |
| GET | `/api/applications/job/{jobId}` | Get job applications | RECRUITER |
| PUT | `/api/applications/{id}/status` | Update status | RECRUITER |

### Saved Jobs Endpoints

| Method | URL | Description | Access |
|--------|-----|-------------|--------|
| POST | `/api/saved/{jobId}` | Save job | CANDIDATE |
| DELETE | `/api/saved/{jobId}` | Unsave job | CANDIDATE |
| GET | `/api/saved` | Get saved jobs | CANDIDATE |

## 💻 Usage Guide

### As a Candidate

1. **Register** as a Candidate
2. **Login** with your credentials
3. **Browse Jobs** - View all available positions
4. **Apply** - Upload your resume (PDF/DOC) and apply
5. **Track Applications** - Monitor your application status
6. **Save Jobs** - Bookmark interesting jobs for later

### As a Recruiter

1. **Register** as a Recruiter
2. **Login** to access recruiter dashboard
3. **Post Jobs** - Create new job listings
4. **Manage Jobs** - Update or delete your postings
5. **Review Applications** - View candidates who applied
6. **Update Status** - Change application status (Pending/Reviewed/Shortlisted/Rejected)

## 🔒 Security Features

- Passwords are hashed using BCrypt
- JWT tokens for stateless authentication
- Role-based endpoint access
- CORS properly configured
- Input validation on all endpoints
- SQL injection protection via JPA

## 🧪 Testing with Postman

1. **Register a user**
   ```
   POST http://localhost:8080/api/auth/register
   Body: {
     "name": "John Doe",
     "email": "john@example.com",
     "password": "password123",
     "role": "CANDIDATE"
   }
   ```

2. **Login**
   ```
   POST http://localhost:8080/api/auth/login
   Body: {
     "email": "john@example.com",
     "password": "password123"
   }
   ```

3. **Use the token**
   - Copy the token from response
   - Add to headers: `Authorization: Bearer <your-token>`

## ⚠️ Common Issues & Solutions

### Database Connection Failed
- Check if MySQL is running
- Verify password in application.properties
- Ensure database `job_portal_db` exists

### File Upload Fails
- Check uploads directory permissions
- Ensure file size < 5MB
- Use only PDF, DOC, or DOCX files

### 401 Unauthorized
- Include valid JWT token in headers
- Token might be expired (login again)
- Check role permissions for endpoint

### CORS Errors
- Ensure backend is running on port 8080
- Frontend should be accessed via same origin

## 🚀 Deployment

### Build for Production
```bash
mvn clean package
```
This creates `target/job-portal-backend-1.0.0.jar`

### Run JAR file
```bash
java -jar target/job-portal-backend-1.0.0.jar
```

### Environment Variables (for production)
```properties
# Use environment variables for sensitive data
spring.datasource.password=${DB_PASSWORD}
jwt.secret=${JWT_SECRET}
```

## 📊 Database Schema

### Users Table
- `id` (Primary Key)
- `name`
- `email` (Unique)
- `password`
- `role` (CANDIDATE/RECRUITER)
- `created_at`

### Jobs Table
- `id` (Primary Key)
- `title`
- `description`
- `location`
- `salary`
- `recruiter_id` (Foreign Key to users)
- `created_at`

### Applications Table
- `id` (Primary Key)
- `candidate_id` (Foreign Key to users)
- `job_id` (Foreign Key to jobs)
- `resume_url`
- `status`
- `applied_at`
- Unique constraint: one candidate per job

### Saved Jobs Table
- `id` (Primary Key)
- `candidate_id` (Foreign Key to users)
- `job_id` (Foreign Key to jobs)
- `saved_at`
- Unique constraint: one save per job per candidate

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is created for educational purposes as part of portfolio development.

## 📧 Contact

**Kathirselvam**
- GitHub: [@kathirselvamv](https://github.com/kathirselvamv)
- Email: kathirselvamv82@gmail.com

Project Link: [https://github.com/kathirselvamv/job-portal-backend](https://github.com/kathirselvamv/job-portal-backend)

## 🙏 Acknowledgments

- Spring Boot Documentation
- MySQL Documentation
- JWT Documentation

---

## ⭐ Show your support

If you found this project helpful, please give it a ⭐ on GitHub!

---

**Built with ❤️ by Kathirselvam**
```

This README is now complete with:
- ✅ Your name (Kathirselvam)
- ✅ Your GitHub username (kathirselvamv)
- ✅ Your email (kathirselvamv82@gmail.com)
- ✅ Complete project documentation
- ✅ API endpoints
- ✅ Setup instructions
- ✅ Troubleshooting guide
- ✅ Database schema

You can now add this to your GitHub repository to showcase your project professionally!
