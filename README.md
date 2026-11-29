<div align="center">

  <a href="https://vangarimama.vercel.app">
    <img src="./static/images/favicon.svg" alt="Vangari Mama Logo" width="88" height="88" />
  </a>

  # Vangari Mama

  **Smart Digital Scrap Trading & Circular Economy Marketplace**

  *Connecting households, workshops, and businesses with verified scrap buyers across all 64 districts of Bangladesh — featuring live price bidding, instant checkout, and automated commission tracking.*

  <p align="center">
    <a href="https://vangarimama.vercel.app">
      <img src="https://img.shields.io/badge/Live_Demo-vangarimama.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Django-6.1-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django 6.1" />
    <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" alt="Cloudinary" />
  </p>

  <p align="center">
    <a href="https://github.com/TanvirRafi716/vangarimama/stargazers">
      <img src="https://img.shields.io/github/stars/TanvirRafi716/vangarimama?style=flat-square&color=10B981" alt="GitHub Stars" />
    </a>
    <a href="https://github.com/TanvirRafi716/vangarimama/network/members">
      <img src="https://img.shields.io/github/forks/TanvirRafi716/vangarimama?style=flat-square&color=1A6638" alt="GitHub Forks" />
    </a>
    <a href="https://github.com/TanvirRafi716/vangarimama/issues">
      <img src="https://img.shields.io/github/issues/TanvirRafi716/vangarimama?style=flat-square&color=0F3D21" alt="Issues" />
    </a>
    <img src="https://img.shields.io/github/last-commit/TanvirRafi716/vangarimama?style=flat-square&color=10B981" alt="Last Commit" />
  </p>

  <p align="center">
    <a href="https://vangarimama.vercel.app"><strong>🌐 Live Application</strong></a> ·
    <a href="#-key-features"><strong>✨ Features</strong></a> ·
    <a href="#-system-architecture--workflow"><strong>🏗️ Architecture</strong></a> ·
    <a href="#-ui-showcase"><strong>📸 Screenshots</strong></a> ·
    <a href="#-getting-started"><strong>🚀 Getting Started</strong></a> ·
    <a href="https://github.com/TanvirRafi716/vangarimama/issues"><strong>🐛 Report Bug</strong></a>
  </p>

</div>

---

<div align="center">
  <img src="./static/images/vangari-app-preview.png" alt="Vangari Mama App Preview" width="100%" />
</div>

---

## 📖 Overview

**Vangari Mama** modernizes traditional scrap (*vangari*) trading by replacing opaque doorstep bargaining with a transparent, role-driven digital marketplace. Sellers can list recyclable materials—metals, plastics, e-waste, paper, and industrial scrap—with clear unit pricing and quantities, while recyclers and collectors can either purchase immediately or negotiate competitive offers in real time.

| Pillar | What It Solves |
| :--- | :--- |
| ♻️ **Circular Economy** | Streamlines recyclable material recovery from households and businesses to recyclers. |
| 🤝 **Fair Price Discovery** | Supports both fixed-price instant purchases and interactive buyer-seller bidding. |
| 🛡️ **Verified Trust Loop** | Enforces email-activated accounts, Google OAuth 2.0, and post-order mutual ratings. |
| 🇧🇩 **Built for Bangladesh** | Native `+880` phone validation (`region='BD'`), `Asia/Dhaka` timezone, and all **64 districts**. |

---

## ✨ Key Features

### 🔐 Identity, Roles & Access Control
- **Role-Based User System (`CustomUser`):** Dedicated workflows and permission guards for **Sellers**, **Buyers**, and **Admins**.
- **Hybrid Authentication:** Email/password registration with automated **HTML token activation emails** (powered by Django Signals) plus one-click **Google OAuth 2.0** via `django-allauth`.
- **Account Security:** Built-in password change, custom password reset via email tokens, and custom permission-denied / 404 error pages.
- **Localized Profiles:** Cloud-hosted profile avatars, bios, validated Bangladeshi phone numbers, and 64-district address mapping.

