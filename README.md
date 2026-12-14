# QueryBridge JDBC

A lightweight, metadata-driven Java persistence library built on top of the standard Java Database Connectivity (JDBC) API.

QueryBridge provides a single generic repository for executing SQL statements, performing CRUD operations, and mapping database records to Java objects without Spring, Hibernate, JPA, or reflection-based mapping.

This is a mentoring project. The following architecture and interfaces define the intended behavior, not a finished implementation.

## Project Objectives

- Understand native JDBC, SQL execution and resource management.
- Apply OOP, interfaces, generics and dependency inversion.
- Implement explicit entity metadata and object mapping.
- Generate basic SQL statements from metadata.
- Provide a reusable generic repository with batch operations.
- Integrate the library into the existing Task Management System.

## Technology Stack

- Java 21
- Maven (JAR library)
- JDBC (`java.sql`)
- PostgreSQL and the PostgreSQL JDBC driver
- Docker and Docker Compose
- JUnit 5

No persistence framework is required. PostgreSQL is used for testing, while the library uses standard JDBC interfaces.

## Architecture

```mermaid
flowchart TD
    subgraph Consumer[Consumer Application - Task Manager]
        APP[Main / Application Service]
        USER[User / Task / Project]
        META[UserMetadataProvider / TaskMetadataProvider]
        USER --- META
    end

    subgraph Library[QueryBridge JDBC]
        DE[DatabaseEntity]
        DM[DatabaseMetadata]
        REPO[GenericRepository]
        IMPL[DefaultGenericRepository]
        REG[MetadataRegistry]
        SQL[SqlGenerator]
        EXEC[QueryExecutor]
        CONN[ConnectionProvider]

        IMPL -. implements .-> REPO
        IMPL --> REG
        IMPL --> SQL
        IMPL --> EXEC
        REG --> DM
        DM --> DE
        EXEC --> CONN
    end

    USER -. implements .-> DE
    META -. implements .-> DM
    APP -->|Registers providers| REG
    APP -->|CRUD operations| REPO
    EXEC --> JDBC[Native JDBC API]
    CONN --> JDBC
    JDBC --> PG[(PostgreSQL)]
```

The compile-time dependency goes in only one direction:

```mermaid
flowchart LR
    A[Task Manager] -->|Maven dependency| B[QueryBridge JDBC]
    B --> C[Java JDBC API]
```

QueryBridge must never import consumer classes such as `User`, `Task` or `UserMetadataProvider`. The consumer defines its own entities and metadata providers, registers them at startup and supplies the registry to the repository.

## Core Components

| Component | Responsibility |
| --- | --- |
| `DatabaseEntity` | Common entity contract with a `Long` identifier |
| `DatabaseMetadata` | Table information, column values and row mapping |
| `MetadataRegistry` | Registers and resolves metadata by entity class |
| `GenericRepository` | Defines the public CRUD and SELECT operations |
| `DefaultGenericRepository` | Coordinates metadata resolution, SQL generation and execution |
| `SqlGenerator` | Generates parameterized SQL statements |
| `QueryExecutor` | Executes SQL, binds parameters and processes results |
| `ConnectionProvider` | Provides JDBC connections |
| `DataAccessException` | Wraps database access errors |

## 1. DatabaseEntity

Every supported entity implements a simple interface:

```java
public interface DatabaseEntity {

    Long getId();
}
```

Example consumer-side entity:

```java
public class User implements DatabaseEntity {

    private Long id;
    private String name;
    private String email;

    // Constructors, getters and setters
}
```

For the first version, every entity has a single `Long` primary key named `id`. IDs are assigned by the consumer before insertion. Database-generated IDs and composite keys are postponed.

## 2. DatabaseMetadata

Every supported entity has a corresponding metadata provider.

```java
public interface DatabaseMetadata<T extends DatabaseEntity> {

    Class<T> entityType();

    String tableName();

    Map<String, Object> toColumnValues(T entity);

    T mapRow(ResultSet resultSet) throws SQLException;
}
```

Example consumer-side provider:

```java
public class UserMetadataProvider implements DatabaseMetadata<User> {

    // Implement table name, column values and ResultSet mapping
}
```

The provider must:

- Identify the Java entity class and corresponding database table.
- Return the entity's column names and values, including `id`.
- Convert the current `ResultSet` row into a Java object.

The key `id` must match `entity.getId()`. Use a consistent column order when generating SQL and binding values; for example, use the same ordered list of column names for both. All entities in a single batch must use the same set of mapped columns. Nullable values must be supported. The mapper must not advance or close the `ResultSet`.

Metadata is defined explicitly without annotations or reflection. Table and column names are supplied by trusted metadata, not arbitrary user input.

## 3. MetadataRegistry

The registry belongs to QueryBridge, but metadata implementations belong to the consumer application.

