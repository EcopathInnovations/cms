# Powerplay feature inventory

Nov 30, 2026 · @Ecopath

Powerplay is a construction ERP built around projects, with five pillars: task progress and QC, material procurement and inventory, assets, labour attendance, and payables/payments. Explored read-only from the Eco Path Innovations account; nothing was created or changed. The account shows a "plan has expired" banner, so some modules may be hidden.

## Organisation-level modules

The left sidebar has 5 groups. Every list page shares the same pattern: filters, Manage Columns, Show only deleted, Export Excel, and KPI tiles above the table.

| Group | Module | What it does |
| --- | --- | --- |
| Core | Projects | Card grid of projects with % complete, planned dates, status (Active/Completed), New Project, Export Excel |
| Core | Dashboard (My Board) | Cross-project analytics: Received vs Paid, project financials, expenses this FY, indent tracking, PO tracking, issues opened/closed |
| Core | Reports & Extracts | Generate project progress reports and Excel exports asynchronously; files kept 15 days |
| Library | Material (BOM) | Master material list with item code, category, unit, specs, stock; import/export |
| Library | Vendor | Vendor master with category (Material, Labour), project mapping, bulk upload |
| Library | Client | Client master, used for raising bills |
| Library | Asset | Owned and rented asset register: type, category, location, overhead spends, status |
| Library | Checklist Templates | Reusable QA/QC checklist templates applied to tasks |
| Progress & Quality | Tasks | All tasks across projects; filters for status, delayed, open issues, work orders, pending to certify |
| Progress & Quality | Issues | Site issues raised on a task or standalone, with assignee, deadline and comment thread |
| Progress & Quality | Checklist Logs | Filled QC checklists |
| Manage: Material | Indent | Site material requests with approval, fulfilment and delivery tracking |
| Manage: Material | RFQ | Request quotes from vendors, compare responses, award |
| Manage: Material | Purchase Order | POs with approval, revisions, delivery route, payment schedule, payable tracking |
| Manage: Material | GRN | Goods received at site against a PO/TO or independent; triggers "Record Payable" |
| Manage: Material | Inventory | Per-project stock: in-stock qty, stock worth, min-stock alerts, estimated vs actual qty, variance; also subcontractor and team-member inventories |
| Manage: Material | Transfers and Requests | Move material between sites or people; transfer requests |
| Manage: Material | Material Issue / Return | Issue material to subcontractors and log returns |
| Manage: Material | Material Consumption | Daily usage log per project with quantity, entry by, tags, remarks |
| Manage: Asset | Indent, GRN, Transfers, Inventory & Warehouse | Same procurement loop as material, for equipment (owned or rented) |
| Manage: Manpower | Labour | Labour register and summary: projects, advance left, payment due |
| Manage: Manpower | Vendor Labour | Labour contractors, paid per worker or by worker count |
| Manage: Manpower | Labour Work Updates | Work done by labour per day |
| Financials: Cashflow | Payables | Bills owed (from POs, attendance, contracts) with due, overdue, withholdings/retention and release; record view and party view |
| Financials: Cashflow | Expenses | Spend by category: Material, Subcontractor, Attendance, Petty Spend, Misc, Assets |
| Financials: Cashflow | Wallet | Team and personal petty-cash wallets with top-up requests and approval |
| Financials | Payments / Payment Requests | Record outgoing payments (with approval) and raise payment or top-up requests |
| Financials | Credit | Upsell page for Powerplay's material credit line (not a product feature to copy) |
| Help | Support Ticket | Tickets, setup requests, product feedback, tutorial videos |

## Inside a project

Opening a project swaps the sidebar to a project-scoped workspace. Most org modules reappear here, filtered to the one site.

| Area | What it shows |
| --- | --- |
| Project dashboard | % complete, actual vs planned dates with days of delay, task counts (not started / in progress / completed, each with delayed), deadline and scheduled tasks, daily progress updates, breakdown by category, tag and user, optional S-curve against baseline |
| Reports | Create a progress report (PDF) for the project |
| Tasks (project plan) | Plan view (Gantt-style) and list view; WBS outline with parent tasks; baseline; start/end, actual start/end, delay, work category, links (dependencies); weightage; Upload Plan; Generate Report |
| Issues | Project-scoped issues |
| Material | Indents and Purchase Orders for this project |
| Asset | Indent, GRN, Transfers, Inventory |
| Manpower | Daily labour attendance (present, half day, overtime hours), vendor labour, work updates; prompts to record payables for unpaid days |
| Payments Received | Client receipts: billed (incl. GST), received, outstanding, payment mode, TXN reference |
| Drive | Project file store, auto-filed into folders for Task, Material, Issues and Attendance uploads, plus bulk download |
| Project Settings | Profile and dates, members and roles, PO settings (GSTIN, address, T&Cs), approval chains, tags; S-curve toggle |

