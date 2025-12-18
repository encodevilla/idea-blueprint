# ADR-001: Laravel + Livewire + Filament as Default Stack

**Date:** 2025-12-18
**Status:** Accepted
**Decision Makers:** Repository Owner

---

## Context

This starter repository needs a default technology stack that:
- Enables rapid MVP development
- Reduces decision fatigue for new projects
- Works well for most common web application use cases
- Supports solo developers and small teams
- Can scale from prototype to production

---

## Decision

We will use **Laravel + Livewire + Filament** as the recommended technology stack for projects built with this starter repository.

### Stack Components

1. **Laravel 11.x** - Backend framework
2. **Livewire 3.x** - Reactive frontend components
3. **Filament 3.x** - Admin panel and CRUD interface
4. **Tailwind CSS** - Styling
5. **Alpine.js** - Minimal JavaScript interactivity (comes with Livewire)
6. **PostgreSQL/MySQL** - Database

---

## Rationale

### Why Laravel?

**Strengths:**
- ✅ Mature, well-documented framework with 10+ years of refinement
- ✅ Excellent ecosystem (packages, tools, hosting)
- ✅ Built-in features: authentication, queues, emails, file storage
- ✅ Strong conventions reduce decision-making
- ✅ Large community and abundant learning resources
- ✅ Great for both MVPs and production applications

**Considerations:**
- Requires PHP knowledge
- Server-side rendering (not ideal for highly interactive SPAs)

### Why Livewire?

**Strengths:**
- ✅ Build reactive interfaces without writing JavaScript
- ✅ No API layer needed (reduces boilerplate)
- ✅ Simple mental model: "just PHP"
- ✅ Tight integration with Laravel
- ✅ Fast development velocity
- ✅ Works great with Filament

**Considerations:**
- Not suitable for highly interactive, real-time collaborative UIs
- Relies on server round-trips (slower than pure client-side frameworks)
- Less appropriate if mobile apps are primary target

**Ideal for:**
- Traditional web applications
- CRUD-heavy interfaces
- Admin panels
- B2B SaaS
- Internal tools

### Why Filament?

**Strengths:**
- ✅ Beautiful, production-ready admin panels out of the box
- ✅ Dramatically reduces CRUD development time
- ✅ Highly customizable while providing sensible defaults
- ✅ Built on Livewire (consistent stack)
- ✅ Excellent form builder and table components
- ✅ Active development and community

**Considerations:**
- Opinionated design (great for admin, limiting for custom public UIs)
- Learning curve for customization

**Use cases:**
- Admin panels (primary use)
- Internal tools
- Rapid prototyping
- Backend dashboards

---

## Alternatives Considered

### React/Vue + Laravel API

**Pros:**
- Richer client-side interactions
- Easier to add mobile apps later
- More frontend developers familiar with these tools

**Cons:**
- Requires maintaining separate frontend/backend codebases
- More boilerplate (API controllers, serializers, state management)
- Slower development for CRUD operations
- More complex deployment

**Verdict:** Better for apps requiring complex UI interactions or native mobile apps, but overkill for most MVPs.

### Next.js + Supabase/Firebase

**Pros:**
- Modern JavaScript ecosystem
- Excellent for static/hybrid rendering
- Great hosting options (Vercel)

**Cons:**
- Less mature than Laravel for complex backend logic
- Requires learning multiple tools (Next.js, backend-as-a-service)
- Can be more expensive at scale
- Less PHP community support

**Verdict:** Excellent choice for content-heavy sites and marketplaces, but Laravel offers more structure for typical SaaS applications.

### Django + HTMX

**Pros:**
- Python ecosystem (great for ML/data applications)
- HTMX provides similar simplicity to Livewire

**Cons:**
- Smaller ecosystem for web applications compared to Laravel
- Fewer ready-made admin panels like Filament
- Team more familiar with PHP

**Verdict:** Strong alternative if Python is preferred, but Laravel/Livewire ecosystem is more mature for this use case.

---

## Consequences

### Positive

1. **Faster MVP development** - Filament + Livewire eliminate tons of boilerplate
2. **Single language** - PHP for both frontend and backend reduces context switching
3. **Simpler deployment** - No separate frontend build/hosting
4. **Easier maintenance** - One codebase, one set of dependencies
5. **Lower learning curve** - Fewer technologies to master

### Negative

1. **Mobile app strategy** - If native apps are needed, we'll need to build APIs anyway
2. **Frontend limitations** - Not ideal for highly interactive UIs (Figma-like, real-time collaboration)
3. **Hiring considerations** - Smaller pool of Livewire developers compared to React/Vue
4. **Migration path** - If we need to move to SPA architecture later, it requires significant refactoring

### Mitigations

1. **Mobile apps:** If needed, build a separate Laravel API alongside Livewire UI
2. **Interactive features:** Use Alpine.js or Vue components for specific interactive elements
3. **Hiring:** Laravel developers can learn Livewire quickly (similar to Blade)
4. **Future flexibility:** Keep business logic in Services layer to ease potential migration

---

## Implementation

### Standard Setup for New Projects

```bash
# Install Laravel
composer create-project laravel/laravel project-name

# Install Livewire
composer require livewire/livewire

# Install Filament
composer require filament/filament
php artisan filament:install --panels

# Install Tailwind (usually comes with Laravel)
npm install
```

### When This Stack is Perfect

- ✅ B2B SaaS applications
- ✅ CRUD-heavy applications
- ✅ Admin panels and internal tools
- ✅ Content management systems
- ✅ E-commerce platforms
- ✅ Workflow management tools
- ✅ Solo developers or small teams
- ✅ Need to ship fast

### When to Consider Alternatives

- ❌ Highly interactive, real-time collaborative interfaces (use React/Vue)
- ❌ Native mobile apps are primary product (use API-first approach)
- ❌ Team has no PHP experience but strong JavaScript skills (use Next.js/Remix)
- ❌ Need to hire from large talent pool (React/Vue have more developers)

---

## Success Metrics

This decision will be considered successful if:

1. ✅ We can build MVPs in 1-2 weeks instead of 1-2 months
2. ✅ 80% of ideas fit well with this stack
3. ✅ Maintenance overhead is low
4. ✅ Team productivity increases

---

## Review Date

**Next Review:** 2026-01-01 (1 year from decision)

At review, consider:
- Are we hitting development speed goals?
- Have we encountered use cases where this stack was limiting?
- Has the ecosystem evolved (new alternatives, deprecations)?
- Do we need to adjust recommendations?

---

## References

- [Laravel Documentation](https://laravel.com/docs)
- [Livewire Documentation](https://livewire.laravel.com/docs)
- [Filament Documentation](https://filamentphp.com/docs)
- [Laravel Beyond CRUD](https://laravel-beyond-crud.com)

---

**Related Decisions:**
- [ADR-002: Directory Structure](_docs/decisions/002-directory-structure.md)
