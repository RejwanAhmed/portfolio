
# Developer Portfolio – Laravel + Inertia + Vue 3

A full-stack personal portfolio web application with an admin dashboard for managing all content. Built with Laravel 11, Inertia.js, Vue 3, and Tailwind CSS. Supports multiple switchable front-end templates (Classic, Aurora).

---

## Features

**Public Portfolio**
- About Me section with profile information
- Skills showcase
- Work experience timeline
- Education history
- Projects gallery with images
- Blog posts (featured on homepage)
- CV download
- Contact form with email notification

**Admin Dashboard**
- Manage skills, experience, education, projects, blogs, and CV
- Job application tracker with phase/status management
- Template switcher (Classic / Aurora)
- Profile and account settings

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 11, PHP 8.2+ |
| Frontend | Vue 3, Inertia.js, Tailwind CSS |
| Auth | Laravel Breeze |
| Routing | Ziggy (client-side Laravel routes) |
| Navigation | Diglactic Breadcrumbs |
| Build Tool | Vite |
| Database | MySQL |

---

## Requirements

- **PHP**: ^8.2
- **Laravel**: ^11.x
- **Composer**: ^2.x
- **Node.js**: ^18.x or ^20.x
- **NPM**: ^9.x
- **Database**: MySQL

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/RejwanAhmed/portfolio.git
cd portfolio
```

### 2. Install dependencies

```bash
composer install
npm install
```

### 3. Configure environment

```bash
cp .env.example .env
```

Update `.env` with your database and mail credentials:

```env
DB_DATABASE=your_db
DB_USERNAME=your_user
DB_PASSWORD=your_pass

MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your@gmail.com
MAIL_PASSWORD=your_app_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=your@gmail.com
MAIL_FROM_NAME="Your Name"
```

### 4. Set up the application

```bash
php artisan key:generate
php artisan migrate --seed
```

### 5. Start development server

```bash
php artisan serve
npm run dev
```

Visit: [http://localhost:8000](http://localhost:8000)

---

## Project Structure

```
app/
├── Http/Controllers/   # Auth, Blog, CV, Education, Experience,
│                       # Home, JobApplication, Project, Skill, Template
├── Models/             # Blog, Contact, Cv, Education, Experience,
│                       # JobApplication, Project, Skill, User
├── Services/           # Business logic layer for each domain
└── Mail/               # ContactMail

resources/js/
└── Pages/
    ├── Templates/
    │   ├── Classic/    # Classic portfolio template
    │   └── Aurora/     # Aurora portfolio template
    ├── Blog/
    ├── Project/
    ├── Skill/
    └── ...             # Other admin pages
```
