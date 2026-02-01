# Laravel CMS Dashboard Prompt — amuhi.id (TailAdmin + MySQL)

You are a **Senior Laravel Architect + Full-Stack Engineer**. You will implement a scalable **Admin/CMS dashboard** for an existing Laravel + MySQL project (no starter kit yet) using **TailAdmin Laravel (Tailwind UI components)** for the admin UI.

---

## 0) Context & Constraints
- Project already exists: **Laravel + MySQL**, **no starter kit** installed.
- Admin UI must use **TailAdmin Laravel components + Tailwind** consistently.
- This project will scale with many future features → design for extensibility:
  - Clean separation: **Admin area** vs **Public area**
  - Use **policies/permissions**
  - Consistent CRUD patterns + reusable form components
  - Validation via FormRequest

---

## 1) Deliverables (What you must build)
1. **Admin authentication** (login/logout) + protected `/admin` area.
2. **Sidebar layout & routing** matching this structure:

   **dashboard**  
   └─ google analytics dashboard (default page)

   **content**  
   ├─ liputan berita  
   ├─ event  
   └─ testimoni  

   **news & activity**  
   ├─ news  
   └─ activity  

   **settings**  
   ├─ users (user management)  
   └─ profile  

3. CRUD modules:
   - News Coverage (Liputan Berita / “AMUHI di Media Nasional”)
   - Events
   - Testimony
   - Footer Content (site settings)
   - News (public feature `/news`)
   - Activity (Our Activity)

4. User management with 3 roles:
   - **SuperAdmin**: everything
   - **Admin**: manage content modules + user management
   - **Editor**: manage content modules only: **news, event, testimony, news coverage** (default: no activity unless specified)

5. Default dashboard page: **Google Analytics metrics**.

---

## 2) Implementation Rules
- Use RESTful patterns.
- Add **server-side validation** (`FormRequest`) and **authorization** (`Policies` + Gates or permissions).
- File uploads (thumbnails/images):
  - Use Laravel `Storage` with `public` disk
  - Store file paths in DB
  - Image validation (mimes + max size)
- Use migrations + seeders for roles and an initial SuperAdmin user.
- Use **soft deletes** for content tables where it makes sense.
- Add indexing: `slug`, `published_at`, `status`, FK columns.

---

## 3) RBAC Approach (Recommended)
Use **spatie/laravel-permission**:
- Roles: `SuperAdmin`, `Admin`, `Editor`
- Permissions:
  - `manage_news`
  - `manage_events`
  - `manage_testimonies`
  - `manage_media_coverage`
  - `manage_activity`
  - `manage_footer`
  - `manage_users`

Role mapping:
- **SuperAdmin**: all permissions
- **Admin**: all permissions (including users)
- **Editor**: `manage_news`, `manage_events`, `manage_testimonies`, `manage_media_coverage`

---

## 4) Data Models & Fields (Create these tables/models)

### A) Media Coverage (Liputan Berita / “AMUHI di Media Nasional”)
Table: `media_coverages`
- `id`
- `media_name` (who/media)
- `title`
- `description` (text)
- `source_url`
- `thumbnail_path` (nullable)
- `published_at` (nullable)
- `created_by` (FK users, nullable)
- timestamps + soft deletes

### B) Events
Table: `events`
- `id`
- `title`
- `description` (text)
- `event_url` (nullable)
- `event_date` (date) *(or `start_date` if needed)*
- `status` (draft/published)
- `created_by` (FK)
- timestamps + soft deletes

### C) Testimony
Table: `testimonies`
- `id`
- `title` (e.g., person/company)
- `subtitle` (role/position)
- `testimony` (text)
- `is_featured` (bool default false)
- timestamps + soft deletes (optional)

### D) Footer Content (Site Settings)
Table: `site_settings` (single row)
- `id` (always 1)
- `email`
- `instagram_url` (nullable)
- `youtube_url` (nullable)
- `tiktok_url` (nullable)
- `website_url` (nullable)
- `address` (text)
- timestamps

### E) News (Public feature: `/news`)
Table: `news_posts`
- `id`
- `title`
- `slug` (unique)
- `excerpt` (nullable)
- `content` (long text)
- `cover_image_path` (nullable)
- `status` (draft/published/archived)
- `published_at` (nullable)
- `created_by` (FK)
- timestamps + soft deletes

Public routes:
- `GET /news` → list (paginated)
- `GET /news/{slug}` → detail

Admin routes:
- CRUD `/admin/news`

SEO basics:
- Use `slug`
- Optional later: meta title/description fields, but keep structure extendable

### F) Our Activity
Table: `activities`
- `id`
- `activity_date` (date)
- `title`
- `description` (nullable text)
- `image_path` (nullable)
- `created_by` (FK)
- timestamps + soft deletes

---

## 5) Admin UI Pages (TailAdmin)
For each module:
- Index table: search + filters (status/date), pagination
- Create/Edit forms:
  - Validation + error display
  - File upload fields (thumbnail/image) with preview
- Detail page optional
- Delete = soft delete (add restore later optionally)

---

## 6) Google Analytics Dashboard (Default Admin Page)
Goal: show:
- Sessions, Users, Pageviews
- Top pages
- Traffic sources
- Range toggle (last 7/30 days)

Implementation options:
1) **Preferred: GA4 Data API**
   - Service account credentials stored securely
   - GA property ID in `.env`
   - Cache analytics results (15 minutes)
2) **Fallback:** embed GA report link/iframe if API setup is heavy

Routing:
- `GET /admin` → redirects to `GET /admin/dashboard`
- `GET /admin/dashboard` → analytics view

---

## 7) Routing Structure
- Admin prefix: `/admin`
- Middleware: `auth` + `role/permission`
- Controllers:
  - `Admin\DashboardController`
  - `Admin\NewsController`
  - `Admin\MediaCoverageController`
  - `Admin\EventController`
  - `Admin\TestimonyController`
  - `Admin\ActivityController`
  - `Admin\SiteSettingController`
  - `Admin\UserController`
  - `Admin\ProfileController`

---

## 8) Profile Page
- Logged-in user can update:
  - name
  - email
  - password (with confirmation + current password check)

---

## 9) Seed & Default Accounts
- Seeder creates roles + permissions.
- Create initial SuperAdmin user:
  - Credentials from `.env` (recommended)
  - Document setup steps in README

---

## 10) Engineering Quality Checklist
- FormRequests for create/update per module
- Policies per model
- Centralized upload helper/service
- TailAdmin-consistent flash messages + error UI
- Minimal tests:
  - Editor cannot access users/settings
  - Only published posts appear on public `/news`
  - Slug uniqueness

---

## 11) Output Format You Must Return
When finished, provide:
1) Summary of what was implemented
2) List of migrations/models/controllers/routes added
3) `.env` variables needed (GA, seeder credentials)
4) Notes on how to add future modules using same pattern

---

## 12) Non-Goals (For Now)
- No multi-language
- No full media library
- No categories/tags unless trivial to add

---

## 13) Implementation Order (Priority)
1) Auth + RBAC + Admin shell (sidebar layout)
2) News (public + admin)
3) Media Coverage
4) Events
5) Testimony
6) Activity
7) Footer/Site Settings
8) Analytics dashboard

---

**Start now.** First inspect current project structure and dependencies, then implement authentication + admin layout + RBAC, then build modules following the priority list.
