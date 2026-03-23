# 🚀 Roadmap: What's Next for BOUNDLY

BOUNDLY is in **active development** (currently `v0.5.2-alpha`). Our goal is to make it the most complete and efficient DDD framework for the PHP ecosystem.

---

## 🚢 Shipped Features
- [x] **Polymorphic Relations** (MorphTo, MorphMany, MorphOne)
- [x] **Deep Save** (Nested Creation)
- [x] **Governance** (#[Policy] Integration)
- [x] **Field-Level Permissions** (Role-based column access)
- [x] **Morph Maps** (Alias support for class names)
- [x] **Action Test Stubs** (Auto-generation for custom Actions)
- [x] **Infrastructure Isolation** (Laravel Engine cleanup)
- [x] **Many-to-Many Relationships** (With magic pivot sync)
- [x] **One-to-Many / One-to-One Relationships**
- [x] **Magic Domain Migrations**
- [x] **Attribute-Based Entity Registration**
- [x] `#[Entity]` + Auto CRUD: Define an entity → get a full REST API instantly
- [x] `#[Column]` + Auto Migrate: `core:migrate` translates attributes to DDL
- [x] `#[Auditable]` / `#[SoftDelete]` / `#[TenantAware]`: Enterprise behavioral traits
- [x] `#[Action]` + ActionDispatcher: Override any CRUD route with custom business logic
- [x] `#[Authorize]` + ResourceAuthorize: Role-based access control from a single attribute
- [x] Auto Validation & Sanitization: Payloads validated against entity metadata automatically
- [x] Nested Eager Loading: `?include=posts.comments.author` with dot-notation. **Fully N+1 optimized (WHERE IN under the hood)**
- [x] Cursor Pagination: Efficient `?cursor=<id>` pagination for large datasets
- [x] Advanced Filters: `_not`, `_in`, `_null`, OR groups (`?or[]=`)
- [x] `core:cache`: Static metadata cache for zero-overhead production boot
- [x] `core:docs`: Auto-generated OpenAPI 3.0 (Swagger) specification
- [x] `core:migrate --dry-run`: Preview schema changes before applying
- [x] Migration History: `boundly_migrations` table for idempotent, tracked runs
- [x] `core:make:test`: Auto-generates smart integration tests for Entities
- [x] `BoundlyTestCase`: Enables magic SQLite `:memory:` migrations prior to each standard test
- [x] `core:make:entity`: Scaffolds Pure DDD Entities with pre-filled attributes in `Domain/`
- [x] PostgreSQL Parity: Abstract schema inspection and native `ILIKE` implementation

---

## 📅 Planned Features

### 🔗 v0.6.0 (Deep Scaffolding)
- [ ] **Morph Maps Migration**: Command to update DB types if class names change.

### 📜 v0.6.0 (Governance)
- [ ] **Audit Trail Dashboard**: UI to view `autitable` changes.
- **Field-Level Permissions**: Restrict which columns are visible per role.
- **Event Sourcing Hooks**: First-class support for Domain Events audit log.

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
