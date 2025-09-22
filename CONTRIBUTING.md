# Contributing to Streem Backend Platform

We welcome contributions to the Streem Backend Platform! This document provides guidelines for contributing to the project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Contribution Workflow](#contribution-workflow)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Database Changes](#database-changes)
- [API Documentation](#api-documentation)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)

## Code of Conduct

This project adheres to a code of conduct that ensures a welcoming environment for all contributors. By participating, you are expected to uphold this code.

### Our Standards

- Use welcoming and inclusive language
- Be respectful of differing viewpoints and experiences
- Gracefully accept constructive criticism
- Focus on what is best for the community
- Show empathy towards other community members

## Getting Started

### Prerequisites

Before contributing, ensure you have:

- **Java 17+** (OpenJDK recommended)
- **PostgreSQL 11+** with database `dwi` 
- **MongoDB 5.0+** with replica set configured
- **Gradle 7.0+** (or use included wrapper)
- **Git** for version control
- **IDE** (IntelliJ IDEA, VS Code, or Eclipse)

### Repository Structure

```
streem-backend-platform/
├── backend/                 # Main application module
│   ├── src/main/java/      # Application source code
│   ├── src/main/resources/ # Configuration files
│   ├── src/test/java/      # Test source code
│   └── build.gradle        # Module dependencies
├── config/                 # Configuration files
│   ├── checkstyle.xml      # Code style rules
│   └── mongo/              # MongoDB configuration
├── docs/                   # Documentation
│   ├── data-model-layer.md # Entity documentation
│   └── data-access-layer/  # Repository documentation
├── gradle/                 # Gradle wrapper files
├── observability-stack/    # Monitoring configuration
└── newrelic/              # APM configuration
```

## Development Setup

### 1. Fork and Clone

```bash
# Fork the repository on GitHub
# Clone your fork
git clone https://github.com/YOUR_USERNAME/streem-backend-platform.git
cd streem-backend-platform

# Add upstream remote
git remote add upstream https://github.com/leucinetech/streem-backend-platform.git
```

### 2. Database Setup

```bash
# PostgreSQL
createdb dwi
createuser dwi_user --pwprompt

# MongoDB (with replica set)
mongod --replSet rs0 --dbpath /data/db
mongo --eval "rs.initiate()"
```

### 3. Configuration

Copy and configure environment settings:

```bash
cp backend/src/main/resources/application.properties.example backend/src/main/resources/application-local.properties
```

Update with your database credentials:

```properties
# PostgreSQL Configuration
datasource.host=localhost
datasource.port=5432
datasource.database=dwi
datasource.username=dwi_user
datasource.password=your_password

# MongoDB Configuration
mongodb.host=localhost
mongodb.port=27017
mongodb.database=ontology
mongodb.replica-set=rs0
```

### 4. Build and Run

```bash
# Build the application
cd backend && ./gradlew clean build

# Run database migrations
./gradlew update

# Start the application
./gradlew bootRun

# Verify: http://localhost:8080/actuator/health
```

## Contribution Workflow

### 1. Create a Feature Branch

```bash
# Sync with upstream
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/your-feature-name
```

### 2. Make Changes

- Follow the [coding standards](#coding-standards)
- Write comprehensive tests
- Update documentation as needed
- Ensure all tests pass

### 3. Commit Changes

```bash
# Stage changes
git add .

# Commit with descriptive message
git commit -m "feat: Add job execution validation

- Implement parameter validation for job execution
- Add business rule checking for required parameters
- Include comprehensive test coverage
- Update API documentation

Fixes #123"
```

### 4. Push and Create Pull Request

```bash
# Push to your fork
git push origin feature/your-feature-name

# Create pull request on GitHub
```

## Coding Standards

### Java Code Style

We follow the **Google Java Style Guide** with some modifications:

#### Package Structure

```java
com.leucine.streem
├── api/                    # REST controllers
├── domain/                 # Business entities
├── service/                # Business logic
├── repository/             # Data access layer
├── dto/                    # Data transfer objects
├── config/                 # Configuration classes
├── exception/              # Custom exceptions
└── util/                   # Utility classes
```

#### Naming Conventions

```java
// Classes: PascalCase
public class JobExecutionService { }

// Methods and variables: camelCase
public void executeJob(String jobId) { }
private boolean isValidParameter;

// Constants: UPPER_SNAKE_CASE
public static final String DEFAULT_STATUS = "NOT_STARTED";

// Packages: lowercase
package com.leucine.streem.service;
```

#### Code Formatting

```java
// Class structure
public class JobService {
    
    // Static fields
    private static final Logger LOGGER = LoggerFactory.getLogger(JobService.class);
    
    // Instance fields
    private final JobRepository jobRepository;
    private final TaskService taskService;
    
    // Constructor
    public JobService(JobRepository jobRepository, TaskService taskService) {
        this.jobRepository = jobRepository;
        this.taskService = taskService;
    }
    
    // Public methods
    @Transactional
    public Job createJob(CreateJobRequest request) {
        // Implementation
    }
    
    // Private methods
    private void validateJobRequest(CreateJobRequest request) {
        // Implementation
    }
}
```

#### Exception Handling

```java
// Use specific exception types
@Service
public class JobService {
    
    public Job getJob(String jobId) {
        return jobRepository.findById(jobId)
            .orElseThrow(() -> new JobNotFoundException("Job not found: " + jobId));
    }
    
    @Transactional
    public Job executeJob(String jobId) {
        try {
            Job job = getJob(jobId);
            validateJobExecution(job);
            return processJobExecution(job);
        } catch (BusinessException e) {
            LOGGER.error("Business error executing job {}: {}", jobId, e.getMessage());
            throw e;
        } catch (Exception e) {
            LOGGER.error("Unexpected error executing job {}", jobId, e);
            throw new JobExecutionException("Failed to execute job", e);
        }
    }
}
```

### Database Conventions

#### Entity Design

```java
@Entity
@Table(name = "jobs")
public class Job {
    
    @Id
    @Column(name = "id", nullable = false)
    private String id;
    
    @Column(name = "checklist_id", nullable = false)
    private String checklistId;
    
    @Enumerated(EnumType.STRING)
    @Column(name = "state", nullable = false)
    private JobState state;
    
    @CreationTimestamp
    @Column(name = "created_at", nullable = false)
    private LocalDateTime createdAt;
    
    @UpdateTimestamp
    @Column(name = "modified_at", nullable = false)
    private LocalDateTime modifiedAt;
    
    // Getters and setters
}
```

#### Database Naming

- **Tables**: snake_case (e.g., `job_parameters`, `checklist_stages`)
- **Columns**: snake_case (e.g., `created_at`, `facility_id`)
- **Indexes**: `idx_table_column` (e.g., `idx_jobs_facility_id`)
- **Foreign Keys**: `fk_table_column` (e.g., `fk_jobs_checklist_id`)

### API Design

#### REST Controller Structure

```java
@RestController
@RequestMapping("/api/v1/jobs")
@Validated
public class JobController {
    
    private final JobService jobService;
    
    @GetMapping
    public ResponseEntity<Page<JobDto>> getJobs(
            @RequestParam(required = false) String facilityId,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        
        Page<JobDto> jobs = jobService.getJobs(facilityId, PageRequest.of(page, size));
        return ResponseEntity.ok(jobs);
    }
    
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public JobDto createJob(@Valid @RequestBody CreateJobRequest request) {
        return jobService.createJob(request);
    }
    
    @GetMapping("/{jobId}")
    public ResponseEntity<JobDto> getJob(@PathVariable String jobId) {
        JobDto job = jobService.getJob(jobId);
        return ResponseEntity.ok(job);
    }
}
```

#### DTO Patterns

```java
// Request DTOs
@JsonDeserialize(builder = CreateJobRequest.Builder.class)
public class CreateJobRequest {
    
    @NotBlank(message = "Checklist ID is required")
    private final String checklistId;
    
    @NotBlank(message = "Facility ID is required")
    private final String facilityId;
    
    // Builder pattern
    public static class Builder {
        // Implementation
    }
}

// Response DTOs
public class JobDto {
    
    private String id;
    private String checklistId;
    private JobState state;
    private LocalDateTime createdAt;
    
    // Factory method
    public static JobDto from(Job job) {
        return new JobDto(
            job.getId(),
            job.getChecklistId(),
            job.getState(),
            job.getCreatedAt()
        );
    }
}
```

## Testing Guidelines

### Test Structure

```
src/test/java/
├── unit/                   # Unit tests
│   ├── service/           # Service layer tests
│   ├── repository/        # Repository tests
│   └── util/              # Utility tests
├── integration/           # Integration tests
│   ├── api/              # API integration tests
│   └── database/         # Database integration tests
└── testcontainers/       # Container-based tests
```

### Unit Testing

```java
@ExtendWith(MockitoExtension.class)
class JobServiceTest {
    
    @Mock
    private JobRepository jobRepository;
    
    @Mock
    private TaskService taskService;
    
    @InjectMocks
    private JobService jobService;
    
    @Test
    @DisplayName("Should create job successfully with valid request")
    void shouldCreateJobSuccessfully() {
        // Given
        CreateJobRequest request = CreateJobRequest.builder()
            .checklistId("checklist-1")
            .facilityId("facility-1")
            .build();
        
        Job savedJob = Job.builder()
            .id("job-1")
            .checklistId("checklist-1")
            .state(JobState.NOT_STARTED)
            .build();
        
        when(jobRepository.save(any(Job.class))).thenReturn(savedJob);
        
        // When
        JobDto result = jobService.createJob(request);
        
        // Then
        assertThat(result.getId()).isEqualTo("job-1");
        assertThat(result.getState()).isEqualTo(JobState.NOT_STARTED);
        verify(jobRepository).save(any(Job.class));
    }
    
    @Test
    @DisplayName("Should throw exception when job not found")
    void shouldThrowExceptionWhenJobNotFound() {
        // Given
        String jobId = "non-existent-job";
        when(jobRepository.findById(jobId)).thenReturn(Optional.empty());
        
        // When & Then
        assertThatThrownBy(() -> jobService.getJob(jobId))
            .isInstanceOf(JobNotFoundException.class)
            .hasMessage("Job not found: " + jobId);
    }
}
```

### Integration Testing

```java
@SpringBootTest
@TestPropertySource(properties = {
    "spring.datasource.url=jdbc:h2:mem:testdb",
    "spring.jpa.hibernate.ddl-auto=create-drop"
})
@Transactional
class JobServiceIntegrationTest {
    
    @Autowired
    private JobService jobService;
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Test
    void shouldCreateAndRetrieveJob() {
        // Given
        CreateJobRequest request = CreateJobRequest.builder()
            .checklistId("checklist-1")
            .facilityId("facility-1")
            .build();
        
        // When
        JobDto createdJob = jobService.createJob(request);
        JobDto retrievedJob = jobService.getJob(createdJob.getId());
        
        // Then
        assertThat(retrievedJob.getId()).isEqualTo(createdJob.getId());
        assertThat(retrievedJob.getChecklistId()).isEqualTo("checklist-1");
    }
}
```

### API Testing

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@TestMethodOrder(OrderAnnotation.class)
class JobControllerIntegrationTest {
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    @Order(1)
    void shouldCreateJob() {
        // Given
        CreateJobRequest request = CreateJobRequest.builder()
            .checklistId("checklist-1")
            .facilityId("facility-1")
            .build();
        
        // When
        ResponseEntity<JobDto> response = restTemplate.postForEntity(
            "/api/v1/jobs", request, JobDto.class);
        
        // Then
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody().getChecklistId()).isEqualTo("checklist-1");
    }
}
```

### Test Data Management

```java
// Test data builders
public class JobTestDataBuilder {
    
    private String id = "test-job-1";
    private String checklistId = "test-checklist-1";
    private JobState state = JobState.NOT_STARTED;
    
    public static JobTestDataBuilder aJob() {
        return new JobTestDataBuilder();
    }
    
    public JobTestDataBuilder withId(String id) {
        this.id = id;
        return this;
    }
    
    public JobTestDataBuilder inProgress() {
        this.state = JobState.IN_PROGRESS;
        return this;
    }
    
    public Job build() {
        return Job.builder()
            .id(id)
            .checklistId(checklistId)
            .state(state)
            .build();
    }
}

// Usage in tests
@Test
void shouldProcessJobInProgress() {
    // Given
    Job job = aJob().inProgress().build();
    
    // Test implementation
}
```

## Database Changes

### Liquibase Migrations

#### Creating Migrations

```bash
# Generate changelog for new entities
./gradlew diffChangeLog

# Create manual migration
./gradlew generateChangelog
```

#### Migration File Structure

```sql
-- changeset author:ticket-number
-- comment: Brief description of the change

CREATE TABLE job_parameters (
    id VARCHAR(255) NOT NULL,
    job_id VARCHAR(255) NOT NULL,
    parameter_id VARCHAR(255) NOT NULL,
    value JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    modified_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT pk_job_parameters PRIMARY KEY (id),
    CONSTRAINT fk_job_parameters_job_id FOREIGN KEY (job_id) REFERENCES jobs(id),
    CONSTRAINT fk_job_parameters_parameter_id FOREIGN KEY (parameter_id) REFERENCES parameters(id)
);

-- Create indexes
CREATE INDEX idx_job_parameters_job_id ON job_parameters(job_id);
CREATE INDEX idx_job_parameters_parameter_id ON job_parameters(parameter_id);
CREATE INDEX idx_job_parameters_value ON job_parameters USING gin(value);

-- rollback: DROP TABLE job_parameters;
```

#### Migration Best Practices

- **Backward Compatibility**: Ensure migrations don't break existing functionality
- **Rollback Scripts**: Always provide rollback instructions
- **Performance**: Consider impact on large tables
- **Testing**: Test migrations on copy of production data

### Schema Documentation

When adding new entities or modifying existing ones:

1. **Update Entity Documentation**: Add to `docs/data-model-layer.md`
2. **Repository Documentation**: Create detailed analysis in `docs/data-access-layer/repositories/`
3. **API Documentation**: Update OpenAPI specifications

## API Documentation

### OpenAPI Specifications

#### Controller Documentation

```java
@RestController
@RequestMapping("/api/v1/jobs")
@Tag(name = "Jobs", description = "Job execution and management operations")
public class JobController {
    
    @Operation(
        summary = "Create a new job",
        description = "Creates a new job instance from a checklist template",
        responses = {
            @ApiResponse(
                responseCode = "201",
                description = "Job created successfully",
                content = @Content(schema = @Schema(implementation = JobDto.class))
            ),
            @ApiResponse(
                responseCode = "400",
                description = "Invalid request parameters",
                content = @Content(schema = @Schema(implementation = ErrorResponse.class))
            )
        }
    )
    @PostMapping
    public ResponseEntity<JobDto> createJob(
            @Valid @RequestBody 
            @io.swagger.v3.oas.annotations.parameters.RequestBody(
                description = "Job creation request",
                required = true
            ) CreateJobRequest request) {
        
        return ResponseEntity.status(HttpStatus.CREATED)
            .body(jobService.createJob(request));
    }
}
```

#### DTO Documentation

```java
@Schema(description = "Job creation request")
public class CreateJobRequest {
    
    @Schema(
        description = "ID of the checklist template to create job from",
        example = "checklist-123",
        required = true
    )
    @NotBlank(message = "Checklist ID is required")
    private String checklistId;
    
    @Schema(
        description = "ID of the facility where job will be executed",
        example = "facility-456",
        required = true
    )
    @NotBlank(message = "Facility ID is required")
    private String facilityId;
    
    @Schema(
        description = "Optional job parameters and metadata",
        example = "{\"priority\": \"HIGH\", \"department\": \"Production\"}"
    )
    private Map<String, Object> metadata;
}
```

### API Documentation Updates

When modifying APIs:

1. **Update OpenAPI Annotations**: Keep documentation in sync with code
2. **Example Responses**: Provide realistic example data
3. **Error Codes**: Document all possible error responses
4. **Versioning**: Follow API versioning strategy

## Pull Request Process

### Before Submitting

- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] All tests pass locally
- [ ] Database migrations tested
- [ ] API documentation updated
- [ ] Breaking changes documented

### Pull Request Template

```markdown
## Description

Brief description of the changes and their purpose.

## Type of Change

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

## Testing

- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] API tests added/updated
- [ ] Manual testing completed

## Database Changes

- [ ] Liquibase migrations included
- [ ] Rollback tested
- [ ] Performance impact assessed

## Documentation

- [ ] README updated
- [ ] API documentation updated
- [ ] Entity documentation updated (if applicable)
- [ ] Repository documentation updated (if applicable)

## Checklist

- [ ] Code follows the style guidelines
- [ ] Self-review completed
- [ ] Code is commented where necessary
- [ ] Tests added for new functionality
- [ ] All tests pass
- [ ] No new compiler warnings
- [ ] Documentation updated
```

### Review Process

1. **Automated Checks**: CI pipeline must pass
2. **Code Review**: At least one review from team member
3. **Database Review**: DBA review for schema changes
4. **Security Review**: Security review for sensitive changes
5. **Performance Review**: Performance review for critical paths

## Issue Reporting

### Bug Reports

When reporting bugs, include:

```markdown
## Bug Description

Clear description of the bug and expected behavior.

## Steps to Reproduce

1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

## Expected Behavior

Description of what you expected to happen.

## Actual Behavior

Description of what actually happened.

## Environment

- **OS**: [e.g. Windows 10, Ubuntu 20.04]
- **Java Version**: [e.g. Java 17.0.1]
- **Application Version**: [e.g. 4.9.11]
- **Database**: [e.g. PostgreSQL 13.2]

## Additional Context

Any additional information, configuration, or logs.

## Logs

```
Include relevant log output here
```

### Feature Requests

When requesting features:

```markdown
## Feature Description

Clear description of the proposed feature.

## Use Case

Description of the use case or problem this feature would solve.

## Proposed Solution

Description of your proposed solution (if you have one).

## Alternative Solutions

Description of alternative solutions you've considered.

## Additional Context

Any additional context or examples.
```

## Development Tools

### Recommended IDE Settings

#### IntelliJ IDEA

```xml
<!-- Code Style: Google Java Style -->
<!-- Imports: Optimize on save -->
<!-- Checkstyle: Enable with config/checkstyle.xml -->
```

#### VS Code

```json
{
  "java.format.settings.url": "https://raw.githubusercontent.com/google/styleguide/gh-pages/eclipse-java-google-style.xml",
  "java.checkstyle.configuration": "./config/checkstyle.xml"
}
```

### Git Hooks

```bash
# Install pre-commit hooks
cp scripts/pre-commit .git/hooks/
chmod +x .git/hooks/pre-commit
```

## Resources

### Documentation

- **[Spring Boot Documentation](https://spring.io/projects/spring-boot)**
- **[Spring Data JPA](https://spring.io/projects/spring-data-jpa)**
- **[Liquibase Documentation](https://docs.liquibase.com/)**
- **[Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)**

### Tools

- **[Gradle](https://gradle.org/)** - Build automation
- **[Checkstyle](https://checkstyle.sourceforge.io/)** - Code quality
- **[JaCoCo](https://www.jacoco.org/)** - Code coverage
- **[Testcontainers](https://www.testcontainers.org/)** - Integration testing

## Questions?

If you have questions about contributing, please:

1. Check existing documentation
2. Search existing issues
3. Create a new issue with your question
4. Contact the development team

Thank you for contributing to Streem Backend Platform!