# ADR-002: Feature-Based Directory Organization with _docs Prefix

**Date:** 2025-12-18
**Status:** Accepted
**Decision Makers:** Repository Owner

---

## Context

As we standardize on Laravel + Livewire + Filament, we need to establish an official directory structure that:

1. Bridges planning documentation with production code
2. Scales from MVP to production applications
3. Follows Laravel best practices while adding opinionated improvements
4. Makes code easy to navigate and maintain
5. Reduces cognitive load when finding/organizing files

---

## Decision

We will adopt a **feature-based directory structure** with the following key principles:

### 1. Use `_docs/` for All Documentation

```
_docs/                      # Underscore prefix
├── 01-documentation/
├── 02-design/
├── 03-database/
├── 04-architecture/
├── conventions/
└── decisions/
```

### 2. Organize Livewire Components by Feature with Short Action Names

```
app/Livewire/
└── [Feature]/              # e.g., Projects
    ├── List.php            # NOT ListProjects.php
    ├── Create.php          # NOT CreateProject.php
    ├── Edit.php
    └── Show.php
```

**Namespace:** `App\Livewire\Projects\List` (folder provides context)

### 3. Mirror View Structure

```
resources/views/livewire/
└── projects/
    ├── list.blade.php      # Matches Projects\List.php
    ├── create.blade.php
    ├── edit.blade.php
    └── show.blade.php
```

### 4. Business Logic in Services Layer

```
app/Services/
└── [Feature]/
    ├── [Feature]Service.php        # Main CRUD operations
    └── [Feature][Action]Service.php # Specific concerns
```

---

## Rationale

### Why `_docs/` Instead of `docs/`?

**Considered Options:**
1. `docs/` - Standard convention
2. `_docs/` - Underscore prefix
3. Separate repository for documentation

**Decision:** Use `_docs/` prefix

**Reasons:**

1. **Visual Distinction**
   - Immediately signals "this is meta/documentation, not application code"
   - No confusion with auto-generated API docs or build output

2. **Directory Sorting**
   - Underscore-prefixed directories appear at the top of listings
   - Easy to find documentation quickly

3. **Tooling Compatibility**
   - Many build tools automatically skip `_` prefixed directories
   - Prevents documentation from being processed by build systems
   - No need for complex .gitignore or build exclusions

4. **Convention Alignment**
   - Follows patterns like `_ide_helper.php`, `__tests__`, `__mocks__`
   - Common in modern development workflows

5. **Namespace Safety**
   - No chance of PSR-4 autoloading conflicts
   - Clear separation from application code

**Trade-offs:**
- ❌ Less "standard" than plain `docs/`
- ✅ More semantic and intentional
- ✅ Better tooling support

### Why Feature-Based Livewire Organization?

**Problem with Type-Based Organization:**

```
app/Livewire/
├── ListProjects.php      # Redundant "Projects"
├── CreateProject.php     # Redundant "Project"
├── EditProject.php
├── ListTasks.php         # Redundant "Tasks"
└── CreateTask.php
```

Issues:
- Namespace: `App\Livewire\ListProjects` - says "Projects" twice
- All files at same level - hard to navigate with many features
- Renaming a feature requires renaming many files
- No clear feature boundaries

**Solution: Feature Folders with Action Names:**

```
app/Livewire/
├── Projects/
│   ├── List.php          # Clean, contextual
│   ├── Create.php
│   ├── Edit.php
│   └── Show.php
└── Tasks/
    ├── List.php
    └── Create.php
```

Benefits:
- Namespace: `App\Livewire\Projects\List` - clear and concise
- Features grouped together - easy navigation
- Rename feature = rename one folder
- Clear boundaries between features
- Scales beautifully with nested features

**Example with Nested Features:**

```
app/Livewire/Projects/
├── List.php              # App\Livewire\Projects\List
├── Create.php
└── Tasks/                # Nested feature
    ├── List.php          # App\Livewire\Projects\Tasks\List
    └── Complete.php
```

### Why Standard Action Verbs?

**Standard CRUD Actions:**
- `List.php` - Index/listing page
- `Create.php` - Create form
- `Edit.php` - Edit form
- `Show.php` - Detail view
- `Delete.php` - Delete confirmation (if complex)

**Custom Actions:**
- `Archive.php`, `Restore.php`, `Export.php`, `Import.php`, `Duplicate.php`

**Benefits:**
- Predictable naming across features
- Easy to understand component purpose
- Consistent with Laravel resource controller conventions
- New developers know exactly where to find things

### Why Services Layer?

**Problem:** Business logic in Livewire components or controllers

```php
// ❌ Bad: Logic in Livewire component
class CreateProject extends Component
{
    public function save()
    {
        // 50 lines of business logic here
        // Hard to test, reuse, or maintain
    }
}
```

**Solution:** Extract to Services

