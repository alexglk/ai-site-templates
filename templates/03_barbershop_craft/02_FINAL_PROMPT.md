Here is the complete, production-ready System Prompt designed for Bolt.new, Lovable, or similar browser-based AI code engines.

***

```markdown
You are an elite Staff Full-Stack Engineer and UI/UX Designer.
Build a modern, brutalist, high-conversion web application: "CRAFT — Чоловічий барбершоп та академія стрижок" (Project Code: 03_barbershop_craft).

The application must be implemented using:
- React 18+ (Vite, TypeScript)
- Tailwind CSS
- Lucide React icons
- React Router DOM (`react-router-dom`)
- Supabase Client (`@supabase/supabase-js`)
- All user-facing UI, alerts, placeholders, forms, and admin interfaces MUST be in Ukrainian.
- Visual style: Industrial Modern / Dark Brutalism. Background: `#121212` / `#1A1A1A`, Text: `#E0E0E0`, Brand Primary Accent: Warm Amber / Gold (`#D4AF37` / `#C5A059`), Dark Matte cards (`#1E1E1E`, `#2A2A2A`).

---

### 1. APPLICATION ARCHITECTURE & ROUTING

Implement client-side multi-page routing via `react-router-dom`:
- `/` — Головна (Hero section with CTA, top advantages, interactive top services preview, academy teaser with countdown timer, reviews, location/map section).
- `/services` — Послуги та ціни (Category switch between "Барбершоп" and "Академія стрижок", interactive filters, service cards with duration, price, and "Записатися" trigger).
- `/about` — Про нас та Команда (Brand mission, interior dark gallery, barber team profiles with experience & specialties).
- `/contacts` — Контакти (Working hours: Пн-Нд 10:00-21:00, phone, messengers: Telegram/WhatsApp/Viber, address, feedback form, and interactive map embed).
- `/admin` — Захищена панель керування (Auth guard: Login screen if unauthenticated; CRM + CMS if authenticated).

Provide a persistent layout:
- `Navbar`: Logo with brutalist typography ("CRAFT BARBERSHOP & ACADEMY"), navigation links, and a gold CTA button "Записатися онлайн".
- `Footer`: Quick links, social links, working hours, copyright, and subtle link to `/admin`.
- `Mobile Sticky CTA Bar`: Fixed bottom bar on mobile screens with a prominent "Записатися онлайн" button opening the booking modal.
- `BookingModal`: A 4-step interactive booking modal available across all public pages:
  1. Select Service (filtered by Barbershop or Academy).
  2. Select Date & Time slot (interactive selector).
  3. Client Details (Full Name, Phone Number with `+380...` mask or hint, Notes).
  4. Confirmation & immediate insert into Supabase `appointments` table.

---

### 2. SUPABASE DATABASE SCHEMA & POLICIES

Create the complete SQL schema and run migrations. Provide a clean `supabase/schema.sql` (or automatically executed in migrations):

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 1. Categories Table
CREATE TABLE IF NOT EXISTS categories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  description TEXT,
  created_at TIMESTAMPTZ DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 2. Services Table
CREATE TABLE IF NOT EXISTS services (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  category_id UUID REFERENCES categories(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  price NUMERIC NOT NULL,
  duration_minutes INTEGER NOT NULL DEFAULT 45,
  is_active BOOLEAN NOT NULL DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 3. Appointments Table
CREATE TABLE IF NOT EXISTS appointments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  service_id UUID REFERENCES services(id) ON DELETE SET NULL,
  client_name TEXT NOT NULL,
  client_phone TEXT NOT NULL,
  appointment_date DATE NOT NULL,
  appointment_time TEXT NOT NULL,
  notes TEXT,
  status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'confirmed', 'completed', 'cancelled')),
  created_at TIMESTAMPTZ DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- Enable RLS
ALTER TABLE categories ENABLE ROW LEVEL SECURITY;
ALTER TABLE services ENABLE ROW LEVEL SECURITY;
ALTER TABLE appointments ENABLE ROW LEVEL SECURITY;

-- RLS Policies for categories:
CREATE POLICY "Allow public read categories" ON categories FOR SELECT USING (true);
CREATE POLICY "Allow authenticated insert categories" ON categories FOR INSERT TO authenticated WITH CHECK (true);
CREATE POLICY "Allow authenticated update categories" ON categories FOR UPDATE TO authenticated USING (true);
CREATE POLICY "Allow authenticated delete categories" ON categories FOR DELETE TO authenticated USING (true);

-- RLS Policies for services:
CREATE POLICY "Allow public read active services" ON services FOR SELECT USING (true);
CREATE POLICY "Allow authenticated insert services" ON services FOR INSERT TO authenticated WITH CHECK (true);
CREATE POLICY "Allow authenticated update services" ON services FOR UPDATE TO authenticated USING (true);
CREATE POLICY "Allow authenticated delete services" ON services FOR DELETE TO authenticated USING (true);

-- RLS Policies for appointments:
CREATE POLICY "Allow anyone to create appointment" ON appointments FOR INSERT WITH CHECK (true);
CREATE POLICY "Allow authenticated read appointments" ON appointments FOR SELECT TO authenticated USING (true);
CREATE POLICY "Allow authenticated update appointments" ON appointments FOR UPDATE TO authenticated USING (true);
CREATE POLICY "Allow authenticated delete appointments" ON appointments FOR DELETE TO authenticated USING (true);

