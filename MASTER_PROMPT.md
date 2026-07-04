# MASTER PROMPT — NewCare Clinic Case Management System

> Copy everything below this line and give it to an AI coding agent to build the system.

---

## ROLE

You are a senior full-stack developer. Build a complete **Clinic Case Management System** for **NewCare Clinic**, a medical clinic serving hotel guests in Sharm El Sheikh, Egypt. The clinic registers daily patient cases (tourists staying at partner hotels), produces medical reports, tracks services/medications/consumables per case, and follows each case through billing until payment.

## ARCHITECTURE REQUIREMENT — LOCAL FIRST, WEB LATER

The system must run **100% locally on a single Windows PC with no internet required**, but must be built so it can later be deployed to the web **without rewriting**:

- Build it as a **web application served locally**: backend API + browser-based frontend, accessed at `http://localhost` on the clinic PC.
- Recommended stack: **Python (FastAPI or Django) or Node.js (Express/Next.js)** backend, **SQLite** database for local mode with an ORM (SQLAlchemy / Prisma) so switching to **PostgreSQL** for web deployment is a config change only.
- All file storage (uploaded documents, generated reports) goes to a configurable local folder (`./data/uploads`), abstracted so it can later point to cloud storage.
- Provide a simple **one-click start** (a `start.bat` / desktop shortcut that launches the server and opens the browser).
- Include **automatic daily database backup** to a local `./backups` folder.
- Phase 2 (web): same codebase deployed to a server with PostgreSQL, HTTPS, and login from anywhere. Design authentication and configuration with this in mind from day one.

## USERS & ROLES

Simple login with username/password. Roles:

1. **Receptionist** — registers cases, enters patient/insurance/billing data, uploads documents, manages statuses, sends emails.
2. **Doctor** — everything receptionist can do, plus create/edit the **medical report** section.
3. **Admin** — everything, plus manage users and the dropdown lists (hotels, travel agencies, insurance companies, services, medications, consumables, prices).

## PART 1 — CASE REGISTRATION

### Step 1: Patient & case information

**Mandatory fields (case cannot be saved without them):**

| # | Field | Type |
|---|-------|------|
| 1 | Patient full name | Text |
| 2 | Date of birth | Date, displayed/entered as **dd/mm/yyyy** (auto-calculate and show age) |
| 3 | Hotel name | Dropdown: `Rehana Royal Beach`, `Rehana Sharm Resort` (admin can add more later) |
| 4 | Room number | Text |
| 5 | Nationality | Dropdown with **all world nationalities**, searchable |
| 6 | Gender | Dropdown: `Male`, `Female` |
| 7 | Case reported by | Dropdown: `Walk-in`, `Reception`, `Insurance company`, `Hotel guide`, `Other` — if `Other`, show a required free-text field to write the referrer |

**Optional fields (can be left empty and completed later at any time):**

| # | Field | Type |
|---|-------|------|
| 8 | Passport number | Text |
| 9 | Phone number | Text |
| 10 | Travel agency | Dropdown from an admin-managed travel agency list, plus `Other` → free-text manual entry |
| 11 | Arrival date | Date dd/mm/yyyy |
| 12 | Departure date | Date dd/mm/yyyy |

### Step 2: Case category (mandatory choice)

**Category A — Insurance case.** Sub-type (choose one):
- **Direct billing** — the insurance company pays the clinic directly. May include a **franchise/deductible** paid by the patient (if any, record the amount and its currency).
- **Pay & reimburse** — the patient pays the clinic here and claims reimbursement from their insurance.

Insurance details form (shown only for insurance cases):
- Insurance policy name (insurance company name) — dropdown from admin-managed list + `Other` manual entry
- Policy number — text
- Coverage period — start date and end date (dd/mm/yyyy)
- Deductible — `Yes` / `No`; if Yes → amount + currency
- Currency — dropdown: `EGP`, `USD`, `EUR`, `GBP`
- Assistance company — text/dropdown (admin-managed list)
- Assistance case reference number — text
- Local provider — `Yes` / `No`; if Yes → local provider name + **local provider reference number**

**Category B — Cash case.**
- Currency — dropdown: `EGP`, `USD`, `EUR`, `GBP`

### Step 3: Case number generation

On save, generate a **unique sequential case number starting with `NC26`**, e.g. `NC26-0001`, `NC26-0002`, … The prefix year part (`26`) must be configurable in settings so it can roll to `NC27` etc. Case numbers are never reused or edited.

## PART 2 — MEDICAL REPORT (doctor only)

Each case contains one medical report with these sections (all free-text unless noted; every section optional so the doctor can complete it progressively):

