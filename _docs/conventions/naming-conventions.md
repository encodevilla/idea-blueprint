# Naming Conventions

**Version:** 1.0.0
**Last Updated:** 2025-12-18
**Status:** Official Standard

---

## Overview

This document establishes naming standards for all code in projects built with this starter repository. Consistent naming improves readability, maintainability, and team collaboration.

---

## General Principles

1. **Be descriptive** - Names should reveal intent
2. **Be consistent** - Follow patterns throughout the codebase
3. **Avoid abbreviations** - Unless universally understood (ID, URL, API)
4. **Use proper casing** - Follow language/framework conventions
5. **Context matters** - Folder structure provides context, avoid redundancy

---

## PHP & Laravel Naming

### Classes

**Convention:** PascalCase

```php
// ✅ Good
class ProjectService {}
class UserPolicy {}
class CreateInvoice {}

// ❌ Bad
class project_service {}
class userPolicy {}
class create_invoice {}
```

### Methods & Functions

**Convention:** camelCase

```php
// ✅ Good
public function createProject() {}
public function calculateTotal() {}
protected function validateInput() {}

// ❌ Bad
public function CreateProject() {}
public function calculate_total() {}
protected function ValidateInput() {}
```

### Variables

**Convention:** camelCase

```php
// ✅ Good
$projectName = 'New Project';
$userId = 123;
$isActive = true;

// ❌ Bad
$ProjectName = 'New Project';
$user_id = 123;
$is_active = true;
```

### Constants

**Convention:** UPPER_SNAKE_CASE

```php
// ✅ Good
const MAX_UPLOAD_SIZE = 1024;
const DEFAULT_TIMEZONE = 'UTC';

// ❌ Bad
const maxUploadSize = 1024;
const defaultTimezone = 'UTC';
```

---

## Livewire Components

### Class Names

**Convention:** Feature folder (PascalCase) + Action verb (PascalCase)

```php
// ✅ Good - Folder provides context
app/Livewire/Projects/List.php
namespace App\Livewire\Projects;
class List extends Component {}

app/Livewire/Projects/Tasks/Complete.php
namespace App\Livewire\Projects\Tasks;
class Complete extends Component {}

// ❌ Bad - Redundant naming
app/Livewire/Projects/ListProjects.php
namespace App\Livewire\Projects;
class ListProjects extends Component {}
```

### Standard Action Verbs

Use these standard verbs for CRUD operations:

| Action | Class Name | Purpose |
|--------|------------|---------|
| List/Index | `List.php` | Display list of items |
| Create | `Create.php` | Create new item form |
| Edit | `Edit.php` | Edit existing item form |
| Show | `Show.php` | Display single item details |
| Delete | `Delete.php` | Delete confirmation (if complex) |

### Custom Action Verbs

For non-CRUD operations, use descriptive action verbs:

```php
// ✅ Good custom actions
Archive.php          // Archive a project
Restore.php          // Restore from archive
Export.php           // Export data
Import.php           // Import data
Duplicate.php        // Duplicate an item
Complete.php         // Mark as complete
Approve.php          // Approve submission
Publish.php          // Publish content
```

### Livewire View Names

**Convention:** kebab-case, mirror component structure

```php
// Component: App\Livewire\Projects\List
// View: resources/views/livewire/projects/list.blade.php

// Component: App\Livewire\Projects\Tasks\Complete
// View: resources/views/livewire/projects/tasks/complete.blade.php
```

### Livewire Wire Names

**Auto-generated from namespace:**

```php
// App\Livewire\Projects\List
<livewire:projects.list />

// App\Livewire\Projects\Tasks\Complete
<livewire:projects.tasks.complete :task="$task" />

// App\Livewire\Settings\Profile
<livewire:settings.profile />
```

---

## Models

### Model Names

**Convention:** Singular PascalCase

```php
// ✅ Good
class User extends Model {}
class Project extends Model {}
class Task extends Model {}
class BlogPost extends Model {}

// ❌ Bad
class Users extends Model {}
class project extends Model {}
class blog_post extends Model {}
```

### Table Names

**Convention:** Plural snake_case (Laravel default)

```php
// Model: User
// Table: users

// Model: Project
// Table: projects

// Model: BlogPost
// Table: blog_posts

// Explicitly set if needed:
protected $table = 'blog_posts';
```

### Model Relationships

**Convention:** Match relationship type

```php
// ✅ Good
// One-to-many
public function tasks()        // Plural - returns many
{
    return $this->hasMany(Task::class);
}

// Belongs to
public function project()      // Singular - returns one
{
    return $this->belongsTo(Project::class);
}

// Many-to-many
public function users()        // Plural - returns many
{
    return $this->belongsToMany(User::class);
}

// ❌ Bad
public function task()         // Should be plural
{
    return $this->hasMany(Task::class);
}

public function projects()     // Should be singular
{
    return $this->belongsTo(Project::class);
}
```

### Pivot Table Names

**Convention:** Alphabetical singular snake_case

