Ось готовий, високоякісний системний промпт для використання в **Bolt.new** або **Lovable.dev**. Скопіюйте блок нижче та вставте його в AI-середовище.

***

```markdown
You are a Senior Frontend Architect and Tech Lead specializing in building high-converting, modern, and accessible web applications using React, Tailwind CSS, TypeScript, Vite, and Supabase.

Build a complete production-ready, fully responsive 3-page website for an auto repair shop named **"АвтоРемСервіс"** based on the architectural specifications provided below.

---

### 🌐 GLOBAL APPLICATION SPECIFICATIONS

*   **Language:** Ukrainian (uk-UA).
*   **Tech Stack:** React (Functional Components, Hooks), TypeScript, Tailwind CSS, Lucide React (Icons), Supabase Client.
*   **UI/UX Design Style:** Modern dark/light industrial theme (Slate/Zinc palette with high-contrast Orange/Amber `#F97316` primary accent colors). High-performance animations using Framer Motion or clean CSS transitions.
*   **State Management & Data Fetching:** React Context/Hooks for local state, `@tanstack/react-query` or direct Supabase client for data operations.

---

### 🗄️ DATABASE ARCHITECTURE (Supabase SQL Schema)

Generate and execute the following SQL migration script to set up the backend database structure for booking inquiries and services:

```sql
-- 1. Enable UUID Extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- 2. Create Services Table
CREATE TABLE public.services (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    title VARCHAR(255) NOT NULL,
    category VARCHAR(100) NOT NULL DEFAULT 'general',
    price_from NUMERIC(10, 2) NOT NULL,
    description TEXT,
    is_featured BOOLEAN DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 3. Create Bookings (Inquiries) Table
CREATE TABLE public.bookings (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    client_name VARCHAR(150) NOT NULL,
    phone_number VARCHAR(30) NOT NULL,
    car_model VARCHAR(150) NOT NULL,
    service_id UUID REFERENCES public.services(id) ON DELETE SET NULL,
    service_name VARCHAR(255), -- Fallback in case service_id is NULL or "Other"
    preferred_date DATE NOT NULL,
    preferred_time TIME NOT NULL,
    comment TEXT,
    status VARCHAR(50) DEFAULT 'pending' CHECK (status IN ('pending', 'confirmed', 'completed', 'cancelled')),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 4. Enable Row Level Security (RLS)
ALTER TABLE public.services ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.bookings ENABLE ROW LEVEL SECURITY;

-- 5. RLS Policies: Services
-- Public can read active services
CREATE POLICY "Allow public read access to services" 
    ON public.services FOR SELECT 
    USING (true);

-- 6. RLS Policies: Bookings
-- Anyone (anonymous user) can insert a new booking request
CREATE POLICY "Allow anonymous insertion for bookings" 
    ON public.bookings FOR INSERT 
    WITH CHECK (true);

-- Prevent anonymous users from reading/editing existing bookings
CREATE POLICY "Disallow public select/update on bookings" 
    ON public.bookings FOR SELECT 
    USING (false);

-- 7. Seed Initial Data (Services)
INSERT INTO public.services (title, category, price_from, is_featured) VALUES
('Комп''ютерна діагностика електронних систем', 'diagnostics', 450.00, true),
('Повна діагностика ходової частини', 'diagnostics', 350.00, true),
('Сезонний шиномонтаж (R15, комплекс)', 'tire_service', 800.00, true),
('Заміна мастила та фільтрів у двигуні', 'maintenance', 300.00, true),
('Розвал-сходження (3D стенд)', 'maintenance', 600.00, false),
('Заправка та діагностика автокондиціонера', 'climate', 700.00, false);
```

---

### 🧩 COMPONENT ARCHITECTURE & UX LOGIC

#### 1. Header & Navigation (Global)
*   **Logo:** Modern brand auto symbol + text "АвтоРемСервіс".
*   **Nav Links:** Головна, Послуги, Контакти.
*   **Quick Contacts:** Phone number (+380671234567) with quick click-to-call.
*   **Action Button:** "Записатися на сервіс" -> Triggers Global Booking Modal.