**1. Complaint & History**
- Patient complaint
- History of present complaint
- **If trauma / incident** (checkbox reveals these fields):
  - When it happened (date + time)
  - Where it happened (place of incident)
  - How it happened (circumstances of the trauma/incident)
  - Alcohol consumption: `Yes` / `No` (note: based on visual signs) + optional note
- Allergies: `No` / `Yes` → if Yes, specify (text)
- Chronic illness: `No` / `Yes` → if Yes, specify (text)

**2. Examination**
- General examination (include vital signs: BP, HR, RR, Temp, SpO2)
- Respiratory
- Head and neck
- Heart
- Neurological
- Abdomen
- Extremities
- Local examination

**3. Investigations**
- Laboratory investigations (list + results; allow attaching result files)
- Radiology investigations (list + findings; allow attaching images/files)

**4. Diagnosis**
- Free text + optional ICD-10 code field

**5. Management**
- Treatment/management plan
- Procedure needed: `Yes` / `No` → if Yes, procedure description
- Medications prescribed (name, dose, frequency, duration — repeatable rows)
- Follow-up visit: `Yes` / `No` → if Yes: follow-up date; each follow-up visit gets its own entry inside the case containing: date, findings, vital signs, any procedure performed, prognosis
- Fit to fly: `Yes` / `No` / `Not assessed` + comment
- Recommendations

**6. Report export**
- One click exports the full medical report to **Word (.docx) and PDF**, on a professional clinic letterhead template (clinic name/logo placeholder, case number, patient details header, doctor name & signature line, date). The exported file is automatically saved into the case's documents.

## PART 3 — SERVICES, MEDICATIONS & CONSUMABLES (billing items)

Inside each case, three item lists (each row: item from admin-managed price list or manual entry, quantity, unit price, total; currency follows the case currency):

1. **Services provided** — e.g. Examination, Follow-up visit, Procedure, Night visit, Emergency call, etc.
2. **Medications provided** — from an admin-managed medication list with prices.
3. **Consumables used** — from an admin-managed consumables list with prices.

The system totals each list and shows a **grand total for the case**, and can generate an **invoice (PDF/Word)** listing all items with the case number, patient details, and totals.

## PART 4 — CASE DOCUMENTS

Each case has a documents area to upload/attach files (PDF, images, docs), each with a type label:
- Passport copy/stamp
- Voucher
- Flight tickets
- Insurance policy
- Patient information form
- Investigations (lab results)
- Radiology images/reports
- Medical report (auto-added on export)
- Invoice (auto-added on generation)
- Other

Show a **document completeness checklist** per case so staff can see what is still missing.

## PART 5 — CASE STATUS & WORKFLOW TRACKING

The main screen is a **case list table** (newest first) with search and filters (by date range, hotel, category cash/insurance, insurance company, status, patient name, case number). Each case row shows its status flags:

| Status field | Values |
|--------------|--------|
| Case created | date (automatic) |
| Documents completed | Yes / No |
| Sent by email | Yes / No (+ date) |
| Invoice sent | Yes / No (+ date) |
| GOP (Guarantee of Payment) received | Yes / No (+ date, insurance cases) |
| Paid | Paid / Not paid (+ date, amount) |

Color-code rows/badges by status (e.g. red = missing documents, yellow = awaiting GOP/payment, green = paid & complete). Include a simple **dashboard**: cases today / this month, cash vs insurance count, unpaid cases, revenue per currency.

## GENERAL REQUIREMENTS

- All dates displayed as **dd/mm/yyyy** everywhere.
- Every dropdown list (hotels, travel agencies, insurance companies, assistance companies, nationalities, services, medications, consumables) must be editable by Admin in a settings area — no hardcoded lists in code.
- Autosave or explicit save with confirmation; never lose entered data on navigation.
- Audit trail: record who created/edited each case and when.
- UI in **English**, clean, fast, usable on a normal PC screen; keyboard-friendly data entry for the receptionist.
- Validate inputs (dates, required fields) with clear error messages.
- Seed the database with: the two hotels, the four currencies, full nationality list, the "case reported by" options, and example services (Examination, Follow-up).
- Provide a README with install steps for a non-technical user on Windows (one-click start) and instructions for the future web deployment.

## DELIVERABLES

1. Full source code, well-structured and commented.
2. Database schema/migrations.
3. Word/PDF report and invoice templates.
4. `start.bat` / launcher for local use + backup script.
5. README (local install + future web deployment guide).
6. Sample seeded data and one demo case for testing.

Build it phase by phase: (1) case registration + case list + case numbers, (2) medical report + exports, (3) billing items + invoice, (4) documents + statuses + dashboard, (5) users/roles + admin settings. After each phase the app must run and be testable.
