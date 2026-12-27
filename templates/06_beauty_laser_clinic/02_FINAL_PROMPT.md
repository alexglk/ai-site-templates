Ось готовий, високодеталізований **System Prompt** для Bolt.new / Lovable. Ви можете скопіювати його повністю та вставити в AI-генератор.

---

```markdown
You are a Senior Full-Stack Architect and Expert Prompt Engineer. Create a production-ready, highly responsive, multi-page web application and lite CRM system for "Центр лазерної епіляції та апаратної косметології" (Laser Hair Removal & Cosmetology Center).

The application must be built using React (Vite + TypeScript), Tailwind CSS, Lucide Icons, React Router DOM, and Supabase.

IMPORTANT LANGUAGE REQUIREMENT:
- Write all code, components, comments, and instructions in English.
- ALL USER-FACING TEXT, NAVIGATION, FORMS, BADGES, AND ADMIN INTERFACES MUST BE IN UKRAINIAN (Українська мова).

---

### 1. TECH STACK & ARCHITECTURE

- **Frontend:** React (Vite + TypeScript), Tailwind CSS, Lucide React Icons (`lucide-react`), `react-router-dom` (v6).
- **Backend & Database:** Supabase (@supabase/supabase-js) with Row Level Security (RLS) policies.
- **State Management & Data Fetching:** React Hooks + Supabase JS Client.
- **Routing:** Multi-page SPA setup with paths:
  - `/` — Head (Hero, Benefits, Featured Services, Promo Banners, Reviews Preview, Lead Magnet, Footer)
  - `/services` — Full Services Catalog with category tabs, search/filter, prices, and FAQ accordions
  - `/about` — Clinic history, certifications, premium equipment specs, team profiles
  - `/contacts` — Dynamic contact details, interactive location map placeholder, working hours, direct form
  - `/admin` — Protected CRM & Management Dashboard

---

### 2. DESIGN SYSTEM & VISUAL GUIDELINES

Apply a soft, luxury aesthetic tailored for high-end aesthetic medicine & cosmetics:
- **Color Palette:**
  - Background: `#FAFAFA` (soft porcelain) and pure `#FFFFFF`
  - Text Primary: `#2D2D2D` (refined graphite)
  - Text Secondary: `#666666` (muted slate)
  - Brand Accent: `#C5A880` (warm champagne gold) and `#8E735B` (deep bronze for hover states)
  - Dark Accent (CTA): `#1A1A1A` with contrast text `#FFFFFF`
  - Status Colors:
    - Pending: `#EAB308` (Yellow)
    - Confirmed: `#3B82F6` (Blue)
    - Completed: `#22C55E` (Green)
    - Cancelled: `#EF4444` (Red)
- **Typography:**
  - Headings: Serif display style (`Playfair Display` or Tailwind `font-serif`) for elegance.
  - Body & Form Controls: Sans-serif (`Inter` or system sans) for clarity.
- **UI Components & Micro-interactions:**
  - Sticky Header with quick contact info, working hours, and "Записатися" (Book Now) CTA button.
  - Floating Quick-Action Bar (Bottom-right) with Telegram/Viber/Phone links.
  - Interactive Booking Modal accessible globally from any "Записатися" button.
  - Smooth transitions, responsive tables, interactive cards, and touch-friendly controls.

---

### 3. DATABASE SCHEMA & SUPABASE INTEGRATION

Execute the following SQL migration script in Supabase to create tables, enable RLS, set up policies, and insert realistic Ukrainian seed data.

