# 🛡️ SafeSite 360
### Digital Construction Safety, Permit to Work & Compliance Management System

**Project stage:** Planning / Proof of Concept (PoC) · **Version target:** Demo v1.0 · **Platforms:** Responsive Web + Android · **Commercial release:** Future phase

> **Project status:** This repository currently documents a proposed solution. Features, integrations, security safeguards, mobile builds and deployments described below are planned unless marked implemented. The demo is for evaluation and client presentation only—not an authorized substitute for a site's approved Permit-to-Work (PTW) process.

## 📑 Contents
1. [Vision and scope](#-vision-and-scope)
2. [Stakeholders and organization hierarchy](#-stakeholders-and-organization-hierarchy)
3. [Roles and permissions](#-roles-and-permissions)
4. [Functional modules](#-functional-modules)
5. [Seven work permit types](#-seven-work-permit-types)
6. [Permit lifecycle and approval workflow](#-permit-lifecycle-and-approval-workflow)
7. [Lift plans, MEWP and training](#-lift-plans-mewp-and-training)
8. [Inspection, incidents and reporting](#-inspection-incidents-and-reporting)
9. [Dashboard and user experience](#-dashboard-and-user-experience)
10. [Proposed technology architecture](#-proposed-technology-architecture)
11. [Data model](#-data-model)
12. [Repository structure](#-repository-structure)
13. [Local setup and deployment plan](#-local-setup-and-deployment-plan)
14. [Demo journey and sample data](#-demo-journey-and-sample-data)
15. [Security and safety controls](#-security-and-safety-controls)
16. [Development roadmap](#-development-roadmap)
17. [Commercialization roadmap](#-commercialization-roadmap)
18. [Acceptance criteria](#-acceptance-criteria)
19. [Limitations and disclaimer](#-limitations-and-disclaimer)

## 🎯 Vision and scope

SafeSite 360 is a proposed **multi-organization, multi-project** construction safety platform for **administrators, client teams, vendors and subcontractors**. It aims to digitize the preparation, review, authorization, monitoring and closure of site safety records.

**Primary goals**
- Streamline PTW requests and site-specific authorization workflows.
- Enable individual logins and granular access to assigned projects.
- Organize safety documents, equipment records, inspections, training and incidents.
- Provide auditable dashboards, status tracking, expiry warnings and reports.
- Demonstrate a complete sample workflow to prospective clients before pursuing a commercial rollout.

**Demo scope:** synthetic projects, workers, companies, equipment and documents; no operational permits, actual safety authorizations or client-sensitive data.

## 🏢 Stakeholders and organization hierarchy

```text
Platform Super Admin
└── Project / Platform Admin
    ├── Client Organization
    │   ├── Client Project Manager
    │   ├── Client Engineer
    │   └── Client Safety / Authorized Issuer
    ├── Vendor Organization
    │   ├── Vendor Manager
    │   ├── Vendor Engineer
    │   └── Equipment Coordinator / Technician
    └── Subcontractor Organization
        ├── Project Manager
        ├── Project Engineer
        ├── Site Engineer
        ├── Safety Officer
        └── Supervisor
```

An administrator can register multiple organizations and link each to one or more projects. Users have **individual accounts** and can be members of multiple projects with different roles. An organization type does not automatically grant access to every project.

| Party | Responsibility | Typical access |
| --- | --- | --- |
| **Client** | Project oversight, technical and safety review, authorized PTW issuance where applicable | Assigned project records, reviews, approvals, reports |
| **Vendor** | Supply of materials/equipment, certificates, delivery and maintenance records | Its own supplies, equipment, TPI and related submissions |
| **Subcontractor** | Work execution, manpower, safety submissions and site coordination | Its own permits, workers, inspections and reports |
| **Platform / Project Admin** | Configuration and membership management | Scoped administrative settings |

> The precise responsibilities of client, vendor and subcontractor are configurable per contract/site. Vendor users may need PTW access if they execute site activities.

## 🔐 Roles and permissions

**Role-based access control (RBAC)** must be enforced on the backend, not solely by hiding UI controls. Permissions are **project-scoped** and may be supplemented with explicit workflow assignments.

| Role | Main actions |
| --- | --- |
| Super Admin | Platform configuration, organization provisioning, audit oversight |
| Project Admin | Project creation, membership, workflow templates and assignments |
| Admin Safety | Site safety configuration, safety checklist management |
| Client Project Manager | Project monitoring, assigned managerial reviews |
| Client Engineer | Technical review and comments |
| Client Safety / Authorized Issuer | Final safety authorization **only when formally designated** |
| Vendor Manager / Engineer | Equipment and supply records, assigned submissions |
| Subcontractor Project Manager | Internal managerial review and execution monitoring |
| Project Engineer | Technical documents, coordination, work package review |
| Site Engineer | Draft and submit permits; site updates and closure requests |
| Safety Officer | JSA/HIRA checks, inspections, safety review, observations |
| Supervisor | Toolbox talks, worker attendance, daily pre-work checks |

**Permission examples:** `project.view`, `permit.create`, `permit.submit`, `permit.technical_review`, `permit.safety_review`, `permit.issue`, `permit.suspend`, `permit.close`, `equipment.manage`, `training.record`, `reports.export`, `users.manage`.

**Design rules:** no self-approval where segregation of duties is required; no unauthorized cross-organization record browsing; all decisions logged with actor, timestamp and reason.

## 🧰 Functional modules

| Module | Planned features |
| --- | --- |
| Organization Management | Organization type, contact, status and project associations |
| User Management | Invite/create account, assign role, activate/deactivate, reset access |
| Project Management | Project code, zones, locations, shifts, project membership |
| Permit to Work | Seven PTW templates, dynamic forms, attachments, review, issue, close |
| Job Safety Analysis (JSA) | Task steps, hazards, controls, reviewers, document revision |
| HIRA / Risk Assessment | Hazard, likelihood, severity, controls, residual risk |
| Toolbox Talk (TBT) | Topic, trainer, attendance, worker acknowledgment |
| Lift Plan | Lift category, load, rigging, ground conditions, team, drawings and review |
| MEWP | Operator training, assessment, competency and equipment checks |
| Safety Training | Training matrix, courses, attendance, certificates and validity |
| Equipment & TPI | Asset list, certificates, inspection dates, defects and restrictions |
| Inspections & Audits | Scheduled checklists, findings, corrective actions and evidence |
| Incident / Near Miss | Reporting, investigation, severity, actions and closeout |
| Safety Observations / NCR | Unsafe acts/conditions, assignment, evidence and verification |
| Document Control | Versioning, document categories, review and access control |
| Notifications | Review assignments, rejection, expiry, overdue actions |
| Dashboard & Reports | Permit counts, open actions, training coverage, trend indicators |
| QR Verification | Read-only permit summary and current status with access restrictions |
| Audit Trail | Immutable-style event log design for status changes and decisions |

## 📝 Seven work permit types

All permits use common fields such as **permit number, project, location, work description, requester, contractor, workforce, start/end window, hazards, control measures, checklist, attachments, review history and final status**.

| Permit | Additional information / safeguards |
| --- | --- |
| **Electrical Work Permit** | Circuit/equipment ID, isolation points, LOTO, voltage, test-before-touch, competent persons |
| **Hot Work Permit** | Welding/cutting/grinding, fire watch, combustibles, extinguishers, gas test where required, post-work fire checks |
| **Work at Height Permit** | Work elevation, fall protection, anchors, platform/scaffold inspection, rescue plan |
| **Confined Space Permit** | Entry team/attendant, atmosphere measurements, ventilation, isolation, communication, retrieval/rescue arrangements |
| **Excavation Permit** | Excavation depth, utility scan, drawings, shoring/sloping, access, barricades, soil and adjacent structures |
| **Lifting Permit** | Load/radius, crane/rigging details, capacity validation, exclusion zone, lift plan and certificates |
| **General Work Permit** | Work activity, area conditions, housekeeping, PPE and task-specific controls |

**Key controls (future implementation):** mandatory fields per permit type, required document checklist, site-specific approval routing, permit validity, shift extension/revalidation, suspension, reopening by new authorization and closeout verification.

> Checklists are templates only; they must be reviewed against project rules and applicable laws/standards before live use.

## 🔄 Permit lifecycle and approval workflow

### Proposed configurable states
```text
DRAFT
  ↓ Submit
SUBMITTED → TECHNICAL_REVIEW → SAFETY_REVIEW → MANAGER_REVIEW
  ↓ (when configured)
CLIENT_TECHNICAL_REVIEW → AUTHORIZED_ISSUER_REVIEW
  ↓ Issue only after all mandatory checks
ISSUED → ACTIVE → CLOSURE_REQUESTED → CLOSED
          ↘ SUSPENDED → REVALIDATION / NEW AUTHORIZATION
```

At any review stage, an authorized reviewer may **return for correction** or **reject** with a recorded reason. **EXPIRED** permits must not remain actionable. Different projects can configure a shorter or longer approval chain, conditional reviewers, and delegation rules.

**Typical demonstration path**
1. Site Engineer prepares an Electrical PTW, JSA, isolation checklist and supporting files.
2. Project Engineer performs technical verification.
3. Subcontractor Safety Officer checks hazards and controls.
4. Project Manager gives the required internal review.
5. Client Engineer completes technical review where configured.
6. Client Safety / designated Permit Issuer completes final issuance.
7. Authorized personnel verify pre-start conditions and activate the permit.
8. Site team requests closure; designated authority verifies handback and closes it.

**Safety-sensitive rules:** approval is not equivalent to a field check; digital issuance must not bypass physical isolation, gas testing, rescue readiness, simultaneous-operation review or site-specific authorization.

## 🏗️ Lift plans, MEWP and training

### Lift Plan Preparation
- General lift information, work area, date and lift classification.
- Equipment/rigging selection, certificates, inspection and competency.
- Load weight, dimensions, center of gravity, lifting points and rigging configuration.
- Crane capacity versus radius, boom configuration and ground/bearing assessment.
- Site sketch, exclusion zone, obstruction/weather review, signaling and contingency plan.
- Technical and safety review, approval and document revision history.

**Note:** calculation tools, if introduced, must be engineered, validated and independently checked by qualified personnel. The demo must not certify a lift as safe.

### MEWP Training & Competency
- Operator profile and training provider.
- Equipment categories (scissor lift, boom lift).
- Training attendance, theory/practical assessment and status.
- Certificates, issue/expiry date, verification record.
- Pre-use inspection, familiarization and rescue-plan reference.
- Dashboard reminders for expiring competencies.

### General Safety Training
- Induction, work-at-height, electrical, hot work, fire safety, emergency response and other configurable topics.
- Course calendar, trainers, attendee list, assessment and certificate tracking.
- Project-level training compliance matrix.

## 🧯 Inspection, incidents and reporting

### Inspection / Third-Party Inspection (TPI)
Asset ID, serial number, owner, inspection checklist, certificate upload, defects, quarantine status, issue and expiry dates.

### Incident and Near-Miss
Event date/time, site location, involved parties, description, immediate action, witness/evidence uploads, investigation, root-cause classification, corrective/preventive actions and closure review.

### Reporting
- Permit register: created, submitted, pending, issued, active, suspended, expired, closed.
- Filters: project, contractor, permit type, date, location, status.
- Training matrix and expiring certificates.
- Asset/TPI register and overdue inspections.
- Safety observation, NCR and CAPA progress.
- Export plans: printable PDF and CSV; QR reference for permits.

## 📊 Dashboard and user experience

**Proposed desktop dashboard:** KPI cards, permit-by-type distribution, reviewer work queue, expiring permits, equipment compliance, overdue actions and project switcher.

**Proposed Android experience:** mobile-first forms, camera attachments, permit lookup/QR scanner, personal assigned tasks, worksite updates and notifications.

**Demo UX principles:** readable in site conditions, clear status labels, minimal taps, accessible form errors, audit details and visible distinction between **demo data** and live records.

## 🧱 Proposed technology architecture

| Layer | Proposed technology |
| --- | --- |
| Source control & CI | GitHub + GitHub Actions |
| Web UI | React + Vite + TypeScript |
| Styling / components | Tailwind CSS, accessible component primitives |
| Android wrapper | Capacitor (shared React frontend) |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| Authorization | PostgreSQL Row Level Security (RLS) and server-side checks |
| Files | Supabase Storage with scoped storage policies |
| Server-side functions | Supabase Edge Functions / trusted backend as required |
| Static web demo | GitHub Pages (no real credentials or secrets) |
| Production web hosting | To be selected after commercial requirements |
| Permit print / export | PDF generation library, with server validation if required |
| QR codes | Generated opaque reference linked to an authorized status view |
| Push messaging | Firebase Cloud Messaging (later phase) |

```text
               GitHub source + CI
                       |
          +------------+-------------+
          |                          |
  React Web Application      Capacitor Android APK
          |                          |
          +------------+-------------+
                       |
              Supabase Auth / API
                       |
        +--------------+-------------+
        |              |             |
    PostgreSQL      Storage     Server Functions
    + RLS           + Rules     + Audit / Validation
```

For the **first showcase**, an entirely client-side React website with clearly labeled fictional records may be sufficient. That demo will **simulate** login and approval behavior rather than provide actual secure authorization. Real logins, restricted storage and durable multi-user workflows require the backend phase.

## 🗃️ Data model

Initial proposed entities:
- `organizations`: id, name, type (client/vendor/subcontractor), status
- `projects`: id, code, name, location, status
- `project_organizations`: project_id, organization_id, contract_scope
- `profiles`: auth_user_id, display_name, organization_id, status
- `project_memberships`: user_id, project_id, role_id, active
- `roles` / `permissions` / `role_permissions`
- `permit_templates`: type, form schema, revision, checklist requirements
- `permits`: reference, type, project_id, requester_id, status, validity window
- `permit_fields`: permit_id, template field, response
- `permit_reviews`: permit_id, stage, reviewer_id, decision, reason, timestamp
- `permit_events`: permit_id, actor_id, event_type, previous/new status
- `documents`: project_id, owner, storage reference, revision, access class
- `workers`, `equipment`, `inspections`, `tpi_certificates`
- `trainings`, `training_attendance`, `competencies`
- `lift_plans`, `jsa_records`, `hira_records`, `toolbox_talks`
- `incidents`, `observations`, `corrective_actions`, `notifications`

All operational records should carry project and ownership context. Plan foreign keys, indexes, retention policies, soft deletion where needed, and defense-in-depth RLS.

## 📂 Repository structure

**Proposed layout — not yet implemented:**
```text
SafeSite-360/
├── README.md
├── public/
├── src/
│   ├── app/
│   ├── components/
│   ├── features/
│   │   ├── auth/
│   │   ├── organizations/
│   │   ├── projects/
│   │   ├── users/
│   │   ├── permits/
│   │   ├── lift-plans/
│   │   ├── mewp/
│   │   ├── training/
│   │   ├── equipment/
│   │   ├── inspections/
│   │   ├── incidents/
│   │   └── reports/
│   ├── lib/
│   └── demo-data/
├── supabase/
│   ├── migrations/
│   └── functions/
├── android/                 # generated via Capacitor
├── docs/
│   ├── workflows/
│   ├── security/
│   └── client-demo/
├── .github/workflows/
├── .env.example             # placeholder names only
└── package.json
```

## 🚀 Local setup and deployment plan

### Planned requirements
- Node.js LTS, npm and Git.
- Android Studio/JDK for Android builds.
- Optional Supabase project once backend integration begins.

### Planned React + Vite initialization
These commands are **scaffolding guidance**. They will become the supported setup once application files are committed.

```bash
git clone https://github.com/Ramanan48/SafeSite-360.git
cd SafeSite-360
npm create vite@latest . -- --template react-ts
npm install
npm run dev
```

**Do not overwrite repository files when scaffolding an existing codebase; inspect changes first.** After app implementation, expected commands will be `npm install`, `npm run dev`, `npm run build`, and `npm run preview`.

### Planned GitHub Pages demo
1. Build frontend with correct Vite base path (`/SafeSite-360/` for a project site).
2. Configure GitHub Actions workflow to install dependencies, build and publish static artifacts.
3. In repository **Settings → Pages**, select **GitHub Actions** as deployment source.
4. Verify deployed URL and routes on desktop and mobile.

**Anticipated demo URL:** https://ramanan48.github.io/SafeSite-360/ — **not live until publishing is configured and a successful deployment is verified**.

### Planned Android build
1. Add Capacitor packages and initialize Android platform after React UI exists.
2. Configure app ID, display name and Android toolchain.
3. Add GitHub Actions APK build with pinned toolchain versions.
4. Obtain a **debug APK** as an Actions artifact for testing.
5. For later distribution, configure secure release signing and Play Store policies as applicable.

**No APK is currently claimed to exist.**

### Planned backend phase
- Create Supabase project, schema migrations, RLS and storage policies.
- Implement verified email-based authentication; never store plaintext passwords.
- Use environment variables for **public** client configuration only.
- Keep service-role keys, signing keys and API secrets out of the repository and frontend.
- Test permission isolation across project/organization and role combinations.

## 🎬 Demo journey and sample data

Demonstration accounts are **fictional role personas**, not real deployed login credentials.

| Demo persona | Scenario |
| --- | --- |
| Super Admin | Create two projects and three organizations |
| Project Admin | Assign users/roles to Project Alpha |
| Site Engineer | Create Electrical Work Permit |
| Project Engineer | Review technical scope and attachments |
| Safety Officer | Check JSA and safety checklist |
| Project Manager | Conduct internal managerial approval |
| Client Engineer | Review project interface and work conditions |
| Client Safety / Authorized Issuer | Simulate final permit issuance |
| Supervisor | Review active permit and submit closure request |
| Vendor Engineer | Upload fictional equipment/TPI certificate |

**Presentation scenario:** create project → onboard organizations → assign roles → submit PTW → return for correction → resubmit → review/authorize → show QR and permit PDF preview → close permit → inspect dashboard and audit history.

**Sample data principles:** use invented company names, non-personal worker identities, fictional permit codes, synthetic dates and placeholder documents clearly watermarked **DEMO / NOT VALID FOR SITE WORK**.

## 🔒 Security and safety controls

**For production (not assumed implemented):**
- Individual identity and secure password/session handling.
- Least-privilege, backend-enforced RBAC and project isolation.
- PostgreSQL RLS and scoped file access with private storage buckets.
- No hardcoded secrets, service-role tokens or real user passwords in source.
- File type/size validation, malware scanning where feasible and signed file URLs.
- Critical action history: who changed what, when and why.
- Approval assignment validation; protection against unauthorized self-issuance.
- Time-zone aware timestamps, permit expiration and audit-consistent corrections.
- Backup/recovery, retention periods, access review, application testing and incident response.
- Independent verification of workflows against the client's PTW rules and applicable legislation.

A QR code must not reveal confidential details without authorization or be treated as sufficient proof of safety authorization. Site personnel must verify the authoritative permit state.

## 🗺️ Development roadmap

| Phase | Deliverables | Status |
| --- | --- | --- |
| 0. Requirements & README | Product specification, roles, safety modules, proposed architecture | **Documented** |
| 1. UI demonstration | Responsive dashboard, navigation, sample data, simulated role switch | Planned |
| 2. PTW prototype | Seven forms, draft/submission, attachments mock, reviewer status | Planned |
| 3. Additional modules | Lift plan, MEWP, safety training, equipment, incident interfaces | Planned |
| 4. Demo exports | PDF preview, QR simulation, reports, client presentation | Planned |
| 5. Android testing | Capacitor integration, debug APK workflow and device testing | Planned |
| 6. Backend foundation | Supabase authentication, schema, RLS, secure upload, server actions | Planned |
| 7. Production hardening | Security review, validation, audit, backups and compliance approvals | Future |
| 8. Commercial delivery | Tenant provisioning, licensing, support and operations | Future |

The README is **not** evidence of feature completion. Mark a module implemented only after code, tests and user verification.

## 💼 Commercialization roadmap

After successful client feedback, potential additions:
- Tenant onboarding and separation for multiple independent customer companies.
- Subscription plans, billing, licensing and payment processing.
- White-label organization branding and custom domains.
- Client-specific PTW templates and configurable approval matrices.
- Managed notifications, escalations and mobile offline sync.
- Production-grade monitoring, backup/recovery and support.
- Enterprise SSO, reporting, integrations and administrative audit tooling.
- Penetration testing, regulatory/legal review, privacy notices and data-processing terms.

**Recommended separation:** prototype with sample data now; integrate real personnel data and issue genuine site permits **only after** the production safety/security reviews and written site authorization.

## ✅ Acceptance criteria

**PoC demonstration is ready when:**
- [ ] Website loads consistently on desktop and mobile.
- [ ] Multiple fictional projects, clients, vendors and subcontractors can be displayed.
- [ ] All 7 permit templates are explorable.
- [ ] Electrical PTW scenario can be demonstrated end-to-end.
- [ ] Role-specific dashboards and approval actions are illustrated accurately.
- [ ] Lift plan, MEWP, training and equipment modules have useful demo screens.
- [ ] Safety observation, incident and inspection records can be viewed in the demo.
- [ ] Dashboard totals match synthetic permit records.
- [ ] Demo PDF/QR screens clearly state **NOT VALID FOR SITE WORK**.
- [ ] Client presentation scenario is documented.
- [ ] Android debug APK builds and is tested **if** mobile delivery is part of this presentation.

**Production acceptance additionally requires:** secure authentication, backend authorization and file access tests, enforced workflow rules, full audit traceability, backup tests, device tests, safety compliance review and client sign-off.

## ⚠️ Limitations and disclaimer

This is an **early-stage concept and demonstration project**. A digital permit interface **does not itself authorize work**. Never use a PoC-generated permit, digital signature, QR result, calculation or training certificate as evidence of actual competence or approval. Valid work authorization must follow the employer's and site's approved safety-management procedures, physical checks, competent personnel responsibilities and governing requirements.

All example records should be fictional; do not upload actual client drawings, worker identity documents, certificates, site incident details or confidential project information to a public demo repository.

---

**Project owner:** [Ramanan48](https://github.com/Ramanan48)  
**Repository:** https://github.com/Ramanan48/SafeSite-360  
**Document purpose:** Product requirements, development guide and client-demo planning  
**Last specification update:** 30 November 2026
