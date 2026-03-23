# 🚀 Roadmap: What's Next for BOUNDLY

BOUNDLY is in **active development** (currently `v0.5.4-alpha`). Our goal is to make it the most complete and efficient DDD framework for the PHP ecosystem.

---

## 🚢 Shipped Features
- [x] **Deep Save** (Nested Creation): Create parents and children in one POST.
- [x] **Governance** (#[Policy] Integration): Automatic mapping of Laravel Policies to API routes.
- [x] **Field-Level Permissions**: Restrict column visibility and editability by role.
- [x] **Polymorphic Relations**: `MorphTo`, `MorphMany`, `MorphOne` support.
- [x] **Morph Maps**: Alias support for class names in polymorphic relations.
- [x] **Action Test Stubs**: Auto-generation for custom Application Action tests.
- [x] **Infrastructure Isolation**: Laravel Engine deeply cleaned and decoupled.
- [x] **Many-to-Many Relationships**: With magic pivot synchronization.
- [x] **One-to-Many / One-to-One Relationships**.
- [x] **Magic Domain Migrations**: Automatic DDL generation from Domain attributes.
- [x] **Attribute-Based Entity Registration**.
- [x] `#[Entity]` + Auto CRUD: Define an entity → get a full REST API instantly.
- [x] `#[Auditable]` / `#[SoftDelete]` / `#[TenantAware]`: Enterprise behavioral traits.
- [x] `#[Action]` + ActionDispatcher: Override any CRUD route with custom business logic.
- [x] `#[Authorize]` + ResourceAuthorize: Simple role-based access control.
- [x] Auto Validation & Sanitization: Payloads validated against metadata.
- [x] Nested Eager Loading: `?include=posts.comments.author` optimized for N+1.
- [x] Cursor Pagination: Efficient pagination for large datasets.
- [x] `core:cache`: Static metadata cache for production boot.
- [x] `core:docs`: Auto-generated OpenAPI 3.0 (Swagger) specification.
- [x] `core:make:entity` & `core:make:test`: scaffolding tools.

---

## 📅 Planned Features

### 🔗 v0.6.0 (Deep Scaffolding)
- [ ] **Custom Validation Rules**: `#[Column(rules: "min:10|unique:users,email")]` support.
- [ ] **File/Media Support**: `#[Attachment]` for automatic file handling (S3/Local).
- [ ] **Data Transformers**: `#[Transform]` to dynamically format API output.
- [ ] **Morph Maps Migration**: Command to update DB types if class-to-alias mapping changes.

### 📜 v0.7.0 (Governance & Events)
- [x] **Real-time Hooks**: Event broadcasting support for real-time applications (using Laravel Echo/Reverb).
- [ ] **Event Sourcing Hooks**: First-class support for Domain Events configuration and audit log.
- [ ] **Audit Trail Dashboard**: UI to view `auditable` changes.

### 🔌 v0.8.0 (Integrations & Pure Adapters)
- [ ] **Email Integration**: Pure `ShouldSendEmail` contract and transactional email adapter documentation.
- [ ] **Payment Gateways**: Stripe/PayPal SDK isolation (returning `PaymentSucceeded` Domain Events).
- [ ] **Cloud Storage**: AWS S3/Cloudflare R2 adapter via `CloudStorageInterface` for clean uploads.
- [ ] **Background Jobs Engine**: Heavy-duty Queues and Cron orchestration from Domain Actions.
- [ ] **OAuth / SSO (Socialite)**: External authentication cleanly coupled with the BOUNDLY user creation engine.

### 📦 v1.0.0 (Production Release)
- **Packagist Support**: `composer create-project epolabs/boundly`.
- **Full Wiki & Documentation**.
- **Performance Benchmarks** vs core Laravel.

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