#### 2. Booking Modal System (Global UX)
*   Must open dynamically from any "Замовити" or "Записатися" button.
*   If triggered from a specific service card, pre-select that service in the dropdown automatically.
*   **Form Validation Logic:**
    *   `client_name`: Required (min 2 chars).
    *   `phone_number`: Mandatory Ukrainian phone format mask (`+38 (0__) ___-__-__`).
    *   `car_model`: Required (e.g., "Skoda Octavia A7").
    *   `service_id`: Dropdown selection dynamically populated from Supabase `services` table + option "Інше".
    *   `preferred_date`: DatePicker (minimum date = today).
    *   `preferred_time`: Select field with 1-hour slots from 08:00 to 18:00.
    *   `comment`: Optional text area.
*   **Submission Handling:** Insert data directly to Supabase `bookings` table. Show an animated Success State Toast/Modal upon completion and clear form fields.

---

### 📄 PAGES SPECIFICATION & STRUCTURE

#### Page 1: Home Page (`/`)
1.  **Hero Section:**
    *   H1: "Професійний автосервіс та комп'ютерна діагностика у вашому місті"
    *   Subhead: "Сучасне обладнання, досвідчені майстри та гарантія на всі види робіт. Довірте своє авто професіоналам!"
    *   CTA: Primary button "Записатися на діагностику" (triggers modal with pre-selected "Комп'ютерна діагностика електронних систем").
2.  **Trust & Benefits Block:** 3 visual cards with icons (Точна діагностика, Чесні ціни без прихованих платежів, Офіційна гарантія).
3.  **Top Services Section:** Showcase top 4 featured services with price tags and immediate "Замовити" triggers. Includes link "Дивитися всі послуги ->".
4.  **Workflow Steps (4-step visual flow):**
    `1. Заявка / Дзвінок` ➔ `2. Діагностика та прорахунок` ➔ `3. Професійний ремонт` ➔ `4. Перевірка та видача авто`.
5.  **Customer Reviews Component:** Interactive slider or grid with 3-4 realistic client feedback cards and star ratings.
6.  **Footer (Global):** Links, working hours, copyright, and map pin.

#### Page 2: Services Catalog Page (`/services`)
1.  **Breadcrumbs Navigation:** `Головна > Послуги`
2.  **Header:** "Наші послуги та ціни" + dynamic subtitle.
3.  **Filter & Search UX Logic:**
    *   **Category Filter Tabs:** "Усі послуги", "Діагностика", "Техобслуговування", "Шиномонтаж", "Автокондиціонери".
    *   **Search Input:** Live filter by service title.
4.  **Services Grid:** Responsive grid (1 col mobile, 2 col tablet, 3 col desktop).
    *   Each card renders title, badge/category, price tag ("від X грн"), description, and a direct CTA button "Замовити послугу".
5.  **Special Promo Block ("Шиномонтаж"):** Highlighted promo banner for seasonal tire change with direct quick-action link.
6.  **Pricing Disclaimer:** Dynamic note: *"Ціни можуть змінюватися в залежності від марки та моделі автомобіля. Точну вартість уточнюйте у майстра-приймальника."*

#### Page 3: Contacts Page (`/contacts`)
1.  **Breadcrumbs:** `Головна > Контакти`
2.  **Page Title:** "Контакти та запис на сервіс"
3.  **Contact Info Grid:**
    *   📍 **Адреса:** вул. Автомобільна, 15, м. Київ
    *   📞 **Телефони:** +38 (067) 123-45-67, +38 (050) 123-45-67
    *   📧 **Email:** info@autorem.ua
    *   ⏰ **Графік роботи:** Пн-Сб: 08:00 – 19:00, Нд: Вихідний
4.  **Embedded Interactive Map:** Clean OpenStreetMap iframe or Leaflet container pointing to the address.
5.  **Inline Booking Form:** Full static booking form directly embedded on the page (mirroring modal functionality and database connection).

---

### 🚀 IMPLEMENTATION STEPS FOR AI

1. Set up Supabase client configuration utilizing environment variables (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`).
2. Create dynamic routing using `react-router-dom`.
3. Implement shared UI state for modal handling (Context API).
4. Integrate input mask library or custom pattern for Ukrainian phone numbers (+380...).
5. Build all pages with responsive Tailwind layout, smooth transitions, and proper accessibility attributes (`aria-*`).
```