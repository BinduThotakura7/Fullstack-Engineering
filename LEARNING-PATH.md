# 04-fullstack-engineering — ordered learning path

Open each numbered topic folder and its README. Check off the concepts in sequence. Add actual code and tests only when practicing. ResolveAI development runs alongside study.

## 05-databases/

### [01-relational-fundamentals/](05-databases/01-relational-fundamentals/README.md)

- [ ] 01. Tables and rows
- [ ] 02. Relationships
- [ ] 03. Relational algebra basics
- [ ] 04. SQL dialects

### [02-select-where-order-by/](05-databases/02-select-where-order-by/README.md)

- [ ] 01. SELECT projection
- [ ] 02. WHERE predicates
- [ ] 03. ORDER BY
- [ ] 04. LIMIT OFFSET

### [03-insert-update-delete/](05-databases/03-insert-update-delete/README.md)

- [ ] 01. INSERT
- [ ] 02. UPDATE
- [ ] 03. DELETE
- [ ] 04. RETURNING
- [ ] 05. Safe transaction use

### [04-keys-and-constraints/](05-databases/04-keys-and-constraints/README.md)

- [ ] 01. Primary keys
- [ ] 02. Foreign keys
- [ ] 03. Unique check not null
- [ ] 04. Defaults

### [05-joins/](05-databases/05-joins/README.md)

- [ ] 01. Inner join
- [ ] 02. Left right full joins
- [ ] 03. Cross join
- [ ] 04. Self join

### [06-aggregates-group-by-having/](05-databases/06-aggregates-group-by-having/README.md)

- [ ] 01. COUNT SUM AVG
- [ ] 02. GROUP BY
- [ ] 03. HAVING
- [ ] 04. NULL behavior

### [07-subqueries-and-ctes/](05-databases/07-subqueries-and-ctes/README.md)

- [ ] 01. Scalar and correlated subqueries
- [ ] 02. EXISTS
- [ ] 03. CTEs
- [ ] 04. Recursive CTEs

### [08-window-functions/](05-databases/08-window-functions/README.md)

- [ ] 01. OVER and PARTITION BY
- [ ] 02. Ranking
- [ ] 03. LAG LEAD
- [ ] 04. Running totals

### [09-normalization-and-erd/](05-databases/09-normalization-and-erd/README.md)

- [ ] 01. Functional dependencies
- [ ] 02. 1NF 2NF 3NF
- [ ] 03. ER diagrams
- [ ] 04. Denormalization

### [10-views/](05-databases/10-views/README.md)

- [ ] 01. Views
- [ ] 02. Materialized views
- [ ] 03. Refresh
- [ ] 04. Permissions

### [11-indexes/](05-databases/11-indexes/README.md)

- [ ] 01. B-tree
- [ ] 02. Composite
- [ ] 03. GIN
- [ ] 04. Partial indexes
- [ ] 05. Write cost

### [12-acid-transactions/](05-databases/12-acid-transactions/README.md)

- [ ] 01. Atomicity
- [ ] 02. Consistency
- [ ] 03. Isolation
- [ ] 04. Durability
- [ ] 05. Rollback

### [13-isolation-mvcc-locks/](05-databases/13-isolation-mvcc-locks/README.md)

- [ ] 01. Isolation levels
- [ ] 02. MVCC
- [ ] 03. Locks
- [ ] 04. Deadlocks
- [ ] 05. Retry

### [14-explain-query-plans/](05-databases/14-explain-query-plans/README.md)

- [ ] 01. EXPLAIN
- [ ] 02. Actual rows and buffers
- [ ] 03. Scans
- [ ] 04. Join algorithms
- [ ] 05. Statistics

### [15-postgresql-administration/](05-databases/15-postgresql-administration/README.md)

- [ ] 01. Roles and privileges
- [ ] 02. psql
- [ ] 03. Configuration
- [ ] 04. Backup restore
- [ ] 05. Monitoring

### [16-mongodb-documents/](05-databases/16-mongodb-documents/README.md)

- [ ] 01. BSON
- [ ] 02. Collections
- [ ] 03. CRUD
- [ ] 04. Embedding vs references
- [ ] 05. Indexes