```sql
-- Enable UUID extension if not enabled
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 1. CATEGORIES TABLE
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 2. SERVICES TABLE
CREATE TABLE services (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category_id UUID REFERENCES categories(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    price NUMERIC(10, 2) NOT NULL,
    duration_minutes INT NOT NULL DEFAULT 30,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- 3. APPOINTMENTS TABLE
CREATE TABLE appointments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    service_id UUID REFERENCES services(id) ON DELETE SET NULL,
    client_name VARCHAR(255) NOT NULL,
    client_phone VARCHAR(50) NOT NULL,
    appointment_date DATE NOT NULL,
    appointment_time TIME NOT NULL,
    notes TEXT,
    status VARCHAR(50) NOT NULL DEFAULT 'pending', -- pending, confirmed, completed, cancelled
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- ROW LEVEL SECURITY (RLS) POLICIES

ALTER TABLE categories ENABLE ROW LEVEL SECURITY;
ALTER TABLE services ENABLE ROW LEVEL SECURITY;
ALTER TABLE appointments ENABLE ROW LEVEL SECURITY;

-- Categories Policies
CREATE POLICY "Allow public read access for categories" ON categories 
    FOR SELECT USING (true);
CREATE POLICY "Allow authenticated full access for categories" ON categories 
    FOR ALL USING (auth.role() = 'authenticated');

-- Services Policies
CREATE POLICY "Allow public read access for services" ON services 
    FOR SELECT USING (true);
CREATE POLICY "Allow authenticated full access for services" ON services 
    FOR ALL USING (auth.role() = 'authenticated');

-- Appointments Policies
CREATE POLICY "Allow public insert access for appointments" ON appointments 
    FOR INSERT WITH CHECK (true);
CREATE POLICY "Allow authenticated read/write access for appointments" ON appointments 
    FOR ALL USING (auth.role() = 'authenticated');

-- SEED DATA (Ukrainian Beauty Clinic)

INSERT INTO categories (id, name, slug, description) VALUES
('11111111-1111-1111-1111-111111111111', 'Лазерна епіляція (Жінки)', 'laser-women', 'Безболісне видалення волосся діодним лазером останнього покоління з системою потрійного охолодження.'),
('22222222-2222-2222-2222-222222222222', 'Апаратна косметологія обличчя', 'facial-cosmetology', 'Інноваційні апаратні методики омолодження, глибокого очищення та ліфтингу шкіри.');

INSERT INTO services (category_id, title, description, price, duration_minutes, is_active) VALUES
('11111111-1111-1111-1111-111111111111', 'Верхня губа / Підборіддя', 'Безболісне видалення пушкового або темного волосся на обличчі діодним лазером.', 250.00, 10, true),
('11111111-1111-1111-1111-111111111111', 'Пахвові западини', 'Повне видалення волосся в зоні пахв. Швидко, безпечно та ефективно.', 350.00, 15, true),
('11111111-1111-1111-1111-111111111111', 'Глибоке бікіні', 'Найпопулярніша процедура. Повне видалення волосся в інтимній зоні з дотриманням максимальної гігієни.', 750.00, 30, true),
('11111111-1111-1111-1111-111111111111', 'Ніжки повністю', 'Опрацювання обох ніг від стегон до стоп. Абсолютна гладкість без подразнень та врослого волосся.', 1200.00, 60, true),
('22222222-2222-2222-2222-222222222222', 'Ультразвукова чистка обличчя', 'Делікатне очищення шкіри від ороговілих клітин та надлишків себуму за допомогою ультразвуку.', 800.00, 60, true),
('22222222-2222-2222-2222-222222222222', 'Карбоновий пілінг (Лазерне омолодження)', 'Всесезонна процедура глибокого очищення та стимуляції вироблення колагену за допомогою наногелю.', 1100.00, 45, true),
('22222222-2222-2222-2222-222222222222', 'RF-ліфтинг обличчя та шиї', 'Безопераційна підтяжка шкіри, стимуляція природного омолодження та розгладження зморшок.', 1000.00, 50, true),
('22222222-2222-2222-2222-222222222222', 'Мікрострумова терапія', 'Лімфодренаж, швидке зняття набряків, покращення тонусу мімічних м’язів обличчя.', 900.00, 40, true);
```

Set up a Supabase client helper (`src/lib/supabase.ts`) that reads configuration safely:
```typescript
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL || '';
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY || '';

export const supabase = createClient(supabaseUrl, supabaseAnonKey);
```

---

### 4. PAGES & COMPONENT SPECIFICATIONS

#### 4.1. Navigation & Public Layout
- **Header:** Logo ("LUMIÈRE Laser & Cosmetology"), links (`Головна`, `Послуги та ціни`, `Про нас`, `Контакти`), phone number (`+380 (97) 123-45-67`), and gold button `Записатися онлайн`.
- **Global Booking Modal:** Activated by any CTA button. Collects:
  1. Service selection (pre-selected if clicked from specific service card)
  2. Date (`input type="date"`) & Time slots selection
  3. Client Full Name & Phone Number
  4. Notes (optional)
  On submit: Insert record into `appointments` table and show a clear Ukrainian success message ("Дякуємо! Ваш запис успішно прийнято. Менеджер зателефонує вам для підтвердження.").