```php
// ✅ Good: Thin component
class Create extends Component
{
    public function save()
    {
        $this->validate();

        $project = app(ProjectService::class)
            ->createProject($this->form);

        return redirect()->route('projects.show', $project);
    }
}

// Business logic in testable service
class ProjectService
{
    public function createProject(array $data): Project
    {
        // All business logic here
        // Easy to test and reuse
    }
}
```

**Benefits:**
- Components stay focused on UI concerns
- Business logic is testable in isolation
- Easy to reuse logic (API endpoints, console commands, etc.)
- Clear separation of concerns

---

## Alternatives Considered

### Alternative 1: Type-Based Organization

```
app/Livewire/
├── CreateProject.php
├── EditProject.php
└── ListProjects.php
```

**Pros:**
- Follows some older Laravel conventions
- All components at one level

**Cons:**
- Redundant naming
- Hard to navigate with many features
- No clear feature boundaries
- Doesn't scale well

**Verdict:** Rejected - doesn't scale, too much redundancy

### Alternative 2: Domain-Driven Design (DDD) Modules

```
app/Modules/
└── Projects/
    ├── Models/
    ├── Livewire/
    ├── Services/
    └── Views/
```

**Pros:**
- Strong module boundaries
- Complete feature encapsulation
- Good for very large applications

**Cons:**
- Over-engineered for most projects
- Requires custom autoloading setup
- Steeper learning curve
- Not standard Laravel

**Verdict:** Rejected for starter template, but document as option for advanced use

### Alternative 3: Keep `docs/` Instead of `_docs/`

**Pros:**
- More standard/conventional
- Easier for newcomers

**Cons:**
- Can conflict with generated documentation
- Less visual distinction
- May be processed by build tools
- Doesn't sort to top of directory listings

**Verdict:** Rejected - `_docs/` provides better tooling support and clarity

---

## Consequences

### Positive

1. **Faster Navigation**
   - Feature-based organization makes files easy to find
   - Documentation at top of directory tree

2. **Better Scalability**
   - Structure works for 5 features or 50 features
   - Nested features support complex domains

3. **Reduced Redundancy**
   - No duplicate feature names in file names
   - DRY principle applied to organization

4. **Easier Refactoring**
   - Rename feature = rename one folder
   - Move feature = move one folder

5. **Clear Separation**
   - Documentation clearly separate from code
   - Business logic separate from presentation

### Negative

1. **Learning Curve**
   - Team needs to learn conventions
   - Different from some Laravel tutorials

2. **More Nested Folders**
   - Deeper directory trees
   - Longer file paths

### Mitigations

1. **Documentation**
   - Clear conventions documented
   - Examples in starter repository
   - Architecture decision records explain "why"

2. **Consistency**
   - Enforce through code reviews
   - Provide templates and generators
   - Use IDE helpers

---

## Implementation Guidelines

### Creating a New Feature

1. Create feature folder in `app/Livewire/[Feature]/`
2. Add action files: `List.php`, `Create.php`, `Edit.php`, `Show.php`
3. Mirror structure in `resources/views/livewire/[feature]/`
4. Create service in `app/Services/[Feature]/[Feature]Service.php`
5. Add model in `app/Models/[Feature].php`
6. Create policy in `app/Policies/[Feature]Policy.php`

### Example: Projects Feature

```bash
# Livewire components
app/Livewire/Projects/
├── List.php
├── Create.php
├── Edit.php
└── Show.php

# Views
resources/views/livewire/projects/
├── list.blade.php
├── create.blade.php
├── edit.blade.php
└── show.blade.php

# Business logic
app/Services/Projects/
└── ProjectService.php

# Model & Policy
app/Models/Project.php
app/Policies/ProjectPolicy.php
```

---

## Validation Criteria

This structure will be considered successful if:

1. ✅ Developers can find files in < 10 seconds
2. ✅ Adding new features follows clear pattern
3. ✅ Code remains maintainable at 20+ features
4. ✅ Documentation is easy to access and reference
5. ✅ Business logic is testable and reusable

---

## Review Date

**Next Review:** 2026-01-01 (1 year from decision)

At review, consider:
- Are there pain points with this structure?
- Has the team requested changes?
- Are there better alternatives available?
- Does this still align with Laravel best practices?

---

## Evolution Path

### Phase 1: MVP (Current)
- Use feature-based structure
- Keep it simple

### Phase 2: Growth (10+ features)
- Consider sub-features (nested folders)
- May add feature groups

### Phase 3: Enterprise (Complex domains)
- Evaluate DDD module approach
- Consider bounded contexts

**Don't over-engineer early!** Start with feature-based and evolve when needed.

---

## References

- [Laravel Beyond CRUD - Application Structure](https://laravel-beyond-crud.com)
- [Livewire Best Practices](https://livewire.laravel.com/docs/best-practices)
- [ADR Process](https://adr.github.io/)

---

## Related Decisions

- [ADR-001: Why Laravel + Livewire + Filament](_docs/decisions/001-why-filament.md)
- [Naming Conventions](_docs/conventions/naming-conventions.md)
- [Directory Structure Documentation](_docs/conventions/directory-structure.md)