### [17-mongodb-aggregation/](05-databases/17-mongodb-aggregation/README.md)

- [ ] 01. Match project group
- [ ] 02. Lookup
- [ ] 03. Pipeline ordering
- [ ] 04. Explain

### [18-redis-caching-ttl/](05-databases/18-redis-caching-ttl/README.md)

- [ ] 01. Key types
- [ ] 02. TTL
- [ ] 03. Cache aside
- [ ] 04. Invalidation
- [ ] 05. Eviction

### [19-pgvector/](05-databases/19-pgvector/README.md)

- [ ] 01. Extension
- [ ] 02. Vector dimensions
- [ ] 03. Distance
- [ ] 04. ANN indexes
- [ ] 05. Filtered retrieval

## 06-spring-boot/

### [01-maven-setup/](06-spring-boot/01-maven-setup/README.md)

- [ ] 01. Project initializer
- [ ] 02. POM
- [ ] 03. Dependencies
- [ ] 04. Build and run

### [02-spring-ioc-di/](06-spring-boot/02-spring-ioc-di/README.md)

- [ ] 01. IoC container
- [ ] 02. Constructor injection
- [ ] 03. Interfaces
- [ ] 04. Bean lifecycle

### [03-beans-and-scanning/](06-spring-boot/03-beans-and-scanning/README.md)

- [ ] 01. Component annotations
- [ ] 02. Scanning
- [ ] 03. Configuration beans
- [ ] 04. Scopes

### [04-boot-auto-configuration/](06-spring-boot/04-boot-auto-configuration/README.md)

- [ ] 01. Starters
- [ ] 02. Conditional configuration
- [ ] 03. Auto configuration report
- [ ] 04. Overrides

### [05-profiles-and-configuration/](06-spring-boot/05-profiles-and-configuration/README.md)

- [ ] 01. Properties YAML
- [ ] 02. Profiles
- [ ] 03. Environment variables
- [ ] 04. Configuration properties

### [06-spring-mvc/](06-spring-boot/06-spring-mvc/README.md)

- [ ] 01. DispatcherServlet
- [ ] 02. Request mapping
- [ ] 03. Binding
- [ ] 04. Response serialization

### [07-rest-controllers/](06-spring-boot/07-rest-controllers/README.md)

- [ ] 01. HTTP verbs
- [ ] 02. Status codes
- [ ] 03. Path query body
- [ ] 04. REST resource naming

### [08-service-repository-layers/](06-spring-boot/08-service-repository-layers/README.md)

- [ ] 01. Controller boundary
- [ ] 02. Service logic
- [ ] 03. Repository abstraction
- [ ] 04. Dependency direction

### [09-dto-mapping/](06-spring-boot/09-dto-mapping/README.md)

- [ ] 01. Request response DTOs
- [ ] 02. Manual mapping
- [ ] 03. MapStruct
- [ ] 04. Entity exposure

### [10-validation/](06-spring-boot/10-validation/README.md)

- [ ] 01. Bean validation
- [ ] 02. Field constraints
- [ ] 03. Custom validation
- [ ] 04. Error payload

### [11-exception-handling/](06-spring-boot/11-exception-handling/README.md)

- [ ] 01. Exception types
- [ ] 02. ControllerAdvice
- [ ] 03. Problem details
- [ ] 04. Logging

### [12-jpa-hibernate/](06-spring-boot/12-jpa-hibernate/README.md)

- [ ] 01. Entities
- [ ] 02. Identifiers
- [ ] 03. Repository methods
- [ ] 04. Persistence context
- [ ] 05. JPQL

### [13-entity-relationships-n-plus-1/](06-spring-boot/13-entity-relationships-n-plus-1/README.md)

- [ ] 01. One to many
- [ ] 02. Many to many
- [ ] 03. Lazy eager
- [ ] 04. Fetch joins
- [ ] 05. N plus 1

### [14-transactions/](06-spring-boot/14-transactions/README.md)

- [ ] 01. Transactional boundaries
- [ ] 02. Propagation
- [ ] 03. Isolation
- [ ] 04. Rollback

### [15-pagination/](06-spring-boot/15-pagination/README.md)

