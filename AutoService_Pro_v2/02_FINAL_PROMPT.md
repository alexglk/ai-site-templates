Ось готовий, високоструктурований системний промпт для розгортання проєкту в **Bolt.new** або **Lovable.dev**. Скопіюйте вміст нижче та вставте його в чат AI-генератора.

***

```markdown
# SYSTEM PROMPT: Production-Ready Auto Service Web Application

You are an expert Senior Frontend Architect and Full-Stack Developer. Build a high-converting, highly responsive 3-page web application for a Car Repair & Diagnostics Center based on the following technical specification.

---

## 1. TECH STACK & ARCHITECTURE

- **Framework:** React 18+ with TypeScript & Vite
- **Styling:** Tailwind CSS + Shadcn UI Components
- **Icons:** Lucide React
- **State Management & Data Fetching:** TanStack Query (React Query)
- **Backend & Database:** Supabase (Database, Auth, Client API)
- **Form Handling:** React Hook Form + Zod (for validation)
- **Routing:** React Router v6

---

## 2. DATABASE SCHEMAS & SECURITY (Supabase SQL)

Execute the following database structure, ENUM types, and Row Level Security (RLS) policies:

```sql
-- Create ENUM for Booking Status
CREATE TYPE booking_status AS ENUM ('pending', 'confirmed', 'completed', 'cancelled');

-- Create Services Table
CREATE TABLE public.services (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT NOT NULL,
    price_starting_from NUMERIC(10, 2) NOT NULL,
    category VARCHAR(100) NOT NULL,
    is_featured BOOLEAN DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- Create Bookings / Leads Table
CREATE TABLE public.bookings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    client_name VARCHAR(150) NOT NULL,
    phone_number VARCHAR(20) NOT NULL,
    car_model VARCHAR(150),
    service_id UUID REFERENCES public.services(id) ON DELETE SET NULL,
    service_name_fallback VARCHAR(255),
    status booking_status DEFAULT 'pending' NOT NULL,
    user_consent BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- Enable RLS
ALTER TABLE public.services ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.bookings ENABLE ROW LEVEL SECURITY;

-- POLICIES FOR SERVICES
-- Anyone can view services
CREATE POLICY "Allow public read access to services" 
ON public.services FOR SELECT USING (true);

-- POLICIES FOR BOOKINGS (Leads capture)
-- Anyone can submit a booking request (Public Insert)
CREATE POLICY "Allow anonymous users to insert bookings" 
ON public.bookings FOR INSERT 
WITH CHECK (user_consent = true);

-- Seed Initial Data for Services
INSERT INTO public.services (title, slug, description, price_starting_from, category, is_featured) VALUES
('Комп’ютерна діагностика двигуна та ЕБУ', 'computer-diagnostics', 'Повна перевірка електронних систем, зчитування та скидання помилок.', 450.00, 'Diagnostics', true),
('Повний комплекс шиномонтажу (R15)', 'tire-service-r15', 'Зняття/встановлення, демонтаж, балансування та накачування 4 коліс.', 800.00, 'Tire Service', true),
('Діагностика та ремонт ходової частини', 'suspension-repair', 'Перевірка амортизаторів, сайлентблоків, важелів, шарових опор на підйомнику.', 300.00, 'Repair', true),
('Заміна мастила та фільтрів', 'oil-change', 'Злив старого мастила, заміна масляного, повітряного та салонного фільтрів.', 250.00, 'Maintenance', false),
('Розвал-сходження (3D)', 'wheel-alignment-3d', 'Регулювання кутів встановлення коліс на сучасному 3D стенді.', 600.00, 'Maintenance', false),
('Заправка та обслуговування автокондиціонерів', 'ac-service', 'Вакуумування системи, перевірка на герметичність, заправка фреоном та мастилом.', 900.00, 'Maintenance', false);
```

---

## 3. UI/UX LOGIC & BEHAVIOR

### Dynamic Filtering on Services Page
- Implement dynamic category filter buttons (All, Diagnostics, Tire Service, Repair, Maintenance).
- Implement a real-time search input field filtering services by title and description.
- Implement price range sorting (Ascending / Descending).

### Quick Booking Modal System
- Clicking **"Записатися"** or **"Замовити послугу"** on any card opens a global Modal (`QuickBookingModal`).
- If clicked from a specific service card, pre-select that service inside the dropdown automatically.
- Form Validation Rules (using Zod):
  - `client_name`: min 2 characters, required.
  - `phone_number`: Valid Ukrainian format `+38 (0XX) XXX-XX-XX` with mask input.
  - `car_model`: Optional.
  - `service_id`: Required.
  - `user_consent`: Must be checked (`true`).
- On Successful Submit:
  - Send data to Supabase `bookings` table.
  - Display a success toast message using `sonner` or `react-hot-toast`.
  - Close the modal and reset form state.

---

## 4. PAGES & STRUCTURE REQUIREMENTS

### Global Components
- **Header:** Sticky navbar with Logo, Links (Головна, Послуги, Контакти), Clickable Phone Numbers (`tel:+380670000000`), CTA Button ("Записатися на сервіс").
- **Footer:** Address, Google Maps quick link, working hours (Пн-Сб: 08:00 – 19:00), social links, copyright.

### Page 1: Home (`/`)
1. **Hero Section:** High-impact background image of auto service, strong H1 title, dynamic subhead, quick action trigger.
2. **Advantages ("Чому ми?"):** 4 Grid cards (Точна діагностика, Гарантія, Чесні ціни, Швидкість).
3. **Featured Services Overview:** Render 3 featured services from Supabase + link "Дивитися всі послуги".
4. **How We Work:** 4-step linear visual process (Call -> Diagnostics -> Agreement -> Car Handover).
5. **Inline Lead Capture Form:** Embedded quick contact card.

### Page 2: Services & Pricing (`/services`)
1. **Breadcrumbs:** `Головна -> Послуги`.
2. **Header:** Title + Category Filter Tabs + Search bar.
3. **Services Grid:** Responsive grid (1 col mobile, 2 col tablet, 3 col desktop) displaying service cards with price tags ("від X грн") and "Записатися" CTA.
4. **Promo Banner:** Visual callout for promotional offers (e.g., "-10% на шиномонтаж при заміні мастила").
5. **Quick Booking Section.**

### Page 3: Contacts (`/contacts`)
1. **Breadcrumbs:** `Головна -> Контакти`.
2. **Split Screen Layout:**
   - **Left Column:** Full contact details, interactive phone links, operational hours, visual address pointers.
   - **Right Column:** Embedded interactive Google Maps snippet.
3. **Full Booking Form Section.**

---

## 5. DESIGN & STYLING GUIDELINES
- **Color Palette:** Premium Dark Slate/Zinc background accents, Industrial Automotive Red/Orange as primary CTA highlight (`#E53E3E` or `#F97316`), Clean Off-White for background readability.
- **Typography:** Sans-serif (Inter or Montserrat), bold high-contrast headlines.
- **Mobile First:** Ensure absolute responsiveness across all viewports (Mobile, Tablet, Desktop).
```