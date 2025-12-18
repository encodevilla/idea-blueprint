# Official Directory Structure

**Version:** 1.0.0
**Last Updated:** 2025-12-18
**Status:** Official Standard

---

## Overview

This document defines the official directory structure for all projects built with this starter repository. The structure is designed to:

- ✅ Bridge planning documentation with production code
- ✅ Follow Laravel + Livewire + Filament best practices
- ✅ Scale from MVP to production
- ✅ Support feature-based organization
- ✅ Keep business logic separate from presentation

---

## Complete Directory Structure

```
your-idea-name/
│
├── 📁 _docs/                          # All planning & documentation
│   ├── 01-documentation/              # Phase 1: Core planning
│   │   ├── 01-idea.md                # Problem, solution, value prop
│   │   ├── 02-features.md            # Feature breakdown
│   │   ├── 03-audience.md            # Target users & personas
│   │   ├── 04-mvp.md                 # MVP scope definition
│   │   └── 05-user-stories.md        # User stories & acceptance criteria
│   │
│   ├── 02-design/                     # Phase 2: UI/UX design
│   │   ├── wireframes.html           # Low-fidelity layouts
│   │   ├── mockups.html              # High-fidelity designs
│   │   ├── components.html           # UI component library
│   │   └── assets/                   # Images, logos, etc.
│   │       └── .gitkeep
│   │
│   ├── 03-database/                   # Phase 3: Data structure
│   │   ├── schema.md                 # Complete database schema
│   │   ├── erd.md                    # Entity relationship diagram
│   │   └── sample-data.md            # Realistic sample data
│   │
│   ├── 04-architecture/               # Phase 4: Technical decisions
│   │   ├── tech-stack.md             # Technology choices & rationale
│   │   ├── api-design.md             # API endpoints & contracts
│   │   └── deployment.md             # Hosting & deployment strategy
│   │
│   ├── conventions/                   # Coding standards & practices
│   │   ├── directory-structure.md    # This file
│   │   ├── naming-conventions.md     # File & class naming standards
│   │   ├── coding-standards.md       # PHP, Blade, Livewire best practices
│   │   └── testing.md                # Testing guidelines
│   │
│   ├── decisions/                     # Architecture Decision Records (ADR)
│   │   ├── 001-why-filament.md       # Why Laravel + Livewire + Filament
│   │   └── 002-directory-structure.md # Directory organization rationale
│   │
│   ├── AI_WORKFLOW.md                # Step-by-step AI prompts
│   └── CHANGELOG.md                  # Documentation changes log
│
├── 📁 app/                            # Laravel Application Code
│   ├── Console/
│   │   ├── Commands/                 # Custom Artisan commands
│   │   │   └── .gitkeep
│   │   └── Kernel.php
│   │
│   ├── Exceptions/
│   │   └── Handler.php               # Global exception handler
│   │
│   ├── Filament/                     # Filament Admin Panels
│   │   ├── Resources/                # Auto-generated CRUD resources
│   │   │   ├── UserResource.php
│   │   │   └── UserResource/
│   │   │       ├── Pages/
│   │   │       │   ├── CreateUser.php
│   │   │       │   ├── EditUser.php
│   │   │       │   └── ListUsers.php
│   │   │       └── RelationManagers/
│   │   │
│   │   ├── Pages/                    # Custom Filament pages
│   │   │   └── Dashboard.php
│   │   │
│   │   └── Widgets/                  # Dashboard widgets
│   │       └── StatsOverview.php
│   │
│   ├── Http/
│   │   ├── Controllers/              # Keep minimal (Livewire handles most)
│   │   │   └── Controller.php
│   │   ├── Middleware/
│   │   │   └── Authenticate.php
│   │   └── Requests/                 # Form validation requests
│   │       └── .gitkeep
│   │
│   ├── Livewire/                     # Frontend Livewire components
│   │   ├── Auth/
│   │   │   ├── Login.php             # App\Livewire\Auth\Login
│   │   │   ├── Register.php
│   │   │   └── ResetPassword.php
│   │   │
│   │   ├── Dashboard/
│   │   │   └── Overview.php          # App\Livewire\Dashboard\Overview
│   │   │
│   │   ├── Projects/                 # Feature: Projects
│   │   │   ├── List.php              # App\Livewire\Projects\List
│   │   │   ├── Create.php            # App\Livewire\Projects\Create
│   │   │   ├── Edit.php              # App\Livewire\Projects\Edit
│   │   │   ├── Show.php              # App\Livewire\Projects\Show
│   │   │   ├── Archive.php           # Custom action
│   │   │   └── Tasks/                # Nested feature
│   │   │       ├── List.php          # App\Livewire\Projects\Tasks\List
│   │   │       ├── Create.php
│   │   │       ├── Edit.php
│   │   │       └── Complete.php
│   │   │
│   │   └── Settings/
│   │       ├── Profile.php
│   │       └── Preferences.php
│   │
│   ├── Models/                       # Eloquent models
│   │   ├── User.php
│   │   ├── Project.php
│   │   └── Task.php
│   │
│   ├── Policies/                     # Authorization policies
│   │   ├── ProjectPolicy.php
│   │   └── TaskPolicy.php
│   │
│   ├── Providers/
│   │   ├── AppServiceProvider.php
│   │   ├── AuthServiceProvider.php
│   │   ├── EventServiceProvider.php
│   │   └── FilamentServiceProvider.php
│   │
│   ├── Services/                     # Business logic (keep out of controllers)
│   │   ├── Projects/
│   │   │   ├── ProjectService.php    # CRUD operations
│   │   │   └── ProjectExportService.php # Export to PDF/Excel
│   │   ├── Tasks/
│   │   │   └── TaskService.php
│   │   └── Billing/
│   │       ├── StripeService.php
│   │       └── InvoiceGenerator.php
│   │
│   ├── Helpers/                      # Custom helper functions
│   │   └── helpers.php               # String, date, formatting helpers
│   │
│   ├── Traits/                       # Reusable traits
│   │   ├── HasUuid.php
│   │   └── Searchable.php
│   │
│   └── View/
│       └── Components/               # Blade components
│           ├── Alert.php
│           ├── Modal.php
│           └── DataTable.php
│
├── 📁 bootstrap/
│   ├── app.php                       # Application bootstrap
│   └── cache/                        # Bootstrap cache
│
├── 📁 config/                        # Laravel config files
│   ├── app.php
│   ├── auth.php
│   ├── database.php
│   ├── filament.php                  # Filament configuration
│   ├── livewire.php                  # Livewire configuration
│   └── services.php
│
├── 📁 database/
│   ├── factories/                    # Model factories for testing
│   │   ├── UserFactory.php
│   │   └── ProjectFactory.php
│   │
│   ├── migrations/                   # Database migrations (version controlled)
│   │   ├── 2024_01_01_000000_create_users_table.php
│   │   └── 2024_01_02_000000_create_projects_table.php
│   │
│   └── seeders/                      # Database seeders
│       ├── DatabaseSeeder.php
│       └── DevelopmentSeeder.php     # Seed with realistic dev data
│
├── 📁 public/                        # Web root (DocumentRoot)
│   ├── index.php                     # Laravel entry point
│   ├── .htaccess                     # Apache rewrite rules
│   ├── robots.txt
│   ├── favicon.ico
│   └── storage/                      # Symlink to storage/app/public
│
├── 📁 resources/
│   ├── css/
│   │   └── app.css                   # Tailwind CSS
│   │
│   ├── js/
│   │   └── app.js                    # Alpine.js + custom JS
│   │
│   └── views/                        # Blade templates
│       ├── layouts/
│       │   ├── app.blade.php         # Main app layout
│       │   └── guest.blade.php       # Guest layout (login, register)
│       │
│       ├── livewire/                 # Livewire component views
│       │   ├── auth/
│       │   │   ├── login.blade.php
│       │   │   ├── register.blade.php
│       │   │   └── reset-password.blade.php
│       │   │
│       │   ├── dashboard/
│       │   │   └── overview.blade.php
│       │   │
│       │   ├── projects/
│       │   │   ├── list.blade.php
│       │   │   ├── create.blade.php
│       │   │   ├── edit.blade.php
│       │   │   ├── show.blade.php
│       │   │   ├── archive.blade.php
│       │   │   └── tasks/
│       │   │       ├── list.blade.php
│       │   │       ├── create.blade.php
│       │   │       ├── edit.blade.php
│       │   │       └── complete.blade.php
│       │   │
│       │   └── settings/
│       │       ├── profile.blade.php
│       │       └── preferences.blade.php
│       │
│       ├── components/               # Blade components
│       │   ├── button.blade.php
│       │   ├── input.blade.php
│       │   ├── card.blade.php
│       │   └── modal.blade.php
│       │
│       └── welcome.blade.php         # Landing page
│
├── 📁 routes/
│   ├── web.php                       # Web routes (Livewire mostly handles this)
│   ├── api.php                       # API routes (if needed)
│   ├── console.php                   # Artisan commands
│   └── channels.php                  # Broadcast channels
│
├── 📁 storage/
│   ├── app/
│   │   ├── public/                   # Public file uploads (symlinked to public/storage)
│   │   └── private/                  # Private files
│   ├── framework/
│   │   ├── cache/
│   │   ├── sessions/
│   │   └── views/
│   ├── logs/
│   │   └── laravel.log
│   └── livewire-tmp/                 # Livewire file uploads
│
├── 📁 tests/
│   ├── Feature/                      # Feature tests
│   │   ├── Auth/
│   │   │   ├── LoginTest.php
│   │   │   └── RegisterTest.php
│   │   └── Projects/
│   │       ├── ListTest.php
│   │       ├── CreateTest.php
│   │       └── Tasks/
│   │           └── CompleteTest.php
│   │
│   ├── Unit/                         # Unit tests
│   │   └── Services/
│   │       └── ProjectServiceTest.php
│   │
│   ├── TestCase.php
│   └── CreatesApplication.php
│
├── 📁 scripts/                       # Deployment & utility scripts
│   ├── deploy.sh                     # Deployment script
│   ├── backup.sh                     # Database backup
│   └── setup-dev.sh                  # Dev environment setup
│
├── 📁 .github/                       # GitHub specific
│   └── workflows/
│       ├── tests.yml                 # Run tests on PR
│       └── deploy.yml                # Auto-deploy on merge
│
├── .env                              # Environment variables (DO NOT COMMIT)
├── .env.example                      # Template for .env
├── .gitignore                        # Git ignore rules
├── .gitattributes                    # Git attributes
├── artisan                           # Laravel CLI
├── composer.json                     # PHP dependencies
├── composer.lock                     # Locked PHP dependencies
├── package.json                      # NPM dependencies (Tailwind, Alpine)
├── package-lock.json                 # Locked NPM dependencies
├── phpunit.xml                       # PHPUnit configuration
├── tailwind.config.js                # Tailwind customization
├── vite.config.js                    # Asset bundling
├── README.md                         # Project overview & setup (single source of truth)
├── CHANGELOG.md                      # Track changes between versions
├── PROGRESS.md                       # Your progress tracker
└── LICENSE                           # Project license
```