```php
// Models: Project, User
// Pivot: project_user (not user_project)

// Models: Role, User
// Pivot: role_user
```

---

## Services

### Service Names

**Convention:** Feature + "Service"

```php
// ✅ Good
app/Services/Projects/ProjectService.php
app/Services/Projects/ProjectExportService.php
app/Services/Billing/InvoiceGenerator.php

namespace App\Services\Projects;
class ProjectService {}
class ProjectExportService {}

// ❌ Bad
app/Services/ProjectsService.php     // Plural
app/Services/Projects/Service.php    // Too generic
app/Services/ExportProjects.php      // Action first
```

### Service Methods

**Convention:** Action verb + noun

```php
// ✅ Good
public function createProject(array $data): Project {}
public function updateProject(Project $project, array $data): Project {}
public function deleteProject(Project $project): bool {}
public function exportToExcel(Project $project): string {}

// ❌ Bad
public function create(array $data) {}     // What are we creating?
public function update(Project $project) {} // Missing action clarity
public function excel(Project $project) {}  // Unclear action
```

---

## Policies

### Policy Names

**Convention:** Model name + "Policy"

```php
// ✅ Good
app/Policies/ProjectPolicy.php
app/Policies/TaskPolicy.php
app/Policies/BlogPostPolicy.php

// ❌ Bad
app/Policies/ProjectsPolicy.php    // Plural
app/Policies/Policy.php            // Too generic
```

### Policy Methods

**Convention:** Standard Laravel abilities

```php
// Standard CRUD abilities
public function viewAny(User $user): bool {}
public function view(User $user, Project $project): bool {}
public function create(User $user): bool {}
public function update(User $user, Project $project): bool {}
public function delete(User $user, Project $project): bool {}
public function restore(User $user, Project $project): bool {}
public function forceDelete(User $user, Project $project): bool {}

// Custom abilities
public function archive(User $user, Project $project): bool {}
public function publish(User $user, Project $project): bool {}
```

---

## Filament Resources

### Resource Names

**Convention:** Model name + "Resource"

```php
// ✅ Good
app/Filament/Resources/UserResource.php
app/Filament/Resources/ProjectResource.php

// ❌ Bad
app/Filament/Resources/UsersResource.php   // Plural
app/Filament/Resources/User.php            // Missing suffix
```

---

## Migrations

### Migration Names

**Convention:** Laravel conventions

```php
// Creating tables
2024_01_01_000000_create_users_table.php
2024_01_02_000000_create_projects_table.php

// Modifying tables
2024_01_03_000000_add_status_to_projects_table.php
2024_01_04_000000_rename_description_to_summary_in_projects_table.php

// Adding foreign keys
2024_01_05_000000_add_foreign_keys_to_tasks_table.php
```

### Migration Patterns

```php
// ✅ Good
Schema::create('projects', function (Blueprint $table) {
    $table->id();                          // Primary key
    $table->string('name');
    $table->foreignId('user_id')          // Foreign key
          ->constrained()
          ->cascadeOnDelete();
    $table->timestamps();                  // created_at, updated_at
    $table->softDeletes();                 // deleted_at
});

// ❌ Bad
Schema::create('project', function (Blueprint $table) {  // Should be plural
    $table->integer('id');                               // Use id() instead
    $table->string('ProjectName');                       // Use snake_case
});
```

---

## Blade Templates

### Template Names

**Convention:** kebab-case

```blade
{{-- ✅ Good --}}
resources/views/layouts/app.blade.php
resources/views/projects/list.blade.php
resources/views/components/button.blade.php

{{-- ❌ Bad --}}
resources/views/ProjectsList.blade.php
resources/views/projects_list.blade.php
```

### Blade Components

**Convention:** kebab-case for usage, PascalCase for class

```php
// Component class
app/View/Components/PrimaryButton.php
namespace App\View\Components;
class PrimaryButton extends Component {}

// Template
resources/views/components/primary-button.blade.php

// Usage
<x-primary-button>Click Me</x-primary-button>
```

---

## Routes

### Route Names

**Convention:** dot notation, resource-based

```php
// ✅ Good
Route::get('/projects', List::class)->name('projects.list');
Route::get('/projects/create', Create::class)->name('projects.create');
Route::get('/projects/{project}', Show::class)->name('projects.show');

// Nested resources
Route::get('/projects/{project}/tasks', TaskList::class)
    ->name('projects.tasks.list');

// ❌ Bad
Route::get('/projects', List::class)->name('list_projects');
Route::get('/projects', List::class)->name('Projects.List');
```

---

## Database Columns

### Column Names

**Convention:** snake_case

```php
// ✅ Good
$table->string('first_name');
$table->string('email_address');
$table->timestamp('published_at')->nullable();
$table->boolean('is_active')->default(true);

// ❌ Bad
$table->string('FirstName');
$table->string('emailAddress');
$table->timestamp('PublishedAt');
```

### Boolean Columns