- [ ] 01. Pageable
- [ ] 02. Sort
- [ ] 03. Page vs Slice
- [ ] 04. Stable ordering

### [16-flyway-migrations/](06-spring-boot/16-flyway-migrations/README.md)

- [ ] 01. Versioned SQL
- [ ] 02. Repeatable migrations
- [ ] 03. Checksums
- [ ] 04. Migration tests

### [17-spring-security/](06-spring-boot/17-spring-security/README.md)

- [ ] 01. Filter chain
- [ ] 02. Authentication
- [ ] 03. Authorization
- [ ] 04. Password hashing
- [ ] 05. CSRF

### [18-oauth2-oidc-jwt/](06-spring-boot/18-oauth2-oidc-jwt/README.md)

- [ ] 01. OAuth roles and flows
- [ ] 02. OIDC identity
- [ ] 03. JWT claims
- [ ] 04. Issuer audience expiration
- [ ] 05. JWKS

### [19-rbac/](06-spring-boot/19-rbac/README.md)

- [ ] 01. Roles and permissions
- [ ] 02. Method security
- [ ] 03. Tenant checks
- [ ] 04. Negative tests

### [20-openapi-swagger/](06-spring-boot/20-openapi-swagger/README.md)

- [ ] 01. OpenAPI schema
- [ ] 02. Swagger UI
- [ ] 03. Examples
- [ ] 04. Contract versioning

### [21-http-clients/](06-spring-boot/21-http-clients/README.md)

- [ ] 01. RestClient WebClient
- [ ] 02. Timeouts
- [ ] 03. Error mapping
- [ ] 04. Retries
- [ ] 05. Resilience4j

### [22-caching/](06-spring-boot/22-caching/README.md)

- [ ] 01. Cache annotations
- [ ] 02. Redis
- [ ] 03. TTL
- [ ] 04. Invalidation
- [ ] 05. Key design

### [23-spring-batch/](06-spring-boot/23-spring-batch/README.md)

- [ ] 01. Job and step
- [ ] 02. Reader processor writer
- [ ] 03. Chunk processing
- [ ] 04. Restart

### [24-websocket-sse/](06-spring-boot/24-websocket-sse/README.md)

- [ ] 01. WebSocket handshake
- [ ] 02. SSE stream
- [ ] 03. Reconnect
- [ ] 04. Authorization

### [25-junit-mockito-mockmvc/](06-spring-boot/25-junit-mockito-mockmvc/README.md)

- [ ] 01. JUnit
- [ ] 02. Mockito
- [ ] 03. MockMvc
- [ ] 04. Slice tests
- [ ] 05. Coverage

### [26-testcontainers/](06-spring-boot/26-testcontainers/README.md)

- [ ] 01. Container lifecycle
- [ ] 02. PostgreSQL test
- [ ] 03. Dynamic properties
- [ ] 04. Cleanup

### [27-actuator/](06-spring-boot/27-actuator/README.md)

- [ ] 01. Health endpoints
- [ ] 02. Metrics
- [ ] 03. Micrometer
- [ ] 04. Readiness
- [ ] 05. Endpoint security

## 07-fastapi/

### [01-setup-and-routing/](07-fastapi/01-setup-and-routing/README.md)

- [ ] 01. Install and run
- [ ] 02. ASGI and Uvicorn
- [ ] 03. App router
- [ ] 04. OpenAPI docs

### [02-http-methods/](07-fastapi/02-http-methods/README.md)

- [ ] 01. GET POST PUT PATCH DELETE
- [ ] 02. Status codes
- [ ] 03. Response models
- [ ] 04. Idempotency

### [03-path-query-parameters/](07-fastapi/03-path-query-parameters/README.md)

- [ ] 01. Path validation
- [ ] 02. Query filters
- [ ] 03. Pagination
- [ ] 04. Defaults

### [04-pydantic/](07-fastapi/04-pydantic/README.md)

- [ ] 01. BaseModel
- [ ] 02. Field constraints
- [ ] 03. Nested schemas
- [ ] 04. Serialization

### [05-dependency-injection/](07-fastapi/05-dependency-injection/README.md)

- [ ] 01. Depends
- [ ] 02. Shared resources
- [ ] 03. Overrides
- [ ] 04. Request lifecycle

