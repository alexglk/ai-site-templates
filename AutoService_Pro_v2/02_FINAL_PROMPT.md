Ось готовий до копіювання системний промпт найвищого рівня для AI-середовищ (Bolt.new або Lovable), оптимізований під production-ready генерацію коду.

---

```markdown
# Role & Architecture Specification: "АвтоРемСервіс" Web Application

You are an expert Senior Full-Stack and Frontend Architect. Build a modern, highly responsive, production-ready automotive service platform named **«АвтоРемСервіс»** based on the technical specifications below.

---

## 1. Tech Stack & Engineering Standards

- **Framework**: React 18+ (Vite) with TypeScript (strict mode enabled).
- **Styling**: Tailwind CSS (mobile-first, semantic tokens).
- **UI Components & Icons**: Radix UI primitives / shadcn/ui, Lucide React icons.
- **State Management & Data Fetching**: `@tanstack/react-query` (v5), Zustand (if global client state is needed).
- **Forms & Validation**: `react-hook-form` + `zod` for type-safe validation schema matching.
- **Notifications**: `sonner` for actionable and accessible toast notifications.
- **Backend / Database**: Supabase (PostgreSQL, Row Level Security, RPC/REST).
- **Routing**: `react-router-dom` (v6) with dynamic page titles and accessible scroll-to-top behavior.

---

## 2. Supabase Database Schema & Security (DDL)

Implement the following database schema with Row Level Security (RLS) configured to allow unauthenticated clients to read active services/categories and submit appointment requests.

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 1. ENUM TYPES
CREATE TYPE appointment_status AS ENUM ('new', 'confirmed', 'in_progress', 'completed', 'cancelled');

-- 2. CATEGORIES TABLE
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    slug TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    sort_order INT DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 3. SERVICES TABLE
CREATE TABLE services (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    category_id UUID REFERENCES categories(id) ON DELETE SET NULL,
    slug TEXT UNIQUE NOT NULL,
    title TEXT NOT NULL,
    short_description TEXT NOT NULL,
    full_description TEXT,
    base_price NUMERIC(10, 2) NOT NULL,
    price_suffix TEXT DEFAULT 'грн',
    is_featured BOOLEAN DEFAULT false,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 4. APPOINTMENTS (LEADS) TABLE
CREATE TABLE appointments (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    service_id UUID REFERENCES services(id) ON DELETE SET NULL,
    client_name TEXT NOT NULL,
    client_phone TEXT NOT NULL,
    car_model TEXT,
    preferred_date DATE NOT NULL,
    preferred_time TIME NOT NULL,
    comment TEXT,
    status appointment_status DEFAULT 'new',
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- ROW LEVEL SECURITY (RLS) POLICIES
ALTER TABLE categories ENABLE ROW LEVEL SECURITY;
ALTER TABLE services ENABLE ROW LEVEL SECURITY;
ALTER TABLE appointments ENABLE ROW LEVEL SECURITY;

-- Public can read categories & services
CREATE POLICY "Public categories are viewable by everyone" 
ON categories FOR SELECT USING (true);

CREATE POLICY "Public services are viewable by everyone" 
ON services FOR SELECT USING (true);

-- Anonymous/Public users can submit appointments, but cannot read or edit them
CREATE POLICY "Public users can insert appointments" 
ON appointments FOR INSERT WITH CHECK (true);

-- Authenticated admins only can view/update appointments
CREATE POLICY "Admins have full access to appointments" 
ON appointments FOR ALL TO authenticated USING (true);

-- SEED DATA
INSERT INTO categories (slug, name, sort_order) VALUES
('diagnostics', 'Діагностика', 1),
('maintenance', 'Технічне обслуговування', 2),
('chassis', 'Ходова частина та колеса', 3),
('climate', 'Кліматичні системи', 4);

INSERT INTO services (category_id, slug, title, short_description, base_price, price_suffix, is_featured) VALUES
((SELECT id FROM categories WHERE slug = 'diagnostics'), 'comp-diag', 'Комп''ютерна діагностика електронних систем', 'Повне зчитування помилок, адаптація блоків керування та аналіз параметрів роботи двигуна.', 450, 'грн', true),
((SELECT id FROM categories WHERE slug = 'diagnostics'), 'chassis-diag', 'Повна діагностика ходової частини', 'Ретельна перевірка підвіски, сайлентблоків, амортизаторів, кульових опор та гальмівної системи.', 350, 'грн', true),
((SELECT id FROM categories WHERE slug = 'chassis'), 'tire-fitting', 'Сезонний шиномонтаж (комплект 4 коліс, R15)', 'Комплексна заміна гуми, якісне 3D-балансування дисків на сучасному німецькому верстаті.', 800, 'грн', false),
((SELECT id FROM categories WHERE slug = 'maintenance'), 'oil-service', 'Заміна мастила та фільтрів двигуна', 'Експрес-відкачування або злив мастила, монтаж масляного, повітряного та паливного фільтрів.', 300, 'грн', true),
((SELECT id FROM categories WHERE slug = 'chassis'), 'wheel-alignment', 'Розвал-сходження (3D)', 'Високоточне комп''ютерне калібрування кутів установки коліс на лазерному стенді останнього покоління.', 600, 'грн', false),
((SELECT id FROM categories WHERE slug = 'climate'), 'ac-refill', 'Заправка та обслуговування автокондиціонерів', 'Вакуумація контуру, повна перевірка на витоки, долив свіжого мастила та заправка фреоном R134a.', 700, 'грн + фреон', false);
```

