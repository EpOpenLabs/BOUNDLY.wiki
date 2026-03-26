# 🚀 Roadmap: What's Next for BOUNDLY

BOUNDLY is in **active development** (currently `v0.9.1`). Our goal is to make it the most complete and efficient DDD framework for the PHP ecosystem.

---

## 🚢 Shipped Features

### Core Architecture
- [x] **Pure DDD Architecture**: Clean folder structure screaming the business, not the framework
- [x] **Infrastructure Isolation**: Laravel Engine deeply cleaned and decoupled in `Infrastructure/LaravelEngine`
- [x] **Attribute-Based Entity Registration**: All framework behavior declared via PHP 8+ Attributes

### Schema & Database
- [x] `#[Entity]` + Auto CRUD: Define an entity → get a full REST API instantly
- [x] `#[Column]`, `#[Id]`, `#[PrimaryKey]`: Full column type support
- [x] `#[ForeignKey]`: FK constraints with cascade options (CASCADE, SET NULL, RESTRICT)
- [x] `#[Index]`, `#[UniqueConstraint]`: Database optimization attributes
- [x] **Magic Domain Migrations**: Automatic DDL generation from Domain attributes
- [x] **Many-to-Many Relationships**: With automatic pivot table synchronization
- [x] **One-to-Many / One-to-One Relationships**
- [x] **Polymorphic Relations**: `#[MorphTo]`, `#[MorphMany]`, `#[MorphOne]` support
- [x] **Morph Maps**: Alias support for class names in polymorphic relations

### Behavioral Traits (Enterprise Features)
- [x] `#[Auditable]`: Track created_by / updated_by automatically
- [x] `#[Blameable]`: Extended audit with deleted_by tracking
- [x] `#[SoftDelete]`: Logical deletion with query filtering
- [x] `#[TenantAware]`: Multi-tenant data isolation
- [x] `#[Timestampable]`: Auto-manage created_at/updated_at
- [x] `#[Sluggable]`: Auto-generate URL-friendly slugs
- [x] `#[Authorize]`: Role-based access control
- [x] `#[Policy]`: Laravel Policy integration for fine-grained authorization
- [x] **Field-Level Permissions**: Restrict column visibility and editability by role

### Security (Enterprise-Grade)
- [x] `#[Hidden]`: Exclude properties from API responses
- [x] `#[Encrypted]`: AES-256-CBC encryption at rest
- [x] `#[Hashed]`: One-way hashing (bcrypt/Argon2)
- [x] `#[RateLimit]`: API rate limiting with per-IP/user tracking
- [x] **Security Headers Middleware**: X-Frame-Options, X-Content-Type-Options, HSTS, CSP
- [x] **CORS Middleware**: Configurable cross-origin resource sharing
- [x] **Request Size Limit**: Protection against large payload attacks
- [x] **Security Logging**: Comprehensive audit trail with 16+ event types
- [x] **Brute Force Protection**: Automatic lockout with progressive delays
- [x] **Input Sanitization**: XSS, SQLi, and PHP injection detection
- [x] `#[ApiKey]`: API Key authentication with scopes
- [x] `#[ThrottleLogin]`: Login attempt throttling attribute
- [x] `#[Ownership]`: Object-level authorization (BOLA/IDOR protection)
- [x] `#[SecureUpload]`: Secure file upload with validation
- [x] `#[JsonSchema]`: JSON Schema validation
- [x] **Authentication Contracts**: Flexible integration with Sanctum, JWT, OAuth

### Validation (40+ Attributes)
- [x] **Type**: Email, Url, IpAddress, Uuid, Json, IsoDate, Timezone, ColorHex, Slug, MacAddress
- [x] **Numeric**: Min, Max, Between, Positive, Negative, Integer, Decimal
- [x] **String**: MinLength, MaxLength, LengthBetween, Alpha, Alphanumeric, Numeric, Pattern, StartsWith, EndsWith, Contains
- [x] **Format**: Phone, CreditCard, PostalCode, Coordinates
- [x] **Database**: Unique, Exists, Enum
- [x] **File**: Image, Mimes, FileSize
- [x] **Compound**: Required, Confirmed, Password, StrongPassword, SameAs, DifferentFrom

### Query Engine
- [x] Partial search: `?name_like=boundly`
- [x] Range filtering: `?age_gte=18&score_lte=100`
- [x] NOT and IN operators: `?category_not=5&id_in=1,2,3`
- [x] OR filter groups: `?or[name_like]=john&or[email_like]=john`
- [x] **Nested Eager Loading**: `?include=posts.comments.author` (N+1 optimized)
- [x] **Cursor Pagination**: Efficient for large datasets
- [x] Sorting & standard pagination

### Actions & Use Cases
- [x] `#[Action]` + ActionDispatcher: Override any CRUD route with custom business logic
- [x] `#[Action]` + Auto Middleware: Declarative middleware on Actions
- [x] **Deep Save** (Nested Creation): Create parents and children in one POST
- [x] **Action Test Stubs**: Auto-generation for custom Application Action tests