### [06-async-endpoints/](07-fastapi/06-async-endpoints/README.md)

- [ ] 01. Async def
- [ ] 02. Await IO
- [ ] 03. Blocking calls
- [ ] 04. Timeout and cancellation

### [07-sqlalchemy/](07-fastapi/07-sqlalchemy/README.md)

- [ ] 01. Engine and sessions
- [ ] 02. Models
- [ ] 03. Queries
- [ ] 04. Transactions
- [ ] 05. Async sessions

### [08-alembic/](07-fastapi/08-alembic/README.md)

- [ ] 01. Revision generation
- [ ] 02. Upgrade
- [ ] 03. Downgrade caveats
- [ ] 04. Migration tests

### [09-middleware-exceptions/](07-fastapi/09-middleware-exceptions/README.md)

- [ ] 01. Middleware order
- [ ] 02. Exception handlers
- [ ] 03. Request IDs
- [ ] 04. Error response

### [10-authentication/](07-fastapi/10-authentication/README.md)

- [ ] 01. Bearer token
- [ ] 02. JWT verification
- [ ] 03. Scopes
- [ ] 04. Tenant checks

### [11-file-uploads/](07-fastapi/11-file-uploads/README.md)

- [ ] 01. Multipart
- [ ] 02. Size and type limits
- [ ] 03. Safe filenames
- [ ] 04. Object storage

### [12-background-tasks/](07-fastapi/12-background-tasks/README.md)

- [ ] 01. BackgroundTasks
- [ ] 02. Durable queue distinction
- [ ] 03. Idempotency
- [ ] 04. Failure handling

### [13-streaming-responses/](07-fastapi/13-streaming-responses/README.md)

- [ ] 01. Generators
- [ ] 02. SSE
- [ ] 03. Disconnects
- [ ] 04. Backpressure

### [14-httpx/](07-fastapi/14-httpx/README.md)

- [ ] 01. AsyncClient
- [ ] 02. Connection pooling
- [ ] 03. Timeout
- [ ] 04. Error mapping

### [15-pytest-api-testing/](07-fastapi/15-pytest-api-testing/README.md)

- [ ] 01. TestClient
- [ ] 02. Fixtures
- [ ] 03. Dependency overrides
- [ ] 04. Async tests

## 08-frontend/

### [01-html-semantics/](08-frontend/01-html-semantics/README.md)

- [ ] 01. Document structure
- [ ] 02. Semantic elements
- [ ] 03. Head metadata
- [ ] 04. Accessible headings

### [02-forms-inputs/](08-frontend/02-forms-inputs/README.md)

- [ ] 01. Input types
- [ ] 02. Labels
- [ ] 03. Validation
- [ ] 04. Form submission

### [03-css-box-model/](08-frontend/03-css-box-model/README.md)

- [ ] 01. Selectors
- [ ] 02. Cascade and specificity
- [ ] 03. Margin border padding
- [ ] 04. Sizing

### [04-flexbox/](08-frontend/04-flexbox/README.md)

- [ ] 01. Flex direction
- [ ] 02. Alignment
- [ ] 03. Wrap
- [ ] 04. Responsive rows

### [05-css-grid/](08-frontend/05-css-grid/README.md)

- [ ] 01. Grid tracks
- [ ] 02. Areas
- [ ] 03. Gap
- [ ] 04. Responsive columns

### [06-responsive-design/](08-frontend/06-responsive-design/README.md)

- [ ] 01. Media queries
- [ ] 02. Fluid sizing
- [ ] 03. Mobile first
- [ ] 04. Breakpoints

### [07-accessibility/](08-frontend/07-accessibility/README.md)

- [ ] 01. Keyboard navigation
- [ ] 02. Focus
- [ ] 03. ARIA basics
- [ ] 04. Contrast

### [08-tailwind/](08-frontend/08-tailwind/README.md)

- [ ] 01. Utility classes
- [ ] 02. Responsive variants
- [ ] 03. Theme tokens
- [ ] 04. Build setup

### [09-javascript-variables-operators/](08-frontend/09-javascript-variables-operators/README.md)