#### 4.2. Main Page (`/`)
- **Hero Section:** Headline: *"Гладка шкіра назавжди. Сучасний діодний лазер без болю"*, subtext, CTAs: "Записатися зі знижкою -20%" and "Переглянути послуги". High-end aesthetic imagery.
- **Key Advantages:** 4 feature cards (Medical Certification, Sapphire Cooling, Experienced Masters, Zero Pain Guarantee).
- **Featured Services:** Interactive cards loaded live from Supabase `services`.
- **Promotional Packages:** Visual banners for combo deals (e.g. "Глибоке бікіні + Пахви = Знижка 25%").
- **Reviews Preview & Lead Form:** "Безкоштовна консультація косметолога".
- **Footer:** Full menu, contact details, operational hours (09:00 - 20:00 щодня), and social links.

#### 4.3. Services & Pricing Page (`/services`)
- Filter tabs generated dynamically from `categories`.
- Search bar to filter services by name.
- Grid of service cards displaying: Title, Description, Duration (`X хв`), Price (`X грн`), and direct "Записатися" button.
- **FAQ Accordion:** Common questions regarding laser hair removal preparation, contraindications, and skin recovery.

#### 4.4. About Us Page (`/about`)
- Section on clinic standards and technology (Diode Triple-Wave Laser).
- Certification & Medical Equipment highlights.
- Specialist team grid with avatars, job titles, and experience badges.

#### 4.5. Contacts Page (`/contacts`)
- Address: *м. Київ, вул. Хрещатик, 15*
- Phone numbers, email, messaging shortcuts (Telegram, WhatsApp, Viber).
- Embedded mock map UI block (Interactive visual placeholder with clinic marker).
- Contact inquiry form.

---

### 5. PROTECTED ADMIN PANEL (`/admin`)

#### 5.1. Authentication Logic
- Check initial session with `supabase.auth.getSession()`.
- Listen to state changes via `supabase.auth.onAuthStateChange()`.
- **Unauthenticated View:** Minimalist admin login form (`Email` + `Пароль`) triggering `supabase.auth.signInWithPassword()`. Show realistic validation error messages in Ukrainian if authorization fails.

#### 5.2. Authenticated Dashboard Layout
- Top Header showing logged-in admin email, dynamic tab switcher, and "Вийти" (Sign Out) button calling `supabase.auth.signOut()`.
- **Two Main Admin Tabs:**

##### Tab 1: "Заявки" (Appointments Management - CRM Lite)
- Table view querying `appointments` JOINED with `services(title, price)`:
  - Client Name & Phone number
  - Booked Service Title
  - Date & Time
  - Status Badge (`В обробці`, `Підтверджено`, `Виконано`, `Скасовано`)
  - Admin Action Dropdown to update status in real-time (`UPDATE appointments SET status = ...`)
  - Delete appointment option (`DELETE FROM appointments WHERE id = ...`)
- Filters bar: Filter by status dropdown and date filter.
- Quick Stats Header: Total Appointments count, Pending count, Confirmed count.

##### Tab 2: "Послуги та ціни" (Services & Categories CRUD)
- Ability to view, add, edit, and delete services (`services` table).
- Service Form Modal (Title, Category dropdown, Price, Duration in minutes, Description, Active toggle).
- Ability to view, add, and edit categories (`categories` table).

---

### 6. DEPLOYMENT & SPA CONFIGURATION

Create deployment configuration files for Netlify SPA routing:

1. **`public/_redirects`**:
```text
/*   /index.html   200
```

2. **`netlify.toml`**:
```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

3. Ensure `.env.example` file contains:
```env
VITE_SUPABASE_URL=https://your-supabase-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
```

---

### 7. EXECUTION STEPS & QUALITY CHECKLIST

1. Build clean, modular TypeScript components (`Header`, `Footer`, `BookingModal`, `ServiceCard`, `AdminLogin`, `AdminAppointments`, `AdminServices`).
2. Ensure mobile-first responsiveness for smartphones, tablets, and desktop screens.
3. Handle Supabase loading states, errors, and empty database tables gracefully.
4. Use Lucide icons (`Calendar`, `Clock`, `Sparkles`, `Phone`, `MapPin`, `User`, `CheckCircle`, `Trash2`, `Edit`, `LogOut`, `Plus`, `Search`) to enhance navigation and readability.
5. Double-check that all visual text on the site and admin side is 100% in professional Ukrainian.
```