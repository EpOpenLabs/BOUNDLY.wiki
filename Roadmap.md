# 🚀 Roadmap: What's Next for BOUNDLY

BOUNDLY is in **active development** (currently `v0.5.1-alpha`). Our goal is to make it the most complete and efficient DDD framework for the PHP ecosystem.

---

## ✅ Shipped in Current Version (v0.2.x - v0.5.x)

These features are **live** in the current codebase:

| Feature | Description |
|---------|-------------|
| `#[Entity]` + Auto CRUD | Define an entity → get a full REST API instantly |
| `#[Column]` + Auto Migrate | `core:migrate` translates attributes to DDL |
| `#[Auditable]` / `#[SoftDelete]` / `#[TenantAware]` | Enterprise behavioral traits |
| `#[Action]` + ActionDispatcher | Override any CRUD route with custom business logic |
| `#[Authorize]` + ResourceAuthorize | Role-based access control from a single attribute |
| Auto Validation & Sanitization | Payloads validated against entity metadata automatically |
| Nested Eager Loading | `?include=posts.comments.author` with dot-notation. **Fully N+1 optimized (WHERE IN under the hood)** |
| Cursor Pagination | Efficient `?cursor=<id>` pagination for large datasets |
| Advanced Filters | `_not`, `_in`, `_null`, OR groups (`?or[]=`) |
| `core:cache` | Static metadata cache for zero-overhead production boot |
| `core:docs` | Auto-generated OpenAPI 3.0 (Swagger) specification |
| `core:migrate --dry-run` | Preview schema changes before applying |
| Migration History | `boundly_migrations` table for idempotent, tracked runs |
| `#[ManyToMany]` Support | Auto-creates pivot tables from attributes and auto-syncs payload arrays |
| `core:make:test` | Auto-generates smart integration tests for Entities |
| `BoundlyTestCase` | Enables magic SQLite `:memory:` migrations prior to each standard test |
| `core:make:entity` | Scaffolds Pure DDD Entities with pre-filled attributes in `Domain/` |
| PostgreSQL Parity | Abstract schema inspection and native `ILIKE` implementation |
| Infrastructure Isolation | Deeply cleaned `LaravelEngine` (basement), removing legacy tests and redundancy |

---

## 📅 Planned Features

### 🔗 v0.6.0 (Polymorphic Relations & Deep Scaffolding)
- **Polymorphic Relations**: `#[MorphTo]` / `#[MorphMany]` attribute support.
- **Action Test Stubs**: Pre-built request/response assertions for custom Actions.

### 📜 v0.6.0 (Governance)
- **`#[Policy]` Integration**: Automatic mapping of Domain policies to API authorization.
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