### 📦 Marketplace & Scrap Listings
- **Dynamic Inventory CRUD:** Sellers publish listings with title, description, unit price, quantity, category, and cloud-stored photos.
- **Search & Category Filtering:** Buyers filter available scrap inventory by category or multi-field keyword search (`title`, `description`, `category`) with server-side pagination.
- **Admin Category Control:** Platform administrators create and manage standardized scrap categories directly from the dashboard.

### 💰 Live Bidding & Automated Order Engine
- **Offer Negotiation (`bids`):** Buyers submit custom price offers (`PENDING`) on active listings; Sellers review incoming offers in a dedicated queue to **Accept** or **Reject**.
- **Instant Checkout & Commission (`orders`):** Finalizing a purchase automatically computes total order value (`price × quantity`), applies an **8% platform commission**, generates a protected order record, and transitions the listing status to `SOLD_OUT`.

### 🔔 Signal-Driven Notifications & Verified Reviews
- **Real-Time In-App Alerts (`notifications`):** `post_save` Django signals notify sellers immediately when new bids arrive and alert buyers when their offers are accepted or declined, complete with read/unread tracking.
- **Order-Verified Reviews (`reviews`):** Buyers and sellers rate and review each other after completing a transaction, backed by a database-level `UniqueConstraint` (`unique_review_per_order`) to prevent duplicate or fake feedback.

---

## 🏗️ System Architecture & Workflow

### End-to-End Trading Flow

```mermaid
flowchart LR
    subgraph Onboarding
        U["User Sign-Up / Google OAuth"] --> R{"Select Role"}
    end

    R -->|SELLER| S["Create Scrap Listing<br/>(Price, Qty, Image)"]
    R -->|BUYER| M["Browse & Filter<br/>Marketplace"]
    S --> M

    M -->|Direct Checkout| O["Create Order<br/>(Auto 8% Commission)"]
    M -->|Negotiate| B["Submit Price Offer<br/>(PENDING)"]

    B -.->|Django Signal| N1["Notify Seller"]
    B --> D{"Seller Decision"}
    D -->|Accept| A["Offer ACCEPTED"]
    D -->|Reject| X["Offer REJECTED"]
    A -.->|Django Signal| N2["Notify Buyer"]
    A --> O

    O --> L["Listing Marked SOLD_OUT"]
    L --> V["Mutual Rating & Review"]
```

### Core Data Model (ER Overview)

```mermaid
erDiagram
    CustomUser ||--o{ Listing : "sells"
    Category ||--o{ Listing : "classifies"
    CustomUser ||--o{ Offer : "places"
    Listing ||--o{ Offer : "receives"
    CustomUser ||--o{ Order : "buys / sells"
    Listing ||--o{ Order : "fulfilled_in"
    Order ||--o{ Review : "verified_by"
    CustomUser ||--o{ Notifications : "receives"

    CustomUser {
        int id PK
        string username
        string role "BUYER | SELLER"
        string phone "BD (+880)"
        string district "64 Districts"
        cloudinary profile_image
    }
    Listing {
        int id PK
        string title
        decimal price
        decimal quantity
        string status "AVAILABLE | SOLD_OUT"
        cloudinary image
    }
    Offer {
        int id PK
        decimal offer_price
        string status "PENDING | ACCEPTED | REJECTED"
    }
    Order {
        int id PK
        decimal final_price
        decimal commission_rate "Default 8.00%"
        decimal commission_amount
    }
    Review {
        int id PK
        int rating
        text comment
    }
```

---

## 📸 UI Showcase