## Key workflows

Three loops carry most of the product. Each step can have its own approval chain (see the next section).

**Material: procure to pay**

1. Site raises an **Indent** (material request) for a project.
2. Optional **RFQ** to vendors; compare responses and award one.
3. Create a **Purchase Order** from the indent or award, with payment schedule and T&Cs.
4. Site records a **GRN** when goods arrive; stock lands in project **Inventory**.
5. GRN or PO becomes a **Payable**; record **Payments** against it, with withholding/retention release.
6. Material is **Issued** to subcontractors, **Transferred** between sites, **Returned**, or logged as **Consumption**; inventory tracks variance against estimated quantity.

**Labour: attendance to payable**

1. Register labour (direct) or vendor labour (contractor crews).
2. Mark daily attendance in the project: present, half day, overtime. An add-on enforces live photo attendance from the mobile app with cut-off locks.
3. Log labour work updates (work done).
4. Record a **Payable** for attended days; advances are tracked and netted.
5. Pay via **Payments**, or from a site **Wallet** topped up through a payment request.

**Progress and quality**

1. Upload or build a project plan (WBS, dates, dependencies, baseline, weightage).
2. Site posts task progress updates (with photos into Drive).
3. Raise **Issues** on blocked tasks; assign, set deadline, discuss in thread.
4. Fill **QC checklists** from templates; tasks can require certification ("pending to certify").
5. Dashboard, S-curve and **Auto DPR** (scheduled daily progress report) report it out.

## Settings, roles and approvals

Configuration is where Powerplay is deepest. Multi-level approvals with conditional logic cover almost every document type.

| Setting | What it controls |
| --- | --- |
| Team Members | Org members and invitations |
| Roles and permission | Custom roles (defaults include Admin, Organization Manager, Project Manager, Site Manager, Site Engineer, Finance Manager, Collaborator Organisation). Each permission has View / Create / Edit / Delete plus "only assigned" scoping, across Progress, Resources, Inventory, Procurement, Attendance, Receivables, Financials, Assets, Organisation |
| Organisation profile | Company details, GSTIN and addresses |
| Sequence IDs | Numbering formats for Indent, PO, GRN, Material Issue, Transfer Order/Request, Work Order, RFQ, Payable, Project |
| Forms | Mandatory, additional and unique fields for PO, RFQ, Transfer Order, payments, money requests, GRN |
| Auto DPR | Automated daily progress report: pick up to 25 projects, recipients and send time |
| Categories / Tags / UOMs | Work categories, material categories, tags, units of measure |
| Approvals | Approver chains per type: Indent, RFQ, vendor award, PO, GRN, subcontractor issue/return, transfer request, asset indent/transfer/GRN, budget, resource planner, payable, client invoice, payments received, work order, checklist log |
| Attendance | Cut-off locking of past dates; paid add-on for live photo attendance and selfie punch in/out for staff |
| Address Directory | Saved delivery and billing addresses |
| PDF settings | Brand colour and templates for reports, PO, GRN, Transfer Order/Request, Payable and RA (running account) Payable PDFs |

Project-level settings add per-project members with a role, PO details (GSTIN, address, T&Cs) and project-specific approval chains.

## Hidden or plan-gated features

These show up in approvals, permissions or filters but have no menu entry on this account. That's likely because the plan has expired, but I couldn't confirm it without upgrading.

- **Budget** and **Resource Planner** (both have approval chains)
- **Client Invoice / RA billing** (client invoice approvals, RA Payable PDF; Clients page says "add a client to start raising bills")
- **Work Orders** for subcontractors (sequence ID, approvals, task filter "Tasks with Work Order")
- **BOQ** (Tags setting has a "TaskBOQ" tab)
- **Payment Terms** and **Petty Cash** (permission entries)
- **AI** button in the top bar (not opened)
- A mobile app is where site staff do most data entry: attendance photos, progress updates. I only saw the web portal.

## What to build first

Don't clone all of this. Powerplay's breadth comes from about 25 near-identical list-plus-approval screens. My recommendation is to build the shared foundation once, then add modules on top in the order your team actually uses Powerplay. Your data shows the most activity in tasks, indents, POs, GRNs, consumption and labour payables, so start there.

1. **Foundation:** organisation, projects, members, roles with View/Create/Edit/Delete permissions, sequence IDs, and one generic approval engine.
2. **Progress:** task plan with WBS, dates, dependencies and % complete; daily progress updates with photos; issues; the project dashboard.
3. **Material loop:** material master, vendors, Indent, PO, GRN, inventory, consumption.
4. **Labour and money:** attendance, payables, payments, petty-cash wallet.
5. **Later:** RFQ, transfers, assets, QC checklists, client receipts and billing, Auto DPR, PDF templates.

The biggest risk is the approval engine. If it's bolted onto each module separately, every later module costs twice as much.
