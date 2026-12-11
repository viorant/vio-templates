[![Viorant](https://imagedelivery.net/OpxJsEfTnxSLJ2LxB4fICw/viorant/logos/viorant/public)](https://viorant.ai)

# vio-templates

Version [0.1.0](VERSION) · [Changelog](CHANGELOG.md)

A library of ready-to-deploy [Viorant](https://viorant.ai) agents. Each agent is a portable `agent.vio` bundle with its own README and license. Agents are grouped by use case, and `repository.json` indexes all of them so a website, the `vio` CLI or a hub can search the library and fetch an agent.

## Layout

```text
vio-templates/
├── repository.json            # machine-readable index of every agent
├── README.md
├── CHANGELOG.md
├── VERSION
└── <Category>/                # one folder per use case, no spaces
    └── <Agent-Name>/
        ├── agent.vio          # the bundle
        ├── README.md          # prerequisites, credentials, deploy and call steps
        └── LICENSE.md         # MIT
```

Folder names never contain spaces. Words are joined with `-`.

## Agent sets

Each set has 20 single-purpose agents. A table row links to the template’s setup and example input.

### Service solopreneurs

| Agent | What it does |
| --- | --- |
| [Viorant Appointment No-Show Logger](Solopreneurs/Appointment-No-Show-Logger) | Turn attendance records into a consistent no-show incident log. |
| [Viorant Client Acceptance Checklist Builder](Solopreneurs/Client-Acceptance-Checklist-Builder) | Convert agreed service deliverables into a client acceptance checklist. |
| [Viorant Client Asset Intake Checker](Solopreneurs/Client-Asset-Intake-Checker) | Check that a service client supplied the files and approvals required to start. |
| [Viorant Client Data Return Checklist](Solopreneurs/Client-Data-Return-Checklist) | Prepare a checklist for returning client files at the end of a service engagement. |
| [Viorant Client Review Request Drafter](Solopreneurs/Client-Review-Request-Drafter) | Draft a review request after a completed service engagement. |
| [Viorant On-Site Visit Checklist Builder](Solopreneurs/On-Site-Visit-Checklist-Builder) | Build a practical readiness checklist for a service visit at a client site. |
| [Viorant Proposal Follow-up Drafter](Solopreneurs/Proposal-Follow-up-Drafter) | Draft one follow-up for a pending service proposal using the contact history. |
| [Viorant Service Area Eligibility Checker](Solopreneurs/Service-Area-Eligibility-Checker) | Determine whether a job location falls inside the provider’s coverage rules. |
| [Viorant Service Cancellation Terms Summarizer](Solopreneurs/Service-Cancellation-Terms-Summarizer) | Explain the provider’s supplied cancellation and rescheduling terms for one appointment. |
| [Viorant Service Capacity Planner](Solopreneurs/Service-Capacity-Planner) | Check whether booked work and new service jobs fit the owner’s capacity. |
| [Viorant Service Change Request Reviewer](Solopreneurs/Service-Change-Request-Reviewer) | Compare a client change request with the agreed scope and draft a change note. |
| [Viorant Service Delivery Status Note](Solopreneurs/Service-Delivery-Status-Note) | Draft a client status note from the provider’s confirmed delivery updates. |
| [Viorant Service Inquiry Fit Screener](Solopreneurs/Service-Inquiry-Fit-Screener) | Screen a new inquiry against the provider’s services, minimum job size and exclusions. |
| [Viorant Service Kit Restock Checklist](Solopreneurs/Service-Kit-Restock-Checklist) | Turn counts and reorder thresholds into a restock list for upcoming service jobs. |
| [Viorant Service Package Cost Worksheet](Solopreneurs/Service-Package-Cost-Worksheet) | Calculate the direct cost and contribution of a standard service package. |
| [Viorant Service Quote Builder](Solopreneurs/Service-Quote-Builder) | Calculate an itemized service quote from a supplied rate card and job brief. |
| [Viorant Service Referral Partner Matcher](Solopreneurs/Service-Referral-Partner-Matcher) | Compare an out-of-scope inquiry with a supplied partner directory. |
| [Viorant Service Warranty Intake Organizer](Solopreneurs/Service-Warranty-Intake-Organizer) | Collect the facts needed to hand off a service warranty claim. |
| [Viorant Subcontractor Work Order Drafter](Solopreneurs/Subcontractor-Work-Order-Drafter) | Prepare a subcontractor work order from an approved job brief. |
| [Viorant Testimonial Permission Tracker](Solopreneurs/Testimonial-Permission-Tracker) | Track whether client testimonials have permission for specific uses. |

## Service solopreneurs

| Agent | What it does |
| --- | --- |
| [Viorant Service Quote Builder](Solopreneurs/Service-Quote-Builder) | Calculate an itemized service quote from a supplied rate card and job brief. |
| [Viorant Client Asset Intake Checker](Solopreneurs/Client-Asset-Intake-Checker) | Check that a service client supplied the files and approvals required to start. |
| [Viorant Service Change Request Reviewer](Solopreneurs/Service-Change-Request-Reviewer) | Compare a client change request with the agreed scope and draft a change note. |
| [Viorant Proposal Follow-up Drafter](Solopreneurs/Proposal-Follow-up-Drafter) | Draft one follow-up for a pending service proposal using the contact history. |
| [Viorant Service Capacity Planner](Solopreneurs/Service-Capacity-Planner) | Check whether booked work and new service jobs fit the owner’s capacity. |
| [Viorant Client Review Request Drafter](Solopreneurs/Client-Review-Request-Drafter) | Draft a review request after a completed service engagement. |

### Startups

| Agent | What it does |
| --- | --- |
| [Viorant Activation Event Trace Checker](Startups/Activation-Event-Trace-Checker) | Trace one onboarding journey against expected event order and known prerequisites. |
| [Viorant Beta Exit Readiness Scorecard](Startups/Beta-Exit-Readiness-Scorecard) | Assess a product beta against its agreed exit criteria. |
| [Viorant Build or Buy Criteria Mapper](Startups/Build-or-Buy-Criteria-Mapper) | Compare build and buy options against a startup’s stated decision criteria. |
| [Viorant Community Feedback Deduplicator](Startups/Community-Feedback-Deduplicator) | Group repeated product feedback into traceable threads without inflating demand. |
| [Viorant Competitor Distribution Teardown](Startups/Competitor-Distribution-Teardown) | Assess a competitor’s acquisition tactics from supplied public evidence. |
| [Viorant Customer Advisory Board Agenda Builder](Startups/Customer-Advisory-Board-Agenda-Builder) | Build a customer advisory session agenda around decisions and feedback goals. |
| [Viorant Customer Interview Evidence Coder](Startups/Customer-Interview-Evidence-Coder) | Code customer interview excerpts into traceable evidence about needs and workarounds. |
| [Viorant Design Partner Fit Scorer](Startups/Design-Partner-Fit-Scorer) | Score nominated design partners against a pilot’s participation requirements. |
| [Viorant Early Access Support Playbook Drafter](Startups/Early-Access-Support-Playbook-Drafter) | Draft response and escalation rules for an early-access product cohort. |
| [Viorant Feature Flag Retirement Reviewer](Startups/Feature-Flag-Retirement-Reviewer) | Review evidence that a product feature flag is ready for retirement. |
| [Viorant Integration Listing Readiness Checker](Startups/Integration-Listing-Readiness-Checker) | Check an integration marketplace listing against its submission requirements. |
| [Viorant Investor Update Drafter](Startups/Investor-Update-Drafter) | Turn verified startup metrics and milestones into a concise investor update. |
| [Viorant Launch Demo Storyboard](Startups/Launch-Demo-Storyboard) | Turn a product workflow into a short launch-demo storyboard. |
| [Viorant Pricing Page Plan Matrix Auditor](Startups/Pricing-Page-Plan-Matrix-Auditor) | Check that plan entitlements are accurately represented on a pricing page. |
| [Viorant Product Claim Evidence Checker](Startups/Product-Claim-Evidence-Checker) | Check product-launch claims against the evidence supplied for each claim. |
| [Viorant Search Content Refresh Prioritizer](Startups/Search-Content-Refresh-Prioritizer) | Rank existing pages for a refresh using search and content evidence. |
| [Viorant Search Visibility Change Triage](Startups/Search-Visibility-Change-Triage) | Explain changes in organic search visibility using supplied period reports. |
| [Viorant Startup Pricing Interview Guide](Startups/Startup-Pricing-Interview-Guide) | Draft a neutral interview guide about buyer budgets and purchase trade-offs. |
| [Viorant Vendor Exit Readiness Reviewer](Startups/Vendor-Exit-Readiness-Reviewer) | Identify gaps in a startup’s ability to migrate away from a vendor. |
| [Viorant Waitlist Invitation Batch Planner](Startups/Waitlist-Invitation-Batch-Planner) | Prioritize an opt-in waitlist batch using cohort goals and capacity limits. |

## Startups

| Agent | What it does |
| --- | --- |
| [Viorant Investor Update Drafter](Startups/Investor-Update-Drafter) | Turn verified startup metrics and milestones into a concise investor update. |
| [Viorant Competitor Distribution Teardown](Startups/Competitor-Distribution-Teardown) | Assess a competitor’s acquisition tactics from supplied public evidence. |
| [Viorant Launch Demo Storyboard](Startups/Launch-Demo-Storyboard) | Turn a product workflow into a short launch-demo storyboard. |
| [Viorant Customer Interview Evidence Coder](Startups/Customer-Interview-Evidence-Coder) | Code customer interview excerpts into traceable evidence about needs and workarounds. |
| [Viorant Feature Flag Retirement Reviewer](Startups/Feature-Flag-Retirement-Reviewer) | Review evidence that a product feature flag is ready for retirement. |
| [Viorant Search Visibility Change Triage](Startups/Search-Visibility-Change-Triage) | Explain changes in organic search visibility using supplied period reports. |

### Single-user daily life

| Agent | What it does |
| --- | --- |
| [Viorant Digital Photo Album Curator](Daily-Life/Digital-Photo-Album-Curator) | Organize a personal photo selection into a captioned album outline. |
| [Viorant Errand Batch Planner](Daily-Life/Errand-Batch-Planner) | Group errands into a practical sequence using supplied locations and opening hours. |
| [Viorant Event Invitation RSVP Tracker](Daily-Life/Event-Invitation-RSVP-Tracker) | Turn event replies into a current headcount and outstanding RSVP list. |
| [Viorant Family Recipe Card Formatter](Daily-Life/Family-Recipe-Card-Formatter) | Convert informal recipe notes into a structured recipe card. |
| [Viorant Gift Occasion Shortlister](Daily-Life/Gift-Occasion-Shortlister) | Suggest gift ideas from recipient preferences, budget and delivery constraints. |
| [Viorant Home Document Finder Index](Daily-Life/Home-Document-Finder-Index) | Create a retrieval index for household documents and where they are stored. |
| [Viorant Home Donation Sorter](Daily-Life/Home-Donation-Sorter) | Group household items into donation batches using recipient acceptance rules. |
| [Viorant House Guest Welcome Note](Daily-Life/House-Guest-Welcome-Note) | Draft a home welcome note for guests using the host’s supplied instructions. |
| [Viorant Household Inventory Indexer](Daily-Life/Household-Inventory-Indexer) | Organize possessions into a searchable room-by-room household inventory. |
| [Viorant Household Maintenance Calendar](Daily-Life/Household-Maintenance-Calendar) | Turn appliance and household maintenance intervals into a dated checklist. |
| [Viorant Household Subscription Review](Daily-Life/Household-Subscription-Review) | Summarize subscription usage and upcoming renewals against the user’s priorities. |
| [Viorant Laundry Care Sorter](Daily-Life/Laundry-Care-Sorter) | Sort garments into laundry loads using their supplied care labels. |
| [Viorant Library Loans Organizer](Daily-Life/Library-Loans-Organizer) | Organize library loans by due date, renewability and return location. |
| [Viorant Moving Box Label Planner](Daily-Life/Moving-Box-Label-Planner) | Plan numbered moving-box labels and a matching unpacking index. |
| [Viorant Pantry Meal Planner](Daily-Life/Pantry-Meal-Planner) | Plan meals around ingredients already on hand and the time available. |
| [Viorant Personal Wardrobe Outfit Planner](Daily-Life/Personal-Wardrobe-Outfit-Planner) | Build outfits for specified occasions using items already owned. |
| [Viorant Return Window Organizer](Daily-Life/Return-Window-Organizer) | Extract return deadlines and required steps from purchase and policy records. |
| [Viorant Trip Packing Checklist](Daily-Life/Trip-Packing-Checklist) | Create a packing checklist for the itinerary, activities and luggage limits supplied. |
| [Viorant Utility Move Checklist](Daily-Life/Utility-Move-Checklist) | Organize household utility transfer steps and target dates for a move. |
| [Viorant Weekend Reading Selector](Daily-Life/Weekend-Reading-Selector) | Pick a personal reading shortlist from an existing queue and available time. |

## Daily life

| Agent | What it does |
| --- | --- |
| [Viorant Pantry Meal Planner](Daily-Life/Pantry-Meal-Planner) | Plan meals around ingredients already on hand and the time available. |
| [Viorant Household Maintenance Calendar](Daily-Life/Household-Maintenance-Calendar) | Turn appliance and household maintenance intervals into a dated checklist. |
| [Viorant Errand Batch Planner](Daily-Life/Errand-Batch-Planner) | Group errands into a practical sequence using supplied locations and opening hours. |
| [Viorant Household Subscription Review](Daily-Life/Household-Subscription-Review) | Summarize subscription usage and upcoming renewals against the user’s priorities. |
| [Viorant Trip Packing Checklist](Daily-Life/Trip-Packing-Checklist) | Create a packing checklist for the itinerary, activities and luggage limits supplied. |
| [Viorant Return Window Organizer](Daily-Life/Return-Window-Organizer) | Extract return deadlines and required steps from purchase and policy records. |

### University

| Agent | What it does |
| --- | --- |
| [Viorant Assignment Requirements Trace Checker](University/Assignment-Requirements-Trace-Checker) | Map a student’s draft to the deliverables and constraints in an assignment brief. |
| [Viorant Citation Reference Crosscheck](University/Citation-Reference-Crosscheck) | Reconcile in-text citation keys with bibliography entries in a supplied manuscript. |
| [Viorant Conference Abstract Limit Checker](University/Conference-Abstract-Limit-Checker) | Check a conference abstract against the submission’s format and word limits. |
| [Viorant Course Deadline Extractor](University/Course-Deadline-Extractor) | Extract dated course deliverables from named syllabi and announcements. |
| [Viorant Course Prerequisite Path Checker](University/Course-Prerequisite-Path-Checker) | Check a proposed term schedule against supplied program prerequisite rules. |
| [Viorant Exam Revision Coverage Planner](University/Exam-Revision-Coverage-Planner) | Build an exam revision plan around syllabus topics and confidence gaps. |
| [Viorant Lab Report Rubric Mapper](University/Lab-Report-Rubric-Mapper) | Map a student’s existing lab report sections to course rubric requirements. |
| [Viorant Literature Screening Assistant](University/Literature-Screening-Assistant) | Screen titles and abstracts against a supplied review protocol. |
| [Viorant Office Hours Question Preparer](University/Office-Hours-Question-Preparer) | Turn a student’s attempted work into a concise office-hours question list. |
| [Viorant Peer Review Response Matrix](University/Peer-Review-Response-Matrix) | Map reviewer comments to revisions, evidence and unresolved responses. |
| [Viorant Qualitative Coding Consistency Reviewer](University/Qualitative-Coding-Consistency-Reviewer) | Check whether qualitative coding decisions follow the research codebook. |
| [Viorant Replication Materials Inventory](University/Replication-Materials-Inventory) | Inventory the files and instructions a reader would need to reproduce a published analysis. |
| [Viorant Research Data Dictionary Reviewer](University/Research-Data-Dictionary-Reviewer) | Check a research data dictionary for missing definitions and incompatible encodings. |
| [Viorant Research Paper Validator](University/Research-Paper-Validator) | Audit whether a manuscript’s claims, methods and reported results are supported by its evidence. |
| [Viorant Research Poster Layout Planner](University/Research-Poster-Layout-Planner) | Organize supplied research content into a poster layout for the available space. |
| [Viorant Seminar Discussion Question Builder](University/Seminar-Discussion-Question-Builder) | Draft discussion questions grounded in assigned readings. |
| [Viorant Statistical Assumption Checker](University/Statistical-Assumption-Checker) | Review whether a proposed statistical method fits the study design and supplied data. |
| [Viorant Study Recruitment Copy Reviewer](University/Study-Recruitment-Copy-Reviewer) | Check participant recruitment copy against supplied institutional approval conditions. |
| [Viorant Thesis Defense Practice Builder](University/Thesis-Defense-Practice-Builder) | Generate defense practice questions from the student’s supplied thesis summary. |
| [Viorant Thesis Milestone Mapper](University/Thesis-Milestone-Mapper) | Build a thesis timeline from program requirements and supervisor checkpoints. |

## University

| Agent | What it does |
| --- | --- |
| [Viorant Research Paper Validator](University/Research-Paper-Validator) | Audit whether a manuscript’s claims, methods and reported results are supported by its evidence. |
| [Viorant Literature Screening Assistant](University/Literature-Screening-Assistant) | Screen titles and abstracts against a supplied review protocol. |
| [Viorant Course Deadline Extractor](University/Course-Deadline-Extractor) | Extract dated course deliverables from named syllabi and announcements. |
| [Viorant Statistical Assumption Checker](University/Statistical-Assumption-Checker) | Review whether a proposed statistical method fits the study design and supplied data. |
| [Viorant Seminar Discussion Question Builder](University/Seminar-Discussion-Question-Builder) | Draft discussion questions grounded in assigned readings. |
| [Viorant Thesis Milestone Mapper](University/Thesis-Milestone-Mapper) | Build a thesis timeline from program requirements and supervisor checkpoints. |

## Other library agents

| Category | Agent | What it does |
| --- | --- | --- |
| Compliance | [Audit Evidence Coverage Reviewer](Compliance/Audit-Evidence-Coverage-Reviewer) | Check whether each control has current, relevant evidence before an audit. |
| Compliance | [Legal Workflow Assistant](Compliance/Legal-Workflow-Assistant) | Organize legal intake, summarize agreement terms and prepare materials for review. |
| Compliance | [Regulatory Circular Impact Router](Compliance/Regulatory-Circular-Impact-Router) | Splits a regulatory circular into obligations, classifies them binding or directory, and routes them to internal controls. |
| Customer-Support | [Code-Switched Voice Turn Handler](Customer-Support/Code-Switched-Voice-Turn-Handler) | Handles one lossy voice transcript and replies with a short utterance that survives a dropped line. |
| Customer-Support | [Customer Support Assistant](Customer-Support/Customer-Support-Assistant) | Assess tickets, draft replies and escalations, and convert resolved cases into help articles. |
| Customer-Support | [Multilingual Farmer Advisory](Customer-Support/Multilingual-Farmer-Advisory) | Answers farmers in their own language and escalates when a safe answer needs a dose, a vet or a doctor. |
| Customer-Support | [Repeat Contact Root Cause Analyst](Customer-Support/Repeat-Contact-Root-Cause-Analyst) | Group repeat contacts into likely product, process or documentation causes. |
| Customer-Support | [Support SLA Breach Reviewer](Customer-Support/Support-SLA-Breach-Reviewer) | Identify support cases that missed or are approaching a documented service deadline. |
| Education | [Learning Assistant](Education/Learning-Assistant) | Explain concepts and prepare practice materials at the learner's level. |
| Engineering | [Code Review Assistant](Engineering/Code-Review-Assistant) | Review code changes and architecture for defects, maintainability, and design trade-offs. |
| Engineering | [Daily Standup Agent](Engineering/Daily-Standup-Agent-Bishal) | Writes a daily standup from Jira and posts it to Slack. |
| Engineering | [Viorant Data Pipeline Health Reviewer](Engineering/Data-Pipeline-Health-Reviewer) | Review pipeline run evidence for freshness, quality failures and downstream impact. |
| Engineering | [Day Work Plan](Engineering/Day-Work-Plan) | Builds the previous working day's update from Jira, Confluence, Slack and GitHub, and posts it to Slack. |
| Engineering | [Dependency Upgrade Impact Reviewer](Engineering/Dependency-Upgrade-Impact-Reviewer) | Turn dependency release notes and pinned versions into a migration impact review. |
| Engineering | [Deployment Reliability Assistant](Engineering/Deployment-Reliability-Assistant) | Interpret deployment records, review operational incidents and audit delivery practices. |
| Engineering | [Incident Timeline Reconstructor](Engineering/Incident-Timeline-Reconstructor) | Build an evidence-linked incident timeline from issue records and operational logs. |
| Engineering | [Quality Assurance Planning Assistant](Engineering/Quality-Assurance-Planning-Assistant) | Draft test plans and clear reports for functional defects. |
| Engineering | [Viorant RAG Evaluation and Retrieval Reviewer](Engineering/RAG-Evaluation-and-Retrieval-Reviewer) | Diagnose retrieval and citation failures using supplied RAG evaluation traces. |
| Engineering | [Release Evidence Gate](Engineering/Release-Evidence-Gate) | Assemble a release decision from pull requests, acceptance checks and unresolved blockers. |
| Engineering | [Slack Engineering Summary](Engineering/Slack-Engineering-Summary) | Summarises the engineering Slack channel and saves it to Notion. |
| Engineering | [Software Engineering Assistant](Engineering/Software-Engineering-Assistant) | Prepare engineering plans, reviews, incident summaries and technical documentation. |
| Engineering | [Standup Updates](Engineering/Standup-Updates) | Turns standup notes from Google Drive into one grouped Slack post. |
| Engineering | [Viorant Technical Documentation Release Reviewer](Engineering/Technical-Documentation-Release-Reviewer) | Check a technical draft against source evidence and prepare a publish-readiness decision. |
| Engineering | [Weekly Release Recap](Engineering/Weekly-Release-Recap) | Compares what was planned, what shipped and whether usage moved. |
| Finance | [Accounting Workflow Assistant](Finance/Accounting-Workflow-Assistant) | Prepare accounting drafts and check financial records for discrepancies. |
| Finance | [Billing Discrepancy Investigator](Finance/Billing-Discrepancy-Investigator) | Compare billed amounts with contract terms and isolate the cause of discrepancies. |
| Finance | [Credit Covenant Breach Monitor](Finance/Credit-Covenant-Breach-Monitor) | Checks a reporting pack against covenants, with every figure traced to its source. |
| Finance | [Insurance Claim Intake Triage](Finance/Insurance-Claim-Intake-Triage) | Extracts claim facts, gives a coverage position and a reserve band, and records fraud indicators as observations. |
| Finance | [Receivables Aging Reviewer](Finance/Receivables-Aging-Reviewer) | Build an as-of receivables aging table and prioritize overdue accounts for review. |
| Healthcare | [Care-Gap Outreach Prioritiser](Healthcare/Care-Gap-Outreach-Prioritiser) | Ranks open care gaps into a call list with a compliant script, or escalates clinically. |
| Healthcare | [Diagnostic Medical Imaging](Healthcare/Diagnostic-Medical-Imaging) | Summarize supplied imaging findings for clinician review. |
| Healthcare | [Diet Plan for Diabetes Patient](Healthcare/Diet-Plan-for-Diabetes-Patient) | Draft a nutrition plan from supplied patient information for clinician review. |
| Healthcare | [Sleep Deprived Issue](Healthcare/Sleep-Deprived-Issue) | Review sleep logs and identify habits that may affect sleep. |
| Healthcare | [Stress Management](Healthcare/Stress-Management) | Organize stress-management intake, planning and follow-up. |
| Human-Resources | [People Operations Assistant](Human-Resources/People-Operations-Assistant) | Draft people operations materials and summarize supplied workforce data for review. |
| Human-Resources | [Recruiting Workflow Assistant](Human-Resources/Recruiting-Workflow-Assistant) | Prepare structured interviews and summarize candidate evidence against job requirements. |
| Marketing | [Blog Post Generator](Marketing/Blog-Post-Generator) | Turns a brief into a publish-ready SEO article in five stages. |
| Marketing | [Community Management Assistant](Marketing/Community-Management-Assistant) | Plan community engagement and prepare consistent moderation responses. |
| Marketing | [Content Creation Assistant](Marketing/Content-Creation-Assistant) | Develop long-form content and adapt it to different publishing formats. |
| Marketing | [Conversion Copywriting Assistant](Marketing/Conversion-Copywriting-Assistant) | Draft landing page and advertising copy for a defined audience and offer. |
| Marketing | [Experiment Readout Reviewer](Marketing/Experiment-Readout-Reviewer) | Check whether an experiment's evidence supports shipping, iterating or stopping. |
| Marketing | [Growth Experiment Assistant](Marketing/Growth-Experiment-Assistant) | Plan growth experiments and diagnose conversion funnel changes. |
| Marketing | [Localization Release Reviewer](Marketing/Localization-Release-Reviewer) | Catch meaning, terminology and formatting problems before localized content ships. |
| Marketing | [Marketing Strategy Assistant](Marketing/Marketing-Strategy-Assistant) | Prepare campaigns, draft copy and analyze marketing performance from supplied evidence. |
| Marketing | [Search Content Assistant](Marketing/Search-Content-Assistant) | Plan keyword coverage and draft search-oriented content from supplied research. |
| Marketing | [Social Content Planning Assistant](Marketing/Social-Content-Planning-Assistant) | Draft social content and prepare a publishing calendar for review. |
| Operations | [Business Operations Assistant](Operations/Business-Operations-Assistant) | Plan operational changes, document processes and prepare status and vendor reviews. |
| Operations | [Viorant Conference Operations Desk](Operations/Conference-Operations-Desk) | Prepare a conference readiness review across tracks, speakers, venue capacity and sponsor commitments. |
| Operations | [Contract Renewal Calendar Builder](Operations/Contract-Renewal-Calendar-Builder) | Extract notice and renewal deadlines from executed agreements into a reviewable calendar. |
| Operations | [Industrial Anomaly Triage](Operations/Industrial-Anomaly-Triage) | Gives a plant anomaly a severity call and a schedulable maintenance work order. |
| Operations | [Project Planning Assistant](Operations/Project-Planning-Assistant) | Break projects into deliverables and make dependencies and risks visible. |
| Operations | [Startup Analysis Assistant](Operations/Startup-Analysis-Assistant) | Analyze company metrics and market evidence to inform founder decisions. |
| Product | [Accessibility Handoff Checker](Product/Accessibility-Handoff-Checker) | Turn a design and acceptance criteria into an implementation-ready accessibility checklist. |
| Product | [Analytics Event Contract Reviewer](Product/Analytics-Event-Contract-Reviewer) | Review proposed tracking events for coverage, naming and unnecessary data collection. |
| Product | [Ideation Assistant](Product/Ideation-Assistant) | Generate options for a problem and compare them against explicit criteria. |
| Product | [Product Design Assistant](Product/Product-Design-Assistant) | Review product designs, develop design system guidance and prepare developer handoffs. |
| Product | [Product Planning Assistant](Product/Product-Planning-Assistant) | Draft product specs, prioritize roadmaps and synthesize research and metrics. |
| Product | [Trial Activation Drop-off Analyst](Product/Trial-Activation-Drop-off-Analyst) | Find where trial users stall and identify evidence-backed onboarding experiments. |
| Productivity | [Daily Planning Assistant](Productivity/Daily-Planning-Assistant) | Organize tasks into a practical daily schedule and review unfinished work. |
| Productivity | [Granola to Notion Agent](Productivity/Granola-to-Notion-Agent-Bishal) | Copies new Granola meeting transcripts into a Notion database without duplicates. |
| Productivity | [Viorant Inbox and Calendar Triage Desk](Productivity/Inbox-and-Calendar-Triage-Desk) | Triage supplied inbox threads and calendar entries into drafts, scheduling options and follow-ups. |
| Productivity | [Viorant Meeting Briefing Desk](Productivity/Meeting-Briefing-Desk) | Build a short pre-meeting brief from the agenda, attendee roles and previous decisions. |
| Productivity | [Meeting Decision and Action Extractor](Productivity/Meeting-Decision-and-Action-Extractor) | Turn a meeting transcript into a decision log and action register with traceable evidence. |
| Productivity | [Writing and Editing Assistant](Productivity/Writing-and-Editing-Assistant) | Draft and revise prose for a specified audience, purpose and format. |
| Research | [Data Analysis Assistant](Research/Data-Analysis-Assistant) | Investigate supplied datasets and schemas, design read-only queries, and prepare visual reports. |
| Research | [Viorant Mathematical Proof Review Studio](Research/Mathematical-Proof-Review-Studio) | Review proof attempts for hidden assumptions, unsupported steps and counterexamples. |
| Research | [Metric Definition Reconciler](Research/Metric-Definition-Reconciler) | Explain why dashboards disagree by comparing definitions and source evidence. |
| Research | [Viorant Model Evaluation Desk](Research/Model-Evaluation-Desk) | Design model comparisons and turn supplied benchmark results into a decision memo. |
| Research | [Research Synthesis Assistant](Research/Research-Synthesis-Assistant) | Synthesize supplied research and assess the strength of supporting sources. |
| Research | [Survey Response Quality Screen](Research/Survey-Response-Quality-Screen) | Screens a survey response as keep, flag or remove, with quoted evidence. |
| Sales | [Closed-Won Handoff Reviewer](Sales/Closed-Won-Handoff-Reviewer) | Turn deal evidence into an implementation handoff with owners and unresolved promises. |
| Sales | [Deal Slippage Investigator](Sales/Deal-Slippage-Investigator) | Explain movement in expected deal close dates using available CRM evidence. |
| Sales | [Lead Scraper](Sales/Lead-Scraper) | Turns a plain lead request into an Apify scrape and saves the leads to Notion. |
| Sales | [Product Listing Assistant](Sales/Product-Listing-Assistant) | Write product listings and review them against supplied marketplace requirements. |
| Sales | [RFP Compliance Matrix](Sales/RFP-Compliance-Matrix) | Builds a cited compliance matrix and a bid or no-bid call from a tender. |
| Sales | [Sales Workflow Assistant](Sales/Sales-Workflow-Assistant) | Prepare account briefs, meeting materials, sales drafts and forecasts. |
| Security | [Access Recertification Reviewer](Security/Access-Recertification-Reviewer) | Reconcile access-review evidence against approved roles and prepare reviewer decisions. |
| Security | [Application Security Finding Triage](Security/Application-Security-Finding-Triage) | Triages one security finding with a scope gate, a severity, a fix and a detection note. |
| Security | [Defensive Threat Intelligence Assistant](Security/Defensive-Threat-Intelligence-Assistant) | Summarize supplied advisories and prioritize remediation for affected systems. |
| Security | [Vendor Security Questionnaire Reviewer](Security/Vendor-Security-Questionnaire-Reviewer) | Review vendor security answers against requested controls and supporting evidence. |

## Use an agent

1. Pick an agent folder and read its `README.md`. It lists the model provider, API keys, connectors and any values you must edit first.
2. Install the CLI and sign in. Stage any OAuth connectors required by the template using its README.
3. From the agent folder, validate and deploy:

```bash
vio validate agent.vio
vio deploy agent.vio --target viorant_cloud
```

Templates using Viorant Managed Mid run on Viorant credits. Bring-your-own-key (BYOK) templates need a key for the provider listed in their README. Connector-enabled templates list the required setup in their own README. After staging authorization, use `vio validate agent.vio --check-tools` to check that the connected account exposes the declared tools.

Some agents have known gaps, such as undeclared connectors or unfilled placeholders. Each README lists them under "Known gaps" or "Before you deploy".

## repository.json

`repository.json` is the search index. It has a `schema_version` and an `agents` array. Each entry has these fields:

| Field | Description |
| --- | --- |
| `uid` | The agent's `manifest.id` from its `agent.vio`. Unique and stable. |
| `name` | Display name. |
| `description` | One-sentence summary, written for search results. |
| `category` | Use-case category. Matches the top-level folder name. |
| `directory` | Path to the agent folder from the repository root. The bundle is `<directory>/agent.vio`. |
| `created` | `manifest.created` from the `agent.vio`, in ISO 8601. |
| `author` | Always `Viorant`. |
| `sha` | SHA-256 of `agent.vio`, as lowercase hex. Clients use it to verify a download. |

Example entry:

```json
{
  "uid": "rfp-compliance-matrix",
  "name": "RFP Compliance Matrix",
  "description": "Builds a cited compliance matrix and an honest bid or no-bid call from a tender and a capability pack.",
  "category": "Sales",
  "directory": "Sales/RFP-Compliance-Matrix",
  "created": "2026-09-23T00:00:00.000Z",
  "author": "Viorant",
  "sha": "<sha256 of agent.vio>"
}
```

## Adding or changing an agent

1. Put the agent in `<Category>/<Agent-Name>/` with `agent.vio`, `README.md` and `LICENSE.md`. Use an existing category when one fits.
2. After any edit to `agent.vio`, run `vio digest agent.vio --fix` and `vio validate agent.vio`.
3. Add or update the entry in `repository.json`. Recompute `sha` whenever `agent.vio` changes, because every edit invalidates it:

```bash
shasum -a 256 <directory>/agent.vio
```

4. Never commit credentials. The `.vio/` folder an agent creates locally holds `.env.provider` and `.env.connectors`, and it must stay out of source control.

## License

Each agent is available under the [MIT License](Marketing/Blog-Post-Generator/LICENSE.md), copyright Viorant Inc. A copy sits in every agent folder.