<table>
  <tr>
    <td width="50%" align="center">
      <strong>🏪 Seller Dashboard</strong><br/><br/>
      <img src="./media/git_ss/sellerdashboard.png" alt="Seller Dashboard" width="100%" />
    </td>
    <td width="50%" align="center">
      <strong>🛒 Buyer Dashboard</strong><br/><br/>
      <img src="./media/git_ss/buyerdashboard.png" alt="Buyer Dashboard" width="100%" />
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <strong>👤 User Profile & Account Management</strong><br/><br/>
      <img src="./media/git_ss/profileview.png" alt="Profile View" width="85%" />
    </td>
  </tr>
</table>

<details>
  <summary><strong>🖼️ Click to expand Full Landing Page Preview</strong></summary>
  <br/>
  <div align="center">
    <img src="./media/git_ss/fullpage.png" alt="Full Landing Page" width="90%" />
  </div>
</details>

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend Framework** | Django 6.1, Python 3.10+, Gunicorn (WSGI) |
| **Frontend & Styling** | HTML5, Django Templates, Tailwind CSS, Vanilla JavaScript |
| **Database** | SQLite3 (Local Development), PostgreSQL Ready (`psycopg2-binary`, `dj-database-url`) |
| **Authentication** | Custom `AbstractUser`, `django-allauth` (Google OAuth 2.0), Token Email Activation |
| **Media & Static Storage** | Cloudinary (`cloudinary`, `django-cloudinary-storage`), WhiteNoise (Compressed Static) |
| **Utilities & Dev Tools** | `django-phonenumber-field`, `python-decouple`, `Pillow`, `django-debug-toolbar` |
| **Hosting & CI/CD** | Vercel Serverless Python (`@vercel/python`) |

---

## 📂 Project Structure

```text
vangarimama/
├── vangari_mama/          # Project configuration (settings, root URLs, WSGI/ASGI)
├── core/                  # Landing page, About, Services, Contact & custom error views
├── users/                 # CustomUser model, Auth, Google OAuth, Signals & Role Dashboards
├── listings/              # Scrap Categories, Listing CRUD, Searchable Marketplace
├── bids/                  # Buyer offer submission & Seller accept/reject workflow
├── orders/                # Direct checkout, 8% commission engine & Order details
├── reviews/               # Post-order mutual rating & review system
├── notifications/         # Signal-driven in-app user notifications
├── static/                # Tailwind CSS, custom styles, scripts & brand assets
├── media/                 # Local dev uploads & repository UI screenshots
├── manage.py              # Django management entrypoint
├── requirements.txt       # Locked Python dependencies
├── tailwind.config.js     # Tailwind template content configuration
└── vercel.json            # Vercel WSGI build & static caching rules
```

### Primary URL Namespaces

| Prefix | Module | Responsibility |
| :--- | :--- | :--- |
| `/` | `core` | Home, About Us (`/about-us/`), Services (`/services/`), Contact (`/contact-us/`) |
| `/users/` | `users` | Sign-up, Sign-in, Email Activation, Profile, Password Reset & Role Dashboards |
| `/accounts/` | `allauth` | Google Social OAuth 2.0 authentication callbacks |
| `/listings/` | `listings` | Marketplace (`/marketplace/`), Create/Edit Listings, Category management |
| `/bids/` | `bids` | Make Offer, Seller Offer Review Queue, Accept/Reject actions, My Bids |
| `/orders/` | `orders` | Instant Buy (`/buy-item/<id>`), Order History & Invoice Details |
| `/reviews/` | `reviews` | Verified post-order review submission |
| `/notifications/` | `notifications` | Notification center & mark-as-read redirects |

---

## 🚀 Getting Started

### Prerequisites

- **Python** `3.10+`
- **Git**
- **Cloudinary Account** (free tier works for image uploads)
- **SMTP Credentials** (e.g., Gmail App Password for account activation emails)
- *(Optional)* **Node.js / npm** (only if recompiling Tailwind CSS styles)

### 1. Clone the Repository

```bash
git clone https://github.com/TanvirRafi716/vangarimama.git
cd vangarimama
```

### 2. Create & Activate a Virtual Environment