Suggested public API:

```java
public class MetadataRegistry {

    public void register(DatabaseMetadata<?> metadata) {
        // Register by metadata.entityType()
    }

    public <T extends DatabaseEntity> DatabaseMetadata<T> resolve(Class<T> type) {
        // Resolve registered metadata
    }
}
```

Use a collection such as `Map<Class<?>, DatabaseMetadata<?>>` internally. Reject duplicate registrations and unknown entity classes with clear errors. If an unchecked cast is required, isolate it in the registry and preserve the invariant that each key matches its provider's entity type.

### Consumer initialization

The consumer creates and registers providers manually before using the repository:

```java
var registry = new MetadataRegistry();
registry.register(new UserMetadataProvider());
registry.register(new TaskMetadataProvider());
registry.register(new ProjectMetadataProvider());

// queryExecutor is already configured with a ConnectionProvider
GenericRepository repository =
        new DefaultGenericRepository(registry, queryExecutor);
```

This is manual dependency injection. No component scanning, automatic discovery or dependency injection framework is needed.

## 4. GenericRepository

A single repository handles all registered entity classes. Separate repositories per entity are not required.

```java
public interface GenericRepository {

    <T extends DatabaseEntity>
    List<T> findAll(Class<T> type);

    <T extends DatabaseEntity>
    Optional<T> findById(Class<T> type, Long id);

    <T extends DatabaseEntity>
    List<T> select(Class<T> type, String sql, List<?> params);

    <T extends DatabaseEntity>
    void insert(Class<T> type, List<T> entities);

    <T extends DatabaseEntity>
    void update(Class<T> type, List<T> entities);

    <T extends DatabaseEntity>
    void delete(Class<T> type, List<Long> ids);
}
```

### Expected Usage

```java
List<User> users = repository.findAll(User.class);
Optional<User> user = repository.findById(User.class, 1L);

repository.insert(User.class, List.of(user1, user2));
repository.update(Task.class, List.of(task1, task2));
repository.delete(User.class, List.of(1L, 2L));
```

Custom SQL is passed directly to the repository:

```java
List<User> users = repository.select(
    User.class,
    "SELECT * FROM users WHERE name = ?",
    List.of("Alex")
);
```

- `findAll()` and `select()` return an empty list when nothing matches.
- `findById()` returns `Optional.empty()` when the ID does not exist.
- Custom SELECT statements must return the columns required by the metadata mapper.
- Empty mutation lists are no-ops; null or invalid IDs are rejected.
- Mutation operations return `void`; SQL errors are propagated rather than silently ignored.

## 5. SqlGenerator

Generate SQL for `findAll`, `findById`, `insert`, `update` and `delete` using the table name and column values supplied by metadata. Custom SELECT statements are executed as provided, not generated.

Example generated statements:

```sql
SELECT * FROM users;
SELECT * FROM users WHERE id = ?;
INSERT INTO users (id, name, email) VALUES (?, ?, ?);
UPDATE users SET name = ?, email = ? WHERE id = ?;
DELETE FROM users WHERE id = ?;
```

Requirements:

- Generate parameterized SQL and keep SQL generation separate from execution.
- Validate table and column identifiers from metadata (simple identifiers are sufficient).
- Include the assigned `id` in INSERT and exclude it from UPDATE assignments.
- Always use the primary key in generated UPDATE and DELETE conditions.
- Ensure generated placeholders and parameter order match.
- Never concatenate parameter values into SQL strings.

## 6. QueryExecutor

Use the standard JDBC API to execute SQL and return mapped results.

Responsibilities:

- Obtain a connection using `ConnectionProvider`.
- Create a `PreparedStatement` and bind positional parameters.
- Use `executeQuery()` for SELECT and `executeUpdate()` for individual mutations.
- Iterate through the `ResultSet` and map each row using `DatabaseMetadata`.
- Close connections, statements and result sets using try-with-resources.
- Handle SQL exceptions and preserve their original cause.

Start with individual executions. Once CRUD works, use `addBatch()` and `executeBatch()` for list-based mutations. Until transaction support is implemented, do not guarantee that a failed batch rolls back all previous changes.

### Query Execution Flow

```mermaid
sequenceDiagram
    participant App as Consumer Application
    participant Repo as GenericRepository
    participant Reg as MetadataRegistry
    participant Sql as SqlGenerator
    participant Exec as QueryExecutor
    participant Conn as ConnectionProvider
    participant DB as PostgreSQL
    participant Meta as Consumer Metadata Provider

    App->>Reg: register(UserMetadataProvider) at startup
    App->>Repo: findById(User.class, 1L)
    Repo->>Reg: resolve(User.class)
    Reg-->>Repo: DatabaseMetadata for User
    Repo->>Sql: Generate SELECT by ID
    Sql-->>Repo: SQL with placeholder
    Repo->>Exec: Execute SQL with ID and metadata
    Exec->>Conn: getConnection()
    Conn-->>Exec: Connection
    Exec->>DB: Execute prepared statement
    DB-->>Exec: ResultSet
    opt Row present
        Exec->>Meta: mapRow(resultSet)
        Meta-->>Exec: User object
    end
    Exec->>Exec: Close JDBC resources
    Exec-->>Repo: Mapped result
    Repo-->>App: Optional of User
```

