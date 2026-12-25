# Hi, I'm Pradip Khatiwada

**Backend & Full-Stack Engineer** based in Nepal, focused on clean architecture, domain-driven backend systems, exact financial data modeling, and accessible web interfaces.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Pradip_Khatiwada-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pradip-khatiwada-835a2a374/)

---

### Tech Stack

- **Languages:** TypeScript, JavaScript (ES2024), SQL, Java, Python
- **Backend & Data:** Node.js, Express, Prisma ORM, PostgreSQL, REST APIs, Zod, JWT Authentication
- **Frontend:** React, Vite, TanStack Query, React Hook Form, Tailwind CSS, i18next (EN/NE)
- **Testing & Tooling:** Vitest, Supertest, React Testing Library, GitHub Actions CI, ESLint, Prettier, Git

---

### Featured Project

#### [Sahakari Ledger (सहकारी खाता)](https://github.com/lucyfer-cmd/sahakari-ledger)
Full-stack double-entry accounting and ledger platform built for Nepali savings and credit cooperatives (SACCOS).
- **Exact Money & Ledger Integrity:** Stores all NPR amounts as integer paisa (`BIGINT`), enforces balanced immutable journal postings in PostgreSQL, and uses row-level locking (`SELECT ... FOR UPDATE`) to prevent concurrent overdrafts.
- **Nepali Domain Support:** Converts Gregorian storage dates to **Bikram Sambat (BS 2000–2090)**, formats amounts in lakh/crore grouping with full Nepali numeral (`०-९`) support, calculates daily closing-balance savings interest with TDS, and generates flat & declining-balance loan schedules.
- **Bilingual & Tested:** Full English/Nepali UI with role-based access control (`ADMIN`, `ACCOUNTANT`, `COLLECTOR`, `MEMBER`) and 290+ automated unit, route, and integration tests.

---

### Other Projects

| Project | Stack | Overview |
| --- | --- | --- |
| **[AI Subscription Management](https://github.com/lucyfer-cmd/Subscription-management)** | Java, Swing | Desktop app modeling Personal & Pro AI subscription tiers, token context-window validation, team seats, and object serialization. |
| **[Scientific Calculator](https://github.com/lucyfer-cmd/Scifi_Calculator)** | Java, Swing | Custom recursive-descent expression parser with live evaluation preview, `DEG`/`RAD` trigonometry, memory registers, and a dark UI. |
| **[Medical Store Inventory & Billing](https://github.com/lucyfer-cmd/MedicalStore-Inventory-Management)** | Python, CLI | Wholesale pharmacy stock and billing CLI supporting tablet/strip units, bulk strip discounts, restocking, and automated VAT invoices. |