```bash
# macOS / Linux
python3 -m venv venv
source venv/bin/activate

# Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### 3. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory (loaded via `python-decouple`):

```ini
# Core Django Settings
SECRET_KEY=your-super-secret-django-key
DEBUG=True
FRONTEND_URL=http://127.0.0.1:8000
BACKEND_URL=http://127.0.0.1:8000

# Cloudinary Media Storage
cloud_name=your_cloudinary_cloud_name
api_key=your_cloudinary_api_key
api_secret=your_cloudinary_api_secret
secure=True

# SMTP Email Configuration (Account Activation & Password Reset)
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USE_TLS=True
EMAIL_HOST_USER=your_email@gmail.com
EMAIL_HOST_PASSWORD=your_email_app_password

# Optional: PostgreSQL (uncomment PostgreSQL block in vangari_mama/settings.py)
# DB_NAME=vangarimama
# DB_USER=postgres
# DB_PASSWORD=your_db_password
# DB_HOST=localhost
# DB_PORT=5432
```

> **Tip for Local Testing:** When running over plain HTTP (`http://127.0.0.1:8000`), if login sessions don't persist in your browser, set `CSRF_COOKIE_SECURE = not DEBUG` and `SESSION_COOKIE_SECURE = not DEBUG` in `vangari_mama/settings.py`.

### 5. Apply Migrations & Create a Superuser

```bash
python manage.py migrate
python manage.py collectstatic --noinput
python manage.py createsuperuser
```

### 6. Run the Development Server

```bash
python manage.py runserver
```

Visit **`http://127.0.0.1:8000/`** in your browser (Admin panel at **`http://127.0.0.1:8000/admin/`**).

*(Optional)* If modifying Tailwind classes in HTML templates, run the Tailwind watcher in a second terminal:

```bash
npx tailwindcss -i ./static/css/tailwind.css -o ./static/css/output.css --watch
```

---

## ☁️ Deployment (Vercel)

This repository is pre-configured for zero-hassle serverless deployment on **Vercel**:

1. Push your repository to GitHub.
2. Import the project in [Vercel](https://vercel.com) — `vercel.json` automatically routes requests to `vangari_mama/wsgi.py` via `@vercel/python` and serves `/static/*` with immutable cache headers (`max-age=31536000`).
3. Add all `.env` variables in **Vercel Project Settings → Environment Variables** (set `DEBUG=False` and configure a cloud PostgreSQL database such as Neon or Supabase for persistent production data).
4. Add your production domain to `ALLOWED_HOSTS` and `CSRF_TRUSTED_ORIGINS` in `vangari_mama/settings.py`.

---

## 🗺️ Roadmap

- [x] Role-based authentication (`Buyer`, `Seller`, `Admin`) & Google OAuth 2.0
- [x] Cloudinary-powered scrap marketplace with search & category filtering
- [x] Real-time buyer-seller price negotiation & signal notifications
- [x] Automated 8% commission calculation & order invoicing
- [ ] Online payment gateway integration (SSLCommerz / bKash)
- [ ] Accepted-offer dynamic price override during order checkout
- [ ] District-based geolocation filtering & interactive pickup map
- [ ] Real-time WebSocket chat between buyers and sellers

---

## 🤝 Contributing

Contributions make the open-source community thrive! To contribute:

1. **Fork** the repository
2. **Create** your feature branch (`git checkout -b feat/amazing-feature`)
3. **Commit** your changes (`git commit -m "feat: add amazing feature"`)
4. **Push** to the branch (`git push origin feat/amazing-feature`)
5. **Open** a Pull Request

---

## 👤 Author

**MD. Tanvir Hasan Rafi**
- GitHub: [@TanvirRafi716](https://github.com/TanvirRafi716)
- Live Project: [vangarimama.vercel.app](https://vangarimama.vercel.app)

---

<div align="center">
  <sub>Built with ❤️ in Bangladesh to power a cleaner, smarter circular economy. Star ⭐ this repo if you find it useful!</sub>
</div>