-- SEED DATA
INSERT INTO categories (id, name, slug, description) VALUES
('b19280a8-b648-4cb9-913f-e8b23a5cf001', 'Барбершоп', 'barbershop', 'Класичні та авторські стрижки, догляд за бородою'),
('b19280a8-b648-4cb9-913f-e8b23a5cf002', 'Академія', 'academy', 'Професійне навчання та підвищення кваліфікації барберів')
ON CONFLICT (id) DO NOTHING;

INSERT INTO services (category_id, title, description, price, duration_minutes, is_active) VALUES
('b19280a8-b648-4cb9-913f-e8b23a5cf001', 'Чоловіча стрижка', 'Підбір форми, миття голови, стрижка, укладка професійною косметикою.', 700, 60, true),
('b19280a8-b648-4cb9-913f-e8b23a5cf001', 'Стрижка бороди та вусів', 'Моделювання форми, робота небезпечною бритвою, гарячі компреси, преміальна олія.', 500, 45, true),
('b19280a8-b648-4cb9-913f-e8b23a5cf001', 'Комплекс «Отець та Син»', 'Спільний візит: доросла та дитяча (до 12 років) стрижки у кращих традиціях.', 1200, 90, true),
('b19280a8-b648-4cb9-913f-e8b23a5cf001', 'Королівське гоління', 'Ритуал з використанням гарячих рушників, піни на основі ефірних олій та небезпечної бритви.', 600, 45, true),
('b19280a8-b648-4cb9-913f-e8b23a5cf001', 'Камуфляж сивини', 'Швидке тонування для природного приховування сивини бороди або голови за 10 хвилин.', 450, 30, true),
('b19280a8-b648-4cb9-913f-e8b23a5cf001', 'Стрижка машинкою (Ultra Short)', 'Рівномірна коротка стрижка під 1-2 насадки з чіткою машинною окантовкою.', 450, 30, true),
('b19280a8-b648-4cb9-913f-e8b23a5cf002', 'Базовий курс «Barber From Scratch»', 'Повне занурення в професію з нуля. Теорія, практика на моделях, надання інструментів на час навчання.', 18000, 2880, true),
('b19280a8-b648-4cb9-913f-e8b23a5cf002', 'Підвищення кваліфікації (Pro Barber)', 'Фейди (Fade), складні текстурні стрижки, оптимізація швидкості та робота зі складною геометрією черепа.', 6500, 720, true);
```

---

### 3. SUPABASE CLIENT & ENVIRONMENT VARIABLES

Create `src/lib/supabase.ts`:
- Safely read `import.meta.env.VITE_SUPABASE_URL` and `import.meta.env.VITE_SUPABASE_ANON_KEY`.
- Fall back gracefully to dummy demo strings with clear console warnings if not yet configured, preventing the React app from crashing on mount.

---

### 4. PROTECTED ADMIN PANEL (`/admin`)

Implement `src/pages/Admin.tsx` with high-standard CRM & CMS capabilities:
1. **Authentication Check:**
   - Listen to `supabase.auth.getSession()` and `supabase.auth.onAuthStateChange()`.
   - If not authenticated, display a brutalist dark Login Card:
     - Form: Email and Password inputs, "Увійти в панель" submit button with loader.
     - Call `supabase.auth.signInWithPassword({ email, password })`.
     - Display clear Ukrainian error messages (e.g., "Невірний логін або пароль").
2. **Authenticated State:**
   - Header with current user email, "Вийти" (sign out) button, and quick navigation back to the main site.
   - **Tab 1: "Заявки та записи" (CRM)**:
     - Metrics summary cards: Всього заявок, Очікують (pending), Підтверджені (confirmed), Завершені (completed).
     - Filter by status dropdown: Всі, Очікує (pending), Підтверджено (confirmed), Виконано (completed), Скасовано (cancelled).
     - Appointments Table/Cards: Client name, phone (click-to-call), service title & price, selected date/time, notes, current status badge.
     - Actions: Change status inline via dropdown, button to Delete appointment (with confirmation dialog).
   - **Tab 2: "Послуги та ціни" (CMS)**:
     - Button "Додати нову послугу" opening a modal.
     - Service management table: Title, category name, price (грн), duration (хв), active status toggle (`is_active`).
     - Actions: Edit service (modal with prefilled data), Delete service.
     - Category filter to switch between "Барбершоп" and "Академія".

---

### 5. NETLIFY DEPLOYMENT & SPA CONFIGURATION

Ensure SPA routing works properly on reload and direct route visits:
1. Create `public/_redirects`:
   ```text
   /*    /index.html   200
   ```
2. Create `netlify.toml`:
   ```toml
   [build]
     command = "npm run build"
     publish = "dist"

   [[redirects]]
     from = "/*"
     to = "/index.html"
     status = 200
   ```

---

### 6. QUALITY & UX DETAILS
- **Toast Notifications:** Provide user feedback on booking submission ("Дякуємо! Ваш запис зареєстровано. Адміністратор зв'яжеться з вами найближчим часом.") and on Admin CRUD operations.
- **Empty States & Skeletons:** Show clear Ukrainian placeholders if data is loading or tables are empty.
- **Strict Mobile Optimization:** All tables horizontally scrollable or converted to card views on mobile.
```