---

## 3. UI/UX Specifications & State Logic

### A. Quick Booking Modal (Global Flow)
- **Trigger**: Any "Записатися", "Швидкий запис", or service card CTA button opens a responsive dialog (Radix Dialog / shadcn `Dialog`).
- **Preselection**: When triggered from a specific service card, pass the `service_id` via state or URL query (`?service=id`) to auto-select and lock/highlight that service in the dropdown.
- **Form Masking & Validation**:
  - `client_name`: min 2 chars.
  - `client_phone`: Strict Ukrainian phone mask: `+38 (0XX) XXX-XX-XX` using custom input mask or regex verification `^(\+?380)[0-9]{9}$`.
  - `preferred_date`: Native datepicker or accessible Calendar component. Disabled past dates and Sundays (day === 0).
  - `preferred_time`: Select field restricted to operating hours (09:00 - 18:30 in 30-min intervals).
- **UX States**:
  - `idle`: Standard pristine form.
  - `submitting`: Disable inputs, display Spinner, replace submit label with "Відправка запису...".
  - `success`: Swap modal content with a clear Checkmark animation: "Заявку прийнято! Ми зателефонуємо вам протягом 10 хвилин." Includes a "Закрити" button.
  - `error`: Inline field errors + Sonner error toast on Supabase failure.

### B. Dynamic Services Filtering (`/services`)
- **Category Filter Tabs**: Horizontal scrollable badges (`Всі послуги`, `Діагностика`, `ТО`, `Ходова`, `Клімат`).
- **Live Search**: Instant text input filtering by service title and description with debouncing (300ms).
- **Responsive Layout**:
  - 3-column grid (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6`).
  - Empty search state: "Послуг за вашим запитом не знайдено" with a reset filter button.
- **Service Cards**:
  - Badges for category & featured status.
  - Price indicator (`від [price] [suffix]`).
  - Clear hierarchy: Title -> 2-line clamped description -> Bottom metadata & primary button "Записатися".

---

## 4. Structure & Content Architecture

### Global Shared Layout
- **Navbar**: Logo (`АвтоРемСервіс`), links (`Головна`, `Послуги`, `Контакти`), emergency phone `+38 (067) 000-00-00` (clickable `tel:`), and a dynamic "Записатися онлайн" CTA button opening the modal.
- **Footer**: Company bio, quick navigation, contacts, working hours (Пн–Пт: 09:00–19:00, Сб: 09:00–16:00, Нд: Вихідний), legal disclaimer, copyright.

### Page 1: Home (`/`)
1. **Hero Section**:
   - Title: `Професійний автосервіс та комп'ютерна діагностика`
   - Subtitle: `Швидке визначення несправностей, сучасне обладнання та офіційна гарантія на всі види робіт.`
   - CTAs: Primary "Записатися на діагностику" (opens modal), Secondary "Переглянути ціни" (anchors/routes to `/services`).
   - Trust Badges: `Гарантія 12 місяців`, `Сучасні сканери`, `Майстри з досвідом 5+ років`.
2. **Advantages Grid**: 4 cards highlighting speed, transparent estimate approvals before repairs, parts inventory, and certified team.
3. **Featured Services**: Display top services (`is_featured = true`) fetched dynamically from Supabase.
4. **Step-by-Step Workflow**: 1. Запис онлайн -> 2. Діагностика та погодження кошторису -> 3. Виконання робіт -> 4. Контроль якості та видача авто.
5. **Customer Reviews**: Testimonials slider/grid with vehicle tags (e.g., "Volkswagen Passat B8", "BMW X5").
6. **Lead Magnet**: "Отримайте 10% знижки на першу комп'ютерну діагностику" inline capture form.

### Page 2: Services & Pricing (`/services`)
1. **Breadcrumbs**: `Головна` > `Послуги`.
2. **Catalog Toolbar**: Live Search input + Category pill filters.
3. **Services Grid**: Complete list loaded from the DB with fallback skeletons.
4. **Deep-Dive Promo Banners**:
   - *Шиномонтаж*: Highlight German balance calibration, sensor safety, tyre storage availability.
   - *Комп'ютерна діагностика*: Detailed explanation of dealer-level protocol scanning vs generic OBD2 tools.
5. **Direct CTA Bar**: "Не впевнені, яка послуга потрібна? Опишіть симптом майстру."

### Page 3: Contacts (`/contacts`)
1. **Breadcrumbs**: `Головна` > `Контакти`.
2. **Contact Grid**:
   - Physical Address: `м. Київ, вул. Автомобільна, 12Б (навпроти WOG)`
   - Phone Numbers: `+38 (067) 000-00-00` (Direct links for Telegram / Viber)
   - Working Hours & Email: `info@autorem.ua`
3. **Interactive Map**: Google Maps / OpenStreetMap responsive iframe embedded with custom pin coordinates.
4. **Booking & Contact Form**: Complete implementation of the appointment form with client feedback note: *"Заповніть форму нижче, і наш адміністратор зв'яжеться з вами протягом 10 хвилин для уточнення деталей візиту."*

---

## 5. Implementation Guidelines
- Keep all TypeScript interfaces strongly typed (create a central `types/database.ts` reflecting the schema).
- Add skeleton loaders for asynchronous Supabase requests.
- Ensure strict WCAG contrast compliance: high contrast dark slate/zinc neutral tones with high-visibility automotive accent colors (e.g., amber/orange `#F59E0B` or electric blue `#2563EB`).
```