- [ ] 01. let const
- [ ] 02. Primitive types
- [ ] 03. Operators
- [ ] 04. Coercion

### [10-loops-functions/](08-frontend/10-loops-functions/README.md)

- [ ] 01. Loops
- [ ] 02. Functions
- [ ] 03. Arrow functions
- [ ] 04. Parameters

### [11-arrays-objects/](08-frontend/11-arrays-objects/README.md)

- [ ] 01. Arrays
- [ ] 02. Objects
- [ ] 03. Destructuring
- [ ] 04. Spread

### [12-array-methods/](08-frontend/12-array-methods/README.md)

- [ ] 01. Map filter reduce
- [ ] 02. Find some every
- [ ] 03. Immutable updates
- [ ] 04. Sorting

### [13-scope-closures-hoisting/](08-frontend/13-scope-closures-hoisting/README.md)

- [ ] 01. Lexical scope
- [ ] 02. Closure
- [ ] 03. Hoisting
- [ ] 04. Temporal dead zone

### [14-dom/](08-frontend/14-dom/README.md)

- [ ] 01. DOM selection
- [ ] 02. Create elements
- [ ] 03. Modify attributes
- [ ] 04. Safe text

### [15-events/](08-frontend/15-events/README.md)

- [ ] 01. Listeners
- [ ] 02. Bubbling
- [ ] 03. Delegation
- [ ] 04. Prevent default

### [16-es-modules/](08-frontend/16-es-modules/README.md)

- [ ] 01. Import export
- [ ] 02. Default exports
- [ ] 03. Module boundaries
- [ ] 04. Bundling

### [17-promises-async-await/](08-frontend/17-promises-async-await/README.md)

- [ ] 01. Promise states
- [ ] 02. Chaining
- [ ] 03. Async await
- [ ] 04. Rejection handling

### [18-fetch-errors/](08-frontend/18-fetch-errors/README.md)

- [ ] 01. Fetch
- [ ] 02. HTTP status checks
- [ ] 03. JSON
- [ ] 04. AbortController

### [19-event-loop/](08-frontend/19-event-loop/README.md)

- [ ] 01. Call stack
- [ ] 02. Task queue
- [ ] 03. Microtasks
- [ ] 04. Rendering

### [20-browser-storage/](08-frontend/20-browser-storage/README.md)

- [ ] 01. Local and session storage
- [ ] 02. Serialization
- [ ] 03. Security limitations
- [ ] 04. Preferences

### [21-typescript-types-interfaces/](08-frontend/21-typescript-types-interfaces/README.md)

- [ ] 01. Primitive and object types
- [ ] 02. Interfaces
- [ ] 03. Unions
- [ ] 04. Narrowing

### [22-generics-utility-types/](08-frontend/22-generics-utility-types/README.md)

- [ ] 01. Generic functions
- [ ] 02. Constraints
- [ ] 03. Partial Pick Omit
- [ ] 04. Mapped types

### [23-npm-vite/](08-frontend/23-npm-vite/README.md)

- [ ] 01. npm scripts
- [ ] 02. Dependencies
- [ ] 03. Lockfile
- [ ] 04. Vite dev and build

### [24-react-jsx-components/](08-frontend/24-react-jsx-components/README.md)

- [ ] 01. JSX
- [ ] 02. Components
- [ ] 03. Composition
- [ ] 04. Keys

### [25-props-state/](08-frontend/25-props-state/README.md)

- [ ] 01. Props
- [ ] 02. State
- [ ] 03. Immutable updates
- [ ] 04. Lifting state

### [26-controlled-forms/](08-frontend/26-controlled-forms/README.md)

- [ ] 01. Input state
- [ ] 02. Events
- [ ] 03. Validation
- [ ] 04. Submission

### [27-usestate-useeffect/](08-frontend/27-usestate-useeffect/README.md)

- [ ] 01. useState
- [ ] 02. useEffect
- [ ] 03. Dependencies
- [ ] 04. Cleanup

### [28-useref-usememo-usecallback/](08-frontend/28-useref-usememo-usecallback/README.md)

- [ ] 01. Refs
- [ ] 02. Memoization
- [ ] 03. Callback identity
- [ ] 04. Measure before optimizing

