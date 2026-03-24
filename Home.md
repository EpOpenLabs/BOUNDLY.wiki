# 🪄 Welcome to the BOUNDLY Wiki

**BOUNDLY** is a high-performance PHP framework based on **Metadata-Driven Architecture** and **Convention-over-Configuration**. It eliminates boilerplate code by using PHP 8+ **Attributes** as the single source of truth for your infrastructure.

> *Define your Domain. BOUNDLY handles the rest.*

---

## 🧭 Navigation

### 🚀 Getting Started
- [[Installation]]: How to get BOUNDLY up and running.
- [[Architecture]]: Understanding the Pure DDD folder structure.
- [[CLI-Commands]]: Reference for `core:watch`, `core:migrate`, `core:cache`, and `core:docs`.
- [[Automated-Testing]]: How to write tests for your Actions and Entities.

### 🧬 Core Concepts
- [[Installation]]: How to get BOUNDLY up and running.
- [[Architecture]]: Understanding the Pure DDD folder structure.
- [[Entity-Definition]]: Defining your domain entities with schema attributes.
- [[Relations-Definition]]: All relationship types (BelongsTo, HasMany, ManyToMany, Polymorphic).
- [[Action-Definition]]: Declaring API endpoints on your use cases.
- [[DTOs]]: Data Transfer Objects pattern for clean Action-to-Domain communication.
- [[Query-Engine]]: Powerful filtering, sorting, pagination, and eager loading.
- [[Behavioral-Traits]]: Using `#[Auditable]`, `#[SoftDelete]`, `#[TenantAware]`, `#[Authorize]`, and more.
- [[Security-Attributes]]: Using `#[Hidden]`, `#[Encrypted]`, `#[Hashed]`, and `#[RateLimit]`.
- [[Validation-Attributes]]: Comprehensive data validation with 40+ built-in validators.
- [[Configuration]]: All configuration options explained.

### 🏭 Production Features (v0.9.0)
- [[Health-Checks]]: Monitor service health with `/health`, `/health/liveness`, `/health/readiness`.
- [[Logging]]: Structured logging with request correlation IDs and audit trails.
- [[Cache]]: Response caching with automatic invalidation.
- [[Exception-Handling]]: Standardized API responses and error codes.

### 🔐 Security (v0.9.0)
- [[Security-Attributes]]: Updated with IP Access Control, HMAC Signing, and Tier Throttling.

### 🚀 Deployment
- [[Production-Checklist]]: Pre-deployment checklist, deploy strategies, and monitoring hooks.

---

## 🤝 Community & Support
- [[Contributing]]: How to help grow the project.
- [[Roadmap]]: What's coming next for BOUNDLY.
- [GitHub Repository](https://github.com/EpOpenLabs/BOUNDLY)

---

## 📊 Current Version

**BOUNDLY v0.9.0** - Production Readiness & Advanced Security

- 218+ passing tests
- PHPStan Level 5 with 0 errors
- Complete security suite with HMAC, IP controls, and tier throttling

---

**Made with ❤️ by [EpOpenLabs](https://github.com/EpOpenLabs)**