### CLI & DevTools
- [x] `core:watch`: Development daemon with auto DB sync
- [x] `core:migrate`: Safe schema evolution engine with dry-run
- [x] `core:cache`: Static metadata cache for production boot
- [x] `core:docs`: Auto-generated OpenAPI 3.0 (Swagger) specification
- [x] `core:make:entity`: Scaffolding tool for new entities
- [x] `core:make:test`: Auto-generation for entity tests
- [x] **Full Internationalization**: CLI output in English and Spanish

### Real-Time & Events
- [x] **Agnostic WebSockets Bridge**: Event broadcasting decoupled from infrastructure (Reverb, Pusher, Soketi)
- [x] `ShouldBroadcastToExterior` contract for pure domain event broadcasting

### Documentation
- [x] **Complete Wiki Documentation**: All attributes documented with examples
- [x] **Docblocks on all Attributes**: IDE autocomplete and inline documentation

### Quality Assurance
- [x] **PHPStan Level 5**: Static analysis with 0 errors
- [x] **Unit Tests**: 218+ tests covering all core components
- [x] **GitHub Actions CI**: Automated testing and analysis on every PR
- [x] **Code Style**: Laravel Pint integration with pre-configured rules

---

## 📅 Planned Features

### 🔗 v0.8.0 (Integrations & Pure Adapters) ✅
- [x] **API Rate Limiting**: `#[RateLimit]` attribute with per-IP/user tracking
- [x] **Security Logging**: SecurityLogger service with 16+ event types
- [x] **Brute Force Protection**: BruteForceProtectionService with lockout
- [x] **Input Sanitization**: XSS, SQLi, PHP injection detection
- [x] **API Key Authentication**: `#[ApiKey]` with scopes support
- [x] **Object-Level Authorization**: `#[Ownership]` BOLA/IDOR protection
- [x] **File Upload Security**: `#[SecureUpload]` with validation
- [x] **Authentication Contracts**: Sanctum, JWT, OAuth integration adapters
- [ ] **Email Integration**: Pure `ShouldSendEmail` contract and transactional email adapter documentation
- [ ] **Payment Gateways**: Stripe/PayPal SDK isolation (returning `PaymentSucceeded` Domain Events)
- [ ] **Cloud Storage**: AWS S3/Cloudflare R2 adapter via `CloudStorageInterface` for clean uploads
- [ ] **Background Jobs Engine**: Heavy-duty Queues and Cron orchestration from Domain Actions
- [ ] **OAuth / SSO (Socialite)**: External authentication cleanly coupled with the BOUNDLY user creation engine

### 📜 v0.9.1 (Bug Fixes & Improvements) ✅
- [x] **Audit Column Detection**: Improved `core:migrate` to check if audit columns are already defined in config before auto-adding
- [x] **Foreign Key Detection**: Fixed FK column detection to respect user-defined columns in config
- [x] **BigInt Support**: Added `bigint` and `bigintunsigned` type mapping in migration engine
- [x] **Error Code Fix**: Fixed `GenericApiController` to handle non-integer error codes properly
- [x] **Route Exclusions**: Excluded `auth` and `health` from generic route patterns to prevent conflicts

### 📜 v0.9.0 (Production Readiness) ✅
- [x] **Exception Handler**: Custom API exception handling with standardized responses
- [x] **API Response Format**: Opt-in unified JSON response format with success/error structure
- [x] **Transactional Attribute**: `#[Transactional]` for atomic database operations
- [x] **Health Checks**: Auto-discovery with custom check interface for DB, cache, queue, storage
- [x] **Structured Logging**: Configurable JSON logging with correlation IDs, slow queries, audit trail
- [x] **Database Timeouts**: Connection, read, and write timeout configuration
- [x] **Response Cache**: Automatic invalidation on entity changes with manual override
- [x] **IP Whitelist/Blacklist**: `IpAccessControl` service with CIDR/wildcard matching
- [x] **Request Signing**: HMAC-SHA256 request signature verification
- [x] **Tier-based Throttling**: Different rate limits per API tier (free/basic/pro/enterprise)

### 📜 v0.9.5 (Advanced Features)
- [ ] **Event Sourcing Hooks**: First-class support for Domain Events configuration and audit log
- [ ] **Audit Trail Dashboard**: UI to view `auditable` changes
- [ ] **Custom Validation Rules**: `#[Column(rules: "min:10|unique:users,email")]` support
- [ ] **File/Media Support**: `#[Attachment]` for automatic file handling (S3/Local)
- [ ] **Data Transformers**: `#[Transform]` to dynamically format API output
- [ ] **Morph Maps Migration**: Command to update DB types if class-to-alias mapping changes

### 📦 v1.0.0 (Production Release)
- **Packagist Support**: `composer create-project epolabs/boundly`
- **Full Wiki & Documentation**
- **Performance Benchmarks** vs core Laravel

---

## 🤝 Community Requests

We are listening! If you have ideas for traits or attributes that could simplify your domain logic:
1. Open a **[Feature Request](https://github.com/EpOpenLabs/BOUNDLY/issues/new?template=feature_request.md)**.
2. Join the **[Discussions](https://github.com/EpOpenLabs/BOUNDLY/discussions)**.
3. Help us by contributing a Pull Request.

---

## ☕ Support the Project

If BOUNDLY is saving you time or you love the concept, consider supporting us to keep the development going.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Donate-violet.svg)](https://www.buymeacoffee.com/epolabs)

---

**Back to:** [[Home]] 🪄