### [29-custom-hooks/](08-frontend/29-custom-hooks/README.md)

- [ ] 01. Hook rules
- [ ] 02. Shared stateful logic
- [ ] 03. API hook
- [ ] 04. Testing hooks

### [30-react-router/](08-frontend/30-react-router/README.md)

- [ ] 01. Routes
- [ ] 02. Nested routes
- [ ] 03. Parameters
- [ ] 04. Navigation

### [31-context/](08-frontend/31-context/README.md)

- [ ] 01. Provider
- [ ] 02. Consumer
- [ ] 03. Context updates
- [ ] 04. Scope

### [32-tanstack-query/](08-frontend/32-tanstack-query/README.md)

- [ ] 01. Query keys
- [ ] 02. Fetching
- [ ] 03. Mutations
- [ ] 04. Invalidation

### [33-react-hook-form/](08-frontend/33-react-hook-form/README.md)

- [ ] 01. Register fields
- [ ] 02. Validation
- [ ] 03. Errors
- [ ] 04. Submission

### [34-redux-toolkit/](08-frontend/34-redux-toolkit/README.md)

- [ ] 01. Store
- [ ] 02. Slices
- [ ] 03. Reducers
- [ ] 04. Selectors
- [ ] 05. Async thunks

### [35-authentication-ui/](08-frontend/35-authentication-ui/README.md)

- [ ] 01. OIDC redirect
- [ ] 02. Session handling
- [ ] 03. Protected routes
- [ ] 04. Logout

### [36-error-boundaries/](08-frontend/36-error-boundaries/README.md)

- [ ] 01. Loading states
- [ ] 02. Error boundaries
- [ ] 03. Retry
- [ ] 04. Empty states

### [37-next-js-lab/](08-frontend/37-next-js-lab/README.md)

- [ ] 01. File routing
- [ ] 02. Server and client components
- [ ] 03. Rendering
- [ ] 04. Caching lab

### [38-component-tests/](08-frontend/38-component-tests/README.md)

- [ ] 01. Queries by role
- [ ] 02. User events
- [ ] 03. Mock API
- [ ] 04. Assertions

### [39-playwright/](08-frontend/39-playwright/README.md)

- [ ] 01. Browser setup
- [ ] 02. Locators
- [ ] 03. User journey
- [ ] 04. Trace and CI

## 09-fullstack/

### [01-client-server-architecture/](09-fullstack/01-client-server-architecture/README.md)

- [ ] 01. Browser client
- [ ] 02. API server
- [ ] 03. Database
- [ ] 04. Network boundaries

### [02-request-lifecycle/](09-fullstack/02-request-lifecycle/README.md)

- [ ] 01. DNS TLS
- [ ] 02. HTTP request
- [ ] 03. Gateway
- [ ] 04. Backend and response

### [03-rest-integration/](09-fullstack/03-rest-integration/README.md)

- [ ] 01. CRUD calls
- [ ] 02. Typed client
- [ ] 03. Errors
- [ ] 04. Pagination

### [04-cors/](09-fullstack/04-cors/README.md)

- [ ] 01. Origin
- [ ] 02. Preflight
- [ ] 03. Allowed headers
- [ ] 04. Credentials

### [05-cookies-sessions-tokens/](09-fullstack/05-cookies-sessions-tokens/README.md)

- [ ] 01. Cookies
- [ ] 02. Session IDs
- [ ] 03. Token lifecycle
- [ ] 04. CSRF and XSS tradeoffs

### [06-openapi-contracts/](09-fullstack/06-openapi-contracts/README.md)

- [ ] 01. Schema
- [ ] 02. Code generation
- [ ] 03. Validation
- [ ] 04. Compatibility

### [07-websockets-sse/](09-fullstack/07-websockets-sse/README.md)

- [ ] 01. WebSocket
- [ ] 02. SSE
- [ ] 03. Reconnect
- [ ] 04. Authorization

### [08-graphql-lab/](09-fullstack/08-graphql-lab/README.md)

- [ ] 01. Schema types
- [ ] 02. Queries mutations
- [ ] 03. Resolvers
- [ ] 04. N plus 1