## 7. ConnectionProvider

```java
public interface ConnectionProvider {

    Connection getConnection() throws SQLException;
}
```

The initial implementation uses `DriverManager`. The consumer provides the JDBC URL, username and password. Do not hardcode credentials or commit real passwords to Git.

Use Docker Compose to run PostgreSQL locally. The database driver is required at runtime, but connection management uses only standard JDBC interfaces.

## Error Handling

Introduce a simple `DataAccessException` for JDBC failures. Preserve the original `SQLException` as its cause. Report unknown metadata, invalid parameters and duplicate registrations clearly. The library must not swallow errors or leak JDBC resources.

## Project Structure

```text
querybridge-jdbc/
├── pom.xml
├── README.md
├── docker-compose.yml
├── .env.example
├── .gitignore
└── src/
    ├── main/java/dev/querybridge/jdbc/
    │   ├── entity/
    │   │   └── DatabaseEntity.java
    │   ├── metadata/
    │   │   ├── DatabaseMetadata.java
    │   │   └── MetadataRegistry.java
    │   ├── repository/
    │   │   ├── GenericRepository.java
    │   │   └── DefaultGenericRepository.java
    │   ├── query/
    │   │   ├── SqlGenerator.java
    │   │   └── QueryExecutor.java
    │   ├── connection/
    │   │   ├── ConnectionProvider.java
    │   │   └── DriverManagerConnectionProvider.java
    │   └── exception/
    │       └── DataAccessException.java
    └── test/
        ├── java/
        └── resources/schema.sql
```

The Task Manager remains a separate Maven project. Its production entities and metadata providers are never placed in the QueryBridge library. Small test-only entities and providers may be defined in the library's tests.

## Development Roadmap (2–3 weeks)

### Phase 1 — JDBC Fundamentals

- [ ] Configure PostgreSQL using Docker Compose.
- [ ] Connect using DriverManager and execute basic SQL manually.
- [ ] Implement ConnectionProvider and QueryExecutor.
- [ ] Learn PreparedStatement, ResultSet and try-with-resources.

### Phase 2 — Metadata and Repository

- [ ] Implement DatabaseEntity, DatabaseMetadata and MetadataRegistry.
- [ ] Create example metadata providers in the consumer application or tests.
- [ ] Implement SqlGenerator and the single GenericRepository.
- [ ] Implement findAll, findById and custom SELECT.
- [ ] Implement INSERT, UPDATE and DELETE for lists of entities or IDs.

### Phase 3 — Testing and Integration

- [ ] Add tests for metadata resolution and SQL generation.
- [ ] Test CRUD, parameter binding, empty lists and nullable columns on PostgreSQL.
- [ ] Add batch execution after basic CRUD is working.
- [ ] Build and install the Maven JAR locally.
- [ ] Integrate the library into Task Manager, starting with users.
- [ ] Review the implementation and document how to run it.

### Future Milestone — Transactions

Once the basic implementation is working, introduce transaction management. Operations within a transaction must share one connection, commit on success and roll back on failure. This is a separate milestone, not part of the initial acceptance criteria.

## Acceptance Criteria

- [ ] PostgreSQL starts with Docker Compose.
- [ ] The library builds as a Maven JAR.
- [ ] Consumer entities implement DatabaseEntity with Long IDs.
- [ ] Consumer metadata providers are registered manually at startup.
- [ ] QueryBridge has no compile-time dependency on the consumer application.
- [ ] One generic repository supports multiple entity types.
- [ ] All six repository operations work with PostgreSQL.
- [ ] SQL values are bound using PreparedStatement.
- [ ] Rows are mapped correctly, including nullable columns.
- [ ] JDBC resources are closed on success and failure.
- [ ] Unit and PostgreSQL integration tests pass.
- [ ] Task Manager uses QueryBridge for at least user persistence.

## Out of Scope for the Initial Version

- Named query registries and named SQL parameters.
- Spring, Hibernate, JPA and custom persistence annotations.
- Reflection and automatic metadata discovery.
- Automatic ID generation, composite keys and relationship mapping.
- Connection pooling, caching, complex query builders and asynchronous execution.
- Advanced transactions and database schema migrations.

The objective is a small, maintainable metadata-driven JDBC library, not a complete ORM framework.