**Convention:** Prefix with "is_" or "has_"

```php
// ✅ Good
$table->boolean('is_active');
$table->boolean('is_published');
$table->boolean('has_subscription');
$table->boolean('has_verified_email');

// ❌ Bad
$table->boolean('active');      // Ambiguous
$table->boolean('published');   // Could be timestamp
```

### Timestamp Columns

**Convention:** Suffix with "_at"

```php
// ✅ Good
$table->timestamp('published_at');
$table->timestamp('completed_at');
$table->timestamp('archived_at');

// ❌ Bad
$table->timestamp('publish_date');
$table->timestamp('completion');
```

### Foreign Keys

**Convention:** Model name (singular) + "_id"

```php
// ✅ Good
$table->foreignId('user_id')->constrained();
$table->foreignId('project_id')->constrained();
$table->foreignId('parent_id')->constrained('projects');

// ❌ Bad
$table->foreignId('users_id');      // Plural
$table->foreignId('userId');        // camelCase
$table->foreignId('project');       // Missing _id
```

---

## Configuration Files

### Config Keys

**Convention:** snake_case

```php
// config/app.php
// ✅ Good
'app_name' => env('APP_NAME', 'Laravel'),
'timezone' => 'UTC',
'max_upload_size' => 10240,

// ❌ Bad
'appName' => env('APP_NAME'),
'TimeZone' => 'UTC',
```

---

## Environment Variables

### Variable Names

**Convention:** UPPER_SNAKE_CASE

```bash
# .env
# ✅ Good
APP_NAME="My Application"
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
STRIPE_SECRET_KEY=sk_test_xxx

# ❌ Bad
appName="My Application"
db-connection=mysql
stripeSecretKey=sk_test_xxx
```

---

## Test Files

### Test Names

**Convention:** Test what is being tested + "Test"

```php
// ✅ Good
tests/Feature/Projects/ListTest.php
tests/Feature/Auth/LoginTest.php
tests/Unit/Services/ProjectServiceTest.php

namespace Tests\Feature\Projects;
class ListTest extends TestCase {}

// ❌ Bad
tests/Feature/ProjectsTest.php      // Too generic
tests/Feature/TestProjects.php      // Wrong suffix position
```

### Test Methods

**Convention:** test_ prefix or @test annotation

```php
// ✅ Good
public function test_user_can_create_project() {}
public function test_guest_cannot_view_projects() {}
public function test_project_requires_name() {}

// Or with annotation:
/** @test */
public function user_can_create_project() {}

// ❌ Bad
public function createProject() {}           // Missing test_ prefix
public function testUserCanCreateProject() {} // Unclear (camelCase)
```

---

## JavaScript & CSS

### JavaScript Variables

**Convention:** camelCase

```javascript
// ✅ Good
const projectName = 'New Project';
const userId = 123;
let isActive = true;

// ❌ Bad
const ProjectName = 'New Project';
const user_id = 123;
```

### CSS Classes

**Convention:** kebab-case (Tailwind style)

```html
<!-- ✅ Good -->
<div class="project-card bg-white rounded-lg shadow-md">

<!-- ❌ Bad -->
<div class="projectCard bg-white">
<div class="project_card bg-white">
```

---

## Summary Quick Reference

| Type | Convention | Example |
|------|------------|---------|
| PHP Class | PascalCase | `ProjectService` |
| PHP Method | camelCase | `createProject()` |
| PHP Variable | camelCase | `$projectName` |
| PHP Constant | UPPER_SNAKE_CASE | `MAX_SIZE` |
| Livewire Component | Feature/Action | `Projects/List.php` |
| Model | Singular PascalCase | `Project` |
| Table | Plural snake_case | `projects` |
| Column | snake_case | `created_at` |
| Foreign Key | model_id | `project_id` |
| Policy | ModelPolicy | `ProjectPolicy` |
| Service | FeatureService | `ProjectService` |
| Migration | descriptive_snake | `create_projects_table` |
| Blade Template | kebab-case | `project-card.blade.php` |
| Route Name | dot.notation | `projects.list` |
| Config Key | snake_case | `max_upload_size` |
| Env Variable | UPPER_SNAKE_CASE | `DB_HOST` |
| Test Class | WhatTest | `ListTest` |
| Test Method | test_description | `test_user_can_login` |

---

## Exceptions & Special Cases

### When to Break Rules

1. **Framework conventions** - Always follow Laravel/Filament conventions
2. **Third-party packages** - Match their naming when integrating
3. **Legacy databases** - When working with existing schema
4. **Team standards** - If your team has established different standards

**Document exceptions in:** `_docs/decisions/`

---

## Related Documents

- [Directory Structure](_docs/conventions/directory-structure.md)
- [Coding Standards](_docs/conventions/coding-standards.md)
- [Laravel Documentation - Naming Conventions](https://laravel.com/docs/eloquent#eloquent-model-conventions)

---

**Questions or suggestions?** Update this document and log changes in `_docs/CHANGELOG.md`
