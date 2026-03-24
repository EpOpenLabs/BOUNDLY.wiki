# 🚀 Installation Guide

BOUNDLY is designed for **modern PHP development**. Install via Composer or clone the repository.

---

## 🛠️ Requirements

- **PHP 8.3+**
- **Composer** (The dependency manager)
- **Laravel 13+** (As the underlying engine, hidden in Infrastructure)
- **Git** (For cloning, optional)
- **A Database** (MySQL, PostgreSQL, or SQLite)

---

## 📦 Option 1: Composer (Recommended)

```bash
composer create-project epolabs/boundly my-project
cd my-project
```

---

## 🔥 Option 2: Git Clone

### 1. Clone the project
```bash
git clone https://github.com/EpOpenLabs/BOUNDLY.git my-project
cd my-project
```

### 2. Install dependencies
```bash
composer install
```

---

## ⚙️ Setup

### 1. Environment
```bash
cp .env.example .env
php artisan key:generate
```

### 2. Database configuration
Edit `.env`:
```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_DATABASE=boundly_app
DB_USERNAME=root
DB_PASSWORD=secret
```

### 3. Start development
```bash
php artisan core:watch
```

*Wait for the scan to finish and your API will be live!* ✨

---

## 📦 Troubleshooting

| Issue | Resolution |
|-------|------------|
| `php` not found | Ensure PHP is in your system PATH. |
| `artisan core` commands missing | Check that your `Infrastructure/` directory exists and providers are registered. |
| Connection refused | Verify your database credentials in `.env`. |

---

**Next Step:** [[Architecture]] 🏛️
