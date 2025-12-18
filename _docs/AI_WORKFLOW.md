# AI Workflow Guide

This document contains **step-by-step prompts** to use with AI (Claude, ChatGPT, etc.) to build out your idea systematically.

---

## How to Use This Guide

1. **Start with Phase 1** (Documentation)
2. **Copy each prompt** and paste it to your AI assistant
3. **Review the output** and paste it into the corresponding `.md` file
4. **Update PROGRESS.md** after completing each task
5. **Move to next phase** only when current phase is complete

---

## Phase 1: Documentation 📝

### Session 1: Core Idea Definition

**Copy this prompt:**
```
I'm using an idea starter template to plan a new product. Help me document my core idea.

My idea in brief: [DESCRIBE YOUR IDEA IN 2-3 SENTENCES]

Please help me create:
1. A clear problem statement (what problem does this solve?)
2. The solution description (how does my idea solve it?)
3. The value proposition (why would people use this?)
4. Key differentiators (what makes this unique?)

Format the output in markdown that I can save to a file.
```

**Save output to:** `01-documentation/01-idea.md`

---

### Session 2: Feature Breakdown

**Copy this prompt:**
```
Based on my idea: [BRIEF RECAP OF YOUR IDEA]

Help me create a comprehensive feature list organized by:
1. Core Features (must-have for MVP)
2. Secondary Features (nice-to-have)
3. Future Features (post-launch ideas)

For each feature, include:
- Feature name
- Brief description (1-2 sentences)
- User value (why this matters)

Format in markdown.
```

**Save output to:** `01-documentation/02-features.md`

---

### Session 3: Target Audience

**Copy this prompt:**
```
For my idea: [BRIEF RECAP]

Help me define:
1. Primary target audience (who will use this most?)
2. Secondary audiences (other potential users)
3. User personas (2-3 detailed personas with demographics, goals, pain points)
4. User needs (what are they trying to accomplish?)

Format in markdown with clear sections.
```

**Save output to:** `01-documentation/03-audience.md`

---

### Session 4: MVP Scope

**Copy this prompt:**
```
Based on all the documentation so far (idea, features, audience):

Help me define the Minimum Viable Product (MVP):
1. What features MUST be in v1.0?
2. What can wait for later versions?
3. What's the core user flow for the MVP?
4. Success metrics: how will we know if MVP is successful?

Be ruthless about keeping the MVP minimal but valuable.

Format in markdown.
```

**Save output to:** `01-documentation/04-mvp.md`

---

### Session 5: User Stories

**Copy this prompt:**
```
For my MVP features: [LIST YOUR MVP FEATURES]

Create user stories in this format:
- As a [user type]
- I want to [action]
- So that [benefit]

Include:
1. User stories for core workflows
2. Acceptance criteria for each story
3. Priority (high/medium/low)

Format in markdown.
```

**Save output to:** `01-documentation/05-user-stories.md`

---

## ✅ Phase 1 Complete Checklist

Before moving to Phase 2, ensure:
- [ ] All 5 documentation files are complete
- [ ] You've reviewed and refined the content
- [ ] MVP scope is clearly defined
- [ ] PROGRESS.md is updated
- [ ] You've committed to git (if using version control)

---

## Phase 2: Design 🎨

### Session 6: Wireframes

**Copy this prompt:**
```
Based on my documented idea in these files:
[PASTE CONTENT OF 01-idea.md and 04-mvp.md]

Create low-fidelity wireframes in HTML + Tailwind CSS for:
1. Main landing/dashboard page
2. [Key screen 2]
3. [Key screen 3]

Requirements:
- Use Tailwind CDN (no build step)
- Grayscale only (no colors yet)
- Simple boxes and placeholder text
- Focus on layout and structure
- Should work when opened directly in browser

Provide complete HTML file with Tailwind CDN included.
```

**Save output to:** `02-design/wireframes.html`

---

### Session 7: High-Fidelity Mockups

**Copy this prompt:**
```
Based on my wireframes in wireframes.html, create high-fidelity mockups with:
1. Real brand colors (suggest a color scheme or I'll provide one)
2. Typography choices
3. Actual content (not Lorem Ipsum)
4. Icons and visual elements
5. Responsive design

Use HTML + Tailwind CSS. Include the Tailwind CDN.
Create mockups for the same screens as wireframes.
```

**Save output to:** `02-design/mockups.html`

---

### Session 8: Component Library

**Copy this prompt:**
```
Extract reusable UI components from my mockups into a component library:

Components needed:
- Buttons (primary, secondary, danger)
- Form inputs (text, email, textarea, select)
- Cards
- Navigation
- Modals
- Alerts/notifications

Create an HTML file showcasing all components with:
- Component name
- Usage example
- Different states (hover, active, disabled)
- HTML + Tailwind code

Use Tailwind CDN.
```