---

## Key Organizational Principles

### 1. Documentation First (`_docs/`)

**Why underscore prefix?**
- ✅ Visual distinction from application code
- ✅ Appears at top of directory listings
- ✅ Follows conventions like `_ide_helper.php`
- ✅ Build tools automatically skip underscore-prefixed directories
- ✅ No PSR-4 autoloading conflicts

**What goes here:**
- All planning documentation (phases 1-4)
- Coding conventions and standards
- Architecture decision records
- Design files (wireframes, mockups)

### 2. Feature-Based Livewire Organization

**Structure:**
```
app/Livewire/
└── [Feature]/
    ├── List.php         # Not ListFeature.php (folder provides context)
    ├── Create.php       # Not CreateFeature.php
    ├── Edit.php
    └── Show.php
```

**Benefits:**
- Folder name provides context (no redundancy)
- Easy to refactor (rename folder, not all files)
- Clean namespaces: `App\Livewire\Projects\List`
- Scales well with nested features

**Standard action verbs:**
- `List.php` - Index/list view
- `Create.php` - Create form
- `Edit.php` - Edit form
- `Show.php` - Detail/view page
- `Delete.php` - Delete confirmation (if complex)
- Custom: `Archive.php`, `Restore.php`, `Export.php`, etc.

### 3. Mirror View Structure