### [09-object-storage-uploads/](09-fullstack/09-object-storage-uploads/README.md)

- [ ] 01. Object keys
- [ ] 02. Presigned URLs
- [ ] 03. Upload validation
- [ ] 04. Access policy

### [10-web-performance/](09-fullstack/10-web-performance/README.md)

- [ ] 01. Core Web Vitals
- [ ] 02. Network waterfall
- [ ] 03. Bundle size
- [ ] 04. Lighthouse

## 10-testing-security/

### [01-unit-testing/](10-testing-security/01-unit-testing/README.md)

- [ ] 01. Arrange act assert
- [ ] 02. Test boundaries
- [ ] 03. Edge cases
- [ ] 04. Coverage

### [02-mocking/](10-testing-security/02-mocking/README.md)

- [ ] 01. Stubs and mocks
- [ ] 02. Dependency isolation
- [ ] 03. Verification
- [ ] 04. Avoid overmocking

### [03-pytest/](10-testing-security/03-pytest/README.md)

- [ ] 01. Fixtures
- [ ] 02. Parametrization
- [ ] 03. Assertions
- [ ] 04. Monkeypatch

### [04-integration-testing/](10-testing-security/04-integration-testing/README.md)

- [ ] 01. Real dependencies
- [ ] 02. Test containers
- [ ] 03. Database cleanup
- [ ] 04. Integration assertions

### [05-api-testing/](10-testing-security/05-api-testing/README.md)

- [ ] 01. HTTP requests
- [ ] 02. Response validation
- [ ] 03. Negative cases
- [ ] 04. Collections

### [06-contract-testing/](10-testing-security/06-contract-testing/README.md)

- [ ] 01. Consumer contracts
- [ ] 02. Provider verification
- [ ] 03. Schema compatibility
- [ ] 04. CI

### [07-end-to-end-testing/](10-testing-security/07-end-to-end-testing/README.md)

- [ ] 01. User journeys
- [ ] 02. Selectors
- [ ] 03. Fixtures
- [ ] 04. Flake prevention

### [08-load-testing-k6/](10-testing-security/08-load-testing-k6/README.md)

- [ ] 01. Workload model
- [ ] 02. Virtual users
- [ ] 03. Percentiles
- [ ] 04. Thresholds

### [09-static-analysis/](10-testing-security/09-static-analysis/README.md)

- [ ] 01. Linting
- [ ] 02. Type checking
- [ ] 03. Static security rules
- [ ] 04. Quality gates

### [10-sql-injection-xss-csrf/](10-testing-security/10-sql-injection-xss-csrf/README.md)

- [ ] 01. Parameterized queries
- [ ] 02. Output encoding
- [ ] 03. CSRF tokens
- [ ] 04. Authorized labs

### [11-oauth2-oidc/](10-testing-security/11-oauth2-oidc/README.md)

- [ ] 01. Authorization code PKCE
- [ ] 02. Tokens
- [ ] 03. OIDC discovery
- [ ] 04. Scopes

### [12-jwt-validation/](10-testing-security/12-jwt-validation/README.md)

- [ ] 01. Signature
- [ ] 02. Issuer audience expiry
- [ ] 03. JWKS rotation
- [ ] 04. Negative tests

### [13-tls-encryption-hashing/](10-testing-security/13-tls-encryption-hashing/README.md)

- [ ] 01. TLS
- [ ] 02. Encryption at rest
- [ ] 03. Hashing and salting
- [ ] 04. Key management

### [14-secrets-and-dependency-security/](10-testing-security/14-secrets-and-dependency-security/README.md)

- [ ] 01. Secret storage
- [ ] 02. Rotation
- [ ] 03. Dependency scanning
- [ ] 04. Least privilege

### [15-threat-modeling/](10-testing-security/15-threat-modeling/README.md)

- [ ] 01. Assets
- [ ] 02. Trust boundaries
- [ ] 03. Threat enumeration
- [ ] 04. Mitigations

### [16-tenant-isolation/](10-testing-security/16-tenant-isolation/README.md)

- [ ] 01. Tenant identity
- [ ] 02. Query filters
- [ ] 03. Row-level security
- [ ] 04. Cross-tenant tests