**Save output to:** `02-design/components.html`

---

## ✅ Phase 2 Complete Checklist

Before moving to Phase 3, ensure:
- [ ] Wireframes cover all MVP screens
- [ ] Mockups have cohesive design system
- [ ] Components are reusable and documented
- [ ] All HTML files open correctly in browser
- [ ] PROGRESS.md is updated

---

## Phase 3: Database 🗄️

### Session 9: Database Schema

**Copy this prompt:**
```
Based on my idea and features:
[PASTE CONTENT OF 01-idea.md and 02-features.md]

Design a complete database schema including:
1. All tables/entities needed
2. Columns with data types
3. Primary keys and foreign keys
4. Constraints (unique, required, etc.)
5. Indexes for performance

Present as markdown tables in this format:

## Table: users
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PK | Unique identifier |
...

Also include a relationships section explaining connections.
```

**Save output to:** `03-database/schema.md`

---

### Session 10: ERD Diagram

**Copy this prompt:**
```
Based on my database schema in schema.md, create an Entity Relationship Diagram using Mermaid syntax.

Include:
- All entities (tables)
- Relationships (one-to-one, one-to-many, many-to-many)
- Cardinality
- Key fields

Format as markdown with mermaid code block.
```

**Save output to:** `03-database/erd.md`

---

### Session 11: Sample Data

**Copy this prompt:**
```
For my database schema, create realistic sample data:
1. 3-5 example records for each main table
2. Demonstrate relationships between tables
3. Use realistic values (not "test123")
4. Show edge cases if relevant

Format as markdown with clear sections for each table.
```

**Save output to:** `03-database/sample-data.md`

---

## ✅ Phase 3 Complete Checklist

Before moving to Phase 4, ensure:
- [ ] Schema covers all MVP features
- [ ] Relationships are clearly defined
- [ ] ERD diagram renders correctly
- [ ] Sample data makes sense
- [ ] PROGRESS.md is updated

---

## Phase 4: Architecture 🏗️ (Optional)

### Session 12: Tech Stack

**Copy this prompt:**
```
For my idea: [BRIEF RECAP]

Recommend a tech stack including:
1. Frontend framework/library
2. Backend framework/language
3. Database technology
4. Hosting/deployment platform
5. Key services/APIs needed

Consider:
- MVP speed (need to ship fast)
- Scalability
- Developer experience
- Cost

Provide reasoning for each choice.
Format in markdown.
```

**Save output to:** `04-architecture/tech-stack.md`

---

### Session 13: API Design

**Copy this prompt:**
```
Based on my features and database schema, design RESTful API endpoints:

For each endpoint include:
- HTTP method (GET, POST, PUT, DELETE)
- URL path
- Request body (if applicable)
- Response format
- Authentication requirements
- Example usage

Format in markdown.
```

**Save output to:** `04-architecture/api-design.md`

---

### Session 14: Deployment Plan

**Copy this prompt:**
```
Create a deployment strategy for my MVP:
1. Development environment setup
2. Staging environment
3. Production hosting recommendations
4. CI/CD pipeline basics
5. Monitoring and logging
6. Backup strategy

Keep it simple and practical for MVP.
Format in markdown.
```

**Save output to:** `04-architecture/deployment.md`

---

## ✅ Phase 4 Complete Checklist

When done:
- [ ] Tech stack decisions are documented
- [ ] API endpoints cover all features
- [ ] Deployment plan is realistic
- [ ] PROGRESS.md shows 100% complete
- [ ] Ready to hand off to developers or start building!

---

## Tips for Best Results

### 🎯 Prompt Writing Tips
- **Be specific**: Include context from previous sessions
- **Reference files**: Paste relevant content from earlier `.md` files
- **Iterate**: Refine AI output, don't accept first draft blindly
- **Stay focused**: One phase at a time

### 🔄 Iteration Strategy
- Complete first pass of all prompts
- Review everything holistically
- Go back and refine weak areas
- Keep documentation consistent

### 📝 Documentation Best Practices
- Use clear headings and structure
- Keep language simple and direct
- Include examples where helpful
- Update as requirements change

---

## Customization

This workflow is a template. Feel free to:
- ✅ Skip sessions that don't apply
- ✅ Add custom sessions for your domain
- ✅ Modify prompts for your specific needs
- ✅ Change the order if it makes sense

The goal is **clarity and completeness**, not rigid adherence.

---

**Ready to start?** → Go to Phase 1, Session 1 and copy your first prompt!