**Livewire components and views mirror each other:**

```
app/Livewire/Projects/List.php
→ resources/views/livewire/projects/list.blade.php

app/Livewire/Projects/Tasks/Complete.php
→ resources/views/livewire/projects/tasks/complete.blade.php
```

**Livewire auto-wiring:**
- `App\Livewire\Projects\List` → `livewire.projects.list`
- `App\Livewire\Projects\Tasks\Complete` → `livewire.projects.tasks.complete`

### 4. Business Logic in Services

**Keep Livewire components thin:**

```
app/Livewire/Projects/Create.php
→ Handles user input, validation, UI state

app/Services/Projects/ProjectService.php
→ Contains business logic for creating projects
```

**Service structure:**
```
app/Services/
└── [Feature]/
    ├── [Feature]Service.php       # Main CRUD operations
    └── [Feature][Action]Service.php # Specific actions (Export, Import, etc.)
```

### 5. Filament Admin Separate from Public UI

```
/admin                              # Filament routes
└── app/Filament/Resources/        # Internal admin CRUD

/                                   # Public routes
└── app/Livewire/                  # Customer-facing UI
```

**Why?**
- Admin panels often have different design requirements
- Easier to lock down admin routes
- Clear separation of concerns

---

## Nested Features Example

### Example: Projects with Tasks

```
app/Livewire/
└── Projects/
    ├── List.php              # App\Livewire\Projects\List
    ├── Create.php            # App\Livewire\Projects\Create
    ├── Edit.php              # App\Livewire\Projects\Edit
    ├── Show.php              # App\Livewire\Projects\Show
    └── Tasks/                # Nested feature: Tasks within Projects
        ├── List.php          # App\Livewire\Projects\Tasks\List
        ├── Create.php        # App\Livewire\Projects\Tasks\Create
        ├── Edit.php          # App\Livewire\Projects\Tasks\Edit
        └── Complete.php      # App\Livewire\Projects\Tasks\Complete

resources/views/livewire/
└── projects/
    ├── list.blade.php
    ├── create.blade.php
    ├── edit.blade.php
    ├── show.blade.php
    └── tasks/
        ├── list.blade.php
        ├── create.blade.php
        ├── edit.blade.php
        └── complete.blade.php

app/Models/
├── Project.php
└── Task.php

app/Services/Projects/
├── ProjectService.php
└── TaskService.php

app/Policies/
├── ProjectPolicy.php
└── TaskPolicy.php
```

**Usage in Blade:**
```blade
{{-- List all projects --}}
<livewire:projects.list />

{{-- Show tasks for a project --}}
<livewire:projects.tasks.list :project="$project" />

{{-- Complete a task --}}
<livewire:projects.tasks.complete :task="$task" />
```

---

## Files to Never Commit

**Add to `.gitignore`:**
```gitignore
# Environment & secrets
.env
.env.backup
.env.production

# Dependencies
/node_modules
/vendor

# IDE
.idea/
.vscode/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Laravel
/public/hot
/public/storage
/storage/*.key
.phpunit.result.cache
Homestead.json
Homestead.yaml
npm-debug.log
yarn-error.log

# Build assets
/public/build
/public/css
/public/js

# Livewire
/storage/livewire-tmp/*
```

---

## Alternative: Modular Structure (Advanced)

**For complex apps with many bounded contexts:**

```
app/Modules/
├── Auth/
│   ├── Models/
│   ├── Livewire/
│   ├── Services/
│   └── Views/
├── Projects/
│   ├── Models/
│   │   └── Project.php
│   ├── Livewire/
│   │   ├── List.php
│   │   └── Create.php
│   ├── Services/
│   │   └── ProjectService.php
│   ├── Policies/
│   │   └── ProjectPolicy.php
│   └── Views/
└── Billing/
    └── ...
```

**Use this when:**
- You have 10+ distinct feature areas
- Features are truly independent
- You need strong module boundaries

**Don't use for:**
- Small MVPs
- First versions of apps
- When features are tightly coupled

---

## Evolution Strategy

### Phase 1: MVP (Start Simple)
```
app/
├── Livewire/          # Few components
├── Models/            # Basic models
└── Services/          # Minimal business logic
```

### Phase 2: Growth (Add Structure)
```
app/
├── Livewire/          # Feature-based folders
├── Models/            # More models
├── Services/          # Service layer for each feature
├── Policies/          # Authorization
└── Traits/            # Reusable behavior
```

### Phase 3: Scale (Consider Modules)
```
app/
└── Modules/           # Domain-driven design
    ├── Feature1/
    ├── Feature2/
    └── Feature3/
```

**Don't over-engineer early!** Start with the standard structure and refactor when pain points emerge.

---

## Common Mistakes to Avoid

### ❌ Don't Do This:
```
app/Livewire/
├── ListProjects.php          # Redundant naming
├── CreateProject.php
└── EditProject.php

app/Services/
└── ProjectService.php        # Too much in one file
```

### ✅ Do This Instead:
```
app/Livewire/Projects/
├── List.php                  # Clean, contextual
├── Create.php
└── Edit.php

app/Services/Projects/
├── ProjectService.php        # CRUD operations
└── ProjectExportService.php  # Specific concern
```

---

## Directory Creation Checklist

When starting a new Laravel project with this structure:

- [ ] Install Laravel
- [ ] Create `_docs/` structure
- [ ] Move planning docs to `_docs/`
- [ ] Set up Livewire feature folders in `app/Livewire/`
- [ ] Create corresponding view folders in `resources/views/livewire/`
- [ ] Set up `app/Services/` directory
- [ ] Configure `.gitignore` for Laravel + Livewire
- [ ] Create `scripts/` for deployment automation
- [ ] Set up GitHub Actions in `.github/workflows/`

---

## References

- [Laravel Directory Structure](https://laravel.com/docs/structure)
- [Livewire Best Practices](https://livewire.laravel.com/docs/best-practices)
- [Filament Documentation](https://filamentphp.com/docs)
- [PSR-4 Autoloading](https://www.php-fig.org/psr/psr-4/)

---

**Related Documents:**
- [Naming Conventions](_docs/conventions/naming-conventions.md)
- [Coding Standards](_docs/conventions/coding-standards.md)
- [Architecture Decision: Directory Structure](_docs/decisions/002-directory-structure.md)

---

**Questions or suggestions?** Update this document and log the change in `_docs/CHANGELOG.md`
