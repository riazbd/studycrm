# MERIDIAN UNISON - COMPLETE PRODUCT SPECIFICATION

---

## EXECUTIVE SUMMARY:

### The Core Problem We're Solving
We're building the **ultimate operational backbone** for multi-branch student visa consultancies in Bangladesh that currently suffer from:
- Fragmented tools (CRM + Accounting + HR + Communication scattered)
- Lost information during handoffs (Tele-counselor → Counselor → Application team)
- No visibility into team collaboration
- Dependency on expensive external SaaS subscriptions
- Manual, paper-based HR and finance processes
- No systematic way to maintain relationships post-visa

### The Unison Solution: Key Differentiators

**1. Stewardship-First Architecture**
- Every entity (Lead, Student, Invoice, Project, Document) can have a **Pod** of stewards
- Not "assigned to one person" but "cared for by a team"
- Roles within pods are contextual (Primary, Observer, Specialist, etc.)
- This eliminates "not my job" syndrome and information silos

**2. Unbreakable Journey Chain**
- **Prospect** (anonymous website visitor) → **Lead** (captured contact) → **Visitor** (scheduled appointment) → **Student** (enrolled) → **Alumnus** (visa granted/traveled)
- **Critical flexibility**: Must also support **Lead → Student** (direct conversion without office visit)
- Every transition is an audited, ceremonial event with automatic workflow triggers

**3. True Monolithic Independence**
- No Zapier, no Mailchimp, no Twilio dependencies
- Built-in SMTP relay (configurable to use any email provider's SMTP settings)
- SMS provider abstraction layer (admin configures API credentials for local BD providers like BulkSMSBD, SSL Wireless, etc.)
- Payment gateway plugin system (admin adds Stripe, PayPal, bKash, Nagad, SSLCommerz via GUI)
- Social media webhook receiver with visual field mapper

**4. Bangladeshi Context Awareness**
- Multi-currency (BDT primary, but track USD, GBP, AUD, CAD for tuition/commissions)
- Mobile-first financial habits (bKash/Nagad/Rocket integration critical)
- High-touch, relationship-driven sales (hence the elaborate visitor/appointment module)
- Common practice: Family members handle finances (hence multi-contact support per student)
- Regulatory: Must track commission declarations for tax purposes
- Staff culture: Attendance tracking, festival bonuses, provident fund management

---

## DESIGN PHILOSOPHY REFINEMENTS

**1. Progressive Disclosure:**
The system will be powerful but not overwhelming. New users see simplified views. Power users can enable advanced features per module.

**2. Mobile Responsiveness (But Desktop-First):**
Core workflows (lead management, student tracking) work beautifully on mobile. But complex tasks (financial reconciliation, report building) are optimized for desktop.

**3. Offline-First Thinking:**
While not a full PWA, the system will gracefully handle poor connectivity (common in Bangladesh). Form data auto-saves as drafts. Critical actions queue and retry.

**4. Delight in Micro-Interactions:**
- Confetti animation when a visa is approved
- Smooth transitions when a Lead becomes a Visitor
- Satisfying checkmarks when tasks complete
- Pulsing indicators for waiting visitors

**5. Accessibility:**
- Bangla language support (switchable UI)
- High contrast mode for low-light offices
- Keyboard shortcuts for power users

---

## 1. SYSTEM ARCHITECTURE OVERVIEW

### 1.1 The Three-Tier Monolith

**Presentation Layer (Frontend):**
- Server-side rendered Blade templates as the foundation
- Laravel Livewire components for stateful, reactive sections (Kanban boards, real-time timeline, visitor check-in dashboard)
- Alpine.js for lightweight interactions (dropdowns, modals, tabs, accordion menus)
- Tailwind CSS-based custom design system ("Meridian UI")
- Minimal JavaScript footprint - no SPA complexity

**Application Layer (Business Logic):**
- Laravel 11+ with strict service-repository pattern
- Domain-driven design for core modules (Lead Management, Student Management, Finance, HRM)
- Event-driven architecture for cross-module communication (e.g., "StudentConverted" event triggers finance invoice creation and document checklist)
- Job queues for heavy operations (bulk email sending, report generation, PDF creation)
- Policy-based authorization (every action checks permissions)

**Data Layer:**
- MySQL 8+ with strict relational integrity
- Optimized indexes for common queries (timeline retrieval, pod member lookups)
- JSON columns only for truly dynamic data (custom field values, integration settings)
- Full-text search indexes for student names, email, phone searches
- Soft deletes across all primary entities (never hard delete leads or students)

### 1.2 Multi-Tenancy Model

**Hierarchy:**
```
System (Super Admin manages)
  └── Agency (Agency Owner's domain)
      ├── Branch 1 (Dhaka Office)
      │   ├── Employees
      │   ├── Leads/Visitors/Students
      │   └── Financials
      ├── Branch 2 (Chittagong Office)
      └── Branch 3 (Sylhet Office)
```

**Data Isolation Strategy:**
- **Agency-level isolation:** Each agency is completely isolated. Agency A cannot see Agency B's data (for future SaaS model)
- **Branch-level soft isolation:** Within an agency, data belongs to a branch, but Agency Owner sees consolidated view
- **Cross-branch collaboration:** A counselor from Dhaka branch can be added to a student's pod in Chittagong branch (permission-based)

**Implementation Pattern:**
- Every major entity has `agency_id` (hard filter - always in query scopes)
- Most entities have `branch_id` (soft filter - used for reporting/segmentation)
- Global scope automatically applies `agency_id` filter based on authenticated user's agency
- Branch Manager role sees filtered queries by their `branch_id`
- Agency Owner role bypasses branch filter, sees all branches

---

## 2. THE STEWARDSHIP ENGINE (DETAILED)

### 2.1 The Stewardships Table (Core Pivot)

**Purpose:** The single source of truth for "who is responsible for what."

**Schema:**
- `id` - Primary key
- `user_id` - Foreign key to users table (the steward)
- `stewardable_id` - ID of the stewarded entity
- `stewardable_type` - Class name (e.g., `App\Models\Lead`, `App\Models\Student`, `App\Models\Invoice`, `App\Models\Project`)
- `role` - String defining the steward's role in this context
- `assigned_at` - Timestamp when stewardship began
- `assigned_by` - User ID who created this stewardship
- `is_primary` - Boolean flag (only one primary steward per entity, but can be null for observer roles)
- `is_active` - Boolean (allows archiving old stewards without deletion)
- `created_at`, `updated_at`

**Role Examples by Entity Type:**
- **Lead:** `Primary Curator`, `Secondary Curator`, `Observer`
- **Visitor:** `Primary Counselor`, `Supporting Counselor`, `Observer`
- **Student:** `Primary Counselor`, `Application Manager`, `Finance Contact`, `Observer`, `University Liaison`
- **Invoice:** `Issuer`, `Approver`, `Collection Responsible`
- **Task:** `Assignee`, `Reviewer`, `Observer`
- **Project:** `Project Lead`, `Team Member`, `Stakeholder`

**Indexes:**
- Composite index on (`stewardable_type`, `stewardable_id`) - Fast pod retrieval
- Index on `user_id` - Fast "show me all my stewardships" queries
- Index on `is_primary` and `is_active` for filtered queries

### 2.2 Stewardship Business Rules

**Primary Steward Logic:**
- Most entities should have exactly one primary steward at any time
- Primary steward receives priority notifications
- Primary steward shown larger/first in UI pod displays
- System prevents removing the last primary steward (must reassign first)

**Pod Assembly UI Pattern:**
- When creating or editing a stewardship pod:
  - Multi-select user dropdown (filterable by role, branch)
  - Selected users appear as avatar chips below
  - Each chip has a role dropdown (defaults to "Team Member")
  - One chip can be starred as "Primary"
  - Save button commits all stewardships in a single transaction

**Automatic Stewardship Scenarios:**
- When a Lead is created by webform: The default "Lead Intake Pod" (defined in branch settings) is auto-assigned
- When a Visitor appointment is scheduled: The selected counselor(s) become stewards with "Primary Counselor" role
- When a Student is converted: The visitor's pod transfers to student, but roles may transform (counselor becomes Primary Counselor)
- When an Invoice goes 7+ days overdue: Branch Manager auto-added as "Escalation Steward"

### 2.3 Derived Metrics from Stewardships

These are calculated, not stored, but frequently displayed:

**User-Level Metrics:**
- **Active Stewardship Count:** How many active entities is this user stewarding?
- **Primary Stewardship Count:** How many entities is this user the primary for?
- **Workload Score:** Weighted calculation (Primary Lead = 2 points, Student = 5 points, Task = 1 point, etc.)
- **Collaboration Index:** Number of unique pods this user is part of (higher = better collaborator)

**Entity-Level Metrics:**
- **Pod Size:** How many active stewards?
- **Pod Completeness:** Are all required roles filled? (e.g., Student should have Primary Counselor + Application Manager + Finance Contact)

---

## 3. CORE DATABASE ENTITIES & RELATIONSHIPS

### 3.1 Organizational Structure

**agencies**
- `id`, `name`, `slug`, `subdomain` (for future multi-tenant SaaS), `logo_path`, `address`, `phone`, `email`, `website`
- `primary_currency` (default BDT), `timezone`, `date_format`, `is_active`, `trial_ends_at`, `subscription_tier`
- `created_at`, `updated_at`

**branches**
- `id`, `agency_id` (FK), `name`, `code` (e.g., 'DKA', 'CTG'), `address`, `phone`, `email`, `city`, `country`
- `is_headquarter` (boolean), `opening_time`, `closing_time`, `working_days` (JSON array: [1,2,3,4,5,6] for Sat-Thu)
- `manager_id` (FK to users - the Branch Manager), `is_active`
- `created_at`, `updated_at`

**users** (Employees)
- `id`, `agency_id`, `branch_id`, `employee_code` (auto-generated, e.g., EMP-DKA-001)
- `first_name`, `last_name`, `email` (unique per agency), `phone`, `avatar_path`
- `password`, `remember_token`, `email_verified_at`
- `role` (enum or FK to roles table: see next section), `designation` (job title, e.g., "Senior Counselor")
- `date_of_birth`, `gender`, `nid_number` (National ID), `blood_group`
- `joining_date`, `confirmation_date`, `resignation_date`, `employment_status` (Active, On Leave, Resigned, Terminated)
- `is_active`, `last_login_at`
- `created_at`, `updated_at`, `deleted_at`

### 3.2 Contact & Client Entities

**prospects** (Anonymous Website Visitors - Optional Entity)
- `id`, `agency_id`, `session_id`, `ip_address`, `user_agent`, `referrer_url`, `landing_page`
- `country_code` (from IP geolocation), `visit_count`, `last_seen_at`
- `converted_to_lead_id` (nullable FK to leads), `converted_at`
- `created_at`, `updated_at`
- **Note:** This is a low-priority entity for analytics. Can be skipped for MVP.

**leads**
- `id`, `agency_id`, `branch_id`, `lead_source` (Webform, Facebook, Walk-in, Referral, Phone Inquiry)
- `source_details` (JSON: if Facebook, store campaign ID; if Referral, store referrer name)
- `first_name`, `last_name`, `email`, `phone`, `whatsapp_number`, `preferred_contact_method` (Email, Phone, WhatsApp)
- `current_address`, `city`, `country` (defaults to Bangladesh)
- `date_of_birth`, `gender`, `highest_education` (SSC, HSC, Bachelor's, Master's)
- `interested_countries` (JSON array: ['USA', 'UK', 'Canada']), `interested_intake` (e.g., Fall 2025)
- `lead_status` (New, Contacted, Qualified, Appointment Scheduled, Disqualified, Converted)
- `qualification_score` (0-100, calculated or manual), `disqualification_reason` (if disqualified)
- `converted_to_visitor_id` (nullable FK), `converted_to_student_id` (nullable FK), `converted_at`
- `last_contacted_at`, `next_followup_at`
- `created_at`, `updated_at`, `deleted_at`

**visitors**
- `id`, `agency_id`, `branch_id`, `lead_id` (nullable FK - null if walk-in visitor)
- `first_name`, `last_name`, `email`, `phone`, `whatsapp_number`
- `current_address`, `city`, `country`, `date_of_birth`, `gender`, `highest_education`
- `interested_countries` (JSON), `interested_intake`
- `appointment_datetime`, `appointment_duration_minutes` (default 30)
- `appointment_type` (In-Person, Online - Zoom link generated), `meeting_link` (if online)
- `visitor_status` (Scheduled, Checked In, In Progress, Completed, No Show, Cancelled, Rescheduled, Converted)
- `checked_in_at`, `checked_in_by` (user_id of receptionist), `waiting_time_minutes` (calculated)
- `consultation_started_at`, `consultation_ended_at`, `consultation_duration_minutes`
- `consultation_notes` (rich text), `outcome` (Enrolled, Follow-up Required, Not Interested, Needs More Time)
- `converted_to_student_id` (nullable FK), `converted_at`
- `created_at`, `updated_at`, `deleted_at`

**students**
- `id`, `agency_id`, `branch_id`, `student_code` (auto-generated: STD-DKA-2025-001)
- `lead_id` (nullable FK), `visitor_id` (nullable FK) - traceability
- **Personal Information:**
  - `first_name`, `last_name`, `email`, `phone`, `whatsapp_number`, `date_of_birth`, `gender`
  - `nid_or_passport_number`, `passport_issue_date`, `passport_expiry_date`
  - `fathers_name`, `mothers_name`, `emergency_contact_name`, `emergency_contact_phone`
  - `permanent_address`, `current_address`, `city`, `country`
- **Academic Background:**
  - `highest_education`, `institution_name`, `graduation_year`, `gpa_or_percentage`
  - `english_test_type` (IELTS, TOEFL, PTE, Duolingo, None), `english_test_score`, `english_test_date`
  - `has_backlogs` (boolean), `backlog_count`
- **Application Details:**
  - `destination_country`, `intake_season` (Fall, Spring, Summer), `intake_year`
  - `preferred_course_level` (Bachelor's, Master's, PhD, Diploma), `preferred_field` (Engineering, Business, etc.)
- **Service Information:**
  - `service_type` (Study Abroad, Visitor Visa, Migration, IELTS Prep) - can be multiple, stored as JSON
  - `enrollment_date`, `expected_departure_date`
  - `student_status` (Active, Application in Progress, Visa Approved, Visa Rejected, Deferred, Withdrawn, Alumni)
  - `current_stage` (Document Collection, University Application, Offer Received, Visa Lodged, Visa Approved, Pre-Departure, Traveled)
- **Financial Snapshot:**
  - `total_service_fee`, `total_paid`, `total_due` (calculated fields, synced from finance module)
  - `payment_status` (Not Paid, Partially Paid, Fully Paid, Refunded)
- **Metadata:**
  - `referred_by_student_id` (nullable FK to students - for alumni referrals), `referral_code` (unique, for alumni to share)
  - `conversion_source` (Lead, Visitor, Direct) - audit field
  - `primary_counselor_id` (denormalized from stewardships for quick access)
  - `created_at`, `updated_at`, `deleted_at`

**alumni**
- **Option 1:** Same table as students, status changes to 'Alumni'
- **Option 2:** Separate table for extended alumni-specific fields
- **Decision:** Use same `students` table with `student_status = 'Alumni'` and additional nullable fields:
  - `alumni_current_university`, `alumni_current_country`, `alumni_course_name`
  - `actual_departure_date`, `graduation_date`, `current_employment` (if known)
  - `is_testimonial_given`, `is_referral_active`, `total_referrals_made`

**student_contacts** (Family Members / Guardians)
- `id`, `student_id` (FK), `contact_type` (Father, Mother, Guardian, Sponsor, Sibling, Self)
- `name`, `relationship`, `phone`, `email`, `address`
- `is_primary_contact` (boolean), `is_financial_contact` (boolean)
- `occupation`, `annual_income` (if financial sponsor)
- `created_at`, `updated_at`

### 3.3 Academic & Service Catalog

**countries**
- `id`, `name`, `code` (ISO 2-letter), `currency_code`, `flag_emoji`, `is_popular` (for quick filters)
- `visa_processing_time_days` (average), `is_active`
- `created_at`, `updated_at`

**universities**
- `id`, `agency_id`, `name`, `country_id` (FK), `city`, `website`, `logo_path`
- `ranking_qs`, `ranking_times`, `university_type` (Public, Private)
- `is_partner` (boolean - do we have commission agreement?), `commission_rate_percentage`
- `commission_type` (Fixed, Percentage, Tiered), `commission_notes` (rich text)
- `contact_person_name`, `contact_person_email`, `contact_person_phone`
- `application_fee_amount`, `application_fee_currency`
- `requirements_overview` (rich text), `documents_checklist` (JSON array of required documents)
- `is_active`, `notes` (internal)
- `created_at`, `updated_at`, `deleted_at`

**courses**
- `id`, `university_id` (FK), `course_name`, `course_code`, `course_level` (Bachelor's, Master's, PhD, Diploma)
- `field_of_study` (Engineering, Business, Arts, Medicine, etc.), `specialization`
- `duration_years`, `duration_months`, `is_full_time` (boolean)
- `tuition_fee_amount`, `tuition_fee_currency`, `tuition_fee_frequency` (Per Year, Total Program)
- `intake_seasons` (JSON: ['Fall', 'Spring']), `application_deadline_notes` (rich text)
- `english_requirement` (IELTS 6.5, TOEFL 90, etc.), `academic_requirement` (GPA 3.0+, etc.)
- `scholarships_available` (boolean), `scholarship_details` (rich text)
- `is_active`, `created_at`, `updated_at`, `deleted_at`

**services** (Service Catalog - What the agency offers)
- `id`, `agency_id`, `service_name` (Study Abroad - USA, IELTS Preparation, Visitor Visa, etc.)
- `service_category` (Study Abroad, Visa Services, Test Prep, Migration)
- `description` (rich text), `features` (JSON array of bullet points)
- `base_price`, `currency`, `price_type` (Fixed, Custom, Free Consultation)
- `is_active`, `created_at`, `updated_at`

---

## 4. POLYMORPHIC DESIGN PATTERNS

Beyond stewardships, the system uses polymorphism extensively for maximum flexibility:

### 4.1 Timeline / Activity Stream

**activities** (The "Scroll of Truth")
- `id`, `agency_id`, `subject_type` (e.g., App\Models\Student), `subject_id` (the student's ID)
- `causer_type` (usually App\Models\User), `causer_id` (who did the action)
- `event_type` (created, updated, deleted, commented, status_changed, document_uploaded, email_sent, payment_received, etc.)
- `description` (human-readable: "Sadia Islam marked SOP as approved")
- `properties` (JSON - stores old/new values, metadata)
- `batch_id` (UUID - groups related activities, e.g., all changes from one form submission)
- `created_at` (activity timestamp)

**Indexes:**
- Composite on (`subject_type`, `subject_id`, `created_at` DESC) - blazing fast timeline queries
- Index on `causer_id` - "show me all my actions"

### 4.2 Comments / Internal Discourse

**comments**
- `id`, `agency_id`, `commentable_type`, `commentable_id` (can comment on Student, Lead, Task, Project, etc.)
- `user_id` (FK - who wrote it), `parent_id` (nullable FK - for threaded replies)
- `body` (rich text with @mention support), `mentioned_users` (JSON array of user IDs mentioned in this comment)
- `is_internal` (boolean - internal comments vs. student-visible notes)
- `is_pinned` (boolean - pin important comments to top)
- `created_at`, `updated_at`, `deleted_at`

**Mention Notification Logic:**
When a comment is created:
1. Parse `body` for `@username` patterns
2. Look up user IDs
3. Store in `mentioned_users` JSON
4. Create notification records for each mentioned user

### 4.3 Documents & Files

**documents**
- `id`, `agency_id`, `documentable_type`, `documentable_id` (Student, Application, Task, Employee, etc.)
- `uploaded_by_user_id` (nullable - could be student or staff), `uploaded_by_student_id` (nullable)
- `document_category` (Passport, Academic Transcript, SOP, LOR, Financial Documents, Contract, etc.)
- `document_type_id` (nullable FK to document_types for structured categorization)
- `file_name`, `file_original_name`, `file_path`, `file_size_kb`, `mime_type`
- `version_number` (default 1), `replaces_document_id` (nullable FK - creates version chain)
- `status` (Pending Review, Approved, Rejected, Expired, Archived), `status_changed_by`, `status_changed_at`
- `expiry_date` (for passports, police clearance, medical certificates)
- `visibility` (Staff Only, Student Visible, Alumni Visible)
- `notes` (internal staff notes about this document)
- `created_at`, `updated_at`, `deleted_at`

**document_types** (Template/Category Definitions)
- `id`, `agency_id`, `name` (Passport Bio Page, 10th Grade Mark Sheet, Bank Statement, etc.)
- `category`, `description`, `is_required_for_students` (boolean), `is_required_for_employees` (boolean)
- `expiry_applicable` (boolean - does this document type have expiry?), `validation_rules` (JSON - file size, formats allowed)
- `created_at`, `updated_at`

### 4.4 Tasks

**tasks**
- `id`, `agency_id`, `branch_id`
- `taskable_type`, `taskable_id` (nullable - task can be related to Student, Application, Project, or standalone)
- `title`, `description` (rich text), `priority` (Low, Normal, High, Urgent)
- `task_status` (To Do, In Progress, Blocked, Completed, Cancelled)
- `due_date`, `due_time`, `reminder_before_hours` (send reminder X hours before due)
- `completed_at`, `completed_by` (user_id)
- `created_by` (user_id), `created_at`, `updated_at`, `deleted_at`
- **Note:** Task assignees are managed via stewardships table (taskable = Task)

### 4.5 Addresses (Polymorphic but Simple)

**Option 1:** JSON field in each entity (Lead, Student, Branch, Employee)
**Option 2:** Separate `addresses` table (over-engineering for this use case)

**Decision:** Use dedicated fields in each entity, not polymorphic. Simpler queries, better validation.

---

## 5. COMMUNICATION LOGS

### 5.1 Unified Communication Table

**communications**
- `id`, `agency_id`, `communicable_type`, `communicable_id` (Student, Lead, Visitor, Alumni)
- `communication_type` (Email, SMS, Phone Call, WhatsApp, Meeting Note)
- `direction` (Inbound, Outbound), `initiated_by_user_id` (nullable)
- **Email-specific:**
  - `from_email`, `to_email` (can be JSON array for CC/BCC), `subject`, `body_html`, `body_plain`
  - `email_status` (Queued, Sent, Delivered, Opened, Clicked, Bounced, Failed)
  - `opened_at`, `clicked_at`, `bounce_reason`
- **SMS-specific:**
  - `from_number`, `to_number`, `message_body`, `sms_status` (Queued, Sent, Delivered, Failed)
  - `sms_provider` (e.g., 'BulkSMSBD'), `sms_provider_message_id`, `delivery_status`, `delivery_at`
- **Call-specific:**
  - `phone_number`, `call_duration_minutes`, `call_outcome` (Answered, No Answer, Busy, Voicemail)
  - `call_notes` (rich text)
- **Meeting-specific:**
  - `meeting_date`, `meeting_duration_minutes`, `meeting_notes` (rich text), `attendees` (JSON array of user IDs)
- `created_at`, `updated_at`

**Why unified table?**
- Single timeline query retrieves all communication types
- Consistent interface for logging
- Simpler reporting (all touchpoints in one query)

**Indexes:**
- Composite on (`communicable_type`, `communicable_id`, `created_at` DESC)
- Index on `communication_type` and `email_status` for campaign analytics

---

## 6. SETTINGS & CONFIGURATION ARCHITECTURE

### 6.1 Flexible Settings Storage

**settings**
- `id`, `agency_id` (nullable - null means system-wide setting), `branch_id` (nullable)
- `group` (general, email, sms, payment, notification, etc.), `key` (unique within group+agency)
- `value` (JSON - stores any data type), `type` (string, number, boolean, json, encrypted)
- `is_public` (boolean - can non-admin users see this?), `description`
- `created_at`, `updated_at`

**Example Settings:**
```
group: 'email', key: 'smtp_host', value: '"mail.agency.com"', type: 'string'
group: 'email', key: 'smtp_port', value: '587', type: 'number'
group: 'sms', key: 'default_provider', value: '"BulkSMSBD"', type: 'string'
group: 'sms', key: 'bulksmsbd_api_key', value: 'xxxxx', type: 'encrypted'
group: 'notification', key: 'visitor_wait_time_alert_minutes', value: '15', type: 'number'
```

### 6.2 Custom Fields (Meta Fields)

**custom_fields**
- `id`, `agency_id`, `entity_type` (Lead, Student, Employee, etc.), `field_name`, `field_label`
- `field_type` (text, number, date, dropdown, checkbox, file), `field_options` (JSON - for dropdown/checkbox)
- `is_required`, `is_searchable`, `display_order`, `is_active`
- `created_at`, `updated_at`

**custom_field_values**
- `id`, `custom_field_id` (FK), `entity_type`, `entity_id`, `value` (JSON - can store any type)
- `created_at`, `updated_at`

**Example Use Case:**
Agency wants to track "IELTS Coaching Branch Preference" for leads:
1. Admin creates custom field: entity_type='Lead', field_name='ielts_branch', field_type='dropdown', options=['Dhaka','Chittagong','Online']
2. When lead form is rendered, system fetches active custom fields for 'Lead' and renders them
3. On save, value stored in custom_field_values table
4. Lead detail page displays custom fields dynamically

---

## 7. DATA INTEGRITY & AUDIT PATTERNS

### 7.1 Soft Deletes Everywhere

**Entities with Soft Deletes:**
- Leads, Visitors, Students, Users, Universities, Courses, Tasks, Projects, Documents

**Why:**
- Regulatory compliance (visa agencies often audited)
- Revenue attribution (deleted counselor's commissions still need to calculate)
- Data recovery (accidental deletion)

**Implementation:**
- `deleted_at` timestamp field (null = active, not-null = deleted)
- Global query scope excludes soft-deleted by default
- "Trash" views for admins to restore

### 7.2 Audit Trail

**Use the `activities` table for comprehensive audit:**
- Every create/update/delete on critical entities logs an activity
- Store `properties` JSON with old/new values
- Filterable audit log UI: "Show me all changes to student STD-DKA-2025-001 in the last 30 days"

### 7.3 Immutable Financial Records

**Principle:** Once a transaction is posted (invoice paid, expense approved), it cannot be edited, only reversed.

**Implementation:**
- `is_posted` boolean on invoices/expenses
- When `is_posted = true`, edit UI is disabled
- "Void" or "Refund" creates a new reversing transaction, preserving the original

---

## 8. DATA FLOW: CRITICAL JOURNEYS

### 8.1 Lead → Visitor → Student (The Happy Path)

**Step 1: Lead Creation**
1. Webform submitted or Facebook lead captured
2. `leads` record created with status='New'
3. Default stewardship pod assigned (based on branch settings)
4. Activity logged: "Lead created from Webform"
5. Workflow engine fires: Send auto-reply email

**Step 2: Lead Qualification**
1. Tele-counselor contacts lead (logged in `communications`)
2. Tele-counselor updates `qualification_score`, sets `lead_status='Qualified'`
3. Activity logged
4. Tele-counselor clicks "Schedule Appointment"

**Step 3: Visitor Creation**
1. Appointment modal opens, pre-filled with lead data
2. Tele-counselor selects date/time, selects Counselor Pod
3. On save:
   - `visitors` record created, `visitor_status='Scheduled'`
   - Lead record updated: `converted_to_visitor_id`, `lead_status='Converted'`
   - Stewardships created for selected counselors
   - Calendar event created
   - Email confirmation sent to visitor
   - Activity logged on both Lead and Visitor timelines

**Step 4: Visitor Check-In**
1. Visitor arrives, receptionist searches name
2. Clicks "Check In" button
3. `visitor_status='Checked In'`, `checked_in_at` = now
4. Notification sent to all stewards
5. Visitor appears in "Antechamber" widget

**Step 5: Student Conversion**
1. Counselor completes consultation, clicks "Convert to Student"
2. Student creation form pre-filled with visitor data
3. Counselor fills additional details (destination country, service fee, etc.)
4. On save:
   - `students` record created
   - Visitor record: `converted_to_student_id`, `visitor_status='Converted'`
   - Stewardship pod transferred (counselor roles may change)
   - **Workflow Engine fires multiple actions:**
     - Generate "Onboarding Fee" invoice
     - Create "Document Collection" checklist
     - Send "Welcome" email to student
     - Create student portal login credentials
   - Activity logged on Visitor and Student timelines

### 8.2 Lead → Student (Direct Conversion)

**When:** Returning client, referral, or walk-in who enrolls immediately without formal appointment

**Flow:**
1. From lead detail page, counselor clicks "Convert Directly to Student"
2. Confirmation modal: "Skip visitor stage? This is irreversible."
3. On confirm:
   - `students` record created
   - Lead updated: `converted_to_student_id`, `lead_status='Converted'`
   - No visitor record created
   - Same workflow triggers as above
   - Activity: "Lead converted directly to student (bypassed visitor stage)"

---

## 9. PERFORMANCE & SCALABILITY CONSIDERATIONS

### 9.1 Indexing Strategy

**Critical Indexes:**
- All foreign keys (automatic in Laravel migrations)
- Composite index on stewardships: (`stewardable_type`, `stewardable_id`, `is_active`)
- Composite index on activities: (`subject_type`, `subject_id`, `created_at`)
- Full-text index on students: (`first_name`, `last_name`, `email`, `phone`, `student_code`)
- Index on students: (`branch_id`, `student_status`, `created_at`)
- Index on communications: (`communicable_type`, `communicable_id`)

### 9.2 Query Optimization Patterns

**Eager Loading:**
- When loading a student, eager load stewardships.user, documents, activities
- Prevents N+1 query problem

**Caching:**
- Cache dropdown options (countries, document types, service catalog) for 24 hours
- Cache user permissions for session duration
- Cache branch settings for 1 hour

**Queue Jobs:**
- Sending bulk emails (campaign to 500 students)
- Generating large PDF reports
- Importing data from external sources
- Processing webhook payloads

---

## 10. SECURITY & DATA PROTECTION

### 10.1 Sensitive Data Handling

**Encrypted Fields:**
- User passwords (bcrypt)
- API keys in settings (Laravel encryption)
- Employee salary details
- Financial account numbers

**Access Control:**
- Policy classes for every major entity
- Before showing/editing a student, check: `StudentPolicy::view($user, $student)`
- Policy checks: Is user in student's pod? Is user a Branch Manager of student's branch? Is user Agency Owner?

### 10.2 File Storage

**Strategy:**
- Store files outside public directory (`storage/app/documents/{agency_id}/{entity_type}/{entity_id}/`)
- Access via authenticated route: `/documents/{document_id}/download`
- Route checks permission before serving file
- Generate signed temporary URLs for student portal access (expires in 1 hour)

**Backups:**
- Daily automated MySQL dump
- Weekly file storage backup
- Store backups on separate server/cloud storage

---

## 1. USER MANAGEMENT ARCHITECTURE

### 1.1 User Types & Distinction

The system has **three distinct user types**, each with separate authentication realms:

**Staff Users (Internal - `users` table):**
- Employees of the agency (counselors, managers, receptionists, etc.)
- Access the main application at `/dashboard`
- Full role-based permission system
- Can be part of stewardship pods
- Track attendance, leave, payroll

**Student/Alumni Users (`students` table with portal access):**
- Clients of the agency
- Access the student portal at `/portal`
- Limited permissions (view own data, upload documents, communicate with pod)
- No role hierarchy - all students have same base permissions
- Can be granted alumni-specific features when status changes

**Partner Users (`partners` table - future consideration):**
- University representatives, sub-agents
- Access limited partner dashboard at `/partner`
- Can only view applications/students related to their university/territory
- Not included in MVP, but architecture should allow for future addition

**For this spec, we focus on Staff Users and Student Users.**

---

## 2. STAFF USER AUTHENTICATION

### 2.1 Registration & Onboarding

**Staff User Creation Flow:**

**Who Can Create:**
- Super Admin: Can create Agency Owners
- Agency Owner: Can create Branch Managers and any staff across all branches
- Branch Manager: Can create staff only for their branch
- HR Manager: Can create staff for their branch (with Branch Manager approval workflow optional)

**Creation Process:**
1. Authorized user navigates to "Add New Employee"
2. Form fields:
   - **Basic Info:** First Name, Last Name, Email, Phone, Date of Birth, Gender, Blood Group, NID Number
   - **Employment:** Branch, Role, Designation (Job Title), Department, Joining Date, Employment Type (Full-Time, Part-Time, Contractual, Intern)
   - **Reporting:** Reports To (select user), Shift (if applicable)
   - **Access:** Role (determines permissions), Status (Active/Inactive)
   - **Photo:** Upload avatar (optional, defaults to initials)
3. On submit:
   - `employee_code` auto-generated: `EMP-{BRANCH_CODE}-{SEQUENTIAL_NUMBER}` (e.g., EMP-DKA-0042)
   - Password auto-generated (secure random string) or user sets temporary password
   - Email sent with credentials and "Set Password" link
   - Activity logged: "Employee {name} created by {creator}"
   - User record created with `email_verified_at = null`, `must_change_password = true`

**First Login Flow:**
1. User receives email: "Welcome to Meridian Unison"
2. Clicks "Set Your Password" (signed URL, expires in 48 hours)
3. Lands on password setup page (auto-login via signed URL)
4. Sets strong password (min 8 chars, 1 uppercase, 1 number, 1 special char)
5. On save: `email_verified_at = now`, `must_change_password = false`
6. Redirected to Dashboard with welcome tour (optional feature)

### 2.2 Login & Session Management

**Login Page:** `/login`

**Login Fields:**
- Email (or Employee Code - flexible)
- Password
- "Remember Me" checkbox (extends session to 30 days)
- "Forgot Password?" link

**Authentication Logic:**
1. Check if user exists in `users` table with matching email/employee_code
2. Verify `is_active = true` and `employment_status = 'Active'`
3. Verify password with bcrypt
4. Check if `must_change_password = true`, redirect to change password
5. Update `last_login_at`, `last_login_ip`
6. Create session (default 2 hours idle timeout)
7. Log activity: "User logged in from {IP} using {Browser}"
8. Redirect to intended page or `/dashboard`

**Multi-Device Management:**
- Track active sessions in `sessions` table (Laravel default)
- User can view "Active Sessions" in profile
- Option to "Log Out All Other Devices"

**Session Security:**
- Session ID regenerated on login (prevent fixation)
- HTTPOnly and Secure cookies
- CSRF protection on all forms
- IP-based anomaly detection (optional): Alert if login from unusual location

### 2.3 Password Management

**Password Reset Flow:**
1. User clicks "Forgot Password" on login page
2. Enter email → System sends password reset link (expires in 1 hour)
3. User clicks link, lands on reset page
4. Enters new password (twice for confirmation)
5. On submit: Password updated, all sessions invalidated except current
6. Activity logged: "Password reset requested and completed"

**Forced Password Change:**
- Branch Manager or HR can mark "Require Password Change on Next Login"
- Use case: Security breach, employee role change, periodic policy

**Password Policy:**
- Minimum 8 characters (configurable in settings)
- Cannot reuse last 3 passwords (store hashed history in `password_histories` table)
- Optional: Enforce change every 90 days (configurable)

### 2.4 Two-Factor Authentication (2FA) - Optional Feature

**Not for MVP, but design should accommodate:**
- Users can enable 2FA in profile settings
- Method: TOTP (Google Authenticator, Authy)
- Recovery codes generated (10 single-use codes)
- If enabled, login requires OTP after password verification

---

## 3. ROLE-BASED ACCESS CONTROL (RBAC)

### 3.1 Role Architecture

**Predefined System Roles:**

These roles are **seeded** into the database and cannot be deleted (can be deactivated if unused):

| Role ID | Role Name | Slug | Hierarchy Level | Description |
|---------|-----------|------|-----------------|-------------|
| 1 | Super Admin | `super_admin` | 0 (Highest) | System architect, manages multiple agencies (for future SaaS) |
| 2 | Agency Owner | `agency_owner` | 1 | Business owner, sees all branches, P&L, settings |
| 3 | Branch Manager | `branch_manager` | 2 | Manages single branch operations, staff, financials |
| 4 | Finance Manager | `finance_manager` | 3 | Manages financial operations (can be branch or agency-wide) |
| 5 | HR Manager | `hr_manager` | 3 | Manages recruitment, payroll, employee relations |
| 6 | Counselor | `counselor` | 4 | Primary client-facing role, guides students |
| 7 | Tele-Counselor | `tele_counselor` | 4 | Qualifies leads remotely, schedules appointments |
| 8 | Application Manager | `application_manager` | 4 | Specialist in university/visa applications |
| 9 | Receptionist | `receptionist` | 5 | Front desk, visitor check-in, phone handling |
| 10 | Accountant | `accountant` | 4 | Financial data entry, invoice creation |
| 11 | Document Officer | `document_officer` | 4 | Manages document collection and verification |
| 12 | Marketing Manager | `marketing_manager` | 3 | Manages campaigns, lead generation, alumni outreach |
| 13 | Employee | `employee` | 6 (Lowest) | Generic staff, minimal permissions |

**Database Schema:**

**roles**
- `id`, `name`, `slug` (unique), `hierarchy_level`, `description`, `is_system_role` (cannot delete if true)
- `agency_id` (nullable - null for system roles, agency-specific for custom roles)
- `is_active`, `created_at`, `updated_at`

**User-Role Assignment:**

**Option A:** Single role per user (simpler, clearer hierarchy)
- `users.role_id` (FK to roles)

**Option B:** Multiple roles per user (more flexible, complex)
- Pivot table: `role_user` (user_id, role_id, assigned_at, assigned_by)

**Decision for this system: Option A (Single Role)**
- Clearer reporting lines
- Simpler permission checks
- If a user needs combined permissions, create a custom role
- User's permissions = Role's permissions + Direct permissions (exceptions)

**Custom Roles:**
- Agency Owner can create custom roles: "Senior Counselor", "Team Lead", "Regional Manager"
- When creating custom role:
  - Select a base role to clone permissions from
  - Customize specific permissions
  - Assign hierarchy level (affects what they can see/manage)

### 3.2 Permission System

**permissions**
- `id`, `name`, `slug` (e.g., `view_students`, `edit_invoices`, `delete_leads`), `module` (Student Management, Finance, HRM, etc.)
- `description`, `is_system_permission` (seeded, cannot delete)
- `created_at`, `updated_at`

**Permission Categories (Modules):**

1. **Dashboard & Reports**
   - `view_dashboard`, `view_agency_reports`, `view_branch_reports`, `export_reports`

2. **Lead Management**
   - `view_leads`, `create_leads`, `edit_leads`, `delete_leads`, `assign_leads`, `qualify_leads`, `export_leads`

3. **Visitor Management**
   - `view_appointments`, `create_appointments`, `edit_appointments`, `cancel_appointments`, `checkin_visitors`, `view_calendar`

4. **Student Management**
   - `view_students`, `create_students`, `edit_students`, `delete_students`, `view_student_financials`, `edit_student_status`, `export_students`

5. **Application Management**
   - `view_applications`, `create_applications`, `edit_applications`, `submit_applications`, `track_applications`

6. **Document Management**
   - `view_documents`, `upload_documents`, `approve_documents`, `reject_documents`, `delete_documents`, `download_documents`

7. **Financial Management**
   - `view_invoices`, `create_invoices`, `edit_invoices`, `delete_invoices`, `record_payments`, `issue_refunds`
   - `view_expenses`, `create_expenses`, `approve_expenses`, `view_financial_reports`, `reconcile_accounts`
   - `view_commissions`, `calculate_commissions`, `approve_commission_payouts`

8. **Human Resource Management**
   - `view_employees`, `create_employees`, `edit_employees`, `delete_employees`, `view_attendance`, `edit_attendance`
   - `view_leave_requests`, `approve_leave`, `reject_leave`, `view_payroll`, `process_payroll`, `view_salary_details`

9. **Settings & Configuration**
   - `manage_branches`, `manage_roles`, `manage_permissions`, `manage_integrations`, `manage_workflows`, `manage_email_templates`

10. **Communication**
    - `send_emails`, `send_sms`, `view_communications`, `create_campaigns`, `view_campaign_analytics`

11. **University & Course Management**
    - `view_universities`, `create_universities`, `edit_universities`, `delete_universities`, `manage_courses`, `manage_partnerships`

12. **Tasks & Projects**
    - `view_tasks`, `create_tasks`, `edit_tasks`, `delete_tasks`, `complete_tasks`, `view_projects`, `manage_projects`

**role_permissions** (Pivot Table)
- `role_id`, `permission_id`, `granted` (boolean - true=granted, false=explicitly denied)
- `created_at`

**user_permissions** (Direct User Permission Overrides - Optional)
- `user_id`, `permission_id`, `granted`
- Use case: Grant Branch Manager extra permission "manage_workflows" for testing, or revoke "delete_students" from a specific counselor

### 3.3 Permission Checking Logic

**Hierarchy-Based Implicit Permissions:**

Principle: Higher hierarchy roles inherit view permissions from lower roles (but not edit/delete).

Example:
- **Counselor** can view their own stewarded students
- **Branch Manager** can view ALL students in their branch (even if not steward)
- **Agency Owner** can view ALL students across all branches

**Permission Check Flow (in application logic):**

When user attempts action "edit student X":
1. Check if user has direct permission `edit_students` (from user_permissions)
2. If not found, check user's role permissions (role_permissions)
3. If permission = false (explicitly denied), reject
4. If permission = true (granted), proceed to context check:
   - Is user a steward of this student? ✓ Allow
   - Is user Branch Manager of student's branch? ✓ Allow
   - Is user Agency Owner? ✓ Allow
   - Else: ✗ Deny

**Context-Aware Permissions:**

Some permissions depend on relationship, not just role:

- `edit_own_profile`: Any user can edit their own profile
- `view_own_payslip`: Any user can view their own payslip
- `edit_stewarded_students`: Users can edit students they steward
- `view_branch_data`: Users can view data from their assigned branch

### 3.4 Default Permission Matrix (Seeded)

**Sample Matrix (abbreviated - full matrix has 100+ permissions):**

| Permission | Super Admin | Agency Owner | Branch Manager | Counselor | Tele-Counselor | Receptionist |
|------------|-------------|--------------|----------------|-----------|----------------|--------------|
| view_dashboard | ✓ | ✓ | ✓ (branch) | ✓ (own data) | ✓ (own data) | ✓ (minimal) |
| create_leads | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| delete_leads | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| edit_students | ✓ | ✓ | ✓ | ✓ (stewarded) | ✗ | ✗ |
| view_student_financials | ✓ | ✓ | ✓ | ✓ (stewarded) | ✗ | ✗ |
| approve_expenses | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| process_payroll | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| manage_roles | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| send_campaigns | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |

**Permission Inheritance Rules:**
- Super Admin: ALL permissions (hardcoded, bypasses checks)
- Agency Owner: All permissions except system-level (multi-agency) management
- Branch Manager: All operational permissions within branch scope
- Department Heads (Finance/HR/Marketing Managers): Full access within their domain
- Staff roles: Scoped to their stewardships and basic operational needs

---

## 4. EMPLOYEE MANAGEMENT FOUNDATION

### 4.1 Employee Data Structure (Extended)

**users** table (extended fields for HR):

**Personal Information:**
- `first_name`, `last_name`, `email`, `phone`, `avatar_path`
- `date_of_birth`, `gender`, `blood_group`, `marital_status`, `religion`
- `nid_number` (National ID), `passport_number`, `driving_license_number`

**Contact Information:**
- `present_address`, `permanent_address`, `city`, `postal_code`, `country` (defaults to Bangladesh)
- `emergency_contact_name`, `emergency_contact_phone`, `emergency_contact_relationship`

**Employment Details:**
- `employee_code` (unique, auto-generated)
- `agency_id`, `branch_id`, `department_id` (nullable FK to departments)
- `role_id` (FK to roles), `designation` (job title string)
- `employment_type` (Full-Time, Part-Time, Contractual, Intern)
- `employment_status` (Active, On Leave, Resigned, Terminated, Retired)
- `joining_date`, `confirmation_date` (after probation), `probation_period_months` (default 3)
- `resignation_date`, `termination_date`, `last_working_date`, `exit_reason` (text)
- `reports_to_user_id` (nullable FK to users - reporting manager)

**Work Configuration:**
- `work_shift_id` (nullable FK to shifts), `default_weekly_hours` (default 40)
- `is_remote_worker` (boolean), `office_location` (building/floor for large offices)

**Account & Access:**
- `is_active` (boolean), `can_login` (boolean - may be inactive but retain data access)
- `last_login_at`, `last_login_ip`, `password_changed_at`

**Timestamps:**
- `created_at`, `updated_at`, `deleted_at`

### 4.2 Supporting HR Tables

**departments**
- `id`, `agency_id`, `branch_id` (nullable - null means agency-wide department)
- `name` (Sales, Operations, Finance, HR, Marketing, IT, Admin), `code` (SALES, OPS, FIN, HR, MKT, IT, ADM)
- `head_user_id` (nullable FK - department head), `description`, `is_active`
- `created_at`, `updated_at`

**designations** (Job Titles - Optional Table)
- `id`, `agency_id`, `title` (Senior Counselor, Junior Accountant, Marketing Executive)
- `department_id` (FK), `level` (Entry, Junior, Mid, Senior, Lead, Manager, Director)
- `description`, `is_active`, `created_at`, `updated_at`

**Alternative:** Store designation as string in `users.designation` (simpler, more flexible)
**Decision:** Use string field for MVP, can normalize later if needed.

**shifts** (Work Shifts)
- `id`, `agency_id`, `branch_id`, `shift_name` (Morning, Evening, Night, General)
- `start_time` (e.g., '09:00:00'), `end_time` (e.g., '18:00:00')
- `working_days` (JSON array: [0,1,2,3,4,5] for Sun-Fri), `break_duration_minutes` (default 60)
- `is_default`, `is_active`, `created_at`, `updated_at`

**employee_documents** (Extends generic documents table with employee-specific context)
- Uses polymorphic `documents` table with `documentable_type = 'App\Models\User'`
- Document categories: Resume, NID Copy, Passport Copy, Educational Certificates, Experience Letters, Offer Letter, Contract, Increment Letter, Warning Letter, Clearance Certificate

---

## 5. BRANCH-BASED ACCESS CONTROL

### 5.1 Data Visibility Rules

**Branch Scoping Logic:**

**For Branch Manager:**
- Dashboard shows: Own branch metrics only
- Lead list shows: Leads where `branch_id = user's branch_id`
- Student list shows: Students where `branch_id = user's branch_id`
- Employee list shows: Employees where `branch_id = user's branch_id`
- Financial reports: Own branch revenue, expenses, commissions

**For Agency Owner:**
- Dashboard shows: Consolidated metrics from all branches + branch-wise breakdown
- All lists show: All records across branches (with branch filter dropdown)
- Financial reports: Agency-wide P&L + branch-wise comparison

**For Cross-Branch Collaboration:**
- A Dhaka counselor can be added to a Chittagong student's stewardship pod
- When viewing that student, Dhaka counselor has full access (via stewardship, not branch)
- Student's `branch_id` remains Chittagong (for revenue attribution)

**Branch Selection for New Records:**
- When creating a lead/student, default to user's branch
- Agency Owner/Branch Managers can override to assign to different branch
- Prevents accidental cross-branch data pollution

### 5.2 Branch Transfer Workflow

**Use Case:** Student enrolled at Dhaka branch, family relocates to Chittagong, wants to transfer service.

**Transfer Process:**
1. Current Branch Manager or Agency Owner clicks "Transfer Student"
2. Modal: Select Target Branch, Select New Primary Counselor (from target branch)
3. Optional: Transfer Reason (text), Transfer Notes
4. On confirm:
   - Student's `branch_id` updated to target branch
   - Activity logged: "Student transferred from Dhaka to Chittagong by {user}"
   - Old stewardship pod marked `is_active = false`
   - New stewardship pod created with target branch counselors
   - Notification sent to old and new pods
   - Financial records remain attributed to original branch (for commission fairness)

**Financial Implication:**
- Revenue stays with originating branch (Dhaka gets credit for enrollment)
- Ongoing support costs attributed to current branch (Chittagong handles queries)
- Configurable in settings: "Transfer revenue attribution?" (Yes/No)

---

## 6. STUDENT/ALUMNI PORTAL AUTHENTICATION

### 6.1 Student Account Creation

**When Student is Created:**
1. Student record created with email and phone
2. System generates:
   - `portal_password` (random secure string, stored hashed)
   - `portal_activation_token` (UUID, expires in 7 days)
3. Email sent: "Welcome! Activate your student portal account"
4. Email contains: Student Code, Username (email or student code), Activation Link

**Activation Flow:**
1. Student clicks activation link
2. Lands on portal setup page (unauthenticated, signed URL)
3. Page shows: "Welcome {Student Name}, set your portal password"
4. Student enters new password (confirmation field)
5. On submit:
   - `portal_password` updated
   - `portal_activated_at = now`
   - `portal_activation_token = null`
6. Auto-login, redirect to `/portal/dashboard`

### 6.2 Student Portal Login

**Login Page:** `/portal/login` (completely separate design from staff login)

**Login Credentials:**
- Option 1: Email + Password
- Option 2: Student Code + Password
- Option 3: Phone + OTP (optional, for low digital literacy users)

**Login Flow:**
1. Enter credentials
2. System checks `students` table
3. Verify `portal_activated_at` is not null (account activated)
4. Verify password
5. Update `last_portal_login_at`
6. Create separate session (guards: web for staff, student for portal)
7. Redirect to `/portal/dashboard`

**Forgot Password:**
- Similar flow to staff password reset
- Email with reset link (or SMS with OTP if email not accessible)

### 6.3 Student Portal Permissions (Simplified)

**Students have fixed permissions (no role system):**
- View own profile and application details
- Upload documents to assigned checklists
- View own financial summary (invoices, payments)
- Communicate with stewardship pod (post comments, reply)
- View university/course information related to their application
- Access resource library (visa guides, pre-departure docs)
- View own timeline/activity history

**Alumni-Specific Permissions (when `student_status = 'Alumni'`):**
- Access alumni directory (opt-in)
- Submit testimonials
- Access referral system and track referrals
- Participate in alumni forum/community

**Students CANNOT:**
- View other students' data
- Edit financial records
- Approve/reject their own documents
- Access staff-only sections (settings, employee data, etc.)

---

## 7. SESSION & SECURITY MANAGEMENT

### 7.1 Session Configuration

**Session Lifetime:**
- Staff: 120 minutes idle timeout (configurable)
- Student Portal: 60 minutes idle timeout
- "Remember Me" extends to 30 days for staff, 14 days for students

**Concurrent Session Handling:**
- Allow multiple sessions per user (staff may be on desktop + mobile)
- Track active sessions in database
- User can view and revoke sessions from profile

**Automatic Logout:**
- After idle timeout, redirect to login with message: "Session expired for security"
- After business hours (optional): Force logout all staff at 11 PM (configurable, disabled by default)

### 7.2 Security Features

**IP Whitelisting (Optional, for high-security agencies):**
- Agency Owner can enable "Office IP Restriction"
- Staff can only login from registered IP ranges
- VPN/remote access requires exception approval

**Login Attempt Limiting:**
- Max 5 failed attempts per IP/email combination in 15 minutes
- After 5 failures: Lock account for 30 minutes (or until password reset)
- Send email alert to user: "Multiple failed login attempts detected"

**Suspicious Activity Detection:**
- Login from new device/location: Send email alert with session details
- Optional: Require email verification for new device (link in email)

**Account Lockout:**
- Branch Manager or HR can lock an employee's account (suspend login)
- Use case: Investigation, policy violation, pending termination
- Locked account cannot login, existing sessions invalidated

### 7.3 Activity Monitoring

**login_activities** Table (Security Audit)
- `id`, `user_id` (nullable), `email_attempted`, `login_type` (staff/student)
- `status` (success, failed, locked_out), `ip_address`, `user_agent`, `country_code` (from IP)
- `failure_reason` (invalid_password, account_inactive, account_locked, etc.)
- `created_at`

**Use Cases:**
- Security dashboard: "Show failed login attempts in last 24 hours"
- User profile: "Your recent login activity" (last 10 logins with device/location)
- Compliance audit: "Export all login records for employee X in date range"

---

## 8. PROFILE MANAGEMENT

### 8.1 Staff User Profile

**Profile Sections (Accessible via top-right avatar dropdown → "My Profile"):**

**1. Personal Information (Tab 1):**
- Editable: Phone, Present Address, Emergency Contact
- Read-only: Name, Email, Employee Code, NID (must request HR to change)
- Upload/Change Avatar
- Change Password (requires current password)

**2. Employment Details (Tab 2):**
- Read-only: Branch, Department, Designation, Joining Date, Reporting Manager
- Displays: Current Shift, Work Schedule

**3. Security & Sessions (Tab 3):**
- Change Password
- Enable/Disable 2FA (if implemented)
- View Active Sessions (list with device, location, last activity, "Revoke" button)
- Download Login Activity Report (last 90 days)

**4. Preferences (Tab 4):**
- Language: English / বাংলা
- Timezone (defaults to branch timezone)
- Email Notifications: Toggle categories (New Lead Assignment, Task Due Soon, Payment Received, etc.)
- SMS Notifications: Toggle On/Off
- Dashboard Widgets: Customize which widgets appear, order

**5. My Documents (Tab 5):**
- View documents uploaded during onboarding (Resume, NID, Certificates)
- Upload additional documents (Training Certificates, etc.)

### 8.2 Student Portal Profile

**Profile Sections (Accessible in Student Portal):**

**1. Personal Details:**
- Editable: Phone, WhatsApp, Current Address, Emergency Contact
- Read-only: Name, Email, Student Code, Date of Birth
- Upload/Change Photo

**2. Academic Background:**
- View: Education history, Test scores
- Request Edit: If incorrect, submit request to counselor

**3. Documents:**
- View all uploaded documents with status (Pending, Approved, Rejected)
- Download approved documents
- Upload new versions if rejected

**4. Security:**
- Change Password
- View Login Activity (last 10 logins)

**5. Preferences:**
- Language: English / বাংলা
- Notification Preferences: Email, SMS toggles

---

## 9. USER SEARCH & FILTERING

### 9.1 Global User Search (Staff)

**Location:** Top navigation bar, search icon

**Functionality:**
- Type in search box: "Sadia", "EMP-DKA-0042", "sadia@agency.com"
- Searches across: Name, Employee Code, Email, Phone, Designation
- Results dropdown shows:
  - Avatar + Name + Designation + Branch
  - Click to view profile or add to pod

**Advanced Search (Staff Directory Page):**
- Filters: Branch, Department, Role, Employment Status, Joining Date Range
- Sort: Name, Employee Code, Joining Date, Designation
- Export: Filtered list to Excel

### 9.2 Steward Selection Interface (Pod Assembly)

**Use Case:** When adding stewards to a lead/student/task

**Interface:**
1. Click "Add to Pod" or "Assign Stewards"
2. Modal opens with multi-select dropdown
3. Dropdown shows:
   - Grouped by: Branch > Department
   - Each user: Avatar + Name + Designation + Current Workload (badge: "12 active")
4. Search box filters list
5. Selected users appear as chips below dropdown
6. Each chip has role dropdown: Primary, Team Member, Observer, etc.
7. "Save" commits all stewardships

**Intelligent Suggestions:**
- If selecting for a student application to UK: Suggest counselors who have "UK" expertise (tagged in profile)
- If student from Dhaka branch: Default to showing Dhaka staff first

---

## 10. DELEGATION & TEMPORARY ACCESS

### 10.1 Delegation Feature (Out of Office)

**Use Case:** Counselor Sadia going on leave, delegates her students to colleague Fahim.

**Implementation:**

**delegations** Table
- `id`, `delegator_user_id` (Sadia), `delegate_user_id` (Fahim)
- `start_date`, `end_date`, `is_active`, `delegation_scope` (all/specific_students)
- `specific_stewardships` (JSON array of stewardship IDs if scope is specific)
- `created_at`, `updated_at`

**Delegation Flow:**
1. Sadia navigates to Profile → Delegation
2. Clicks "Create Delegation"
3. Form: Select Delegate (Fahim), Start Date, End Date
4. Scope: "All my students" or "Select specific students" (multi-select)
5. On save:
   - Delegation record created
   - Fahim receives notification: "Sadia delegated {X} students to you from {date} to {date}"
   - During delegation period:
     - Fahim sees delegated students in his dashboard under "Delegated to Me" section
     - Fahim can view/edit delegated students
     - Activities logged as: "Fahim Ahmed (on behalf of Sadia Islam) updated..."
   - After end date: Delegation auto-expires, Fahim loses access

**Auto-Delegation on Leave:**
- When HR approves Sadia's leave, system prompts: "Delegate your active work?"
- If yes, auto-creates delegation for leave period

---

## 11. ONBOARDING & OFFBOARDING WORKFLOWS

### 11.1 Employee Onboarding Checklist

**When new employee created, trigger:**

**onboarding_checklists** (Can use generic tasks + checklist template)
- Create project: "Onboarding - {Employee Name}"
- Add tasks (auto-assigned to HR Manager + Reporting Manager):
  1. Collect signed offer letter
  2. Collect NID copy and photo
  3. Create email account
  4. Assign desk and equipment
  5. System access setup (add to Meridian Unison)
  6. Add to communication channels
  7. Conduct orientation session
  8. Assign mentor/buddy
  9. Probation review scheduled (3 months out)

**Onboarding Dashboard (HR Manager view):**
- Shows all active onboarding projects
- Progress bar for each (tasks completed / total)
- Alerts for overdue tasks

### 11.2 Employee Offboarding Checklist

**When employee status changes to 'Resigned' or 'Terminated', trigger:**

**offboarding_checklists**
- Create project: "Offboarding - {Employee Name}"
- Tasks (assigned to HR + Branch Manager):
  1. Conduct exit interview
  2. Collect resignation letter / termination letter
  3. Transfer active students to other counselors (delegation made permanent)
  4. Revoke system access (set `is_active = false`, invalidate sessions)
  5. Collect company assets (laptop, ID card, keys)
  6. Settle final payroll (pending salary, leave encashment, provident fund)
  7. Issue clearance certificate
  8. Remove from email lists and communication channels
  9. Archive employee records

**Post-Offboarding:**
- Employee account marked `is_active = false`, `can_login = false`
- Employee still appears in historical data (timeline activities, commission reports)
- Employee profile shows banner: "Former Employee - Left on {date}"

---

## 12. ORGANIZATIONAL HIERARCHY VISUALIZATION

### 12.1 Org Chart (Agency Owner / HR Manager View)

**Page:** `/organization/chart`

**Display:**
- Visual tree diagram (using library like OrgChart.js or custom with Tailwind)
- Top: Agency Owner
- Second level: Branch Managers
- Third level: Department Heads under each branch
- Fourth level: Staff under each department
- Each node shows: Avatar, Name, Designation
- Click node: Quick view panel (contact, email, active stewardships count, "View Profile" button)

**Filters:**
- View by Branch (show only one branch's hierarchy)
- Collapse/Expand departments

### 12.2 Reporting Lines

**On Employee Profile:**
- Section: "Reporting Structure"
  - Reports To: {Manager Name} (clickable)
  - Direct Reports: List of employees reporting to this user (if any)

**Chain of Command:**
- Useful for escalation workflows
- Example: Task approval → If assigned user doesn't approve in 48 hours, escalate to their reporting manager

## The Complete Client Journey (Prospect → Lead → Visitor → Student → Alumnus)

---

## 1. THE CLIENT LIFECYCLE OVERVIEW

### 1.1 Journey Stages & Philosophy

The client journey in Meridian Unison is a **unidirectional, audited progression** through five distinct stages:

```
PROSPECT → LEAD → VISITOR → STUDENT → ALUMNUS
(Optional)  (Entry)  (Optional) (Core)    (Lifecycle)
```

**Stage Definitions:**

1. **Prospect** (Optional, Analytics-Focused)
   - Anonymous website visitor, tracked via session
   - Becomes Lead upon form submission or contact
   - Minimal data: IP, page views, referrer
   - **MVP Status:** Nice-to-have, can be Phase 2

2. **Lead** (The Entry Point)
   - Identified contact with intent to study abroad
   - Under active curation by Tele-Counselor pod
   - Can transition to: Visitor (appointment scheduled) OR Student (direct enrollment) OR Disqualified (dead end)

3. **Visitor** (The Physical Bridge)
   - Lead with confirmed in-person or online appointment
   - Managed through appointment lifecycle (scheduled → checked-in → consulted)
   - Can transition to: Student (enrolled) OR back to Lead (needs more nurturing)

4. **Student** (The Core Business Entity)
   - Enrolled client receiving services
   - Managed through application stages (documents → university → visa → departure)
   - Active revenue relationship
   - Can transition to: Alumnus (visa approved + departed)

5. **Alumnus** (The Lifetime Relationship)
   - Former student who completed journey
   - Source of testimonials, referrals, repeat business
   - Community member

**Critical Business Rules:**

- **No Backwards Movement:** A Student cannot revert to Visitor or Lead (data integrity)
- **Traceability:** Every entity maintains FK links to previous stage (`lead_id`, `visitor_id`)
- **Flexible Path:** Lead can skip Visitor stage and go directly to Student
- **Status Independence:** Within each stage, entity can have various statuses (e.g., Student can be "Active", "Withdrawn", "Deferred" but remains a Student record)

---

## 2. LEAD MANAGEMENT (THE GENESIS ENGINE)

### 2.1 Lead Capture Mechanisms

**A. Webform Capture (Primary)**

**Implementation:**
- Public-facing form on agency website: `/apply` or `/contact`
- Form fields (minimum):
  - Full Name (or First Name + Last Name)
  - Email
  - Phone (with country code selector, defaults to +880)
  - WhatsApp Number (optional, defaults to same as phone)
  - Interested Country (multi-select dropdown)
  - Preferred Intake (dropdown: Fall 2025, Spring 2026, etc.)
  - Message/Query (textarea, optional)
  - Consent checkbox: "I agree to be contacted" (required for GDPR-style compliance)
- Hidden fields captured automatically:
  - `utm_source`, `utm_medium`, `utm_campaign` (from URL params)
  - `referrer_url`, `landing_page`, `ip_address`, `user_agent`
- On submit:
  - AJAX POST to `/api/leads/webform`
  - Server validates, creates Lead record
  - Lead assigned to default "Intake Pod" (configured per branch)
  - Auto-reply email sent immediately
  - User sees success message: "Thank you! We'll contact you within 24 hours."
  - Optionally redirect to WhatsApp: "Chat with us now" (opens WhatsApp with pre-filled message)

**Form Embedding:**
- Agency can embed form on multiple pages (homepage, country-specific pages)
- Form has `landing_page` field to track which page converted

**B. Facebook Lead Ads Integration**

**Setup Workflow (Admin Interface):**
1. Navigate to Settings → Integrations → Facebook Lead Ads
2. Click "Connect Facebook"
3. OAuth flow: User logs into Facebook, grants permission to access Lead Ads
4. System retrieves list of active Lead Ad forms
5. For each form, admin clicks "Configure Mapping"
6. Visual field mapper:
   - Left column: Facebook fields (full_name, email, phone_number, country, etc.)
   - Right column: Meridian fields (first_name, last_name, email, phone, interested_countries, etc.)
   - Drag and drop to map, or use dropdowns
   - For name splitting: Map `full_name` → system auto-splits to first_name + last_name
   - For multi-value fields: Map `country` → `interested_countries` (array)
7. Set default values:
   - Lead Source: "Facebook Lead Ads"
   - Assigned Branch: Select branch
   - Assigned Pod: Select default stewardship pod
8. Save configuration, activate webhook

**Technical Implementation:**
- System generates unique webhook URL: `https://agency.meridian.com/webhooks/facebook/{unique_token}`
- Agency adds this URL to Facebook Lead Ads webhook settings
- When lead submitted on Facebook:
  - Facebook POSTs payload to webhook URL
  - System validates signature (security)
  - Extracts data based on saved mapping
  - Creates Lead record
  - Assigns to configured pod
  - Auto-reply sent (if Facebook provided email)
  - Activity logged: "Lead captured from Facebook Ad Campaign: {campaign_name}"

**C. Manual Lead Entry**

**Use Case:** Phone inquiry, walk-in inquiry (not ready for appointment)

**Workflow:**
1. Receptionist/Tele-Counselor clicks "Add Lead" button (always visible in navigation)
2. Quick-add modal or full form page (configurable)
3. Form fields (same as webform + additional):
   - Lead Source: Dropdown (Phone Inquiry, Walk-In, Referral, Email, Other)
   - If Referral: "Referred By" field (free text or search existing students)
   - Initial Notes: Quick notes from phone conversation
4. On save:
   - Lead created
   - Creator automatically added to stewardship pod as "Primary Curator"
   - Option: "Assign to colleague" checkbox → Opens pod assembly interface

**D. Email Parser (Inbound Email to Lead)**

**Setup:**
1. Agency creates dedicated email: `leads@agency.com`
2. In Settings → Integrations → Email Parser:
   - Enter email credentials (IMAP)
   - System polls inbox every 5 minutes (cron job)
3. When new email received:
   - Extract: Sender email, sender name, subject, body
   - Create Lead:
     - Email → lead.email
     - Sender name → attempt to parse first/last name
     - Subject + Body → lead.initial_notes
     - Lead Source: "Email Inquiry"
   - Assign to default Intake Pod
   - Mark email as read, optionally move to "Processed" folder
   - Send auto-reply: "Thank you, we've received your inquiry..."

**E. Import from CSV/Excel**

**Use Case:** Bulk lead import from event, education fair, purchased database

**Workflow:**
1. Navigate to Leads → Import
2. Download CSV template (with required columns)
3. Upload filled CSV
4. System validates:
   - Required fields present (name, email or phone)
   - Email format valid
   - Phone format valid
   - Duplicate check: "12 leads with matching email already exist, skip or update?"
5. Preview screen: Shows first 10 rows, total count
6. Map columns to fields (if not using template)
7. Select: Lead Source, Branch, Assigned Pod
8. Click "Import"
9. Background job processes (queued)
10. Email sent when complete: "{X} leads imported successfully, {Y} failed (download error log)"

**F. WhatsApp Integration (Future Enhancement, Not MVP)**

### 2.2 Lead Data Structure & Fields

**Core Fields (Already defined, expanded here):**

**Personal Information:**
- `first_name`, `last_name` (required)
- `email` (required, unique validation within agency)
- `phone` (required), `whatsapp_number` (optional)
- `preferred_contact_method` (Email, Phone, WhatsApp) - defaults to Email
- `date_of_birth` (optional at lead stage, required for student conversion)
- `gender` (optional)

**Location:**
- `current_address` (text)
- `city`, `country` (defaults to Bangladesh)

**Educational Background:**
- `highest_education` (dropdown: SSC, HSC, Bachelor's, Master's, Other)
- `institution_name` (optional)
- `graduation_year` (optional)
- `has_backlogs` (nullable boolean)

**Intent & Interest:**
- `interested_countries` (JSON array, multi-select: ['USA', 'UK', 'Canada', 'Australia'])
- `interested_intake` (dropdown: Fall 2025, Spring 2026, Fall 2026, etc.)
- `interested_course_level` (Bachelor's, Master's, PhD, Diploma, Language Course)
- `interested_field` (Engineering, Business, Medicine, Arts, IT, etc.)
- `budget_range` (Low: <10L BDT, Medium: 10-20L, High: >20L, Not Sure)

**Lead Management:**
- `lead_source` (Webform, Facebook, Walk-In, Phone, Referral, Email, Event, Import, Other)
- `source_details` (JSON: campaign_id, referrer_name, event_name, etc.)
- `lead_status` (New, Contacted, Qualified, Nurturing, Appointment Scheduled, Disqualified, Converted)
- `qualification_score` (0-100, calculated or manual override)
- `disqualification_reason` (text, required if status=Disqualified)
- `initial_notes` (captured from form or first contact)

**Engagement Tracking:**
- `first_contacted_at` (timestamp when first communication logged)
- `last_contacted_at` (timestamp of most recent communication)
- `contact_attempt_count` (increments with each outreach)
- `next_followup_at` (datetime for next scheduled follow-up)
- `response_received` (boolean - has lead responded to any outreach?)

**Conversion Tracking:**
- `converted_to_visitor_id` (nullable FK)
- `converted_to_student_id` (nullable FK)
- `converted_at` (timestamp)
- `conversion_type` (to_visitor, to_student_direct)

**System Fields:**
- `agency_id`, `branch_id`, `created_at`, `updated_at`, `deleted_at`
- `created_by_user_id` (who created this lead)

### 2.3 Lead Qualification System

**Purpose:** Prioritize high-intent leads, identify unqualified leads early.

**Qualification Criteria (Configurable Scoring):**

Default score calculation (Agency can customize weights):

| Criterion | Points | Logic |
|-----------|--------|-------|
| Has valid email | 10 | Email format valid |
| Has valid phone | 10 | Phone number format valid |
| Interested country specified | 15 | Not empty |
| Intake specified | 10 | Not "Not Sure" |
| Educational background provided | 15 | Highest education + institution |
| Budget indicated | 10 | Budget range selected |
| Responded to first contact | 20 | Response received within 48h |
| Booked appointment | 30 | Ultimate qualification signal |

**Score Ranges:**
- 0-30: Low Quality (likely unqualified or incomplete data)
- 31-60: Medium Quality (needs nurturing)
- 61-80: High Quality (ready for appointment)
- 81-100: Hot Lead (responded + booked or ready to book)

**Auto-Qualification Rules:**
- Score ≥ 70 → Auto-set status to "Qualified"
- Score < 30 AND no response in 7 days → Flag for review ("Consider disqualifying?")

**Manual Override:**
- Tele-Counselor can manually set qualification score
- Reason required for manual adjustment (logged in activity)

### 2.4 Lead List View (UI Specification)

**Page:** `/leads`

**Layout:**
- Header: 
  - Page title: "Leads" with count badge (e.g., "Leads (347)")
  - Primary action: "Add Lead" button (top-right)
  - Secondary actions: "Import", "Export", "Settings" (dropdown)

**Filter Panel (Left Sidebar, Collapsible):**
- Lead Status (multi-select checkboxes)
- Lead Source (multi-select)
- Branch (multi-select, Agency Owner only)
- Assigned Pod Member (multi-select user list)
- Interested Country (multi-select)
- Intake (multi-select)
- Qualification Score (range slider: 0-100)
- Created Date Range (date picker)
- Last Contact Date Range
- "My Leads Only" toggle (shows only stewarded leads)
- "Unassigned Leads" toggle (no stewards assigned)
- Apply Filters / Clear All buttons

**Main Content Area:**

**View Options (Toggle buttons):**
- List View (default)
- Kanban View (grouped by status)
- Grid View (cards)

**List View Table:**

| Column | Content | Sortable |
|--------|---------|----------|
| (Checkbox) | Multi-select for bulk actions | - |
| Lead ID | `LD-00347` (clickable, opens detail) | Yes |
| Name | Avatar (initials if no photo) + Full Name | Yes |
| Contact | Email (icon) + Phone (icon) + WhatsApp (icon if available) | - |
| Interest | Flag emoji + Countries, Course Level | - |
| Source | Badge (color-coded by source type) | Yes |
| Score | Progress bar (0-100) with number, color: red<30, yellow 30-60, green>60 | Yes |
| Status | Dropdown (inline editable for quick status change) | Yes |
| Pod | Stacked avatars (max 3 visible, +2 if more) | - |
| Last Contact | "2 days ago" (relative time, tooltip shows exact datetime) | Yes |
| Next Follow-up | "Tomorrow 10 AM" (red if overdue) | Yes |
| Created | "5 days ago" | Yes |
| Actions | Dropdown: View, Edit, Schedule Appointment, Disqualify, Delete | - |

**Aging Indicators:**
- Row background subtle color shift:
  - No contact in 3+ days: Light yellow
  - No contact in 7+ days: Light orange
  - Overdue follow-up: Light red
  - Contacted today: Light green (fades after 1 day)

**Bulk Actions (When rows selected):**
- Assign to Pod (opens multi-assign modal)
- Change Status (dropdown)
- Set Next Follow-up (date picker)
- Export Selected
- Delete Selected (confirmation required)

**Pagination:**
- 25/50/100 per page selector
- Standard pagination controls
- "Load More" option (infinite scroll toggle)

### 2.5 Lead Detail View (UI Specification)

**Page:** `/leads/{id}`

**Layout:** 3-column layout

**Left Column (30% width): Lead Summary Card**
- Profile photo (large circular avatar, click to upload)
- Full Name (editable inline)
- Lead Code (e.g., LD-00347)
- Lead Status (dropdown badge, change triggers modal for notes)
- Qualification Score (circular progress indicator)
- Lead Source badge
- Created date + "by {User Name}"

**Quick Actions (Icon buttons):**
- Send Email (opens email composer modal)
- Send SMS (opens SMS composer)
- Log Call (opens call log modal)
- Schedule Appointment (primary action button, full width, prominent)

**Stewardship Pod Section:**
- Header: "Curation Pod" with "Edit Pod" button
- List of stewards:
  - Avatar + Name + Role
  - Primary steward has star icon
- "Add to Pod" button

**Key Dates:**
- First Contact: {date or "Not contacted yet" in red}
- Last Contact: {date}
- Next Follow-up: {date} with "Set Reminder" button

**Center Column (45% width): Tabbed Interface**

**Tab 1: Timeline (Default Active)**
- Unified activity + communication stream
- Filters: All / Communications / Activities / Comments
- Items chronologically (newest first):
  - Communication logs (email sent, SMS sent, call logged) with expand/collapse
  - Status changes ("Status changed from New to Contacted by Sadia")
  - Field updates ("Interested country changed from UK to USA, Canada")
  - Comments/notes (with @mention support)
  - Stewardship changes ("Added to pod by Fahim")
- Comment box at top:
  - Rich text editor (basic formatting)
  - @mention dropdown (types @, shows pod members)
  - Attach file option
  - "Post Comment" button (with checkbox: "Notify all pod members")

**Tab 2: Details**
- Sub-tabs: Personal | Interest | Education
- **Personal Sub-tab:**
  - All contact fields (inline editable or edit mode toggle)
  - Address information
  - Preferred contact method
- **Interest Sub-tab:**
  - Interested countries (multi-select tags)
  - Intake preference
  - Course level, field of study
  - Budget range
  - Notes about preferences
- **Education Sub-tab:**
  - Highest education
  - Institution details
  - Graduation year
  - Academic performance (GPA, percentage)
  - Backlogs information
  - English test status (Taken, Scheduled, Not Taken)

**Tab 3: Communications ({count})**
- Filtered view of only communication items
- Group by type: Emails | SMS | Calls | Meetings
- Each item expandable
- "Log New Communication" button (opens dropdown: Email, SMS, Call, Meeting Note)

**Tab 4: Tasks ({count})**
- List of tasks related to this lead
- Quick add task (inline form)
- Task items with checkbox, assignee, due date
- Completed tasks collapsed by default

**Tab 5: Documents ({count})**
- Any documents uploaded (rare for leads, more common for students)
- Upload button

**Right Column (25% width): Context & Actions**

**Qualification Panel:**
- "Qualification Checklist" (visual checklist):
  - ✓ Contact information complete
  - ✓ Interest defined
  - ✗ Education background provided
  - ✗ Responded to outreach
  - ✗ Appointment booked
- "Calculate Score" button (recalculates based on latest data)
- Manual score override input (with reason field)

**Suggested Actions (Intelligent Prompts):**
Based on lead state, show contextual suggestions:
- "No contact in 5 days → Send follow-up email" (button: "Send Now")
- "High qualification score → Schedule appointment" (button: "Schedule")
- "Low score, no response → Consider disqualifying" (button: "Review")

**Recent Similar Leads:**
- "Leads with similar profile" (same country interest, similar background)
- Shows 3-5 similar leads (name, status, outcome)
- Purpose: Learn from past patterns

**Danger Zone (Collapsible):**
- Disqualify Lead (button, requires reason)
- Delete Lead (button, confirmation modal)
- Merge with Duplicate (if duplicate detection triggered)

### 2.6 Lead Status Workflow

**Status Lifecycle & Transitions:**

```
NEW → CONTACTED → QUALIFIED → APPOINTMENT SCHEDULED → CONVERTED
  ↓         ↓           ↓                ↓
  └─────────┴───────────┴────────> DISQUALIFIED
                        ↓
                   NURTURING (can loop back to CONTACTED)
```

**Status Definitions & Actions:**

**1. NEW**
- Default status on creation
- Triggers: Auto-reply email sent (if configured)
- SLA: Should be contacted within 24 hours
- Visual indicator: Blue badge
- Auto-action: After 24h, if still NEW, alert assigned pod

**2. CONTACTED**
- Set manually when first outreach logged (email sent, call made, SMS sent)
- Or auto-set when first communication logged
- Visual: Yellow badge
- Next step: Qualify or nurture

**3. QUALIFIED**
- Set manually by tele-counselor or auto-set when score ≥ 70
- Indicates lead is ready for appointment
- Visual: Green badge
- Next step: Schedule appointment or continue nurturing

**4. NURTURING**
- Lead needs more time/information before committing
- Set manually
- Visual: Orange badge
- Typical path: Back to CONTACTED after some time
- SLA: Follow-up scheduled, should not stay in nurturing > 30 days without activity

**5. APPOINTMENT SCHEDULED**
- Auto-set when appointment created from lead
- Visual: Purple badge with calendar icon
- This is a terminal status for Lead stage → Lead converts to Visitor

**6. CONVERTED**
- Auto-set when lead converts to Student (direct conversion, bypassing Visitor)
- Visual: Checkmark badge, green
- Terminal status, Lead record locked (read-only)

**7. DISQUALIFIED**
- Set manually with required reason
- Reasons (dropdown):
  - Not Financially Capable
  - Not Serious / Time Waster
  - Outside Service Area
  - Competitor / Spam
  - Duplicate Entry
  - Not Eligible (academic requirements)
  - Went with Another Agency
  - Other (free text required)
- Visual: Red badge
- Lead hidden from default list view (show only with filter)
- Can be re-qualified (status change back with reason)

**Status Change Modal:**
- When changing status (except auto-changes), modal appears:
  - Dropdown: New Status
  - Text area: Reason / Notes (required for Disqualified, optional for others)
  - Checkbox: "Set next follow-up" (shows date/time picker)
  - Checkbox: "Notify pod members"
  - Save button

### 2.7 Lead Assignment & Stewardship

**Default Assignment Rules (Configurable per Branch):**

**Settings:** Settings → Branches → {Branch} → Lead Assignment

**Options:**
1. **Round Robin:**
   - Assign to Tele-Counselor pod in rotation
   - System tracks last assigned user, assigns to next in sequence
   - Fair distribution

2. **Workload-Based:**
   - Assign to Tele-Counselor with lowest current active lead count
   - Prevents overload

3. **Expertise-Based:**
   - Tele-Counselors tagged with country expertise (USA, UK, Canada, etc.)
   - Lead interested in USA → Auto-assign to USA specialist
   - Fallback to Round Robin if no specialist available

4. **Manual Assignment Only:**
   - All new leads go to "Unassigned Pool"
   - Branch Manager distributes manually

**Stewardship Pod Assembly for Leads:**

**Typical Lead Pod Structure:**
- **Primary Curator** (Tele-Counselor): Main contact, responsible for qualification
- **Secondary Curator** (optional): Backup, assists with follow-ups
- **Observer** (optional): Branch Manager or team lead monitoring quality

**Pod Management:**
- Click "Edit Pod" on lead detail
- Modal shows current pod members
- Add/remove users
- Change roles
- Save → Activity logged, notifications sent

**Pod Notifications:**
- When added to pod: "You've been added to {Lead Name}'s curation pod as {Role}"
- When lead status changes: All pod members notified
- When lead inactive for 3 days: Primary curator reminded
- When lead disqualified: All pod members notified

### 2.8 Lead Nurturing & Follow-up System

**Follow-up Scheduler:**

**Setting Next Follow-up:**
- From lead detail, click "Set Next Follow-up"
- Modal:
  - Date picker (defaults to 3 days from now)
  - Time picker (optional)
  - Follow-up type: Call, Email, SMS, WhatsApp
  - Notes: Reminder note ("Discuss scholarship options")
  - Assign to: (defaults to current user, can assign to pod member)
- Save → Follow-up reminder created

**Follow-up Reminders:**
- System checks every 30 minutes for due follow-ups
- Sends notification to assigned user: "Follow-up due for {Lead Name}: {Notes}"
- Notification includes quick actions: Call Now, Send Email, Mark Complete, Snooze (reschedule)

**Follow-up Dashboard Widget:**
- On main dashboard: "My Follow-ups Today" widget
- Lists all leads with follow-up due today, grouped by time
- Click to open lead detail
- Quick mark as complete button

**Automated Nurture Sequences (Email Drip Campaigns):**

**Setup:** Settings → Automation → Nurture Sequences

**Example Sequence: "New Lead Welcome Series"**
1. Trigger: Lead created from webform
2. Action sequence:
   - Immediately: Send "Thank you for your interest" email
   - Day 2: Send "Study Abroad Guide" (PDF attached)
   - Day 5: Send "Success Stories from {Interested Country}"
   - Day 7: Send "Book your free consultation" (CTA to schedule appointment)
3. Stop condition: Lead books appointment OR lead disqualified OR lead unsubscribes

**Sequence Configuration:**
- Visual flowchart builder (drag-and-drop)
- Nodes: Trigger, Wait (X days), Send Email, Send SMS, End
- Branch logic: If lead opened email → Send follow-up A, else → Send follow-up B
- Detailed in (Workflow Automation)

### 2.9 Lead to Visitor Conversion (Appointment Scheduling)

**Trigger:** Tele-Counselor clicks "Schedule Appointment" button on lead detail

**Appointment Scheduling Modal:**

**Step 1: Appointment Details**
- Appointment Type: In-Person (default) / Online (generates Zoom/Google Meet link)
- Date: Calendar picker (shows counselor availability)
- Time: Time slot selector (based on branch working hours, 30-min intervals)
- Duration: Dropdown (30 min, 60 min, 90 min) - default 60 min
- Counselor Pod: Multi-select (defaults to suggesting counselors based on lead interest)
  - Shows each counselor's availability status (Available, Busy, Partially Available)
  - Select Primary Counselor (radio button on one)

**Step 2: Pre-fill Visitor Details**
- Auto-fills from lead data (name, email, phone, interests)
- Tele-Counselor can edit/add missing info
- Field: "Special Notes for Counselor" (e.g., "Very interested in scholarships")

**Step 3: Confirmation & Actions**
- Preview summary
- Checkbox: "Send confirmation email to visitor" (checked by default)
- Checkbox: "Send notification to counselor pod"
- Checkbox: "Add calendar invite (.ics file)"
- Button: "Schedule Appointment"

**On Confirmation:**
1. **Visitor Record Created:**
   - Data copied from lead
   - `lead_id` FK set
   - `visitor_status = 'Scheduled'`
   - `appointment_datetime` set

2. **Lead Record Updated:**
   - `lead_status = 'Appointment Scheduled'`
   - `converted_to_visitor_id` set
   - `converted_at` = now

3. **Calendar Event Created:**
   - Event in system calendar
   - Assigned to all counselor pod members
   - Reminder 30 min before (configurable)

4. **Stewardship Transferred:**
   - Lead's curation pod marked `is_active = false` (archived but visible in history)
   - New stewardship pod created for visitor (selected counselors)

5. **Notifications Sent:**
   - Email to visitor: "Your appointment is confirmed for {date} at {time} with {counselor names}"
     - Includes: Date, time, location/meeting link, preparation checklist, contact info
     - Calendar invite attached
   - Email to counselors: "New appointment scheduled: {Lead Name} on {date}"
   - In-app notifications to pod

6. **Activities Logged:**
   - On Lead timeline: "Appointment scheduled, converted to Visitor"
   - On Visitor timeline: "Visitor created from Lead {LD-00347}"

**Post-Scheduling:**
- User redirected to Visitor detail page
- Success message: "Appointment scheduled successfully!"

---

## 3. VISITOR & APPOINTMENT MANAGEMENT (THE BRIDGE)

### 3.1 The Visitor Entity

**Purpose:** Manage the critical in-person or online consultation phase.

**Visitor States & Lifecycle:**

```
SCHEDULED → CONFIRMED → CHECKED-IN → IN-PROGRESS → COMPLETED → CONVERTED
     ↓           ↓            ↓             ↓            ↓
     └───────────┴────────────┴─────────────┴────────────┴──> NO SHOW / CANCELLED
                                                           ↓
                                                      RESCHEDULED
```

**Status Definitions:**

- **SCHEDULED:** Appointment booked, awaiting confirmation/arrival
- **CONFIRMED:** Visitor confirmed they will attend (via SMS reply or call, optional)
- **CHECKED-IN:** Visitor arrived, receptionist marked check-in
- **IN-PROGRESS:** Counselor started consultation
- **COMPLETED:** Consultation finished, outcome recorded
- **CONVERTED:** Visitor enrolled as student
- **NO SHOW:** Visitor did not arrive, no prior cancellation
- **CANCELLED:** Visitor or agency cancelled before appointment
- **RESCHEDULED:** Original appointment cancelled, new appointment created

### 3.2 The Collaborative Chronograph (Calendar)

**Page:** `/calendar`

**View Modes:**

**A. Individual View**
- Shows single user's appointments
- User selector dropdown (defaults to logged-in user)
- Color-coded by appointment status

**B. Branch View**
- Shows all appointments for a branch
- Color-coded by assigned counselor (each counselor gets a color)
- Filter by counselor (multi-select)

**C. Pod View**
- Shows appointments for a specific pod/team
- Example: "UK Counseling Team" pod
- Shows combined availability and appointments

**Calendar Display Options:**
- Month view (default)
- Week view (detailed, shows time slots)
- Day view (hourly breakdown)
- Agenda view (list of upcoming appointments)

**Appointment Block (in calendar):**
- Time: 10:00 AM - 11:00 AM
- Visitor Name: Rahim Ahmed
- Pod: (Avatars of counselor pod)
- Status badge (color-coded)
- Click → Opens appointment quick-view popover
- Drag & drop to reschedule (if not checked-in yet)

**Quick-View Popover:**
- Visitor name + phone + email
- Appointment time
- Counselor pod
- Status
- Quick actions: View Full Detail, Check-In (if status=Scheduled/Confirmed), Cancel, Reschedule

**Creating Appointment from Calendar:**
- Click on empty time slot
- Quick-add modal:
  - Search existing lead (autocomplete) OR Enter new visitor details
  - Select counselor pod
  - Save → Creates visitor/appointment
- Or drag existing appointment to new slot (reschedule)

### 3.3 Visitor Check-In Process (The Arrival Protocol)

**Scenario:** Visitor arrives at branch office for 10 AM appointment.

**Receptionist Workflow:**

**Step 1: Search Visitor**
- Receptionist navigates to Dashboard or `/visitors/checkin`
- "Antechamber" widget shows today's scheduled appointments:
  - List view: Time | Visitor Name | Counselor Pod | Status | Actions
  - Sorted by appointment time
  - Highlighted: Appointments within next 30 minutes
- Receptionist searches by:
  - Visitor name (autocomplete)
  - Phone number
  - Appointment time
  - Visitor code

**Step 2: Check-In**
- Receptionist clicks "Check In" button next to visitor
- Confirmation modal (optional, can be disabled):
  - "Check in {Visitor Name} for {Time} appointment with {Counselor}?"
  - Button: "Confirm Check-In"
- On confirm:
  - `visitor_status = 'Checked In'`
  - `checked_in_at = now`
  - `checked_in_by = receptionist_user_id`
  - `waiting_time_minutes` starts calculating (difference between checked_in_at and consultation_started_at)

**Step 3: Notifications Triggered**
- **To all counselor pod members:**
  - In-app notification (toast): "{Visitor Name} has checked in and is waiting"
  - Desktop notification (if enabled)
  - Browser tab title flashes (if tab not active)
- **To primary counselor:**
  - More prominent notification (sound alert optional)
  - SMS (if configured): "Your 10 AM appointment {Visitor Name} is waiting"

**Step 4: Antechamber Widget Updates**
- Visitor row background changes to light green (checked-in)
- Shows live waiting timer: "Waiting 03:25" (minutes:seconds, updates every second)
- If waiting > 15 minutes: Background changes to yellow (alert)
- If waiting > 30 minutes: Background changes to red, Branch Manager notified

**Counselor View (Dashboard Widget):**
- Widget: "Waiting Visitors"
- Shows checked-in visitors assigned to user
- Sorted by check-in time (longest wait first)
- Each row:
  - Visitor name
  - Appointment time
  - Waiting duration (live updating, color-coded)
  - "Start Consultation" button

### 3.4 Consultation Process

**Step 1: Start Consultation**
- Counselor clicks "Start Consultation" from dashboard or visitor detail page
- System updates:
  - `visitor_status = 'In Progress'`
  - `consultation_started_at = now`
  - Activity logged: "{Counselor} started consultation"
- Notification to receptionist: "{Visitor} consultation in progress"

**Step 2: During Consultation**
- Counselor accesses visitor detail page (full information available)
- Can view lead history (if converted from lead)
- Takes notes in timeline (comments)
- May upload documents (e.g., visitor brought certificates)
- May create tasks (e.g., "Follow up on scholarship inquiry")

**Step 3: Complete Consultation**
- Counselor clicks "Complete Consultation" button
- Modal: "Consultation Outcome"
  - Outcome (required dropdown):
    - **Enrolled** (will convert to student)
    - **Follow-up Required** (needs more time/documents)
    - **Not Interested** (decided not to proceed)
    - **Considering Options** (comparing agencies)
    - **Deferred** (will decide later, maybe next intake)
  - Consultation Notes (rich text, required)
  - Next Steps (rich text, optional)
  - If outcome = "Enrolled": Checkbox "Convert to Student Now" (checked by default)
  - If outcome = "Follow-up Required": Set follow-up date/time
  - Save button

**On Save:**
- `visitor_status = 'Completed'`
- `consultation_ended_at = now`
- `consultation_duration_minutes = calculated`
- `outcome` stored
- `consultation_notes` stored
- Activity logged

**If "Convert to Student" checked:** Proceed to Student Conversion (Section 3.5)

**If Follow-up Required:**
- Visitor status stays "Completed" but not converted
- Follow-up reminder created
- Visitor can be contacted again, potentially rescheduled

### 3.5 Visitor to Student Conversion (The Conversion Ceremony)

**Trigger:** Counselor clicks "Convert to Student" (from outcome modal or visitor detail page)

**Student Creation Form (Modal or Full Page):**

**Pre-filled from Visitor:**
- Personal information (name, email, phone, DOB, gender, address)
- Interested country, intake, course level
- Lead/Visitor history

**Additional Required Fields:**
- **Service Information:**
  - Service Package: Dropdown (Standard Counseling, Premium, Application Only, Visa Only, etc.) - from services catalog
  - Destination Country: Dropdown (if multiple interests, select final choice)
  - Intake: Confirm or update
  - Course Level: Confirm
  - Field of Study: Dropdown or free text
  
- **Financial Information:**
  - Total Service Fee: Auto-filled from selected service package, editable
  - Payment Plan: Dropdown (Full Payment, Installment - 2 parts, Installment - 3 parts, Custom)
  - First Payment Amount: Number input (if installment, auto-calculates)
  - First Payment Due Date: Date picker (defaults to today)
  - Payment Method: Dropdown (Cash, bKash, Bank Transfer, Card, etc.)

- **Stewardship Pod:**
  - Pre-selected: Visitor's counselor pod
  - Editable: Add Application Manager, Finance Contact
  - Designate Primary Counselor (radio button)

**Optional Fields:**
- Passport Number (if available)
- English Test Status
- Referral Source (if referred by alumnus, select from dropdown)

**Step: Review & Convert**
- Preview panel shows summary
- Checkbox: "Generate welcome email" (checked)
- Checkbox: "Create onboarding tasks" (checked)
- Checkbox: "Generate first invoice" (checked)
- Button: "Convert to Student" (primary, prominent)

**On Conversion:**

1. **Student Record Created:**
   - All data transferred
   - `student_code` auto-generated: `STD-{BRANCH_CODE}-{YEAR}-{SEQUENTIAL}`
   - Example: `STD-DKA-2025-0123`
   - `visitor_id` FK set
   - `lead_id` FK set (if applicable)
   - `enrollment_date = today`
   - `student_status = 'Active'`
   - `current_stage = 'Document Collection'` (first stage)

2. **Visitor Record Updated:**
   - `visitor_status = 'Converted'`
   - `converted_to_student_id` set
   - `converted_at = now`
   - Record becomes read-only (historical reference)

3. **Stewardship Pod Created:**
   - Counselors from visitor pod transferred with roles
   - Additional stewards added (Application Manager, Finance Contact)

4. **Workflow Engine Triggers (if enabled):**
   - **Create Invoice:**
     - Invoice generated for first payment
     - Invoice amount = First Payment Amount
     - Due date = First Payment Due Date
     - Status = Unpaid
     - Stewards: Primary Counselor + Finance Contact
   - **Create Document Checklist:**
     - Project created: "Document Collection - {Student Name}"
     - Tasks created from template based on destination country:
       - Passport bio page
       - Academic transcripts
       - English test scorecard
       - Financial documents
       - SOP, LOR (if applicable)
     - Assigned to Application Manager + Primary Counselor
   - **Send Welcome Email:**
     - Template: "Welcome to {Agency Name}! Your journey begins..."
     - Includes: Student code, portal login link, next steps
     - Attached: Service agreement PDF (auto-generated)
   - **Create Portal Account:**
     - Student portal credentials created
     - Activation email sent

5. **Activities Logged:**
   - Visitor timeline: "Converted to Student {STD-DKA-2025-0123}"
   - Student timeline: "Student enrolled from Visitor {V-00234}, enrolled by {Counselor}"

6. **Notifications:**
   - All pod members: "New student enrolled: {Student Name}"
   - Finance team: "New invoice generated for {Student}"
   - Application Manager: "Document checklist assigned for {Student}"

**Post-Conversion:**
- User redirected to Student detail page
- Confetti animation plays (celebratory micro-interaction)
- Success message: "🎉 {Student Name} successfully enrolled!"

### 3.6 Alternative Conversion: Lead Directly to Student

**Scenario:** Walk-in lead who enrolls immediately, or returning client skipping consultation.

**Trigger:** From lead detail page, button "Convert to Student" (bypasses Visitor stage)

**Confirmation Modal:**
- "Skip Visitor Stage and Convert Directly to Student?"
- Warning: "This action cannot be undone. A visitor record will not be created."
- Checkbox: "I confirm this lead is ready for enrollment"
- Buttons: Cancel, Proceed

**On Proceed:**
- Same student creation form as Section 3.5
- Difference: `visitor_id` remains NULL
- Lead updated: `converted_to_student_id` set, `conversion_type = 'direct'`
- All other workflows identical

**Use Case Tracking:**
- Activity log distinguishes: "Student created from Lead (direct conversion, no appointment)"
- Reporting can track: How many students came via appointment vs. direct?

### 3.7 Visitor List & Management

**Page:** `/visitors`

**Similar to Lead list, with visitor-specific columns:**

**List View Table:**

| Column | Content |
|--------|---------|
| Visitor ID | V-00234 |
| Name | Avatar + Name |
| Appointment Date/Time | "Tomorrow 10:00 AM" (highlighted if today) |
| Counselor Pod | Stacked avatars |
| Status | Badge (Scheduled, Checked In, In Progress, Completed, etc.) |
| Checked In | "15 min ago" or "-" if not checked in |
| Waiting Time | Live timer if checked-in, "-" otherwise |
| Outcome | (if completed) |
| Actions | Check In, Start Consultation, Complete, Reschedule, Cancel, Convert to Student |

**Filters:**
- Status, Counselor, Branch, Appointment Date Range, Outcome (for completed)

**Kanban View (grouped by status):**
- Columns: Scheduled | Checked-In | In Progress | Completed
- Drag-drop to change status (with confirmation)

---

## 4. STUDENT MANAGEMENT (THE WAR ROOM)

### 4.1 Student Entity Deep Dive

**(Core fields already defined, additional context here)**

**Student Stages (Journey Within Student Status):**

The student's journey from enrollment to departure is tracked via `current_stage`:

1. **Document Collection:** Gathering required documents
2. **University Application:** Applying to universities
3. **Offer Received:** University acceptance received
4. **Visa Application:** Applying for student visa
5. **Visa Approved:** Visa granted
6. **Pre-Departure:** Preparing for travel (tickets, accommodation, etc.)
7. **Traveled:** Student has departed (transitions to Alumni status)

**Parallel Status Tracking:**

- `student_status` (overall state): Active, On Hold, Withdrawn, Deferred, Visa Rejected, Alumni
- `current_stage` (process step): Where they are in the journey
- `payment_status` (financial): Not Paid, Partially Paid, Fully Paid, Refunded

### 4.2 The Student War Room (Detail Page UI)

**Page:** `/students/{id}`

**Layout: Enhanced 3-column**

**Header (Full Width):**
- Left: Student avatar (large) + Name + Student Code
- Center: Status badges (Student Status, Current Stage, Payment Status)
- Right: Primary action buttons:
  - "Quick Actions" dropdown (Send Email, SMS, Log Call, Upload Document, Create Task)
  - "Change Stage" button (prominent)
  - "More" dropdown (Edit Details, Change Status, Transfer Branch, Archive)

**Stewardship Pod Header (Full Width, Below Main Header):**
- Label: "Success Pod"
- Primary Counselor: Large avatar + name + role badge ("Primary")
- Other Pod Members: Medium avatars in row + names on hover + roles
- "Edit Pod" button (icon)

**Left Column (25%): Student Summary**

**Personal Information Card:**
- Email (with "Send Email" icon)
- Phone (with "Call" icon, opens call log modal)
- WhatsApp (with WhatsApp icon, opens web.whatsapp.com in new tab)
- Date of Birth (shows age)
- Gender
- Passport Number (if entered)
- Passport Expiry (shows "Expires in 8 months" with color: green >12mo, yellow 6-12mo, red <6mo)

**Academic Background Card:**
- Highest Education
- Institution
- GPA / Percentage
- English Test: IELTS 7.0 (if taken)
- Backlogs: Yes (2) / No

**Application Information Card:**
- Destination Country (flag emoji)
- Intake: Fall 2025
- Course Level: Master's
- Field: Computer Science
- Preferred Universities: (list or "View All" link)

**Financial Summary Card:**
- Total Service Fee: ৳ 1,50,000
- Total Paid: ৳ 50,000 (green)
- Total Due: ৳ 1,00,000 (red if overdue invoice exists)
- Progress bar (33% paid)
- "View Invoices" link

**Key Dates Card:**
- Enrolled: 15 Jan 2025
- Expected Departure: Sept 2025
- Days Since Enrollment: 45 days
- Next Follow-up: (if scheduled)

**Quick Stats:**
- Documents: 8/12 Submitted
- Tasks: 3 Pending, 12 Completed
- Last Activity: 2 hours ago

**Center Column (50%): The Unified Timeline (The Scroll of Truth)**

**This is the heart of the Student War Room.**

**Timeline Header:**
- Title: "Timeline"
- Filters (Icon buttons, toggle on/off):
  - All (default)
  - Communications (email, SMS, call icons)
  - Documents (file icon)
  - Tasks (checkmark icon)
  - Payments (money icon)
  - Status Changes (flag icon)
  - Comments (chat icon)
- Search timeline (text input, searches within timeline content)
- "Load More" at bottom (infinite scroll)

**Timeline Item Types:**

**1. Comment / Internal Discourse:**
- User avatar (left)
- User name + role + timestamp
- Comment body (rich text, rendered HTML)
  - @mentions highlighted, clickable
- Actions: Reply, Edit (if own comment), Delete (if own)
- Replies nested (indented, threaded)

**2. Communication Log:**
- Icon (email/SMS/phone) + Type badge
- Timestamp + Initiated by user
- Expandable:
  - Collapsed: "Email sent to student: {Subject}"
  - Expanded: Full email body, from/to, status (Sent, Delivered, Opened)
- Actions: View Full, Reply (opens composer)

**3. Document Upload:**
- File icon + Document name
- Uploaded by: {User or Student}
- Status badge (Pending, Approved, Rejected)
- Actions: Download, Preview (if PDF/image), Approve, Reject

**4. Status Change:**
- Flag icon
- "{User} changed {field} from {old} to {new}"
- Example: "Sadia Islam changed Current Stage from Document Collection to University Application"
- Reason (if provided)

**5. Task Activity:**
- Checkbox icon
- "{User} completed task: {Task Title}"
- Or: "Task '{Task Title}' assigned to {User}"
- Link to task detail

**6. Payment Recorded:**
- Money icon (green)
- "Payment received: ৳ 25,000 via bKash"
- Invoice link, receipt number
- Recorded by: {User}

**7. Application Milestone:**
- Trophy icon
- "Applied to University of Toronto"
- "Offer received from University of Manchester"
- "Visa application submitted"

**8. System Event:**
- Gear icon
- "Student created from Visitor V-00234"
- "Invoice auto-generated: INV-00567"
- "Welcome email sent"

**Comment Composer (Pinned at Top of Timeline):**
- User's avatar
- Text area: "Add a comment or update..." (expands on focus)
- Formatting toolbar (bold, italic, list, link)
- @mention: Type @ to trigger user dropdown (searches all pod members + other staff)
- Attach file button (uploads to student documents)
- Visibility dropdown: Internal (staff only) / Student Visible (shows in student portal)
- "Post" button
- Checkbox: "Notify all pod members via email"

**Timeline Loading:**
- Initial load: Last 50 items
- Scroll down: Load more (paginated, 50 at a time)
- Scroll to top: "New activity" banner if real-time updates available (Livewire polling)

**Right Column (25%): Context Panels**

**Current Stage Panel:**
- Large badge: Current Stage (e.g., "University Application")
- Stage progress indicator:
  - List of all stages
  - Completed stages: Checkmark (green)
  - Current stage: Highlighted (blue)
  - Future stages: Grayed out
- "Change Stage" button (opens modal)

**Change Stage Modal:**
- Dropdown: Select new stage
- Text area: Reason / Notes (required if moving backwards)
- Date picker: Effective date (defaults to today)
- Checkbox: "Notify pod members"
- Checkbox: "Create tasks for new stage" (if stage templates configured)
- Save button
- On save: Status changed, timeline updated, workflows triggered

**Pending Tasks Panel:**
- List of incomplete tasks assigned to this student
- Each task: Checkbox, Title, Assignee avatar, Due date
- Click checkbox: Mark complete (inline)
- "View All Tasks" link (opens Tasks tab)
- "Add Task" button (inline quick-add)

**Recent Documents Panel:**
- Last 5 uploaded documents
- File name, upload date, status badge
- Quick actions: Download, Approve (if pending)
- "View All Documents" link

**Active Invoices Panel:**
- List of unpaid/partially paid invoices
- Each: Invoice number, amount, due date, amount paid
- Overdue invoices highlighted red
- "Record Payment" quick button (opens payment modal)
- "View All Invoices" link

**Suggested Actions (Intelligent):**
- Based on student state:
  - "3 documents pending approval → Review documents"
  - "Invoice overdue by 5 days → Follow up on payment"
  - "No activity in 7 days → Reach out to student"
  - "Current stage 'Visa Application' for 45 days → Check visa status"

**Bottom Tabs (Full Width, Below 3 Columns):**

**Tab 1: Overview (Default, shows the 3-column layout above)**

**Tab 2: Documents**
- Organized view of all documents
- Group by category: Passport, Academic, Financial, Application Documents, Visa Documents, Other
- Each category expandable
- Document list table:
  - Thumbnail (if image/PDF)
  - File name
  - Category
  - Uploaded by
  - Upload date
  - Version (if multiple versions)
  - Status
  - Actions: Download, Preview, Approve, Reject, Request Replacement, Delete
- "Upload Document" button (opens upload modal)
- Filter: By status, by category, by date range

**Tab 3: Applications**
- List of university applications
- Each application card:
  - University name + logo
  - Course name
  - Application status (Draft, Submitted, Offer Received, Rejected, Accepted, Deferred)
  - Application date, decision date
  - Assigned Application Manager (from pod)
  - Quick actions: View Detail, Update Status, Upload Documents
- "Add Application" button
- Detailed in (Application Orchestration)

**Tab 4: Financials**
- Sub-tabs: Invoices | Payments | Commission
- **Invoices Sub-tab:**
  - List of all invoices (paid and unpaid)
  - Table: Invoice #, Date, Description, Amount, Paid, Due, Status, Actions
  - "Create Invoice" button
- **Payments Sub-tab:**
  - List of all payment transactions
  - Table: Date, Amount, Method, Invoice, Receipt #, Recorded By
  - "Record Payment" button
- **Commission Sub-tab:**
  - Shows commission calculation for this student (once visa approved)
  - Breakdown by pod member with percentages
  - Status: Pending, Claimed, Paid
  - Detailed in (Finance)

**Tab 5: Tasks & Projects**
- List of all tasks related to student
- Filters: Status (Pending, Completed), Assigned to, Due date
- Grouped view: By project (if tasks part of projects like "Document Checklist")
- Task table: Checkbox, Title, Assigned to, Due date, Priority, Status
- "Create Task" button

**Tab 6: Communications**
- Filtered timeline showing only communication items
- Sub-filters: Emails, SMS, Calls, Meetings
- Each expandable
- "Compose Email" / "Send SMS" buttons

**Tab 7: History & Audit**
- Full audit log (all activities, including field changes)
- Filterable by: Date range, User, Event type
- Export option (CSV/PDF)
- Shows: Timestamp, User, Action, Old Value, New Value, IP Address

**Tab 8: Family/Contacts**
- List of associated contacts (from `student_contacts` table)
- Each contact card: Name, Relationship, Phone, Email, Is Primary, Is Financial Contact
- "Add Contact" button
- Use case: Father handles finances, mother emergency contact, guardian in destination country

### 4.3 Student List View

**Page:** `/students`

**Similar structure to Leads, with student-specific features:**

**Filters:**
- Student Status, Current Stage, Payment Status
- Branch, Destination Country, Intake
- Counselor Pod Member
- Date Range (Enrollment date, Expected departure)
- Service Type
- Visa Status (Pending, Approved, Rejected)

**List Columns:**
- Student Code
- Name + Avatar
- Destination Country (flag)
- Intake
- Current Stage (badge)
- Payment Status (progress bar: ৳ X / ৳ Y)
- Primary Counselor
- Enrollment Date
- Last Activity
- Actions (Quick view, Edit, View Detail)

**Bulk Actions:**
- Assign to pod
- Change stage (bulk update)
- Send email campaign (select students, send mass email)
- Export selected

**Views:**
- List (default)
- Kanban (group by Current Stage)
- Cards (grid of student cards with key info)

**Saved Views (Custom Filters):**
- "My Students" (stewarded by logged-in user)
- "Pending Documents" (stage = Document Collection, >7 days)
- "Payment Overdue" (due amount > 0, invoice overdue)
- "Visa Stage" (stage = Visa Application or Visa Approved)
- User can save custom filters as named views

---

## 5. ALUMNI MANAGEMENT (THE LIFETIME RELATIONSHIP)

### 5.1 Student to Alumni Transition

**Trigger:** Manual status change or automatic on criteria

**Manual Transition:**
- From student detail, counselor clicks "Mark as Alumni"
- Modal: "Convert to Alumni Status?"
  - Actual Departure Date (date picker, required)
  - Current University (text input)
  - Current Country (dropdown, defaults to destination country)
  - Course Name (text input)
  - Notes (optional)
  - Checkbox: "Send alumni welcome email"
  - Checkbox: "Add to alumni network"
  - Save button

**On Transition:**
- `student_status = 'Alumni'`
- `actual_departure_date` set
- Alumni-specific fields updated
- Activity logged: "Student transitioned to Alumni status"
- Alumni welcome email sent (if checked)
- Alumni portal features unlocked (referral system, community, testimonials)

**Automatic Transition (Optional Workflow):**
- Trigger: Current Stage changed to "Traveled"
- Auto-sets status to Alumni
- Prompts counselor to fill additional details

### 5.2 Alumni Features

**Alumni Portal Access:**
- Same login as student portal
- Additional menu items appear:
  - Alumni Community (forum/network)
  - Submit Testimonial
  - Referral Dashboard
  - Success Stories

**Referral System:**
- Each alumnus has unique referral link: `https://agency.com/apply?ref={alumni_code}`
- When new lead signs up via this link:
  - Lead record captures `referred_by_student_id`
  - Activity logged: "Lead referred by {Alumnus Name}"
  - If lead converts to student:
    - Alumnus credited
    - Optional: Referral reward (discount, cash back, gift) - configurable
- Alumni Referral Dashboard:
  - Shows: Total referrals, Conversions, Pending, Rewards earned
  - List of referred leads with status

**Testimonial Engine:**
- Alumni navigates to "Submit Testimonial" in portal
- Form:
  - Your experience (rich text area)
  - Rating (5 stars)
  - University attended
  - Course
  - Graduation year
  - Upload photo (optional)
  - Consent to publish on website
  - Submit button
- On submit:
  - Testimonial saved in database
  - Status: Pending Approval
  - Notification to Marketing Manager
  - Marketing Manager reviews, approves/rejects
  - If approved: Testimonial flagged "Ready for Website"
  - Marketing Manager can copy HTML/text for website use

**Alumni Community (Simple Forum):**
- Categories: By country (USA Alumni, UK Alumni, Canada Alumni, etc.)
- Threads: Alumni can post questions, experiences, tips
- Moderation: Staff can moderate, pin important threads
- Search functionality

**Staff View: Alumni Management:**
- Alumni list (filterable by university, country, graduation year, referral activity)
- Alumni can be tagged: "Potential Ambassador", "Active Referrer", "Testimonial Provider"
- Communication: Send alumni newsletters, event invitations

---

## 6. CROSS-JOURNEY FEATURES

### 6.1 Duplicate Detection

**On Lead Creation:**
- System checks for duplicates (matching email or phone)
- If found: "Potential duplicate detected: {Existing Lead Name} (LD-00234)"
- Options:
  - View Existing (opens in new tab)
  - Create Anyway (if false positive)
  - Merge (if confirmed duplicate)

**Merge Flow:**
- Select primary record (keeps this ID)
- Select secondary record (will be archived)
- Preview: Shows field-by-field comparison
- Choose which values to keep for conflicting fields
- Merge stewardships (combine pods)
- Merge timelines (secondary timeline appended to primary)
- Confirm merge
- Secondary record soft-deleted, marked as "Merged into {Primary ID}"

### 6.2 Data Export & Reporting

**Export Options (from list views):**
- Export All (respects current filters)
- Export Selected (checked rows)
- Format: CSV, Excel, PDF
- Choose columns to include

**Scheduled Exports:**
- Settings: Create recurring export
- Example: "Export all students enrolled this month, send to owner@agency.com, every 1st of month"

## Application Orchestration, Document Management & Task/Project Systems

---

## 1. APPLICATION ORCHESTRATION (THE KANBAN ENGINE)

### 1.1 Application Entity & Structure

**Purpose:** Track each university application a student submits as a distinct, manageable entity.

**applications** Table

**Core Fields:**
- `id`, `agency_id`, `branch_id`, `student_id` (FK - one student can have multiple applications)
- `application_code` (auto-generated: `APP-{STUDENT_CODE}-{SEQ}` e.g., `APP-STD-DKA-2025-0123-01`)

**University & Course:**
- `university_id` (FK to universities)
- `course_id` (FK to courses)
- `intake_season` (Fall, Spring, Summer)
- `intake_year` (2025, 2026)
- `course_level` (Bachelor's, Master's, PhD, Diploma)
- `specialization` (specific field within course)

**Application Details:**
- `application_status` (Draft, Document Preparation, Submitted, Under Review, Interview Scheduled, Offer Received, Offer Accepted, Offer Rejected, Waitlisted, Rejected, Withdrawn)
- `application_stage` (for Kanban visualization - explained below)
- `application_type` (Direct, Through Agent, Online Portal)
- `application_fee_paid` (boolean)
- `application_fee_amount`, `application_fee_currency`
- `application_fee_payment_date`

**Important Dates:**
- `application_start_date` (when application process began)
- `submission_date` (when application submitted to university)
- `decision_date` (when university made decision)
- `offer_expiry_date` (deadline to accept offer)
- `course_start_date` (expected program start)

**Outcome & Documents:**
- `offer_type` (Conditional, Unconditional, null if no offer)
- `offer_conditions` (rich text: e.g., "Submit final IELTS 6.5 by May 1")
- `rejection_reason` (text, if rejected)
- `offer_letter_document_id` (FK to documents)
- `acceptance_letter_document_id` (FK)

**Financial (University Fees):**
- `tuition_fee_amount`, `tuition_fee_currency`
- `scholarship_offered` (boolean)
- `scholarship_amount`, `scholarship_type` (Merit, Need-Based, etc.)
- `deposit_required` (boolean), `deposit_amount`, `deposit_paid_date`

**Tracking:**
- `portal_username`, `portal_password` (encrypted - university application portal credentials)
- `application_reference_number` (university's tracking number)
- `notes` (internal notes, rich text)
- `priority` (Low, Normal, High, Urgent)

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**Relationships:**
- Applications use stewardships (pod managing this specific application)
- Applications have tasks (checklist items)
- Applications have document requirements (mapped from university requirements)

### 1.2 Application Stages (Kanban Columns)

**The application journey visualized as a Kanban board with stages:**

**Stage 1: Document Preparation**
- Application created, gathering required documents
- Preparing SOP, LOR, transcripts
- Application fee not yet paid

**Stage 2: Ready to Submit**
- All documents collected and approved
- Application form filled
- Application fee paid
- Awaiting final review before submission

**Stage 3: Submitted**
- Application submitted to university
- Waiting for university acknowledgment
- Tracking application status

**Stage 4: Under Review**
- University acknowledged receipt
- Application under evaluation
- May include interview stage

**Stage 5: Decision Received**
- University made decision (offer or rejection)
- If offer: Evaluating terms
- If rejection: Considering alternatives

**Stage 6: Offer Accepted**
- Student accepted offer
- Paid deposit (if required)
- Proceeding to visa stage

**Stage 7: Closed**
- Application process complete (accepted or rejected)
- Archived for reference

**Flexible Configuration:**
- Agency can customize stage names, order, and count
- Settings → Application Management → Stages
- Each stage can have:
  - Required checklist before moving to next stage
  - Auto-notification triggers
  - SLA (Service Level Agreement) time limits

### 1.3 Application Kanban Board (UI Specification)

**Page:** `/applications` or `/students/{id}/applications` (student-specific view)

**Header:**
- Title: "Application Pipeline"
- View toggles: 
  - "All Applications" (agency-wide, Agency Owner only)
  - "Branch Applications" (Branch Manager default)
  - "My Applications" (shows applications where user is steward)
- Filter button (opens filter sidebar)
- "New Application" button

**Filter Sidebar (Collapsible):**
- Student (search/select)
- Branch (multi-select)
- Destination Country
- Intake (season + year)
- University
- Course Level
- Application Status
- Priority
- Assigned Pod Member
- Created Date Range
- Submission Date Range
- Apply Filters / Clear

**Kanban Board:**

**Column Layout:**
- Horizontal scrollable columns (one per stage)
- Each column:
  - **Header:**
    - Stage name
    - Card count badge (e.g., "Under Review (12)")
    - Column color indicator (customizable)
    - "+" button (quick-add application to this stage)
    - "⋮" menu (collapse column, edit stage settings)
  - **Body:**
    - Scrollable list of application cards
    - Drag-and-drop enabled

**Application Card (in Kanban column):**

**Card Layout (Compact):**
- **Header Row:**
  - University logo (small, left)
  - University name (truncated if long)
  - Priority indicator (colored dot: red=urgent, yellow=high, blue=normal, gray=low)
  - "⋮" menu (View, Edit, Delete)
- **Student Info:**
  - Student avatar + name (clickable, opens student detail in modal or new tab)
  - Student code (small, gray text)
- **Course Info:**
  - Course name (truncated)
  - Intake badge: "Fall 2025"
- **Key Dates:**
  - Icon + "Submitted: 15 Jan" or "Due: 20 Feb" (depending on stage)
  - If deadline approaching (< 7 days): Text turns red
- **Status Indicators:**
  - Document completion: "8/10 docs" with mini progress bar
  - Task completion: "3/5 tasks" with checkmark icon
- **Stewardship Pod:**
  - Small stacked avatars (max 2 visible, +N if more)
- **Footer:**
  - Days in current stage: "5 days" (turns orange if > SLA limit)
  - Comments count: "3" (chat icon)
  - Attachment count: "12" (paperclip icon)

**Card Interaction:**
- Click anywhere on card: Opens application detail modal (quick view)
- Drag card: Smooth animation, drop into another column to change stage
- Hover: Card slightly elevates (shadow effect)

**Drag & Drop Behavior:**
- Grab card from one column
- Hover over target column (column highlights)
- Drop into column
- Confirmation modal (if required for stage):
  - "Move {Application} to {New Stage}?"
  - If moving to "Submitted": "Confirm submission date: [Date Picker]"
  - If moving to "Offer Accepted": "Record deposit payment? [Yes/No]"
  - Text area: "Reason / Notes" (optional)
  - Save button
- On save:
  - `application_stage` updated
  - Activity logged: "{User} moved application to {Stage}"
  - If stage change triggers workflow: Execute (e.g., send notification to student)
  - Card animates to new position

**Board Controls (Top Right):**
- Search applications (text input, searches student name, university, course)
- Group By dropdown: None (default) / Student / University / Intake / Priority
- Sort cards dropdown: Created Date / Submission Date / Priority / Student Name
- View density toggle: Compact (default) / Comfortable / Spacious

**Empty Column State:**
- If no cards in column: "No applications in this stage"
- Illustration or icon
- "Add Application" button

**Kanban Limits (Optional, Configurable):**
- WIP (Work In Progress) limits per column
- Example: "Under Review" max 20 applications
- If limit reached, column header shows warning: "20/20 FULL"
- Prevents drag-drop into full column (encourages processing backlog)

### 1.4 Application Detail View (Modal or Full Page)

**Trigger:** Click on application card, or navigate directly `/applications/{id}`

**Layout: Modal (Quick View) or Full Page (Detailed View)**

**Header:**
- University logo + name
- Course name
- Application code
- Stage badge (current stage, color-coded)
- Status badge (application status)
- Priority dropdown (change inline)
- Close/Back button

**Stewardship Pod (Below Header):**
- Label: "Application Team"
- Pod members with roles:
  - Primary Counselor
  - Application Manager (primary responsible for this application)
  - Document Officer
  - Observer
- "Edit Pod" button

**Tab Navigation:**

**Tab 1: Overview (Default)**

**Two-Column Layout:**

**Left Column:**

**Application Information Card:**
- University: {Name} (link to university detail)
- Course: {Full Course Name}
- Course Level: Master's
- Specialization: Data Science
- Intake: Fall 2025
- Application Type: Direct / Through Agent / Online Portal
- Application Fee: $100 (Paid ✓ on 12 Jan) or (Unpaid ✗)
- Application Reference #: UofT-2025-123456

**Important Dates Card:**
- Application Started: 10 Jan 2025
- Submission Deadline: 15 Mar 2025 (45 days remaining - color-coded)
- Submitted On: (if submitted)
- Decision Expected By: (if known)
- Decision Received On: (if decided)
- Offer Expiry: (if offer received)
- Course Start Date: Sept 2025

**Financial Details Card:**
- Tuition Fee: CAD $45,000/year
- Scholarship: Yes - Merit Scholarship CAD $10,000
- Net Fee: CAD $35,000/year
- Deposit Required: CAD $5,000 (Paid ✓ on 20 Feb)

**Outcome Card (if decision received):**
- Offer Type: Conditional
- Conditions: 
  - Submit final IELTS 6.5 overall by May 1
  - Submit final transcripts by June 1
- Offer Letter: [Download] [View]
- Acceptance Deadline: 1 Apr 2025
- Action buttons:
  - Accept Offer (if not yet accepted)
  - Reject Offer
  - Request Extension

**Right Column:**

**Progress Checklist Card:**
- Visual checklist of application stages
- Each stage: Checkmark (completed), Current (highlighted), Future (gray)
- Progress bar showing % complete

**Document Requirements:**
- List of required documents for this application
- Each item:
  - Document name (e.g., "Academic Transcripts")
  - Status: Not Uploaded / Pending Review / Approved / Rejected
  - Uploaded by: {User/Student}
  - Upload date
  - Actions: Upload, Approve, Reject, Request Revision
- "Upload Document" button

**Tasks for This Application:**
- List of tasks specific to this application
- Each task: Checkbox, Title, Assignee, Due date
- Quick add task (inline)

**Notes & Updates:**
- Internal notes section
- Rich text area for counselor to log updates
- Previous notes listed with timestamp and author
- "Add Note" button

**Tab 2: Timeline**
- All activities related to this application
- Similar to student timeline but filtered to this application
- Communication logs (emails to university, follow-ups)
- Status changes
- Document uploads
- Comments

**Tab 3: Documents**
- All documents associated with this application
- Organized by requirement category:
  - Academic Documents
  - Personal Documents
  - Financial Documents
  - Application Forms
  - Correspondence (offer letters, emails from university)
- Upload interface
- Document approval workflow (detailed in Section 2)

**Tab 4: Tasks & Checklist**
- Complete task list for this application
- Grouped by status: Pending / In Progress / Completed
- Can create task templates per university (e.g., "Toronto application checklist" auto-creates 15 tasks)

**Tab 5: Communication**
- Emails sent to university
- Emails from university (if forwarded/logged)
- Portal messages (if captured)
- Call logs to university admissions
- "Send Email to University" button (opens template)

**Tab 6: Financial**
- Application fee payment details
- Deposit payment details
- Tuition fee breakdown
- Scholarship details
- Invoices related to this application (if agency charges per application)

**Application Actions (Floating Action Bar or Top Right):**
- Change Stage (dropdown, changes Kanban column)
- Update Status (dropdown)
- Upload Document
- Create Task
- Send to Student (share application status via email/portal)
- Print Summary (PDF export of application details)
- Delete Application (confirmation required)

### 1.5 Creating a New Application

**Trigger:** From student detail page → Applications tab → "Add Application" button
Or from Kanban board → "New Application" button

**Application Creation Wizard (Multi-Step Form):**

**Step 1: Select Student**
- If coming from student page: Pre-selected, read-only
- If from Kanban: Search/select student (autocomplete dropdown)
- Shows student basic info (name, code, destination preference)

**Step 2: University & Course Selection**
- Country filter (defaults to student's destination country)
- Search university (autocomplete, searches name)
- Selected university shows: Logo, name, location, ranking
- Course dropdown (filtered by university)
  - Shows: Course name, level, duration, tuition fee
- Intake dropdown: Fall 2025, Spring 2026, etc.
- Or: "University not in system" checkbox → Opens quick-add university form (lightweight)

**Step 3: Application Details**
- Application Type: Direct / Through Agent / Online Portal
- Application Fee: Amount + Currency (pre-filled from university data, editable)
- Application Fee Paid: Yes/No toggle
  - If Yes: Payment date picker
- Priority: Normal (default) / Low / High / Urgent
- Submission Deadline: Date picker (if known)
- Application Portal Credentials:
  - Username (optional)
  - Password (optional, encrypted)
- Initial Stage: Dropdown (defaults to "Document Preparation")

**Step 4: Assign Team (Stewardship Pod)**
- Primary Application Manager: Search/select user (required)
- Additional Team Members: Multi-select
  - Suggested: Student's primary counselor, document officer
- Roles assigned to each (dropdown per member)

**Step 5: Review & Create**
- Summary of all entered data
- Checkbox: "Create document checklist from template" (if template exists for this university)
- Checkbox: "Create task checklist from template"
- Checkbox: "Notify team members"
- "Create Application" button

**On Creation:**
1. Application record created
2. Stewardship pod created
3. If templates enabled:
   - Document requirements created (from university template)
   - Tasks created (from application template)
4. Activity logged on student timeline: "Application created for {University} - {Course}"
5. Notifications sent to pod members
6. User redirected to application detail page
7. Success message: "Application created successfully!"

### 1.6 Application Templates & Checklists

**Purpose:** Standardize application process for each university/country.

**Template Management Page:** Settings → Universities → {University} → Application Templates

**Document Requirement Template:**
- List of documents universally required for this university
- Each item:
  - Document name
  - Category
  - Is Required (boolean)
  - Description / Instructions
  - Accepted formats (PDF, JPEG, etc.)
  - Max file size
- When application created for this university, these requirements auto-populate

**Task Checklist Template:**
- List of standard tasks for applications to this university
- Each task:
  - Task title
  - Description
  - Default assignee role (Application Manager, Counselor, etc.)
  - Estimated due date (relative: e.g., "7 days from application start")
  - Priority
- Example tasks for Canadian university:
  - "Complete online application form"
  - "Obtain official transcripts"
  - "Request LOR from professors"
  - "Write Statement of Purpose"
  - "Pay application fee"
  - "Submit application"
  - "Follow up after 2 weeks"
  - "Respond to offer within deadline"

**Country-Specific Templates:**
- Different countries have different document requirements
- USA: I-20 form, SEVIS fee, etc.
- UK: CAS letter, TB test, etc.
- Canada: Study permit documents, GIC, etc.
- Australia: Genuine Temporary Entrant statement, etc.
- Templates categorized by country, then by university

### 1.7 Bulk Application Operations

**From Application List/Kanban:**
- Select multiple applications (checkboxes on cards, or select all in stage)
- Bulk Actions toolbar appears:
  - Change Stage (move all to selected stage)
  - Assign to Team Member (add user to all selected applications' pods)
  - Set Priority
  - Send Update Email (to students of selected applications)
  - Export (CSV/Excel with application details)
  - Delete (confirmation with count)

**Use Case:** 
- All applications in "Decision Received" stage with "Offer Received" status
- Select all (12 applications)
- Bulk action: "Change Stage" → "Offer Accepted"
- System prompts for confirmation
- All 12 applications moved, activities logged

---

## 2. DOCUMENT MANAGEMENT SYSTEM

### 2.1 Document Architecture Overview

**Core Principle:** Centralized document repository with polymorphic associations, version control, approval workflows, and expiry tracking.

**Documents belong to:**
- Students (passport, transcripts, SOP, LOR, financial docs, etc.)
- Applications (application-specific documents)
- Employees (resume, certificates, contracts, NID, etc.)
- Agency (licenses, partnership agreements, policies)
- Projects (internal documents)

**documents** Table (Defined in, expanded here)

**Key Features:**
1. **Version Control:** New upload can replace old document, creating version chain
2. **Approval Workflow:** Documents go through states (Pending → Approved/Rejected)
3. **Expiry Tracking:** Passports, visas, certificates have expiry dates
4. **Access Control:** Visibility levels (Staff Only, Student Visible, Public)
5. **Categorization:** Organized by type and category

### 2.2 Document Categories & Types

**Predefined Categories:**

**For Students:**
1. **Personal Documents:**
   - Passport (Bio Page, Full Passport)
   - National ID
   - Birth Certificate
   - Photographs

2. **Academic Documents:**
   - SSC Certificate & Marksheet
   - HSC Certificate & Marksheet
   - Bachelor's Degree & Transcripts
   - Master's Degree & Transcripts
   - Provisional Certificates
   - Course Completion Certificates

3. **Test Scores:**
   - IELTS Scorecard
   - TOEFL Scorecard
   - PTE Scorecard
   - Duolingo Certificate
   - GRE Score
   - GMAT Score
   - SAT Score

4. **Financial Documents:**
   - Bank Statements (6 months)
   - Sponsorship Letter
   - Income Tax Returns
   - Property Valuation
   - Fixed Deposit Receipts
   - Loan Sanction Letter
   - Scholarship Award Letter

5. **Application Documents:**
   - Statement of Purpose (SOP)
   - Letter of Recommendation (LOR)
   - Resume/CV
   - Portfolio (for creative fields)
   - Research Proposal (for PhD)
   - Work Experience Letters

6. **Visa Documents:**
   - Visa Application Form
   - Medical Certificate
   - Police Clearance Certificate
   - TB Test Results
   - Biometric Appointment Letter
   - Visa Decision Letter
   - Student Visa (stamped)

7. **Offer & Enrollment:**
   - University Offer Letter (Conditional/Unconditional)
   - Acceptance Letter
   - CAS/I-20/CoE (country-specific enrollment docs)
   - Tuition Fee Receipt
   - Accommodation Confirmation

8. **Service Documents:**
   - Service Agreement (contract with agency)
   - Payment Receipts
   - Refund Request Forms

**For Employees:**
- Resume/CV
- Educational Certificates
- National ID Copy
- Passport Copy
- Offer Letter
- Employment Contract
- Appointment Letter
- Increment Letters
- Warning Letters
- Resignation Letter
- Clearance Certificate
- Training Certificates

**For Agency:**
- Business License
- Trade License
- Tax Registration
- Partnership Agreements with Universities
- Legal Documents
- Policy Documents
- Insurance Certificates

**document_types** Table (Template)
- Predefines all document categories with metadata
- Agency can add custom document types
- Each type has:
  - Category
  - Required fields (description, format restrictions)
  - Whether expiry date is applicable
  - Default visibility
  - Approval required (boolean)

### 2.3 Document Upload Interface

**Upload Locations:**

**A. From Student Detail Page:**
- Navigate to Documents tab
- "Upload Document" button
- Upload modal opens

**B. From Document Request:**
- Student receives notification: "Counselor requested: Updated Passport Copy"
- Student logs into portal, sees pending requests
- Clicks "Upload" next to request
- Upload interface opens (simplified for student)

**C. Bulk Upload (Staff Only):**
- Upload multiple files at once
- Assign each to category after upload
- Use case: Student brings USB with all documents

**Upload Modal (Staff):**

**Step 1: Select Files**
- Drag-and-drop zone: "Drag files here or click to browse"
- Multi-file selection supported
- Shows preview list of selected files
- Each file shows: Filename, size, type icon
- Can remove files before upload

**Step 2: Categorize & Tag**
- For each file (or apply to all):
  - Document Type: Dropdown (searchable, categorized)
  - Document Category: Auto-filled based on type, editable
  - Version: "New Document" (default) or "New Version of..." (dropdown of existing docs)
  - Description: Text input (optional)
  - Tags: Add searchable tags (e.g., "original", "certified", "translated")
  - Expiry Date: Date picker (if applicable to doc type)
  - Visibility: Dropdown (Staff Only, Student Visible, Alumni Visible)
  - Requires Approval: Checkbox (checked by default for student-facing docs)

**Step 3: Upload & Process**
- Progress bar for each file
- On upload complete:
  - File stored in structured directory: `/storage/documents/{agency_id}/students/{student_id}/{document_type}/{filename}`
  - Database record created
  - If "Requires Approval": Status = Pending Review
  - Else: Status = Approved (auto-approved, e.g., internal staff uploads)
  - Activity logged: "{User} uploaded document: {Document Name}"
  - If approval required: Notification sent to pod members with "Approve Documents" permission

**Student Upload Modal (Simplified):**
- Student logs into portal
- Navigates to "My Documents"
- Sees list of required documents (from checklists)
- Each requirement shows:
  - Document name
  - Status: Not Uploaded / Uploaded (Pending) / Approved / Rejected
  - "Upload" or "Re-upload" button
- Upload interface:
  - Drag-and-drop or browse
  - Document type pre-selected (from requirement)
  - Description optional
  - Submit button
- On upload:
  - File uploaded
  - Status: Pending Review (automatically)
  - Student sees: "Document uploaded successfully! Our team will review shortly."
  - Notification to counselor pod: "Student uploaded: {Document Name}"

### 2.4 Document Approval Workflow

**Workflow States:**
1. **Pending Review:** Newly uploaded, awaiting staff review
2. **Approved:** Document verified and accepted
3. **Rejected:** Document has issues, needs replacement
4. **Expired:** Document past expiry date (auto-flagged)
5. **Archived:** Old version replaced by new version

**Approval Process (Staff):**

**Document Review Queue:**
- Dashboard widget: "Documents Pending Approval" (count badge)
- Click to open queue page: `/documents/pending`
- List view:
  - Student name + code
  - Document type
  - Uploaded by (Student or Staff member)
  - Upload date
  - File preview (thumbnail if image/PDF)
  - Actions: Approve, Reject, View Full

**Approve Action:**
- Staff clicks "Approve"
- Quick confirmation: "Approve {Document}?" or Modal with options:
  - Approval notes (optional): "Verified against original"
  - Set expiry date (if not already set and applicable)
  - Notify student (checkbox, default checked)
- On approve:
  - Status = Approved
  - `status_changed_by = user_id`, `status_changed_at = now`
  - Activity logged: "{User} approved document: {Document Name}"
  - If notify student: Email sent "Your {Document Name} has been approved ✓"
  - Document removed from pending queue

**Reject Action:**
- Staff clicks "Reject"
- Rejection modal (required fields):
  - Rejection reason: Dropdown (Poor Quality, Incorrect Document, Expired, Incomplete, Other)
  - Detailed explanation: Text area (required) - explain to student what's wrong
  - Request replacement: Checkbox (default checked) - prompts student to re-upload
  - Notify student: Checkbox (default checked)
- On reject:
  - Status = Rejected
  - Rejection details stored
  - Activity logged
  - If notify student: Email sent with rejection reason and instructions
  - If request replacement: Document request created, student sees in portal "Action Required: Re-upload {Document}"

**Bulk Approval:**
- From pending queue, select multiple documents (checkboxes)
- "Approve Selected" button
- Confirmation: "Approve {X} documents?"
- All approved in one action
- Use case: Student submitted 10 documents, all are good quality, approve all quickly

**Auto-Approval Rules (Optional, Configurable):**
- Settings → Document Management → Auto-Approval
- Rules:
  - If uploaded by staff with "Trusted Uploader" role → Auto-approve
  - If document type is "Internal Only" → Auto-approve
  - If re-uploaded after rejection by same student within 24h → Auto-pend (no auto-approve, ensure review)

### 2.5 Document Versioning

**Scenario:** Student uploads Passport copy (version 1). Later, passport renewed, student uploads new passport.

**Version Chain:**
- Original document: ID=100, version=1, status=Approved
- Student uploads new passport:
  - Upload modal: "Is this a new version of an existing document?"
  - Dropdown shows: "Passport Bio Page (Current)"
  - Student selects, uploads
- New document created: ID=101, version=2, `replaces_document_id=100`
- Original document (ID=100): Status changed to "Archived" (or "Superseded")
- New document (ID=101): Status = Pending Review
- Version chain preserved: ID=101 → replaces → ID=100

**Document History View:**
- On document detail page: "Version History" section
- Shows all versions in chronological order
- Each version: Version #, Upload date, Uploaded by, Status, Download link
- Current version highlighted

**Reverting to Previous Version:**
- Staff can mark an old version as current (if new version incorrect)
- Click "Restore This Version"
- Confirmation modal
- On confirm: Old version status = Approved, new version status = Archived

### 2.6 Document Expiry Tracking

**Applicable Documents:**
- Passport (expiry date)
- Visa (expiry date)
- Police Clearance (valid for 6 months typically)
- Medical Certificate (valid for 6 months)
- English Test Scores (valid for 2 years typically)
- Insurance Policies (annual)

**Expiry Date Handling:**
- When uploading/editing document with expiry applicable type:
  - Expiry Date field required
  - System calculates days until expiry
- Document list shows expiry status:
  - Expired: Red badge, "Expired 15 days ago"
  - Expiring Soon (<30 days): Yellow badge, "Expires in 12 days"
  - Valid: Green badge, "Valid until Dec 2026"

**Expiry Alerts:**
- Daily cron job checks for documents expiring soon
- Notifications triggered:
  - 60 days before expiry: First warning to student + counselor
  - 30 days before: Second warning
  - 7 days before: Urgent warning
  - On expiry day: Document status auto-changed to "Expired"
  - Post-expiry: Daily reminders until renewed

**Dashboard Widget:**
- "Expiring Documents" widget (for counselors)
- Lists all stewarded students' documents expiring in next 30 days
- Grouped by urgency
- Click to view document, request renewal

### 2.7 Document Templates

**Purpose:** Provide students with templates for documents they need to create (SOP, LOR, CV, etc.)

**Template Library:**
- Navigate to: Settings → Document Management → Templates
- List of template categories:
  - Statement of Purpose (SOP) - by country/course
  - Letter of Recommendation (LOR) - format templates
  - Resume/CV - various formats
  - Cover Letters
  - Sponsorship Letters
  - Study Plans

**Template Management:**
- Upload template files (Word, PDF, Google Docs link)
- Each template:
  - Name: "SOP Template - UK Master's"
  - Category: SOP
  - Applicable to: Country, Course Level
  - File: .docx download
  - Instructions: Rich text with guidance
  - Sample/Example: Link to example document
  - Is Active: Boolean

**Student Access to Templates:**
- Student portal → Resources → Document Templates
- Filtered by student's destination country and course level
- Student downloads template, fills, uploads as final document

**Staff Access:**
- From document upload, link: "Need a template? Browse library"
- Download template, share with student

### 2.8 Document Requests (Staff → Student)

**Use Case:** Counselor needs updated bank statement from student.

**Request Process:**
1. From student detail page → Documents tab → "Request Document" button
2. Modal:
   - Document Type: Dropdown (or free text if custom)
   - Description/Instructions: Rich text (e.g., "Please provide updated bank statements for last 6 months showing minimum balance of 30 lakh BDT")
   - Due Date: Date picker (optional)
   - Priority: Normal / Urgent
   - Notify Student: Checkbox (checked)
   - Send via: Email, SMS, Both (defaults to email)
3. Click "Send Request"

**On Request:**
- Document request record created
- Status: Pending
- Activity logged: "{User} requested document from student: {Document Type}"
- Student notified:
  - Email: "Action Required: Upload {Document Type}"
  - In-app notification (if logged into portal)
  - SMS (if "Send via SMS" checked): "Hi {Name}, please upload {Document} to your portal by {Date}. Login: {Portal Link}"

**Student View:**
- Student logs into portal
- Dashboard shows: "Pending Requests (2)" badge
- Navigate to "Requested Documents" page
- List of pending requests:
  - Document type
  - Requested by (counselor name)
  - Request date
  - Due date (highlighted if overdue)
  - Instructions (expandable)
  - "Upload" button
- Student clicks upload, same upload flow as before
- On upload: Request status = Fulfilled, Document status = Pending Review

**Staff Tracking:**
- Document requests widget on dashboard
- Shows: Open requests per student
- Overdue requests highlighted
- Can send reminder: Click "Remind Student"
- On reminder: Notification sent again

### 2.9 Document Sharing & Downloads

**Internal Sharing (Staff to Staff):**
- From document detail, "Share" button
- Modal: Select users or send link
- Generate temporary signed URL (expires in 24h)
- Send via email or copy link

**External Sharing (to University, Embassy):**
- Select documents to share
- "Generate Share Package" button
- Options:
  - Download as ZIP file
  - Generate secure link (password-protected, expiry date)
  - Email directly to recipient
- Package includes:
  - All selected documents
  - Optional: Cover letter (generated from template)
  - Optional: Document checklist (PDF showing all included docs)

**Student Downloads:**
- Students can download their own approved documents anytime from portal
- Download log maintained (who downloaded what, when) for audit

**Bulk Download:**
- From student documents tab, select multiple docs
- "Download Selected" → Downloads as ZIP with organized folder structure

### 2.10 Document Search & Filtering

**Global Document Search:**
- Search bar in main navigation
- Search by:
  - Student name
  - Document type
  - Document content (OCR text extraction for scanned docs - optional advanced feature)
  - Upload date range
  - Status
- Results show: Document name, Student, Type, Upload date, Status, Quick preview

**Advanced Filters (Document List Page):**
- Filter sidebar:
  - Document Type (multi-select)
  - Category
  - Status (Pending, Approved, Rejected, Expired)
  - Uploaded by (User or Student)
  - Upload date range
  - Expiry date range
  - Student (search/select)
  - Requires approval (Yes/No)
  - Has expiry date (Yes/No)
- Apply filters
- Save filter as "Saved View" (e.g., "Expired Passports", "Pending Approvals")

---

## 3. TASK & PROJECT MANAGEMENT

### 3.1 Task Entity Structure

**tasks** Table (Defined, expanded)

**Core Fields:**
- `id`, `agency_id`, `branch_id`
- `title` (required, max 255 chars)
- `description` (rich text, optional but recommended)

**Association (Polymorphic):**
- `taskable_type`, `taskable_id` (can be associated with Student, Application, Lead, Project, or standalone)
- Example: Task "Collect Transcripts" → taskable = Student ID 123
- Example: Task "Follow up with university" → taskable = Application ID 456
- Example: Task "Update website content" → taskable = Project ID 789
- Standalone task: taskable = NULL (general task not tied to entity)

**Task Properties:**
- `task_status` (To Do, In Progress, On Hold, Blocked, Completed, Cancelled)
- `priority` (Low, Normal, High, Urgent) - color-coded
- `task_type` (General, Document Collection, Follow-up, Application Submission, Meeting, Internal, etc.) - categorization

**Dates & Time:**
- `start_date` (optional - when task work should begin)
- `due_date` (required or optional based on settings)
- `due_time` (optional - specific time if deadline is time-sensitive)
- `estimated_hours` (optional - for workload planning)
- `actual_hours` (optional - logged time spent)
- `completed_at`, `completed_by_user_id`

**Reminders:**
- `reminder_enabled` (boolean)
- `reminder_before_hours` (number - send reminder X hours before due)
- `reminder_sent_at` (track if reminder already sent)

**Dependencies:**
- `depends_on_task_id` (nullable FK - this task can't start until dependency completed)
- Use case: "Submit Application" depends on "Upload All Documents"

**Recurring Tasks:**
- `is_recurring` (boolean)
- `recurrence_pattern` (JSON - daily, weekly, monthly, yearly with specific rules)
- `recurrence_end_date` (when to stop creating recurring instances)
- `parent_recurring_task_id` (links instances to original recurring task)

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`
- `project_id` (nullable FK - if task belongs to a project)

**Stewardship:**
- Task assignees managed via `stewardships` table
- Multiple users can be assigned to a task
- Roles: Assignee (responsible), Reviewer (approves completion), Observer (just notified)

### 3.2 Task List Views

**Page:** `/tasks`

**View Options:**

**A. List View (Default)**

**Layout:**
- Header:
  - Title: "Tasks" with count badge
  - "Create Task" button
  - View toggles: My Tasks / Team Tasks / All Tasks
  - Filter button

**Filter Sidebar:**
- Status (multi-select: To Do, In Progress, Completed, etc.)
- Priority
- Due Date: Today, This Week, This Month, Overdue, No Due Date, Custom Range
- Assigned to Me / Assigned to My Team / Unassigned
- Associated with: Student, Application, Lead, Project, None (standalone)
- Task Type
- Branch (Agency Owner/Branch Manager)
- Created by
- Apply / Clear

**Task List Table:**

| Column | Content | Sortable |
|--------|---------|----------|
| (Checkbox) | Multi-select | - |
| Priority | Colored dot (red, yellow, blue, gray) | Yes |
| Title | Task title (clickable) | Yes |
| Status | Badge/Dropdown (inline editable) | Yes |
| Associated | Icon + Name (Student/App/Lead/Project), clickable | - |
| Assigned To | Stacked avatars (pod members) | - |
| Due Date | "Tomorrow", "In 3 days", "Overdue 2 days" (color-coded) | Yes |
| Progress | For tasks with subtasks: "3/5 completed" | - |
| Actions | Checkbox (mark complete), View, Edit, Delete | - |

**Row Colors/Styling:**
- Overdue tasks: Light red background
- Due today: Light yellow background
- Completed tasks: Strikethrough text, grayed out (collapsible section or filtered out)

**Quick Complete:**
- Click checkbox in row
- Task marked complete instantly (no modal)
- Row animates out or moves to completed section
- Activity logged
- Notification sent to task creator and observers

**B. Kanban View (Group by Status)**

- Columns: To Do | In Progress | On Hold | Blocked | Completed
- Task cards similar to application cards
- Drag-drop to change status
- Same filtering applies

**C. Calendar View**

- Tasks displayed on calendar by due date
- Color-coded by priority or status
- Click date to see all tasks due that day
- Click task to open detail modal

**D. Grouped View**

- Group by: Associated Entity, Assigned User, Priority, Project
- Accordion sections
- Example: Group by Student → Shows students with tasks, expandable to see task list

### 3.3 Task Detail View (Modal or Page)

**Header:**
- Task title (editable inline)
- Status dropdown (change inline)
- Priority dropdown
- Completion checkbox (large, prominent if status = To Do)

**Main Content Area:**

**Details Section:**
- Description: Rich text display, click to edit
- Associated with: Link to Student/Application/Lead (clickable, opens in new tab)
- Project: (if part of project, link to project)
- Task Type: Badge
- Due Date: Date + Time
  - Visual indicator: "Due in 2 days" or "Overdue by 3 days" (color-coded)
  - Edit button (opens date/time picker)
- Start Date: (if set)
- Estimated Time: "4 hours"
- Actual Time: "5.5 hours" (if tracked)

**Assignees Section:**
- Label: "Assigned to"
- List of stewards with roles
- Add/remove assignees (opens stewardship modal)
- Each assignee:
  - Avatar + Name + Role
  - If completed: Shows who marked it complete and when

**Dependencies Section (if configured):**
- "Depends on:" Link to dependency task(s)
  - Shows status: If dependency not complete, show "Waiting for: {Task Title}"
  - If dependency complete: ✓ Dependency met
- "Blocks:" Link to tasks that depend on this one

**Subtasks Section (Optional):**
- List of subtasks (child tasks)
- Each: Checkbox, Title, Assignee, Due date
- Add subtask (inline quick-add)
- Subtasks contribute to parent task progress
- Parent task auto-completes when all subtasks done (optional setting)

**Attachments:**
- Files attached to this task
- Upload button
- List with preview, download

**Comments:**
- Timeline of comments on this task
- Comment composer (similar to student timeline)
- @mention assignees

**Activity Log:**
- All changes to this task
- Collapsed by default, expandable

**Actions (Footer or Sidebar):**
- Mark Complete (if not completed)
- Mark Incomplete (if completed, reopen)
- Edit Task (opens edit form or inline editing)
- Duplicate Task
- Convert to Recurring Task
- Delete Task

### 3.4 Creating a Task

**Quick Add (Inline from lists):**
- Text input: "Add a task..."
- Type title, press Enter
- Task created with minimal details (defaults: status=To Do, no due date, assigned to creator)
- Can be edited later

**Full Task Creation Form:**

**Modal/Page:**

**Basic Information:**
- Title (required)
- Description (rich text)
- Task Type (dropdown)
- Priority (dropdown, default Normal)

**Association:**
- Associate with: Dropdown (Student, Application, Lead, Project, None)
- If Student selected: Search/select student
- If Application: Search/select application
- If Project: Select from project list
- None: Standalone task

**Assignment:**
- Assign to: Multi-select users
- Role for each: Assignee, Reviewer, Observer
- Or "Assign to me" checkbox (quick self-assign)

**Scheduling:**
- Start Date (optional)
- Due Date (required by default, can be made optional in settings)
- Due Time (optional)
- Estimated Hours (optional)

**Reminders:**
- Send reminder: Checkbox
- Before: Dropdown (1 hour, 1 day, 3 days, 1 week before due date)

**Advanced (Collapsible):**
- Depends on task: Search/select another task
- Recurring: Setup recurrence pattern
- Tags: Add custom tags for search/filter

**Actions:**
- Save & Add Another
- Save & Close
- Cancel

**On Save:**
- Task created
- Stewardships created for assignees
- Notifications sent to assignees
- If associated with entity: Activity logged on entity timeline
- Creator sees success message

### 3.5 Task Templates & Checklists

**Purpose:** Standardize recurring workflows.

**Example Use Case:** Every new student needs same 15 onboarding tasks.

**Template Creation:**

**Page:** Settings → Task Management → Templates

**Create Template:**
- Template Name: "Student Onboarding Checklist"
- Description
- Applicable to: Student (entity type)
- Tasks in template (list):
  - Each task: Title, Description, Task Type, Priority, Estimated Duration
  - Relative due date: "3 days from trigger", "1 week from trigger"
  - Default assignee role: "Primary Counselor", "Application Manager", etc.
  - Dependencies: Task 2 depends on Task 1, etc.

**Applying Template:**

**Automatic (via Workflow):**
- Workflow: "When Student created → Apply 'Student Onboarding Checklist' template"
- System creates all tasks from template
- Due dates calculated relative to trigger date (student creation date)
- Assignees mapped from student's stewardship pod

**Manual:**
- From student detail, Tasks tab
- "Apply Template" button
- Select template from dropdown
- Preview tasks to be created
- Adjust dates/assignees if needed
- Confirm
- Tasks created

**Pre-built Templates (Seeded):**
- Student Onboarding
- Document Collection (generic)
- USA Application Process
- UK Application Process
- Canada Application Process
- Visa Application Process
- Pre-Departure Preparation
- Employee Onboarding (HR)
- Monthly Financial Close (Finance)

### 3.6 Task Notifications & Reminders

**Notification Triggers:**

1. **Task Assigned:**
   - Recipient: Assignees
   - Message: "You've been assigned a task: {Title} due {Date}"
   - Channels: In-app, Email (optional SMS for urgent)

2. **Task Due Soon:**
   - Recipient: Assignees
   - Message: "Reminder: Task '{Title}' due in {X hours/days}"
   - Timing: Based on reminder settings (default 24h before)
   - Channels: In-app, Email

3. **Task Overdue:**
   - Recipient: Assignees + Task Creator + (if configured) Reporting Manager
   - Message: "Task '{Title}' is overdue by {X days}"
   - Timing: Daily reminder while overdue
   - Escalation: After 3 days overdue, notify assignee's manager

4. **Task Completed:**
   - Recipient: Task creator, observers, associated entity stewards
   - Message: "{User} completed task: {Title}"
   - Channels: In-app notification

5. **Task Commented:**
   - Recipient: Assignees, creator, @mentioned users
   - Message: "{User} commented on task: {Title}"
   - Channels: In-app, Email (for @mentions)

6. **Dependency Met:**
   - Recipient: Assignees of dependent task
   - Message: "Dependency completed! You can now start: {Task Title}"
   - Channels: In-app

**Reminder Settings (User Preferences):**
- Users can customize in Profile → Preferences:
  - Task reminder timing (1 day, 3 days, 1 week before)
  - Notification channels (In-app, Email, SMS)
  - Daily digest: Summary of tasks due today/this week (email at 9 AM)

### 3.7 Task Analytics & Reporting

**Dashboard Widgets:**

**For Individual Users:**
- "My Tasks Summary"
  - Count: Overdue (red), Due Today (yellow), This Week (blue), Total Active
  - Quick links to filtered views
- "Task Completion Rate"
  - Chart: Completed vs. Created over time (last 30 days)
  - Percentage on-time completion

**For Managers:**
- "Team Task Overview"
  - Each team member: Active tasks, Overdue tasks, Completion rate
  - Click to see detail
- "Overdue Tasks Alert"
  - List of all overdue tasks in team
  - Filterable by assignee

**Reports Page:**

**Task Reports:**
1. **Task Completion Report:**
   - Date range selector
   - Filters: User, Status, Priority, Task Type
   - Metrics: Total completed, Avg completion time, On-time rate, Overdue rate
   - Chart: Completion trend over time
   - Export to Excel

2. **User Productivity Report:**
   - Select users (or all)
   - Date range
   - Shows per user: Tasks assigned, Completed, In Progress, Overdue, Avg completion time
   - Leaderboard view (gamification)

3. **Task Type Analysis:**
   - Breakdown by task type
   - Shows: Count, Avg duration, Most common assignees
   - Helps identify bottlenecks (e.g., "Document Collection tasks take longest")

4. **Overdue Task Report:**
   - All currently overdue tasks
   - Grouped by: Assignee, Associated entity, Branch
   - Action plan: Bulk reassign, extend deadlines, escalate

---

## 4. PROJECT MANAGEMENT

### 4.1 Project Entity

**Purpose:** Group related tasks, documents, and activities into a project. Used for internal initiatives, campaigns, complex student cases, or structured workflows.

**projects** Table

**Core Fields:**
- `id`, `agency_id`, `branch_id`
- `project_code` (auto-generated: `PRJ-{YEAR}-{SEQ}`, e.g., PRJ-2025-001)
- `project_name` (required)
- `description` (rich text)

**Project Classification:**
- `project_type` (Student Project, Internal Project, Marketing Campaign, HR Initiative, Office Setup, etc.)
- `project_category` (custom categories, configurable)

**Association:**
- `projectable_type`, `projectable_id` (polymorphic - can be linked to Student, or standalone)
- Example: "Document Collection Project for Student X" → projectable = Student
- Example: "Q1 Marketing Campaign" → projectable = NULL (standalone)

**Status & Progress:**
- `project_status` (Planning, Active, On Hold, Completed, Cancelled)
- `progress_percentage` (0-100, can be manual or auto-calculated from tasks)

**Dates:**
- `start_date`, `end_date` (planned)
- `actual_start_date`, `actual_end_date`
- `expected_completion_date` (updated estimate)

**Stewardship:**
- Projects have stewardship pods
- Roles: Project Lead, Team Member, Stakeholder, Observer

**Budget (Optional):**
- `budget_amount`, `budget_currency`
- `actual_cost` (tracked if project incurs expenses)

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

### 4.2 Project Views

**Project List Page:** `/projects`

**View Modes:**
- List view (table)
- Card view (grid of project cards)
- Kanban view (grouped by status)

**Filters:**
- Project Type, Status, Branch
- Project Lead (user)
- Date Range (start date, end date)
- Associated Entity (Student, None)

**Project Card (in list/grid):**
- Project name
- Project code
- Status badge
- Progress bar (percentage)
- Start - End dates
- Team (stacked avatars of pod)
- Task summary: "12/20 tasks completed"
- Quick actions: View, Edit, Archive

### 4.3 Project Detail Page

**Page:** `/projects/{id}`

**Layout: Tabbed Interface**

**Header:**
- Project name (editable inline)
- Project code (read-only)
- Status dropdown (change inline)
- Progress: Circular progress indicator (percentage)
- Stewardship pod display
- Primary action: "Add Task" button

**Tab 1: Overview**

**Left Column:**

**Project Information:**
- Description
- Project Type, Category
- Status
- Start Date - End Date
- Actual dates (if started/completed)
- Associated with: (link to student/entity if applicable)
- Created by, Created date

**Progress Summary:**
- Tasks: X/Y completed (progress bar)
- Documents: Z uploaded
- Milestones: (if defined)
- Budget: Spent/Total (if budget tracking enabled)

**Project Team (Stewardship Pod):**
- Project Lead (larger avatar)
- Team Members (list)
- "Edit Team" button

**Right Column:**

**Quick Stats:**
- Days until deadline: (color-coded)
- Overdue tasks: (count, red if > 0)
- Pending approvals: (if project has approval gates)

**Recent Activity:**
- Last 10 activities related to project
- Tasks completed, documents uploaded, comments posted

**Tab 2: Tasks**

- Embedded task list (filtered to this project)
- All task management features available
- "Add Task" button (auto-associates with project)
- Task grouping: By status, By assignee, By due date
- Gantt chart view (optional, for timeline visualization)

**Tab 3: Documents**

- All documents associated with project
- Upload interface
- Document categories specific to project type
- Approval workflows (if applicable)

**Tab 4: Timeline**

- Unified activity stream for project
- All tasks, documents, comments, status changes
- Comment composer for team collaboration

**Tab 5: Team**

- Detailed view of project pod
- Each member: Role, Tasks assigned, Tasks completed, Contribution percentage
- Add/remove team members
- Change roles

**Tab 6: Settings (Project Lead only)**

- Edit project details
- Change status
- Set milestones
- Configure approval gates
- Budget settings
- Archive project
- Delete project (confirmation)

### 4.4 Project Templates

**Pre-built Project Templates:**

1. **Student Document Collection:**
   - Creates project with tasks for collecting all required documents
   - Tasks mapped to document types
   - Assignees: Primary Counselor, Document Officer
   - Timeline: 14-day completion target

2. **Marketing Campaign:**
   - Tasks: Planning, Content Creation, Design, Approval, Publishing, Analytics
   - Assignees: Marketing Manager, Designers, Copywriters
   - Milestones: Draft ready, Approved, Launched

3. **Branch Opening:**
   - Tasks: Location scouting, Lease agreement, Interior setup, Hiring, IT setup, Launch event
   - Assignees: Agency Owner, HR, IT, Branch Manager
   - Timeline: 3-month project

4. **Employee Onboarding:**
   - Tasks: HR checklist (from Task templates)
   - Project tracks overall onboarding progress
   - Assignees: HR Manager, Reporting Manager, IT

**Applying Project Template:**
- Click "New Project" → "From Template"
- Select template
- Customize: Name, Dates, Team
- System creates project + all tasks
- Adjustable before finalizing

### 4.5 Project Milestones (Optional Enhancement)

**milestones** Table
- `id`, `project_id`, `milestone_name`, `description`
- `target_date`, `completion_date`, `is_completed`
- `created_at`, `updated_at`

**Usage:**
- Define key milestones for project
- Example: "All documents collected", "University applied", "Offer received"
- Visual milestone timeline on project page
- Milestone completion triggers notifications, workflows

---

## 5. INTEGRATION: TASKS, DOCUMENTS, APPLICATIONS

### 5.1 Unified Workflow Examples

**Scenario 1: Student Onboarding**

**Trigger:** Visitor converted to Student

**Workflow Actions:**
1. Create Project: "Onboarding - {Student Name}"
2. Apply task template: "Student Onboarding Checklist"
3. Create document requests: Passport, Transcripts, Test Scores
4. Assign stewardship pod: Primary Counselor, Application Manager, Document Officer
5. Send welcome email to student with portal access
6. Create first invoice for onboarding fee

**Result:** Structured 14-day onboarding process, all tasks tracked, documents requested, team notified.

**Scenario 2: University Application**

**Trigger:** New Application created for Student

**Workflow Actions:**
1. Create Project: "Application - {University Name} - {Student Name}"
2. Apply task template: "{Country} Application Checklist" (e.g., "UK Application Checklist")
3. Create document checklist from university requirements
4. Assign Application Manager as Project Lead
5. Set project deadline: Application submission deadline
6. Notify student: "Your application to {University} has begun!"

**Result:** Organized application process, clear responsibilities, deadline tracking.

**Scenario 3: Document Approval Cascades**

**Trigger:** All required documents for an application approved

**Workflow Actions:**
1. Auto-complete task: "Collect all documents"
2. Create task: "Review application form"
3. Notify Application Manager: "All documents approved, ready to submit"
4. Change application stage: "Ready to Submit"

**Result:** Seamless progression through application stages based on document status.

---

## 6. TASK & DOCUMENT PERMISSIONS

### 6.1 Task Permissions

**Permission Matrix:**

| Action | Own Task | Pod Task | Branch Task | All Tasks |
|--------|----------|----------|-------------|-----------|
| View | ✓ | ✓ | Manager | Owner/Super Admin |
| Create | ✓ | ✓ | ✓ | ✓ |
| Edit | ✓ | ✓ | Manager | Owner/Super Admin |
| Delete | ✓ | Creator/Manager | Manager | Owner/Super Admin |
| Complete | Assignee | Assignee | Manager | Owner/Super Admin |
| Assign to others | ✓ | ✓ | ✓ | ✓ |

**Business Rules:**
- Users can always view/edit tasks assigned to them
- Users can view tasks for entities they steward (student's tasks visible to student's counselor)
- Branch Managers see all tasks in their branch
- Agency Owners see all tasks across agency

### 6.2 Document Permissions

**Permission Matrix:**

| Action | Upload | View | Approve | Reject | Delete |
|--------|--------|------|---------|--------|--------|
| Student (own docs) | ✓ | ✓ | ✗ | ✗ | Request only |
| Counselor (stewarded student) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Document Officer | ✓ | ✓ | ✓ | ✓ | ✓ |
| Branch Manager | ✓ | ✓ (branch) | ✓ | ✓ | ✓ |
| Agency Owner | ✓ | ✓ (all) | ✓ | ✓ | ✓ |

**Visibility Rules:**
- Documents marked "Staff Only": Students cannot see
- Documents marked "Student Visible": Students see in portal
- Documents marked "Alumni Visible": Alumni see in portal
- Sensitive documents (contracts, financial): Restricted to specific roles

## Financial Management - Part A (Core Financial Structure, Invoicing & Payments)

---

## 1. FINANCIAL MANAGEMENT OVERVIEW

### 1.1 Financial Philosophy for Student Visa Consultancy

**Unique Financial Characteristics:**

1. **Service-Based Revenue:** No inventory, pure service fees
2. **Installment-Heavy:** Students rarely pay full fees upfront (2-3 installments common)
3. **Multi-Currency Reality:** 
   - Service fees in BDT (Bangladeshi Taka)
   - University fees in foreign currency (USD, GBP, CAD, AUD, EUR)
   - Commission from universities in foreign currency
4. **Commission-Based Income:** Secondary revenue from university partnerships
5. **Pod-Based Earnings:** Revenue attribution to teams, not individuals
6. **Cash-Heavy Operations:** Bangladesh still heavily cash-based, mobile money (bKash/Nagad) prevalent
7. **Payment Fragmentation:** Students pay via multiple methods (partial cash, partial bKash, partial bank transfer)
8. **Refund Complexity:** Visa rejections trigger partial refunds with complex calculation

### 1.2 Financial Module Scope

**What the Finance Module Manages:**

✅ **Revenue Side:**
- Student service fee invoicing and collection
- Installment plans and payment schedules
- Commission tracking from university partnerships
- Revenue recognition (when to book income)

✅ **Expense Side:**
- Operational expenses (rent, utilities, salaries, marketing)
- Staff salaries and commissions
- Vendor payments
- Petty cash disbursements

✅ **Reconciliation:**
- Bank account reconciliation
- Cash register reconciliation
- Payment gateway settlement matching

✅ **Reporting:**
- P&L statements (branch-wise, agency-wide)
- Cash flow statements
- Revenue reports (by service, by country, by counselor)
- Commission reports (pending, paid)
- Tax/VAT reports

**What It Doesn't Do (Integration Required):**
- Full double-entry bookkeeping (can export to Tally/QuickBooks)
- Payroll tax calculations (Bangladesh labor law is complex, integrate with payroll service)
- Government tax filing (generates reports, doesn't file)

---

## 2. CHART OF ACCOUNTS & FINANCIAL STRUCTURE

### 2.1 Account Categories

**accounts** Table (Chart of Accounts)

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - null means agency-wide account)
- `account_code` (unique, e.g., "1000", "4100") - Allows custom numbering
- `account_name` (e.g., "Service Revenue - Study Abroad")
- `account_type` (Asset, Liability, Equity, Revenue, Expense)
- `account_category` (sub-type for granular classification)
- `parent_account_id` (nullable FK - for hierarchical chart, e.g., sub-accounts under main account)
- `currency` (default BDT, can be USD, GBP, etc. for foreign currency accounts)
- `is_active`, `is_system_account` (system accounts can't be deleted)
- `opening_balance`, `current_balance` (calculated field, updated with transactions)
- `description`, `created_at`, `updated_at`

**Predefined Account Structure (Seeded for Bangladeshi Consultancy):**

**ASSETS (1000-1999)**
- 1000: Cash on Hand (BDT)
- 1010: Petty Cash
- 1100: Bank Account - {Bank Name} BDT
- 1110: Bank Account - {Bank Name} USD
- 1200: bKash Business Account
- 1210: Nagad Business Account
- 1220: Rocket Business Account
- 1300: Accounts Receivable (Student Payments Due)
- 1400: Security Deposits (Office rent deposits)
- 1500: Fixed Assets (Furniture, Equipment)

**LIABILITIES (2000-2999)**
- 2000: Accounts Payable (Vendor dues)
- 2100: Salaries Payable
- 2200: Commission Payable (to staff)
- 2300: Tax Payable - VAT (15% in Bangladesh)
- 2400: Student Advance Payments (payments received before service delivery)
- 2500: Refunds Payable

**EQUITY (3000-3999)**
- 3000: Owner's Equity
- 3100: Retained Earnings
- 3200: Current Year Profit/Loss

**REVENUE (4000-4999)**
- 4000: Service Revenue - Study Abroad Counseling
- 4010: Service Revenue - Visa Consultation
- 4020: Service Revenue - IELTS Preparation
- 4030: Service Revenue - Migration Services
- 4100: Commission Revenue - University Partnerships
- 4200: Other Income (Late fees, document charges)

**EXPENSES (5000-5999)**
- 5000: Salary Expense
- 5100: Staff Commission Expense
- 5200: Rent Expense
- 5300: Utilities (Electricity, Water, Internet)
- 5400: Marketing Expense
  - 5410: Digital Marketing (Facebook Ads, Google Ads)
  - 5420: Events & Exhibitions (Education fairs)
  - 5430: Print Media
- 5500: Office Supplies
- 5600: Travel & Conveyance
- 5700: Professional Fees (Legal, Accounting)
- 5800: Bank Charges & Payment Gateway Fees
- 5900: Depreciation
- 6000: Other Expenses

**Hierarchy Example:**
- 5000: Salary Expense (parent)
  - 5001: Basic Salary (child)
  - 5002: House Rent Allowance (child)
  - 5003: Medical Allowance (child)
  - 5004: Conveyance Allowance (child)
  - 5005: Bonuses (child)

### 2.2 Financial Settings

**Page:** Settings → Finance → General Settings

**Configurable Parameters:**

**General:**
- Default Currency: BDT (dropdown: all supported currencies)
- Currency Display Format: ৳ 1,50,000 vs 150,000.00 BDT
- Decimal Places: 2 (for most currencies), 0 (for BDT if preferred)
- Fiscal Year Start Month: July (common in Bangladesh) or January
- Tax Identification Number (TIN): Agency's TIN
- VAT Registration Number

**Invoice Settings:**
- Invoice Number Prefix: INV- (customizable per branch: INV-DKA-, INV-CTG-)
- Invoice Number Format: {PREFIX}{YEAR}{SEQUENTIAL} (e.g., INV-2025-00123)
- Next Invoice Number: 124 (auto-increments)
- Invoice Terms & Conditions: Default text (rich text editor)
- Invoice Footer: Company info, bank details
- Invoice Due Date Default: 7 days from issue (configurable: 0, 7, 15, 30 days)
- Late Payment Fee: % or fixed amount per day/week/month overdue
- Enable Partial Payments: Yes (default)
- Auto-send Invoice on Creation: Yes/No

**Payment Settings:**
- Accept Cash: Yes
- Accept Mobile Money: Yes (bKash, Nagad, Rocket)
- Accept Bank Transfer: Yes
- Accept Card Payments: Yes (via payment gateway)
- Accept Checks: Yes/No (less common now in Bangladesh)
- Payment Receipt Prefix: RCP- (customizable)
- Auto-send Receipt on Payment: Yes/No

**Revenue Recognition:**
- Method: Cash Basis (recognize when paid) or Accrual Basis (recognize when invoiced)
- For student consultancy: Hybrid (recognize partial on payment, partial on milestones like visa approval)

**Multi-Currency:**
- Exchange Rate Update: Manual or Auto (from API like fixer.io, exchangerate-api.io)
- Base Currency for Reporting: BDT
- Foreign Currency Accounts: Enable/Disable

---

## 3. INVOICE MANAGEMENT

### 3.1 Invoice Entity Structure

**invoices** Table

**Core Fields:**
- `id`, `agency_id`, `branch_id`
- `invoice_number` (unique, auto-generated, format: INV-DKA-2025-00123)
- `invoice_type` (Service Fee, Commission, Installment, Refund, Other)

**Association (Polymorphic):**
- `invoiceable_type`, `invoiceable_id` (Student, Application, Lead - rare, Employee - for salary advance recovery)
- Most common: Student (for service fees)

**Parties:**
- `bill_to_student_id` (FK - primary student)
- `bill_to_contact_id` (nullable FK to student_contacts - if billing to parent/guardian)
- `bill_to_name`, `bill_to_email`, `bill_to_phone`, `bill_to_address` (denormalized for invoice snapshot)

**Financial Details:**
- `subtotal` (sum of line items before tax)
- `discount_amount`, `discount_percentage`, `discount_reason`
- `tax_amount` (VAT 15% in Bangladesh, configurable)
- `tax_percentage` (15)
- `total_amount` (subtotal - discount + tax)
- `currency` (BDT, USD, etc.)
- `exchange_rate` (if foreign currency, rate on invoice date for conversion to base currency)
- `total_in_base_currency` (for reporting in BDT)

**Payment Tracking:**
- `amount_paid` (sum of all payments against this invoice)
- `amount_due` (total_amount - amount_paid - refunded_amount)
- `payment_status` (Unpaid, Partially Paid, Fully Paid, Overpaid, Refunded, Cancelled)

**Dates:**
- `invoice_date` (issue date)
- `due_date` (payment deadline)
- `paid_date` (when fully paid, nullable)

**Status:**
- `invoice_status` (Draft, Issued, Sent, Viewed, Overdue, Paid, Cancelled, Refunded)
- `is_posted` (boolean - once posted, invoice is immutable, can only be cancelled/refunded)

**Notes & Terms:**
- `notes` (internal notes, not shown to student)
- `terms_and_conditions` (text shown on invoice)
- `payment_instructions` (bank details, bKash number, etc.)

**Metadata:**
- `created_by_user_id`, `issued_by_user_id`
- `created_at`, `updated_at`, `deleted_at`
- `sent_at` (when emailed to student), `viewed_at` (when student opened in portal)

**Stewardship:**
- Invoices have stewardship pods
- Roles: Issuer (created invoice), Collection Responsible (follows up), Approver (if approval workflow)

### 3.2 Invoice Line Items

**invoice_items** Table

**Schema:**
- `id`, `invoice_id` (FK)
- `item_type` (Service, Product - rare, Discount, Tax, Fee)
- `description` (e.g., "Study Abroad Counseling - USA", "IELTS Preparation Course")
- `service_id` (nullable FK to services catalog)
- `quantity` (usually 1 for services)
- `unit_price`, `line_total` (quantity × unit_price)
- `tax_percentage` (can differ per line item), `tax_amount`
- `discount_percentage`, `discount_amount`
- `subtotal` (line_total - discount + tax)
- `sort_order` (for display order on invoice)
- `created_at`, `updated_at`

**Example Invoice Breakdown:**

**Invoice INV-DKA-2025-00123 for Student "Rahim Ahmed":**

| Description | Qty | Unit Price | Line Total | Discount | Subtotal |
|-------------|-----|------------|------------|----------|----------|
| Study Abroad Counseling - Canada | 1 | ৳ 1,00,000 | ৳ 1,00,000 | - | ৳ 1,00,000 |
| University Application Fee (3 unis) | 3 | ৳ 5,000 | ৳ 15,000 | - | ৳ 15,000 |
| Document Processing | 1 | ৳ 10,000 | ৳ 10,000 | - | ৳ 10,000 |
| **Subtotal** | | | | | **৳ 1,25,000** |
| Early Bird Discount (10%) | | | | - ৳ 12,500 | - ৳ 12,500 |
| **Subtotal after Discount** | | | | | **৳ 1,12,500** |
| VAT @ 15% | | | | | ৳ 16,875 |
| **Total Amount** | | | | | **৳ 1,29,375** |

### 3.3 Invoice Creation

**Trigger Points:**

1. **Manual Creation:** Finance team or counselor creates invoice
2. **Automated (Workflow):** Student conversion triggers onboarding fee invoice
3. **Recurring Invoice:** Monthly installment invoices auto-generated
4. **Application-Linked:** When application created, invoice for application fee

**Invoice Creation Form:**

**Page:** `/invoices/create` or from Student detail → Financials tab → "Create Invoice"

**Step 1: Basic Information**

**Invoice Details:**
- Invoice Type: Dropdown (Service Fee, Installment, Application Fee, Other)
- Associated with: Pre-selected if coming from student page, else search/select student
- Bill To: Defaults to student, can change to family contact (dropdown)
- Invoice Date: Date picker (defaults to today)
- Due Date: Date picker (defaults to +7 days, configurable)
- Payment Terms: Dropdown (Due on Receipt, Net 7, Net 15, Net 30, Custom)

**Step 2: Line Items**

**Add Line Items Interface:**
- "Add Item" button (repeatable)
- Each line item:
  - Service: Dropdown (from services catalog) OR Free text description
  - Description: Auto-filled from service, editable (rich text for detailed breakdown)
  - Quantity: Number input (default 1)
  - Unit Price: Number input (auto-filled from service catalog, editable)
  - Discount: % or fixed amount (optional)
  - Tax: Checkbox "Apply VAT" (checked by default), % input (defaults to 15%)
  - Line Total: Auto-calculated, displayed
  - Remove button (trash icon)

**Quick Add Templates:**
- "Add from Template" button
- Dropdown: "Standard Counseling Package", "USA Application Package", "IELTS Course", etc.
- Template auto-populates multiple line items

**Summary Panel (Right Sidebar, Live Updates):**
- Subtotal: ৳ X
- Discount: - ৳ Y
- Tax (VAT 15%): + ৳ Z
- **Total: ৳ A** (large, bold)
- Currency: Dropdown (if multi-currency enabled)
- If foreign currency: Exchange rate input (auto-fetched or manual), Total in BDT: ৳ B

**Step 3: Additional Details**

**Payment Instructions:**
- Rich text editor (defaults to template from settings)
- Include bank details, bKash merchant number, office address for cash payment

**Terms & Conditions:**
- Rich text editor (defaults to template)
- Refund policy, late payment fee clause, etc.

**Internal Notes:**
- Text area (not shown on invoice, for staff reference)

**Attachments:**
- Attach files (service agreement, course details, etc.) to be sent with invoice

**Step 4: Stewardship & Workflow**

**Assign Stewardship:**
- Collection Responsible: Search/select user (defaults to student's primary counselor)
- Finance Contact: Search/select (defaults to branch's finance manager)
- Observers: Multi-select

**Actions on Save:**
- Save as Draft (invoice not issued, can be edited freely)
- Save and Issue (invoice posted, becomes immutable, status = Issued)
- Save, Issue and Send (invoice posted + email sent to student)

**Step 5: Review & Create**

- Preview invoice (shows exactly how student will see it)
- PDF preview in modal or new tab
- Edit button (go back to any step)
- Confirm button: "Issue Invoice" or "Save Draft"

**On Issue (is_posted = true):**
1. Invoice number assigned (if was draft without number)
2. Invoice status = Issued
3. is_posted = true (invoice now immutable)
4. Activity logged on student timeline: "Invoice issued: INV-DKA-2025-00123 for ৳ 1,29,375"
5. Accounts Receivable updated (if accrual accounting)
6. If "Send Email" selected: Email queued with PDF attachment
7. If workflow enabled: Trigger reminders, notifications
8. Stewardship created for assigned users
9. User redirected to invoice detail page

**Draft Invoices:**
- Can be edited freely
- Not counted in financial reports
- Useful for quotes/estimates (can be converted to invoice later)

### 3.4 Invoice Templates

**Purpose:** Pre-define invoice structures for common scenarios.

**invoice_templates** Table

**Schema:**
- `id`, `agency_id`, `template_name`, `description`
- `service_type` (Study Abroad, Visa, IELTS, Migration)
- `default_line_items` (JSON array of line items with description, price, tax)
- `default_terms`, `default_payment_instructions`
- `is_active`, `created_at`, `updated_at`

**Example Templates:**

**Template 1: "Standard Study Abroad Package - USA"**
- Line Items:
  - Counseling Fee: ৳ 80,000
  - 5 University Applications: ৳ 25,000
  - Visa Consultation: ৳ 30,000
  - Document Processing: ৳ 10,000
- Total: ৳ 1,45,000 + VAT
- Terms: 30% upfront, 40% on offer received, 30% on visa approval

**Template 2: "IELTS Preparation - 3 Months"**
- Line Items:
  - Course Fee: ৳ 15,000
  - Study Materials: ৳ 2,000
- Total: ৳ 17,000 + VAT
- Terms: Full payment before course start

**Template 3: "Installment 1 of 3"**
- Line Items:
  - Service Fee - Installment 1: ৳ 50,000
- Total: ৳ 50,000 + VAT
- Terms: Due immediately

**Using Templates:**
- During invoice creation, "Load Template" button
- Select template from dropdown
- Line items auto-populate
- Edit as needed before saving

### 3.5 Invoice Detail View

**Page:** `/invoices/{id}`

**Layout:**

**Header:**
- Invoice Number (large, prominent)
- Status Badge (color-coded: Draft=gray, Issued=blue, Sent=purple, Overdue=red, Paid=green)
- Payment Status Badge (Unpaid, Partially Paid, Fully Paid)
- Student Name + Code (link to student detail)
- Amount Due: ৳ X (red if overdue, green if paid)

**Actions Bar:**
- View PDF (opens invoice PDF in new tab)
- Download PDF
- Send Email (opens email composer with invoice attached)
- Send SMS Reminder (opens SMS composer)
- Record Payment (primary action button, prominent)
- Edit (only if status = Draft)
- Cancel Invoice (if issued but not paid, requires reason)
- More: Duplicate, Convert to Receipt, Activity Log

**Main Content (Two Columns):**

**Left Column (70%): Invoice Display**

**Rendered Invoice (HTML matching PDF):**

```
[Agency Logo]                                    INVOICE

{Agency Name}                                    Invoice #: INV-DKA-2025-00123
{Branch Address}                                 Date: 15 January 2025
{Phone, Email}                                   Due Date: 22 January 2025
TIN: {Tax ID}

BILL TO:
{Student Name}
{Student Address}
{Phone}
{Email}

---

DESCRIPTION                         QTY    UNIT PRICE    TAX     AMOUNT
Study Abroad Counseling - Canada    1      ৳ 1,00,000    15%     ৳ 1,00,000
University Application Fee          3      ৳ 5,000       15%     ৳ 15,000
Document Processing                 1      ৳ 10,000      15%     ৳ 10,000

                                                    Subtotal:    ৳ 1,25,000
                                        Discount (10%):  - ৳ 12,500
                                    Subtotal after Discount:    ৳ 1,12,500
                                             VAT @ 15%:    ৳ 16,875
                                                =============================
                                            TOTAL DUE:    ৳ 1,29,375

---

PAYMENT INSTRUCTIONS:
{Bank details, bKash number, office address}

TERMS & CONDITIONS:
{Terms text}

---
Thank you for your business!
```

**Right Column (30%): Invoice Details & Actions**

**Summary Card:**
- Invoice Date
- Due Date
- Days Overdue: X (if overdue, red text)
- Currency: BDT
- If foreign currency: Exchange Rate, Total in BDT

**Payment Summary Card:**
- Total Amount: ৳ 1,29,375
- Amount Paid: ৳ 50,000 (green)
- Amount Due: ৳ 79,375 (red if overdue)
- Progress Bar: 38.6% paid

**Payment History:**
- List of all payments made against this invoice
- Each payment:
  - Date, Amount, Method, Receipt #
  - Recorded by (user)
  - View Receipt link

**Stewardship Card:**
- Collection Responsible: {User name + avatar}
- Finance Contact: {User name}
- Change Pod button

**Timeline (Collapsible):**
- Invoice created by {User}
- Invoice sent to {Student Email}
- Invoice viewed by student (timestamp)
- Payment received: ৳ 50,000 (timestamp)
- Reminder sent (timestamp)
- All activities chronological

**Related Documents:**
- Service Agreement (if attached)
- Payment Receipts (links)
- Refund Records (if any)

### 3.6 Invoice Status Workflow

**Status Progression:**

```
DRAFT → ISSUED → SENT → VIEWED → PARTIALLY PAID → FULLY PAID
   ↓       ↓        ↓                    ↓
   └───────┴────────┴────────────────> OVERDUE
                                          ↓
                                     CANCELLED / REFUNDED
```

**Status Definitions:**

**DRAFT:**
- Invoice created but not finalized
- Can be edited freely
- Not counted in financial reports
- Not visible to student
- Actions: Edit, Delete, Issue

**ISSUED:**
- Invoice finalized and posted
- Immutable (can't edit, only cancel/refund)
- Counted in financial reports
- Visible to student in portal (if auto-published)
- Actions: Send, Record Payment, Cancel

**SENT:**
- Invoice emailed to student
- `sent_at` timestamp recorded
- Can track if email delivered/opened (email tracking)
- Actions: Resend, Record Payment, Send Reminder

**VIEWED:**
- Student opened invoice in portal or email
- `viewed_at` timestamp
- Indicates student is aware
- Actions: Record Payment, Send Reminder

**PARTIALLY PAID:**
- Some payment received, but not full amount
- `amount_paid > 0` and `amount_due > 0`
- Actions: Record Additional Payment, Send Reminder for Balance

**FULLY PAID:**
- `amount_due = 0`
- `paid_date` set to last payment date
- Actions: View Receipts, Generate Completion Certificate

**OVERDUE:**
- `due_date` passed and `amount_due > 0`
- Auto-flagged daily by cron job
- Actions: Send Overdue Notice, Apply Late Fee, Record Payment, Escalate

**CANCELLED:**
- Invoice voided (e.g., student withdrew before payment)
- Requires cancellation reason
- Cancellation creates reversing entry in accounting
- Actions: View Cancellation Details

**REFUNDED:**
- Payment was made, but refunded (e.g., visa rejection, service cancellation)
- Refund amount recorded
- Partial or full refund
- Actions: View Refund Details

**Automated Status Updates:**
- Issued → Sent: When email sent
- Sent → Viewed: When email opened or portal accessed
- Any → Overdue: Nightly cron checks due_date
- Any → Partially Paid: When first payment recorded
- Partially Paid → Fully Paid: When amount_due reaches 0

### 3.7 Invoice List & Management

**Page:** `/invoices`

**View Options:**
- List View (table)
- Summary View (cards with key metrics)

**Filters:**
- Status (Draft, Issued, Sent, Overdue, Paid, All)
- Payment Status (Unpaid, Partially Paid, Fully Paid)
- Student (search/select)
- Branch (multi-select)
- Date Range (Invoice Date, Due Date)
- Amount Range (min-max)
- Currency
- Assigned to (stewardship filter)
- Invoice Type

**List Table:**

| Column | Content | Sortable |
|--------|---------|----------|
| Invoice # | INV-DKA-2025-00123 (clickable) | Yes |
| Student | Name + Code | Yes |
| Date | Invoice Date | Yes |
| Due Date | Due Date (red if overdue) | Yes |
| Amount | Total amount with currency | Yes |
| Paid | Amount paid (green) | Yes |
| Due | Amount due (red if overdue) | Yes |
| Status | Status badge | Yes |
| Payment Status | Progress bar + badge | - |
| Actions | View, Send, Record Payment, More | - |

**Color Coding:**
- Overdue invoices: Entire row light red background
- Due today: Light yellow
- Paid: Light green (optional, can be filtered out)

**Summary Cards (Top of Page):**
- Total Outstanding: ৳ X,XXX,XXX (sum of all due amounts)
- Overdue Amount: ৳ Y,YYY,YYY (sum of overdue dues)
- This Month Revenue: ৳ Z,ZZZ,ZZZ (sum of paid invoices this month)
- Pending Collection: Count of unpaid invoices

**Bulk Actions:**
- Select multiple invoices (checkboxes)
- Bulk Send Email (send reminders to all selected)
- Bulk Send SMS
- Export Selected (CSV/Excel/PDF)
- Bulk Mark as Sent (if sent offline)

**Quick Search:**
- Search bar: Search by invoice number, student name, amount
- Autocomplete results dropdown

### 3.8 Recurring Invoices

**Use Case:** Monthly installment payments, recurring IELTS course fees, monthly retainer services.

**recurring_invoices** Table

**Schema:**
- `id`, `agency_id`, `branch_id`, `student_id`
- `template_name` (e.g., "Monthly Installment for Rahim Ahmed")
- `invoice_template_id` (FK to invoice templates)
- `recurrence_pattern` (daily, weekly, monthly, yearly)
- `recurrence_interval` (every X days/weeks/months, e.g., every 1 month)
- `start_date` (when to generate first invoice)
- `end_date` (nullable - when to stop, or after X occurrences)
- `occurrences_limit` (e.g., generate 3 invoices then stop)
- `occurrences_count` (how many generated so far)
- `next_invoice_date` (calculated, when to generate next)
- `auto_send` (boolean - auto-email when generated)
- `is_active` (can pause/resume)
- `line_items` (JSON - invoice line items template)
- `total_amount`, `currency`
- `created_at`, `updated_at`

**Recurring Invoice Setup:**

**From Student Detail → Financials → "Set Up Recurring Invoice"**

**Form:**
1. **Invoice Details:**
   - Service Description
   - Line items (same as regular invoice)
   - Total amount

2. **Recurrence Settings:**
   - Frequency: Dropdown (Monthly, Quarterly, Yearly, Custom)
   - Interval: If custom, specify (every X days/weeks/months)
   - Start Date: When to generate first invoice
   - End After: Radio buttons
     - Number of occurrences: Input (e.g., 3 invoices)
     - Specific end date: Date picker
     - Never (until manually stopped)

3. **Invoice Settings:**
   - Payment Terms: Due X days after invoice date
   - Auto-send email: Checkbox
   - Assign collection to: User selector

4. **Preview:**
   - Shows schedule: "Invoice 1 on 15 Jan, Invoice 2 on 15 Feb, Invoice 3 on 15 Mar"
   - Total commitment: ৳ X

5. **Save Recurring Invoice**

**Automatic Generation:**
- Daily cron job (runs at 12:01 AM)
- Checks all active recurring invoices where `next_invoice_date = today`
- Generates invoice from template
- Links to recurring invoice record
- Updates `next_invoice_date` based on pattern
- Increments `occurrences_count`
- If `occurrences_count >= occurrences_limit`, sets `is_active = false`
- If `auto_send = true`, emails invoice to student
- Notification to collection responsible user

**Managing Recurring Invoices:**

**Page:** `/invoices/recurring`

**List View:**
- Active recurring invoices
- Each row: Student, Description, Frequency, Next Invoice Date, Total per Invoice, Occurrences (3 of 5), Actions

**Actions:**
- View Schedule (shows all past and future invoices)
- Pause (temporarily stop generation)
- Resume
- Edit (change amount, frequency - affects future invoices only)
- Cancel (stop and don't generate more)
- Generate Now (manually trigger next invoice before scheduled date)

---

## 4. PAYMENT PROCESSING

### 4.1 Payment Entity Structure

**payments** Table

**Core Fields:**
- `id`, `agency_id`, `branch_id`
- `payment_number` (unique, auto-generated: PAY-DKA-2025-00456 or RCP-DKA-2025-00456)
- `payment_type` (Invoice Payment, Advance Payment, Refund, Expense Payment, Salary Payment)

**Association:**
- `payable_type`, `payable_id` (Invoice, Student - for advance, Expense, Employee)
- Most common: Invoice

**Payer Information:**
- `paid_by_student_id` (FK)
- `paid_by_contact_id` (if family member paid)
- `payer_name`, `payer_phone` (denormalized for receipt)

**Financial Details:**
- `amount` (payment amount)
- `currency` (BDT, USD, etc.)
- `exchange_rate` (if foreign currency)
- `amount_in_base_currency` (for reporting)

**Payment Method:**
- `payment_method` (Cash, Bank Transfer, bKash, Nagad, Rocket, Card, Cheque, Other)
- `payment_gateway` (nullable - if card: SSLCommerz, Stripe, PayPal, etc.)
- `transaction_id` (payment gateway transaction ID or bank reference number)
- `payment_account_id` (FK to accounts - which bank/bKash account received payment)

**Method-Specific Details (JSON):**
- `payment_details` (JSON field storing method-specific data):
  - **Cash:** `{ "received_by": "User Name", "denomination_breakdown": {...} }`
  - **Bank Transfer:** `{ "bank_name": "...", "account_number": "...", "reference": "..." }`
  - **bKash/Nagad/Rocket:** `{ "sender_number": "01712345678", "transaction_id": "ABC123XYZ", "fee": 0 }`
  - **Card:** `{ "card_last4": "1234", "card_brand": "Visa", "gateway_fee": 50 }`
  - **Cheque:** `{ "cheque_number": "123456", "bank": "...", "cheque_date": "...", "clearing_date": "..." }`

**Status:**
- `payment_status` (Pending, Completed, Failed, Reversed, Refunded)
- For most payments: Created as Completed immediately
- For Cheque: Pending → Completed (after clearing)
- For Card: Pending → Completed/Failed (based on gateway response)

**Dates:**
- `payment_date` (when payment made)
- `recorded_at` (when entered in system, usually same as payment_date)
- `cleared_date` (for cheques, when bank cleared)

**Reconciliation:**
- `is_reconciled` (boolean - matched with bank statement)
- `reconciled_at`, `reconciled_by_user_id`

**Receipt:**
- `receipt_number` (unique, can be same as payment_number or separate: RCP-00456)
- `receipt_sent_at` (when emailed/SMS to student)

**Metadata:**
- `recorded_by_user_id` (staff who recorded payment)
- `notes` (internal notes)
- `created_at`, `updated_at`, `deleted_at`

### 4.2 Recording Payment (Manual Entry)

**Trigger:** Staff receives payment (cash, bank transfer notification, bKash confirmation)

**Record Payment Form:**

**Access Points:**
1. From Invoice Detail → "Record Payment" button (most common)
2. From Student Detail → Financials → "Record Payment"
3. From Payments List → "New Payment"

**Form Fields:**

**Step 1: Payment Basics**

**If from Invoice:** Invoice pre-selected, amount defaults to amount_due
**If from Student:** Select invoice from dropdown (shows unpaid/partially paid invoices) OR "Advance Payment (no invoice yet)"

**Payment Information:**
- Payment Date: Date picker (defaults to today, can backdate if needed)
- Amount: Number input (defaults to full amount due, can be partial)
  - If amount > amount_due: Warning "Overpayment detected. Excess: ৳ X will be credited."
- Currency: Dropdown (defaults to invoice currency)
- If foreign currency: Exchange rate input (auto-fetched)

**Step 2: Payment Method**

**Method Selector (Radio buttons or Tabs):**

**A. Cash**
- Received by: User dropdown (defaults to logged-in user)
- Denomination breakdown (optional, for cash register reconciliation):
  - ৳ 1000 × ___ = ৳ ___
  - ৳ 500 × ___ = ৳ ___
  - ৳ 100 × ___ = ৳ ___
  - ৳ 50 × ___ = ৳ ___
  - Total: ৳ ___ (must match payment amount)
- Cash Account: Dropdown (Cash on Hand, Petty Cash)

**B. Bank Transfer**
- Bank Account: Dropdown (agency's bank accounts)
- Reference/Transaction ID: Text input (from bank SMS or statement)
- Sender Account Name: Text input (student or parent name)
- Sender Bank: Text input (optional)
- Transfer Date: Date picker (can differ from recording date)

**C. bKash**
- Agency bKash Account: Dropdown (if multiple accounts)
- Sender Number: Phone input (e.g., 01712345678)
- Transaction ID: Text input (bKash TrxID, e.g., BKJ123XYZ)
- bKash Fee: Number input (if agency absorbs fee, record here)
- Screenshot: File upload (optional, attach bKash SMS screenshot)

**D. Nagad**
- Similar to bKash
- Agency Nagad Account, Sender Number, Transaction ID, Fee, Screenshot

**E. Rocket**
- Similar to bKash/Nagad

**F. Card (via Payment Gateway)**
- Payment Gateway: Dropdown (SSLCommerz, Stripe, bKash Payment Gateway, etc.)
- This option triggers online payment (explained in Section 5)
- For manual entry (offline card swipe):
  - Card Last 4 Digits: Input
  - Card Brand: Dropdown (Visa, MasterCard, Amex)
  - Transaction ID: Input
  - Gateway Fee: Input
  - Gateway Account: Dropdown

**G. Cheque**
- Cheque Number: Input
- Bank Name: Input
- Cheque Date: Date picker
- Cheque Amount: (should match payment amount)
- Expected Clearing Date: Date picker (usually +3-7 days)
- Status: Dropdown (Received, Deposited, Cleared, Bounced)
  - If Received/Deposited: Payment status = Pending
  - If Cleared: Payment status = Completed
- Cheque Image: File upload (scan of cheque)

**Step 3: Additional Details**

**Receipt Information:**
- Auto-generate Receipt Number: Checkbox (checked, generates RCP-DKA-2025-XXX)
- Send Receipt Email: Checkbox (checked, sends email with PDF receipt)
- Send Receipt SMS: Checkbox (sends SMS with receipt number and amount)

**Notes:**
- Internal Notes: Text area (not shown on receipt)
- Receipt Notes: Text area (shown on receipt, e.g., "Thank you for your payment")

**Allocation (if Overpayment or Multiple Invoices):**
- If paying ৳ 60,000 but invoice due is ৳ 50,000:
  - Option 1: Overpayment (৳ 10,000 credit to student account for future invoices)
  - Option 2: Allocate to multiple invoices (show list, allocate ৳ 50K to Invoice 1, ৳ 10K to Invoice 2)

**Step 4: Review & Record**

- Summary panel shows all details
- Preview receipt (optional)
- Button: "Record Payment" (primary, prominent)

**On Record:**

1. **Payment Record Created:**
   - Payment saved with all details
   - If payment_method = Card/bKash/Nagad and via gateway: Payment status = Pending (until gateway confirms)
   - Else: Payment status = Completed

2. **Invoice Updated:**
   - `amount_paid` increased by payment amount
   - `amount_due` decreased
   - If `amount_due = 0`: `payment_status = Fully Paid`, `paid_date = payment_date`
   - If `amount_due < total_amount` and `> 0`: `payment_status = Partially Paid`

3. **Accounting Entry (if enabled):**
   - Debit: Bank/Cash/bKash Account (asset)
   - Credit: Accounts Receivable (asset) OR Service Revenue (revenue, if cash basis)

4. **Receipt Generated:**
   - PDF receipt created (template-based)
   - Stored with payment record
   - If "Send Email" checked: Email queued with PDF attachment
   - If "Send SMS" checked: SMS sent "Payment received: ৳ X. Receipt: RCP-XXX. Thank you! - {Agency}"

5. **Activities Logged:**
   - On invoice timeline: "Payment received: ৳ X via {Method} by {User}"
   - On student timeline: Same
   - On payment record: "Payment recorded by {User}"

6. **Notifications:**
   - If invoice now fully paid: Notification to all invoice stewards "Invoice INV-XXX fully paid"
   - If counselor has commission on this payment: Notification "Commission eligible from payment RCP-XXX"

7. **Workflow Triggers (if configured):**
   - If "First Payment Received" event: Trigger "Start Document Collection" tasks
   - If "Final Payment Received" event: Trigger "Issue Completion Certificate"

8. **User Redirected:**
   - To payment detail page OR back to invoice detail
   - Success message: "Payment of ৳ X recorded successfully. Receipt sent to student."

### 4.3 Payment Detail View

**Page:** `/payments/{id}`

**Header:**
- Receipt Number: RCP-DKA-2025-00456
- Payment Status Badge (Completed, Pending, Failed)
- Amount: ৳ 50,000 (large, prominent)
- Payment Method Badge (Cash, bKash, Bank Transfer)

**Actions:**
- View Receipt (PDF)
- Download Receipt
- Send Receipt Email
- Send Receipt SMS
- Edit (only if payment_status = Pending, or within X hours of creation - configurable)
- Reverse Payment (creates reversing entry, used for errors)
- Mark as Reconciled (finance manager action)

**Main Content:**

**Payment Information Card:**
- Payment Number: RCP-DKA-2025-00456
- Payment Date: 16 Jan 2025
- Amount: ৳ 50,000
- Currency: BDT
- Payment Method: bKash
- Transaction ID: BKJ123XYZ456
- Sender Number: 01712345678
- bKash Fee: ৳ 0
- Received in Account: bKash Business Account - 01700000000

**Invoice Information Card:**
- Invoice Number: INV-DKA-2025-00123 (link)
- Invoice Total: ৳ 1,29,375
- Amount Paid (Before): ৳ 0
- This Payment: ৳ 50,000
- Amount Paid (After): ৳ 50,000
- Amount Due: ৳ 79,375

**Payer Information Card:**
- Student: Rahim Ahmed (STD-DKA-2025-0123)
- Paid by: Rahim Ahmed (Self) OR Father - Kamal Ahmed (if contact)
- Phone: 01712345678
- Email: rahim@email.com

**Receipt Information:**
- Receipt Number: RCP-DKA-2025-00456
- Receipt Generated: 16 Jan 2025 10:45 AM
- Receipt Sent: Yes (Email sent to rahim@email.com on 16 Jan 10:46 AM)
- SMS Sent: Yes (on 16 Jan 10:46 AM)

**Reconciliation Status:**
- Bank Reconciled: No
- (Or) Reconciled: Yes on 20 Jan 2025 by Finance Manager Sadia

**Internal Notes:**
- (If any notes added)

**Timeline:**
- Payment recorded by User X
- Receipt generated
- Email sent to student
- SMS sent to student
- Payment reconciled (if applicable)

**Rendered Receipt Preview:**
- Shows receipt as student sees it (HTML or embedded PDF)

---

## 5. PAYMENT GATEWAY INTEGRATION SYSTEM

### 5.1 Integration Philosophy

**Goal:** Admin can integrate ANY payment gateway (local Bangladesh or international) without developer help, using GUI-only configuration.

**Supported Payment Types:**
1. **Online Card Payments:** SSLCommerz (most popular in Bangladesh), Stripe, PayPal
2. **Mobile Wallets:** bKash Payment Gateway API, Nagad Payment API, Rocket
3. **International:** Stripe, PayPal, Razorpay (for Indian students)

**Integration Architecture:**

**payment_gateways** Table

**Schema:**
- `id`, `agency_id`
- `gateway_name` (e.g., "SSLCommerz", "bKash PGW", "Stripe")
- `gateway_type` (Card, MobileWallet, BankTransfer, Other)
- `gateway_provider` (sslcommerz, stripe, paypal, bkash_pgw, nagad, custom)
- `is_active` (enable/disable gateway)
- `is_test_mode` (sandbox/production toggle)
- `display_name` (shown to students: "Pay with Credit Card", "Pay with bKash")
- `logo_url` (gateway logo to display on payment page)
- `supported_currencies` (JSON array: ["BDT", "USD"])
- `configuration` (JSON - stores all API credentials and settings)
- `webhook_url` (auto-generated unique URL for gateway to send callbacks)
- `webhook_secret` (for signature verification)
- `transaction_fee_type` (Fixed, Percentage, Both)
- `transaction_fee_fixed`, `transaction_fee_percentage`
- `who_pays_fee` (Agency, Customer, Split)
- `sort_order` (display order on payment page)
- `created_at`, `updated_at`

### 5.2 Gateway Configuration Interface (Admin GUI)

**Page:** Settings → Integrations → Payment Gateways

**Gateway List View:**
- Table: Gateway Name, Type, Status (Active/Inactive), Test Mode, Actions
- "Add Payment Gateway" button

**Add/Edit Gateway Form:**

**Step 1: Select Gateway Provider**

**Provider Selection (Radio cards with logos):**
- **Popular in Bangladesh:**
  - SSLCommerz (recommended for Bangladeshi agencies)
  - bKash Payment Gateway
  - Nagad Payment Gateway
  - Rocket Payment (if available)
- **International:**
  - Stripe
  - PayPal
  - Razorpay
- **Custom API (Advanced):**
  - For any other gateway with API documentation

**Step 2: Basic Configuration**

**Gateway Details:**
- Gateway Name: Text input (e.g., "SSLCommerz Live")
- Display Name: Text input (shown to customers: "Pay with Card/Mobile Banking")
- Gateway Type: Auto-filled based on provider, editable dropdown
- Upload Logo: File upload (shown on payment page)
- Supported Currencies: Multi-select (BDT, USD, GBP, EUR, etc.)

**Mode:**
- Test Mode: Toggle (enables sandbox/test credentials)
- Live Mode: (uses production credentials)

**Step 3: API Credentials (Provider-Specific)**

**For SSLCommerz:**
```
Store ID: [text input] (provided by SSLCommerz)
Store Password: [password input]
API Endpoint: [auto-filled: https://securepay.sslcommerz.com]
(If test mode: https://sandbox.sslcommerz.com)
```

**For bKash Payment Gateway:**
```
App Key: [text input]
App Secret: [password input]
Username: [text input]
Password: [password input]
API Version: [dropdown: v1.2.0-beta]
API Base URL: [auto-filled based on mode]
```

**For Stripe:**
```
Publishable Key: [text input] (starts with pk_live_ or pk_test_)
Secret Key: [password input] (starts with sk_live_ or sk_test_)
Webhook Signing Secret: [password input] (for webhook verification)
```

**For PayPal:**
```
Client ID: [text input]
Client Secret: [password input]
Mode: [dropdown: Sandbox / Live]
```

**For Custom API:**
```
API Endpoint (Initiate Payment): [URL input]
HTTP Method: [dropdown: POST / GET]
Authentication Type: [dropdown: API Key / OAuth / Basic Auth / Custom Header]
API Key Header Name: [text input] (e.g., "X-API-Key")
API Key Value: [password input]
Request Payload Format: [Code editor - JSON template with variables]
Example:
{
  "amount": "{{amount}}",
  "currency": "{{currency}}",
  "reference": "{{invoice_number}}",
  "callback_url": "{{callback_url}}",
  "customer_email": "{{customer_email}}"
}

Response Success Field: [text input] (JSON path, e.g., "data.payment_url")
Response Transaction ID Field: [text input] (e.g., "data.transaction_id")

Callback/Webhook URL: [auto-generated, read-only, copyable]
Webhook Verification Method: [dropdown: Signature / Secret / None]
Webhook Secret: [password input]
```

**Step 4: Transaction Fees**

**Fee Configuration:**
- Gateway charges transaction fee: Yes/No toggle
- If Yes:
  - Fee Type: Dropdown (Fixed Amount, Percentage, Fixed + Percentage)
  - Fixed Fee: Number input (e.g., ৳ 25 per transaction)
  - Percentage Fee: Number input (e.g., 2.5%)
  - Who Pays: Radio (Agency absorbs / Customer pays / Split 50-50)
  - Display Fee to Customer: Toggle (show fee breakdown before payment)

**Step 5: Advanced Settings**

**Payment Flow:**
- Redirect vs. Embedded: Radio
  - Redirect: Customer redirected to gateway's payment page
  - Embedded: Payment form embedded in Meridian portal (if gateway supports)
- Success Redirect URL: Auto-filled (`https://agency.meridian.com/payments/success`)
- Failure Redirect URL: Auto-filled (`https://agency.meridian.com/payments/failed`)
- Cancel Redirect URL: Auto-filled (`https://agency.meridian.com/payments/cancelled`)

**Webhook Configuration:**
- Webhook URL: [Display only, copyable] `https://agency.meridian.com/webhooks/payment/{unique_token}`
- Instructions: "Add this URL to your {Gateway} webhook settings"
- Webhook Events to Listen: Checkboxes (payment.success, payment.failed, payment.pending, refund.completed)

**Auto-Reconciliation:**
- Auto-mark payment as completed on webhook: Toggle (enabled by default)
- Require manual verification for large amounts: Toggle
  - If enabled, Threshold: Number input (e.g., > ৳ 1,00,000 requires manual approval)

**Step 6: Test Connection**

- "Test Connection" button
- System makes test API call with dummy data
- If Test Mode: Uses sandbox credentials
- Shows result: ✓ Connection successful OR ✗ Error: {error message}
- If successful: "Gateway ready to use!"

**Step 7: Save & Activate**

- Save Gateway Configuration
- Toggle: Activate Gateway (makes it available on payment page)

**On Save:**
- Gateway configuration stored in database (API keys encrypted)
- Webhook URL generated if not exists
- Gateway appears in payment options for students

### 5.3 Student-Facing Online Payment Flow

**Trigger:** Student receives invoice, clicks "Pay Now" in email or portal

**Payment Page:** `/invoices/{id}/pay` (student portal)

**Page Layout:**

**Header:**
- Invoice Summary:
  - Invoice #: INV-DKA-2025-00123
  - Amount Due: ৳ 79,375
  - Due Date: 22 Jan 2025 (X days remaining)

**Payment Method Selection:**

**Displayed as Cards/Tiles (active gateways only):**

**Tile 1: bKash**
- bKash logo
- "Pay with bKash"
- "Instant payment via bKash app"
- If fee: "Fee: ৳ 20 (2.5%)"
- Radio button

**Tile 2: Credit/Debit Card**
- Card icons (Visa, MasterCard, Amex)
- "Pay with Card"
- "Secure payment via SSLCommerz"
- If fee: "Fee: ৳ 50 (2%)"
- Radio button

**Tile 3: Bank Transfer (Manual)**
- Bank icon
- "Bank Transfer"
- "Transfer to our bank account and upload proof"
- "No fees"
- Radio button

**Tile 4: Pay at Office**
- Office icon
- "Pay in Person"
- "Visit our office to pay via cash/card"
- "No online fees"
- Radio button (doesn't process payment, just shows instructions)

**Step 2: Payment Details**

**If bKash selected (via bKash Payment Gateway API):**
- Amount to Pay: ৳ 79,375 (if customer pays fee: ৳ 79,395)
- Your bKash Number: Input field (01XXXXXXXXX)
- Agreement Checkbox: "I agree to the payment terms"
- "Proceed to Pay" button

**On Proceed:**
1. System calls bKash API `/checkout/create`
2. Receives `paymentID` and `bkashURL`
3. Redirects student to bKash app/web
4. Student enters PIN, confirms
5. bKash redirects back with payment status
6. System calls bKash API `/checkout/execute` to finalize
7. If success: Payment record created, invoice updated, receipt sent
8. Student sees success page

**If Card selected (via SSLCommerz):**
- Amount to Pay: ৳ 79,375 + fee
- Customer Details (pre-filled from student profile):
  - Name
  - Email
  - Phone
- "Proceed to Secure Payment" button

**On Proceed:**
1. System calls SSLCommerz API `/gwprocess/v4.php` with payload:
   ```json
   {
     "store_id": "...",
     "store_passwd": "...",
     "total_amount": 79375,
     "currency": "BDT",
     "tran_id": "INV-DKA-2025-00123-PAY-001",
     "success_url": "https://agency.meridian.com/payments/sslcommerz/success",
     "fail_url": "https://agency.meridian.com/payments/sslcommerz/fail",
     "cancel_url": "https://agency.meridian.com/payments/sslcommerz/cancel",
     "cus_name": "Rahim Ahmed",
     "cus_email": "rahim@email.com",
     "cus_phone": "01712345678",
     "product_name": "Study Abroad Counseling Service",
     "product_category": "Service",
     "product_profile": "general"
   }
   ```
2. SSLCommerz returns `GatewayPageURL`
3. Student redirected to SSLCommerz payment page
4. Student enters card details, 3D Secure OTP
5. SSLCommerz processes payment
6. Redirects to success/fail URL
7. SSLCommerz also sends IPN (Instant Payment Notification) to webhook

**Webhook Handler: `/webhooks/payment/sslcommerz/{token}`**

**On Webhook Received:**
1. Verify signature (validate `verify_sign` from SSLCommerz)
2. Extract data: `tran_id`, `amount`, `status`, `card_type`, `bank_tran_id`
3. Find pending payment by `tran_id`
4. If status = "VALID" or "VALIDATED":
   - Update payment: `payment_status = Completed`, `transaction_id = bank_tran_id`
   - Update invoice: `amount_paid += amount`, update payment_status
   - Generate receipt
   - Send receipt email/SMS
   - Log activity
   - Trigger workflows
5. If status = "FAILED" or "CANCELLED":
   - Update payment: `payment_status = Failed`
   - Log activity
   - Send notification to student: "Payment failed, please try again"
6. Return 200 OK to SSLCommerz

**Student Success Page:**
- Confetti animation
- "Payment Successful! 🎉"
- Receipt Number: RCP-DKA-2025-00456
- Amount Paid: ৳ 79,375
- Payment Method: Visa Card ending in 1234
- Transaction ID: SSL123XYZ789
- "Download Receipt" button
- "View Invoice" button
- "Return to Dashboard" button

**Student Failure Page:**
- "Payment Failed"
- Reason: {gateway error message}
- "Try Again" button (back to payment method selection)
- "Contact Support" button

### 5.4 Payment Gateway Transaction Log

**gateway_transactions** Table (Audit Log)

**Schema:**
- `id`, `agency_id`, `payment_gateway_id`
- `invoice_id`, `payment_id` (nullable initially, linked after payment created)
- `transaction_reference` (unique ID from gateway)
- `amount`, `currency`, `gateway_fee`
- `status` (initiated, pending, success, failed, cancelled, refunded)
- `request_payload` (JSON - what we sent to gateway)
- `response_payload` (JSON - what gateway returned)
- `webhook_payload` (JSON - webhook data received)
- `error_message` (if failed)
- `created_at`, `updated_at`

**Purpose:**
- Full audit trail of all gateway interactions
- Debugging failed payments
- Reconciliation with gateway settlement reports
- Security monitoring

**Admin View: Payment Gateway Transactions**

**Page:** Financials → Payment Gateways → {Gateway} → Transactions

**List View:**
- Filters: Status, Date Range, Amount Range
- Table: Transaction Ref, Invoice, Amount, Status, Gateway, Date, Actions
- Actions: View Details, Retry (if failed), Refund

**Transaction Detail:**
- Shows full request/response payloads (formatted JSON)
- Timeline of status changes
- Link to payment record (if created)
- Link to invoice

---

## 6. MULTI-CURRENCY SYSTEM

### 6.1 Currency Management

**currencies** Table (Preloaded with major currencies)

**Schema:**
- `id`, `currency_code` (ISO 4217: BDT, USD, GBP, EUR, CAD, AUD)
- `currency_name` (Bangladeshi Taka, US Dollar, etc.)
- `currency_symbol` (৳, $, £, €)
- `decimal_places` (2 for most, 0 for BDT if preferred)
- `is_active`, `is_base_currency` (only one can be base - BDT for BD agencies)
- `created_at`, `updated_at`

**Supported Currencies (Seeded):**
- BDT: Bangladeshi Taka ৳
- USD: US Dollar $
- GBP: British Pound £
- EUR: Euro €
- CAD: Canadian Dollar CA$
- AUD: Australian Dollar A$
- NZD: New Zealand Dollar NZ$
- INR: Indian Rupee ₹
- MYR: Malaysian Ringgit RM

### 6.2 Exchange Rate Management

**exchange_rates** Table

**Schema:**
- `id`, `agency_id`
- `from_currency_code`, `to_currency_code`
- `rate` (conversion rate: 1 USD = 110 BDT, so rate = 110)
- `effective_date` (when this rate is effective from)
- `source` (Manual, API, Bank)
- `is_active`
- `created_at`, `updated_at`

**Exchange Rate Configuration:**

**Page:** Settings → Finance → Exchange Rates

**View:**
- Matrix table showing all currency pairs
- Example:

|  | BDT | USD | GBP | EUR | CAD | AUD |
|---|-----|-----|-----|-----|-----|-----|
| **BDT** | 1 | 0.0091 | 0.0071 | 0.0084 | 0.0123 | 0.0137 |
| **USD** | 110 | 1 | 0.78 | 0.92 | 1.35 | 1.50 |
| **GBP** | 141 | 1.28 | 1 | 1.18 | 1.73 | 1.92 |

**Update Rates:**

**Manual Update:**
- Click on any cell
- Input modal: New Rate, Effective Date
- Save
- Historical rates preserved (for past transaction accuracy)

**API Auto-Update:**
- Toggle: "Enable Auto-Update"
- API Provider: Dropdown (Exchange Rate API, Open Exchange Rates, Custom)
- API Key: Input
- Update Frequency: Dropdown (Hourly, Daily, Weekly)
- "Fetch Now" button (manual trigger)

**API Integration (Example: exchangerate-api.io):**
- Cron job runs daily at 9 AM
- Calls: `https://api.exchangerate-api.io/v4/latest/BDT`
- Receives all exchange rates relative to BDT
- Updates `exchange_rates` table with new effective_date = today
- Notification to finance manager: "Exchange rates updated"

**Bank Rate Import:**
- Some agencies use their bank's official rates
- "Import from File" button
- Upload CSV with: From, To, Rate, Date
- System parses and creates exchange rate records

### 6.3 Multi-Currency in Invoices & Payments

**Invoicing in Foreign Currency:**

**Use Case:** Student paying university tuition in USD, agency invoicing for the service fee portion in USD.

**Invoice Creation:**
- Currency: Dropdown (BDT, USD, GBP, etc.)
- If foreign currency selected:
  - Line items entered in that currency
  - Exchange rate auto-fetched (from exchange_rates table)
  - Display: "Total: $1,200 (approx ৳ 1,32,000 at rate 110)"
  - Both amounts stored: `total_amount = 1200`, `currency = USD`, `total_in_base_currency = 132000`

**Payment in Foreign Currency:**
- Student pays $1,200 via PayPal
- Payment recorded in USD
- Exchange rate on payment date used
- If different from invoice rate: Exchange gain/loss calculated and recorded

**Exchange Gain/Loss Tracking:**

**exchange_adjustments** Table
- `id`, `agency_id`, `invoice_id`, `payment_id`
- `invoice_amount_base`, `payment_amount_base`, `difference`
- `gain_or_loss` (Gain / Loss)
- `created_at`

**Example:**
- Invoice: $1,200 at rate 110 = ৳ 1,32,000
- Payment received: $1,200 at rate 112 (rate increased) = ৳ 1,34,400
- Exchange Gain: ৳ 2,400
- Recorded in income as "Foreign Exchange Gain"

**Multi-Currency Reporting:**
- Reports can be generated in any currency
- Dropdown: "View report in: BDT / USD / GBP"
- All amounts converted using latest exchange rate
- Note displayed: "Converted at rate X on date Y"

## Financial Management - Part B (Expenses, Commissions, Reporting & Reconciliation)

---

## 7. EXPENSE MANAGEMENT

### 7.1 Expense Entity Structure

**expenses** Table

**Core Fields:**
- `id`, `agency_id`, `branch_id`
- `expense_number` (auto-generated: EXP-DKA-2025-00089)
- `expense_category_id` (FK to expense_categories)
- `expense_type` (Operational, Staff, Marketing, Travel, Office Supplies, Professional Fees, Other)

**Expense Details:**
- `vendor_id` (nullable FK to vendors table)
- `vendor_name` (denormalized, can be free text if no vendor record)
- `description` (rich text - what was purchased/paid for)
- `expense_date` (when expense incurred)
- `amount`, `currency`
- `exchange_rate` (if foreign currency)
- `amount_in_base_currency`
- `tax_amount`, `tax_percentage` (if VAT applicable)

**Payment Information:**
- `payment_method` (Cash, Bank Transfer, Card, Cheque, bKash, Nagad, Due/Payable)
- `payment_status` (Pending, Paid, Partially Paid, Overdue)
- `paid_date`, `payment_reference`
- `paid_from_account_id` (FK to accounts - which account was debited)

**Approval Workflow:**
- `approval_status` (Draft, Pending Approval, Approved, Rejected, Cancelled)
- `submitted_by_user_id`, `submitted_at`
- `approved_by_user_id`, `approved_at`
- `rejection_reason` (if rejected)
- `requires_approval` (boolean - based on amount threshold)

**Categorization:**
- `is_billable` (boolean - can this be billed to a client? e.g., courier cost for student documents)
- `billable_to_student_id` (nullable FK if billable)
- `invoice_id` (nullable FK - if billed, which invoice)
- `project_id` (nullable FK - if expense for specific project)
- `is_recurring` (boolean)
- `recurrence_pattern` (JSON - for recurring expenses like rent)

**Attachments:**
- `receipt_document_id` (FK to documents - scanned receipt/invoice)
- `has_receipt` (boolean flag)

**Accounting:**
- `account_id` (FK to accounts - expense account: Rent, Utilities, etc.)
- `is_posted` (boolean - posted to accounting, immutable after)

**Metadata:**
- `notes` (internal notes)
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

### 7.2 Expense Categories

**expense_categories** Table

**Schema:**
- `id`, `agency_id`
- `category_name` (Rent, Utilities, Salaries, Marketing, Travel, etc.)
- `category_code` (RENT, UTIL, SAL, MRKT, TRVL)
- `parent_category_id` (nullable FK - hierarchical categories)
- `account_id` (FK to chart of accounts - default account for this category)
- `requires_approval` (boolean - expenses in this category need approval)
- `approval_threshold` (amount above which approval needed, e.g., > ৳ 10,000)
- `is_active`, `created_at`, `updated_at`

**Predefined Categories (Seeded for Bangladesh Consultancy):**

**1. Office & Rent (5200 series)**
- Office Rent
- Security Deposit
- Office Maintenance
- Cleaning Services

**2. Utilities (5300 series)**
- Electricity
- Water
- Internet & Telephone
- Gas

**3. Salaries & Benefits (5000 series)**
- Monthly Salaries (links to payroll, covered in HRM)
- Bonuses
- Overtime
- Staff Welfare

**4. Marketing & Advertising (5400 series)**
- Facebook Ads
- Google Ads
- Print Media (Newspapers, Magazines)
- Outdoor Advertising (Billboards, Banners)
- Event Sponsorships
- Education Fair Booth
- Promotional Materials (Brochures, Flyers)
- Website Maintenance
- SEO/SEM Services

**5. Travel & Conveyance (5600 series)**
- Staff Transportation
- Fuel
- Vehicle Maintenance
- Parking
- Client Visit Travel
- Conference/Training Travel
- International Travel (university visits)

**6. Office Supplies (5500 series)**
- Stationery
- Printing & Photocopying
- Furniture
- Equipment (Computers, Printers)
- Software Subscriptions (non-Meridian)

**7. Professional Fees (5700 series)**
- Legal Fees
- Accounting/Audit Fees
- Consultancy Fees
- Visa Fees (for staff business travel)
- Trademark/Registration Fees

**8. Communication (5300 series)**
- Mobile Bills
- Courier & Postal
- SMS Credits (for student communication)

**9. Banking & Finance (5800 series)**
- Bank Charges
- Payment Gateway Fees
- Loan Interest
- Exchange Loss

**10. Miscellaneous (6000 series)**
- Repairs & Maintenance
- Insurance (Office, Employee)
- Tea/Coffee/Refreshments
- Staff Training
- Recruitment Costs
- Depreciation (auto-calculated)

### 7.3 Expense Creation & Submission

**Access Points:**
1. Main navigation → Expenses → "Add Expense"
2. Quick add widget (for frequent small expenses)
3. From mobile app (staff can submit on-the-go)

**Expense Submission Form:**

**Step 1: Expense Details**

**Basic Information:**
- Expense Date: Date picker (defaults to today, can backdate)
- Expense Category: Dropdown (hierarchical, searchable)
  - Shows: Category Name with icon
  - If category has subcategories: Expandable tree
- Description: Rich text area (required)
  - Placeholder: "e.g., Facebook Ads campaign for January, targeting Dhaka students"
- Amount: Number input (required)
- Currency: Dropdown (defaults to BDT)
- VAT/Tax: Checkbox "VAT applicable" (if checked, auto-calculates 15%)
  - Editable percentage input

**Vendor Information:**
- Vendor: Autocomplete dropdown (searches existing vendors)
  - If vendor not found: "Add New Vendor" inline button
    - Quick add: Vendor Name, Phone, Email (minimal)
  - Or free text if one-time vendor

**Payment Details:**
- Payment Method: Dropdown (Cash, Bank Transfer, Card, bKash, Nagad, Cheque, On Credit/Due)
- If "Cash": Select cash account (Petty Cash, Cash on Hand)
- If "Bank Transfer": Select bank account, add reference number
- If "bKash/Nagad": Add transaction ID
- If "Cheque": Cheque number, bank, date
- If "On Credit/Due": Payment due date (creates payable)
- Payment Status: Auto-set based on method
  - Cash/Transfer/bKash/Nagad: Paid
  - On Credit: Pending
- Payment Date: Date picker (if paid)

**Step 2: Categorization & Assignment**

**Expense Assignment:**
- Branch: Dropdown (defaults to user's branch, Agency Owner can select any)
- Project: Dropdown (if expense related to specific project)
- Is Billable: Checkbox (can this be charged to a student?)
  - If Yes: Select Student (dropdown), Will be added to invoice (checkbox)

**Approval Requirement:**
- If expense amount > category threshold:
  - Display: "This expense requires approval from {Role}"
  - Approver: Auto-selected based on hierarchy (user's manager or Finance Manager)
  - Cannot be posted until approved

**Step 3: Attachments**

**Receipt Upload:**
- Drag-and-drop zone: "Upload receipt/invoice"
- Multi-file supported (front and back of receipt, multiple receipts)
- File types: PDF, JPG, PNG
- For each file: Auto-tagged as "Receipt - {Expense Category} - {Date}"

**Step 4: Review & Submit**

**Summary Panel:**
- Expense Category: {Category Name}
- Amount: ৳ X + VAT ৳ Y = Total ৳ Z
- Paid via: {Method}
- Receipt: Attached ✓ or Missing ⚠️
- Requires Approval: Yes/No

**Actions:**
- Save as Draft (can edit later)
- Submit for Approval (if requires approval)
- Post Expense (if no approval required or user has authority)

**On Submit:**

1. **Expense Record Created:**
   - Status: Draft / Pending Approval / Approved (based on rules)
   - Expense number assigned

2. **If Requires Approval:**
   - Notification to approver: "Expense approval needed: EXP-DKA-2025-00089 for ৳ X by {User}"
   - Email with expense details and receipt attachment
   - In-app notification with quick approve/reject actions

3. **If Auto-Approved or No Approval Required:**
   - Status: Approved
   - If payment method = Paid: Accounting entry created
     - Debit: Expense Account (e.g., 5400 Marketing Expense)
     - Credit: Cash/Bank Account

4. **Activity Logged:**
   - "Expense submitted: {Category} - ৳ X"
   - On user's activity log
   - On branch expense timeline

5. **User Redirected:**
   - To expense detail page
   - Success message: "Expense submitted successfully!" or "Expense pending approval"

### 7.4 Expense Approval Workflow

**Approval Rules (Configurable):**

**Settings → Finance → Expense Approval Rules**

**Configuration:**
- Approval Matrix:
  - Amount Range: ৳ 0 - 5,000 → Auto-Approved (no approval needed)
  - Amount Range: ৳ 5,001 - 50,000 → Requires Manager Approval
  - Amount Range: ৳ 50,001 - 2,00,000 → Requires Finance Manager Approval
  - Amount Range: > ৳ 2,00,000 → Requires Branch Manager + Agency Owner Approval (multi-level)
- Category-specific rules:
  - Marketing expenses > ৳ 10,000 → Requires Marketing Manager approval
  - Salaries/Bonuses → Always requires HR Manager + Branch Manager
- Role-based exemptions:
  - Branch Manager: Auto-approved up to ৳ 1,00,000
  - Agency Owner: Auto-approved (all amounts)

**Approval Interface:**

**Page:** `/expenses/approvals` (Finance Manager/Branch Manager view)

**Pending Approvals Dashboard:**
- Count badge: "12 Pending Approvals"
- List view (table):

| Expense # | Date | Category | Description | Amount | Submitted By | Branch | Receipt | Actions |
|-----------|------|----------|-------------|--------|--------------|--------|---------|---------|
| EXP-DKA-2025-00089 | 18 Jan | Marketing | Facebook Ads Jan | ৳ 45,000 | Sadia Islam | Dhaka | ✓ | Approve / Reject / View |

**Quick Actions (from list):**
- Approve: Click "Approve" button
  - Inline approval (no modal for quick processing)
  - Expense status → Approved
  - Submitted user notified
  - Accounting entry posted
- Reject: Opens rejection modal
  - Rejection Reason: Dropdown (Insufficient Documentation, Exceeds Budget, Unauthorized, Duplicate, Other)
  - Comments: Text area (required)
  - Submit Rejection
  - Expense status → Rejected
  - Submitted user notified with reason
  - Can be resubmitted after corrections

**Detailed View & Approval:**
- Click "View" or expense number → Opens expense detail page
- Shows all expense information, attached receipts (inline preview)
- Approval panel:
  - Approver notes: Text area (optional)
  - "Approve" button (green, prominent)
  - "Reject" button (red)
  - "Request More Info" button (sends notification to submitter)

**Multi-Level Approval:**
- If expense requires multiple approvals:
  - Approval status shows: "Approved by Finance Manager, pending Branch Manager approval"
  - Each approver sees in their queue
  - Sequential approval (Finance → Branch Manager → Owner) or Parallel (any can approve, needs all)

**Bulk Approval:**
- Select multiple expenses (checkboxes)
- "Approve Selected" button
- Confirmation: "Approve {X} expenses totaling ৳ {Y}?"
- All approved in batch

### 7.5 Expense Detail View

**Page:** `/expenses/{id}`

**Header:**
- Expense Number: EXP-DKA-2025-00089
- Status Badges: Approval Status (Approved, Pending, Rejected), Payment Status (Paid, Pending)
- Amount: ৳ 45,000 (large, prominent)
- Category Badge

**Actions Bar:**
- Edit (if status = Draft or Rejected)
- Submit for Approval (if Draft)
- Approve/Reject (if pending and user is approver)
- Mark as Paid (if payment status = Pending)
- Attach Receipt (if missing)
- Convert to Invoice (if billable)
- Delete (if Draft)
- Duplicate (create similar expense)
- View PDF (printable expense report)

**Main Content (Two Columns):**

**Left Column: Expense Information**

**Details Card:**
- Expense Date: 18 Jan 2025
- Category: Marketing → Digital Marketing → Facebook Ads
- Description: {Rich text display}
- Branch: Dhaka
- Project: (if linked) "Q1 Marketing Campaign" (link)
- Billable: Yes → Billed to Student {Name} via Invoice INV-XXX (link)

**Financial Breakdown:**
- Subtotal: ৳ 45,000
- VAT (15%): ৳ 6,750
- Total: ৳ 51,750

**Vendor Information:**
- Vendor: Facebook Ads (Meta Platforms)
- Vendor Contact: (if in system)

**Payment Details:**
- Payment Method: bKash
- Transaction ID: BKJ123XYZ
- Paid From: bKash Business Account
- Payment Date: 18 Jan 2025
- Payment Status: Paid

**Accounting:**
- Expense Account: 5410 - Digital Marketing
- Debit: ৳ 51,750
- Credit Account: 1200 - bKash Business Account
- Posted: Yes (on 18 Jan 2025)

**Attachments:**
- Receipt 1: facebook-invoice-jan2025.pdf (Download, Preview)
- Receipt 2: bkash-screenshot.jpg (Download, Preview)
- "Add Attachment" button

**Right Column: Approval & Activity**

**Approval Workflow Card:**
- Submitted by: Sadia Islam (Marketing Manager) on 18 Jan 10:30 AM
- Approver: Fahim Ahmed (Finance Manager)
- Approval Status: Approved
- Approved on: 18 Jan 3:45 PM
- Approver Notes: "Verified against campaign budget. Approved."

**Timeline:**
- Expense created by Sadia Islam
- Receipt uploaded
- Submitted for approval
- Approved by Fahim Ahmed
- Payment recorded
- Expense posted to accounting
- (If billable) Added to invoice INV-XXX

**Related Transactions:**
- Invoice: INV-DKA-2025-00234 (if billable and invoiced)
- Project: Q1 Marketing Campaign (if linked)

### 7.6 Expense List & Reporting

**Page:** `/expenses`

**Filters:**
- Date Range: This Month (default), Last Month, Last Quarter, This Year, Custom
- Approval Status: All, Pending, Approved, Rejected
- Payment Status: All, Paid, Pending
- Category: Multi-select (with hierarchy)
- Branch: Multi-select
- Submitted By: User selector
- Amount Range: Min-Max
- Has Receipt: Yes/No
- Is Billable: Yes/No

**Summary Cards (Top):**
- Total Expenses (This Month): ৳ X,XXX,XXX
- Pending Approval: ৳ Y,YYY,YYY ({count} expenses)
- Unpaid Expenses: ৳ Z,ZZZ,ZZZ
- Top Category: {Category Name} (৳ A,AAA,AAA)

**List View (Table):**

| Expense # | Date | Category | Description | Vendor | Amount | Status | Payment | Submitted By | Receipt | Actions |
|-----------|------|----------|-------------|--------|--------|--------|---------|--------------|---------|---------|
| EXP-DKA-2025-00089 | 18 Jan | Marketing | Facebook Ads | Meta | ৳ 51,750 | Approved | Paid | Sadia | ✓ | View/Edit |

**Sortable Columns:** Date, Amount, Category, Status
**Exportable:** Excel, CSV, PDF

**Grouped View:**
- Group by: Category, Branch, Month, Vendor
- Shows subtotals per group

**Chart View:**
- Expense Trend: Line chart (monthly expenses over last 12 months)
- Category Breakdown: Pie chart (% of total expenses by category)
- Branch Comparison: Bar chart (expenses per branch)

### 7.7 Recurring Expenses

**Use Case:** Monthly rent, annual license fees, quarterly taxes, utility bills.

**recurring_expenses** Table

**Schema:**
- Similar to recurring_invoices (Response 6-A)
- `id`, `agency_id`, `branch_id`, `expense_category_id`
- `expense_template_name` (e.g., "Monthly Office Rent - Dhaka")
- `vendor_id`, `description`, `amount`, `currency`
- `recurrence_pattern` (monthly, quarterly, annually)
- `start_date`, `end_date`, `next_expense_date`
- `auto_approve` (boolean - if true, auto-approves generated expenses)
- `auto_pay` (boolean - if true, marks as paid automatically - for auto-debits)
- `payment_method`, `paid_from_account_id`
- `is_active`, `created_at`, `updated_at`

**Setup Interface:**

**Page:** Expenses → "Set Up Recurring Expense"

**Form:**
1. Expense Details: Category, Vendor, Description, Amount
2. Recurrence: Frequency (Monthly, Quarterly, Annually), Start Date, End After
3. Automation:
   - Auto-Approve: Checkbox (if enabled, bypasses approval workflow)
   - Auto-Mark as Paid: Checkbox (if payment auto-debited from bank, like rent)
   - Payment Method & Account
4. Notifications: Notify {User} when expense auto-created

**Auto-Generation:**
- Daily cron job
- Generates expense record on `next_expense_date`
- If auto_approve: Status = Approved
- If auto_pay: Payment Status = Paid, accounting entry posted
- Else: Status = Pending Approval
- Notification sent to Finance Manager

**Management:**
- Page: Expenses → Recurring Expenses
- List of active recurring expenses
- Actions: Pause, Edit, Cancel, Generate Now

---

## 8. COMMISSION CALCULATION ENGINE

### 8.1 Commission Philosophy (Pod-Based Revenue Sharing)

**Core Principle:** Revenue from each successful student enrollment is shared among the stewardship pod members based on pre-defined split percentages.

**Commission Eligibility Criteria:**
1. Student must reach "Commission Eligible" milestone (configurable):
   - Default: Visa Approved + Full Payment Received
   - Alternative: Student Traveled (more conservative)
   - Alternative: University Enrollment Confirmed
2. Commission calculated on "Commission Base Amount" (configurable):
   - Option A: Total Service Fee Paid by Student
   - Option B: Total Service Fee - Expenses
   - Option C: Fixed amount per successful visa
   - Option D: University Partnership Commission (if applicable)

**Commission Distribution:** Based on stewardship pod roles and contribution.

### 8.2 Commission Structure Configuration

**Settings → Finance → Commission Settings**

**Global Commission Settings:**

**1. Eligibility Milestone:**
- Trigger Event: Dropdown (Visa Approved, Student Traveled, Full Payment Received, Custom Workflow)
- Additional Conditions: Checkboxes
  - Full service fee paid: Required/Not Required
  - No refund issued: Required
  - Student status: Must be "Alumni" or "Active"

**2. Commission Base Calculation:**
- Base Amount: Radio buttons
  - Total Service Fee Received (from student)
  - Service Fee - Direct Costs (deduct application fees paid to universities, courier costs, etc.)
  - Flat Rate per Successful Visa (e.g., ৳ 10,000 per visa regardless of service fee)
- Include University Commission: Checkbox (add university partnership commission to base)

**3. Default Pod Split Percentages:**

**Template: "Standard Study Abroad - Full Service"**

| Role | Default % | Adjustable | Min % | Max % |
|------|-----------|------------|-------|-------|
| Primary Counselor | 40% | Yes | 30% | 60% |
| Tele-Counselor (Lead Source) | 10% | Yes | 5% | 20% |
| Application Manager | 25% | Yes | 15% | 35% |
| Document Officer | 5% | Yes | 0% | 15% |
| Branch Manager | 15% | No | 15% | 15% |
| Agency Owner | 5% | No | 5% | 5% |
| **Total** | **100%** | - | - | - |

**Multiple Templates:**
- Create different templates for different service types:
  - "Visa Only Service" (different split, no application manager)
  - "IELTS Preparation" (flat fee to instructor)
  - "Migration Service" (higher split to legal specialist)

**4. Payment Terms:**
- Commission Payment Frequency: Dropdown (Monthly, Quarterly, On Student Departure, On Demand)
- Payment Method: Salary Addition / Separate Payout / Bank Transfer
- Minimum Payout Threshold: ৳ X (if commission < threshold, rolls over to next period)

**5. Deductions & Adjustments:**
- Withholding for Refund Risk: % (hold X% of commission for 90 days in case of refund)
- Early Withdrawal Penalty: If student withdraws before visa, commission clawback % applied

### 8.3 Commission Records & Tracking

**commissions** Table

**Schema:**
- `id`, `agency_id`, `branch_id`, `student_id`, `invoice_id` (nullable)
- `commission_code` (unique: COM-STD-DKA-2025-0123-001)
- `commission_type` (Service Fee, University Partnership, Referral Bonus, Other)
- `commission_base_amount` (amount on which commission calculated)
- `total_commission_amount` (sum of all pod member commissions)
- `currency`, `exchange_rate`, `amount_in_base_currency`

**Eligibility & Status:**
- `eligibility_event` (what triggered commission: Visa Approved, Student Traveled, etc.)
- `eligibility_date` (when student became eligible)
- `commission_status` (Pending, Calculated, Approved, Paid, Cancelled, Clawed Back)
- `approved_by_user_id`, `approved_at`
- `paid_date`, `payment_reference`

**Metadata:**
- `created_at`, `updated_at`, `deleted_at`
- `notes` (internal notes about special adjustments)

**commission_splits** Table (Breakdown per Pod Member)

**Schema:**
- `id`, `commission_id` (FK)
- `user_id` (FK - pod member receiving commission)
- `stewardship_role` (role in pod: Primary Counselor, Application Manager, etc.)
- `split_percentage` (e.g., 40.00)
- `commission_amount` (calculated: base × percentage)
- `adjustment_amount` (manual adjustment, positive or negative)
- `final_amount` (commission_amount + adjustment_amount)
- `withholding_amount` (if withholding policy applies)
- `payable_amount` (final_amount - withholding_amount)
- `payment_status` (Pending, Paid, On Hold, Cancelled)
- `paid_date`, `paid_via` (Salary Addition, Bank Transfer, Cash)
- `payment_reference`
- `notes`
- `created_at`, `updated_at`

### 8.4 Commission Calculation Workflow

**Trigger:** Student status changes to "Commission Eligible" (via workflow or manual)

**Automatic Commission Calculation:**

**Step 1: Detect Eligibility**
- Workflow monitors student status changes
- When student reaches "Visa Approved" status:
  - Check conditions:
    - Is full payment received? (if required)
    - Is student status = Alumni or Active?
    - Has refund been issued? (disqualifies if yes)
  - If all conditions met: Trigger commission calculation

**Step 2: Calculate Commission Base**
- Retrieve student's total service fee: ৳ 1,50,000
- If setting = "Deduct Direct Costs":
  - Query expenses marked as billable to this student
  - Total costs: ৳ 10,000 (application fees, courier)
  - Commission Base: ৳ 1,50,000 - ৳ 10,000 = ৳ 1,40,000
- Else: Commission Base = ৳ 1,50,000

**Step 3: Identify Stewardship Pod**
- Query active stewardships for student where `is_active = true`
- Pod members:
  - Sadia Islam: Primary Counselor
  - Rahim Ahmed: Tele-Counselor (sourced lead)
  - Fahim Khan: Application Manager
  - Tasnia Sultana: Branch Manager

**Step 4: Apply Split Template**
- Retrieve commission template: "Standard Study Abroad - Full Service"
- Map pod roles to template percentages:
  - Sadia (Primary Counselor): 40% → ৳ 56,000
  - Rahim (Tele-Counselor): 10% → ৳ 14,000
  - Fahim (Application Manager): 25% → ৳ 35,000
  - Tasnia (Branch Manager): 15% → ৳ 21,000
  - Agency Owner (auto-added): 5% → ৳ 7,000
  - Document Officer role not filled: 5% → Redistributed to Primary Counselor or pool

**Redistribution Logic (if pod incomplete):**
- Option A: Unused % goes to Agency Owner (default)
- Option B: Redistributed proportionally among existing pod members
- Configurable in settings

**Step 5: Create Commission Records**
- Create commission master record:
  - Commission Base: ৳ 1,40,000
  - Total Commission: ৳ 1,33,000 (95%, 5% unfilled)
  - Status: Calculated
- Create commission_splits for each member:
  - 4 splits (Sadia, Rahim, Fahim, Tasnia) + 1 for Owner
  - Each with calculated amounts
  - Payment Status: Pending

**Step 6: Apply Withholding (if configured):**
- If setting = "Withhold 20% for 90 days":
  - Each split's withholding_amount = commission_amount × 20%
  - Payable_amount = commission_amount × 80%
  - Withholding released after 90 days if no refund

**Step 7: Notifications**
- Email to all pod members: "Commission Eligible: {Student Name} - Your Share: ৳ X"
- Email to Finance Manager: "New commission calculated: COM-XXX for approval"
- In-app notifications with link to commission detail

**Step 8: Approval (if required):**
- If commission amount > threshold (e.g., > ৳ 50,000 total): Requires approval
- Finance Manager or Branch Manager reviews
- Approval interface shows:
  - Student details, service details, payment history
  - Commission breakdown with all splits
  - Actions: Approve, Adjust, Reject
- On approval: Status → Approved, ready for payment

### 8.5 Commission Adjustment & Exceptions

**Use Cases:**
- Pod member went above and beyond: Give bonus
- Pod member underperformed: Reduce share
- Dispute resolution: Adjust splits after mediation
- Partial credit: Member left mid-process, credit partial work

**Commission Adjustment Interface:**

**From Commission Detail → "Adjust Splits" button**

**Adjustment Modal:**
- Shows current splits in table
- Each row:
  - User Name, Role, Original %, Original Amount
  - Adjustment Type: Dropdown (Bonus, Penalty, Reallocation, Override)
  - Adjustment %: Input (positive or negative)
  - Adjusted Amount: Auto-calculated
  - Reason: Text area (required)
- Total commission amount: Remains same (unless override)
- Save Adjustments

**On Save:**
- `adjustment_amount` updated in commission_splits
- `final_amount` recalculated
- Activity logged: "Commission adjusted by {User}: {Reason}"
- Affected users notified: "Your commission for {Student} has been adjusted to ৳ X. Reason: {Reason}"

**Override Total Commission:**
- Checkbox: "Override Total Commission Amount"
- Input: New total (can be higher or lower than calculated)
- Reason: Required
- Use case: Special deal, agency owner discretion, dispute settlement

### 8.6 Commission Payment Processing

**Payment Methods:**

**Option 1: Include in Monthly Salary (Default)**
- Commission amounts accumulate in user's "Commission Payable" account
- During payroll processing (HRM), commissions added to salary
- Shown as separate line item in payslip: "Commission: ৳ X"

**Option 2: Separate Payout**
- Finance Manager initiates commission payout (monthly, quarterly)
- Batch payment process
- Each user receives bank transfer for total commissions

**Option 3: On-Demand**
- User requests commission withdrawal from their dashboard
- If amount > minimum threshold: Processed within 7 days
- Payment via bank transfer or bKash

**Commission Payout Workflow:**

**Page:** Finance → Commissions → "Process Payouts"

**Filters:**
- Status: Approved (default)
- Payment Status: Pending
- Date Range: Eligible before {Date}
- Users: Multi-select (or All)
- Branch: Multi-select

**Payout Summary:**
- Total Payable: ৳ X,XXX,XXX
- Number of Recipients: 45 staff
- Breakdown by branch, by user (expandable)

**Action: "Generate Payout Batch"**

**Payout Batch Creation:**
- Batch Name: Auto-generated "Commission Payout - Jan 2025"
- Batch Date: Today
- Payment Method: Dropdown (Bank Transfer, bKash, Cash, Add to Salary)
- List of users with amounts
- Option to exclude individuals (uncheck)
- "Process Payout" button

**On Process:**
1. For each user:
   - Create payment record (in payments table or separate commission_payments)
   - Update commission_splits: `payment_status = Paid`, `paid_date = today`
   - If bank transfer: Generate transfer file (CSV for bank upload)
   - If bKash: Queue bKash payout API calls (if integrated)
   - If salary: Flag for inclusion in next payroll

2. Accounting entries:
   - Debit: Commission Expense (5100)
   - Credit: Bank Account / bKash Account / Salaries Payable

3. Notifications:
   - Email to each user: "Commission paid: ৳ X transferred to your account {Account #}"
   - Receipt/statement showing all commissions paid in this batch

4. Batch record created:
   - `commission_payout_batches` table
   - Batch ID, date, total amount, payment method, processed by, status

**Commission Payment History:**
- User profile → Earnings → Commission History
- Shows all commissions earned:
  - Date Eligible, Student Name, Service Type, Amount, Paid Date, Status
- Filter: Last 30 days, Last Quarter, Last Year, All Time
- Export to Excel

### 8.7 Commission Reporting & Analytics

**Individual User View (Dashboard Widget):**

**"My Commission Summary"**
- This Month Earned: ৳ X (pending approval)
- This Month Paid: ৳ Y
- Total Pending: ৳ Z
- Next Payout Date: 1 Feb 2025
- Link: "View Details"

**Detailed Commission Report (User):**
- List of all students for whom user earned commission
- Each entry:
  - Student Name, Service, Visa Approval Date
  - Commission Status, User's Share, Payment Status
  - Actions: View Student, View Commission Detail

**Manager/Owner View:**

**Page:** Reports → Commission Reports

**Report Types:**

**1. Commission Summary by Period:**
- Date Range selector
- Metrics:
  - Total Commissions Paid: ৳ X,XXX,XXX
  - Total Commissions Pending: ৳ Y,YYY,YYY
  - Number of Eligible Students: 150
  - Average Commission per Student: ৳ Z,ZZZ
- Breakdown table:
  - By User: Name, Total Earned, Total Paid, Pending, Avg per Student
  - By Branch: Branch, Total, Paid, Pending
  - By Service Type: Service, Total, Count

**2. Top Earners Report:**
- Leaderboard (gamification):
  - Rank, User Name, Total Commissions (This Month/Quarter/Year)
  - Visual: Bar chart
- Filterable by branch, service type, time period

**3. Commission Efficiency Report:**
- Shows conversion rate and commission efficiency:
  - User, Leads Handled, Students Enrolled, Visa Approved, Commission Earned, Commission per Lead
- Helps identify high performers

**4. Commission Aging Report:**
- Shows pending commissions by age:
  - Pending 0-30 days: ৳ X ({count} commissions)
  - Pending 31-60 days: ৳ Y
  - Pending 61-90 days: ৳ Z
  - Pending > 90 days: ৳ A (requires attention)
- Drill-down to see individual commissions

**5. Withholding Report:**
- Shows withheld commissions and release dates:
  - User, Student, Amount Withheld, Release Date, Status
- Automated release on due date (if no refund)

**Export Options:** Excel, CSV, PDF

---

## 9. BANK RECONCILIATION

### 9.1 Reconciliation Purpose & Workflow

**Purpose:** Match internal payment/expense records with actual bank/bKash/Nagad account statements to ensure accuracy and detect discrepancies.

**Frequency:** Monthly (minimum), Weekly (recommended), Daily (for high-volume agencies)

### 9.2 Bank Reconciliation Interface

**Page:** Finance → Bank Reconciliation

**Account Selection:**
- Dropdown: Select Account to Reconcile
  - Lists all accounts: Bank Accounts, bKash, Nagad, Cash Accounts
- Date Range: Month selector (default: Last month, can select custom range)

**Reconciliation Dashboard:**

**Account Summary:**
- Account: Standard Chartered Bank - BDT Account (Acc# XXXX1234)
- Period: 1 Jan 2025 - 31 Jan 2025
- Opening Balance (from last reconciliation): ৳ 5,00,000
- Closing Balance (from statement): ৳ 7,50,000
- Expected Closing Balance (from system): ৳ 7,45,000
- **Difference: ৳ 5,000** (highlighted red if non-zero)

**Reconciliation Method:**

**Option 1: Manual Matching (Default)**

**Two-Panel Layout:**

**Left Panel: System Transactions (from Meridian)**
- List of all payments & expenses from this account in date range
- Columns: Date, Type (Payment/Expense), Reference (Invoice/Expense #), Description, Debit, Credit, Reconciled (Checkbox)
- Status: Reconciled ✓ (green) / Unreconciled (gray)

**Right Panel: Bank Statement Entries (Imported or Manual)**
- Import Statement: Button (Upload CSV/Excel from bank)
  - Template: Date, Description, Debit, Credit, Balance
  - Map columns interface
- Or manually enter: Add row, input data
- Columns: Date, Description, Debit, Credit, Matched (icon)

**Matching Process:**
1. Finance Manager reviews both lists side-by-side
2. For each bank entry, finds corresponding system transaction
3. Clicks checkbox on system transaction to mark as reconciled
4. Or drag bank entry to system transaction (visual matching)
5. Matched items turn green, checkbox auto-selected
6. System transaction shows: "Matched with bank entry on {Date}"

**Auto-Matching (Smart Matching):**
- "Auto-Match" button
- System compares:
  - Date (within ±2 days tolerance)
  - Amount (exact match)
  - Description/Reference (fuzzy match)
- Suggests matches: "95% confidence: {System Transaction} ↔ {Bank Entry}"
- User reviews suggestions, confirms or rejects
- Confirmed matches marked reconciled

**Discrepancies:**
- After matching, system shows unmatched items:
  - **In System but Not in Bank:** Transactions recorded in Meridian but not in bank statement
    - Possible reasons: Check not cleared, bank processing delay, error in Meridian
    - Action: Investigate, or mark as "Bank Lag" (will appear in next period)
  - **In Bank but Not in System:** Bank transactions not recorded in Meridian
    - Possible reasons: Bank charges, interest earned, unrecorded transaction, theft/fraud
    - Action: Create adjustment entry in Meridian, investigate

**Adjustment Entries:**
- From discrepancy list, click "Create Adjustment"
- Form:
  - Type: Dropdown (Bank Charge, Interest Income, Unrecorded Payment, Error Correction, Other)
  - Amount: Pre-filled from bank entry
  - Description: Pre-filled, editable
  - Account: Expense or Income account
  - Create button
- On create:
  - Transaction created in system
  - Auto-matched with bank entry
  - Reconciliation difference reduced

**Finalize Reconciliation:**
- When difference = ৳ 0 (all matched or explained):
  - "Finalize Reconciliation" button becomes active
  - Click to finalize
  - Modal: "Mark this reconciliation as complete for {Account} for period {Date Range}?"
  - Confirmation
- On finalize:
  - `bank_reconciliations` table record created:
    - Account, Period, Opening Balance, Closing Balance, Reconciled By, Reconciled At, Status: Completed
  - All matched transactions flagged: `is_reconciled = true`
  - Closing balance becomes opening balance for next period
  - Reconciliation locked (cannot edit matched transactions without unlocking)
  - Activity logged
  - Notification to Finance Manager: "Reconciliation completed for {Account}"

**Option 2: Automatic Reconciliation (Bank API Integration)**

**For Banks with API:**
- Some banks (and bKash/Nagad) offer transaction APIs
- Settings → Integrations → Banking → Add Bank API
- Configuration:
  - Bank Name, API Credentials
  - Auto-fetch frequency: Daily
- System fetches transactions daily
- Auto-matches with system records
- Discrepancies flagged for review
- Finance Manager reviews flagged items, finalizes reconciliation

**Reconciliation Report:**
- Page: Finance → Reports → Reconciliation Reports
- List of all reconciliations: Account, Period, Status (Complete, In Progress, Pending)
- Click to view: Detailed reconciliation report (PDF exportable)
- Shows: All matched items, discrepancies, adjustments, final balance

---

## 10. PETTY CASH MANAGEMENT

### 10.1 Petty Cash System

**Purpose:** Track small, day-to-day cash expenses (tea/coffee, courier, small office supplies) without formal approval workflow.

**petty_cash_accounts** Table
- `id`, `agency_id`, `branch_id`
- `account_name` (e.g., "Dhaka Office Petty Cash")
- `account_code` (PC-DKA-001)
- `custodian_user_id` (FK - who manages this petty cash, usually receptionist or admin)
- `opening_balance`, `current_balance`
- `maximum_balance` (replenishment threshold: e.g., ৳ 10,000 max)
- `minimum_balance` (alert threshold: e.g., ৳ 1,000 min, below which alert for replenishment)
- `is_active`, `created_at`, `updated_at`

**petty_cash_transactions** Table
- `id`, `petty_cash_account_id`
- `transaction_type` (Disbursement, Replenishment)
- `amount`, `balance_after`
- `description`, `category` (Tea/Coffee, Courier, Supplies, Transport, Other)
- `receipt_available` (boolean), `receipt_document_id` (FK)
- `approved_by_user_id` (nullable - if large amount, requires approval)
- `transaction_date`, `recorded_by_user_id`
- `notes`, `created_at`, `updated_at`

### 10.2 Petty Cash Interface

**Page:** Finance → Petty Cash → {Account}

**Dashboard:**
- Account Name: Dhaka Office Petty Cash
- Custodian: Tasnia Sultana
- Current Balance: ৳ 3,250
- Opening Balance: ৳ 10,000
- Total Disbursed (This Month): ৳ 6,750
- Status: Active (green) / Low Balance (yellow if < min) / Critical (red)

**Record Disbursement:**
- Quick-add form (always visible at top):
  - Amount: Input
  - Category: Dropdown
  - Description: Text input
  - Receipt: Upload (optional)
  - "Record" button
- On record:
  - Transaction created
  - Current balance reduced
  - Activity logged
  - If balance < minimum: Alert to custodian & Finance Manager "Petty cash low, replenish soon"

**Transaction List:**
- Table: Date, Description, Category, Amount, Balance After, Receipt, Recorded By
- Filter: Date Range, Category

**Replenishment:**
- "Replenish Petty Cash" button
- Modal:
  - Replenishment Amount: Input (defaults to max - current)
  - Replenished From Account: Dropdown (Main Cash Account, Bank)
  - Payment Method: Cash withdrawal from bank / Transfer from main cash register
  - Approved By: User selector (usually Branch Manager)
  - Receipt/Withdrawal Slip: Upload
  - "Replenish" button
- On replenish:
  - Petty cash balance increased
  - Expense created (or transfer entry): Debit Petty Cash, Credit Source Account
  - Transaction logged
  - Custodian notified

**Petty Cash Reconciliation:**
- Periodically (weekly/monthly), custodian physically counts cash
- "Reconcile Petty Cash" button
- Form:
  - Physical Count: Input actual cash on hand
  - System Balance: Display (from records)
  - Difference: Auto-calculated
  - If difference ≠ 0:
    - Explanation: Text area (cash over/short reason)
    - Adjustment: Create adjustment entry (Cash Over/Short account)
  - "Complete Reconciliation" button
- Reconciliation logged, Finance Manager notified if discrepancy > threshold

---

## 11. FINANCIAL REPORTING & ANALYTICS

### 11.1 Dashboard Financial Widgets

**For Agency Owner:**
- Total Revenue (This Month / YTD): ৳ X,XXX,XXX with % change vs last period
- Total Expenses (This Month / YTD): ৳ Y,YYY,YYY
- Net Profit (This Month / YTD): ৳ Z,ZZZ,ZZZ with profit margin %
- Outstanding Receivables: ৳ A,AAA,AAA (aging: current, 30+, 60+, 90+ days)
- Commission Payable: ৳ B,BBB,BBB

**Charts:**
- Revenue Trend: Line chart (last 12 months)
- Expense Breakdown: Pie chart (top 5 categories)
- Cash Flow: Bar chart (inflow vs outflow monthly)

**For Branch Manager:**
- Same as above, filtered to branch

**For Finance Manager:**
- Pending Approvals: Invoices, Expenses, Commissions (count badges, clickable)
- Bank Balances: List of all accounts with current balances
- Overdue Invoices: Count & amount
- Unreconciled Transactions: Count

### 11.2 Pre-Built Financial Reports

**Page:** Reports → Financial Reports

**Report Categories:**

**A. Revenue Reports**

**1. Revenue Summary Report**
- Date Range: Selector
- Grouping: By Branch / By Service Type / By Counselor / By Country / By Intake
- Metrics:
  - Total Revenue
  - Number of Students
  - Average Revenue per Student
  - Revenue by Payment Method
- Visualization: Bar charts, pie charts
- Export: Excel, PDF

**2. Invoice Aging Report**
- Shows all unpaid invoices grouped by age:
  - Current (not yet due): ৳ X
  - 1-30 days overdue: ৳ Y
  - 31-60 days overdue: ৳ Z
  - 61-90 days overdue: ৳ A
  - 90+ days overdue: ৳ B (bad debt risk)
- Drill-down to individual invoices
- Actions: Send bulk reminders, escalate to collections

**3. Payment Collection Report**
- Date Range: Selector
- Grouping: By Payment Method, By User (who collected), By Branch
- Shows:
  - Total Collected
  - Collection breakdown
  - Trend analysis (collection rate over time)

**4. Revenue Recognition Report** (Advanced)
- For accrual accounting
- Shows:
  - Revenue Earned (services delivered) vs Revenue Received (cash collected)
  - Deferred Revenue (cash received but service not yet delivered)
  - Accrued Revenue (service delivered but not yet invoiced/paid)

**B. Expense Reports**

**1. Expense Summary Report**
- Date Range, Grouping (Category, Branch, User, Vendor)
- Metrics:
  - Total Expenses
  - Breakdown by category
  - Budget vs Actual (if budgets set)
  - Top vendors by spend

**2. Budget Variance Report**
- Compare actual expenses vs budgeted amounts
- Show variance (over/under budget)
- Alert if any category > 10% over budget

**3. Vendor Spend Report**
- Total spend per vendor
- Payment history
- Outstanding payables

**C. Profitability Reports**

**1. Profit & Loss (P&L) Statement**
- Standard accounting P&L
- Structure:
  ```
  INCOME
    Service Revenue - Study Abroad        ৳ 50,00,000
    Service Revenue - Visa Consultation   ৳ 10,00,000
    Commission Revenue                    ৳ 5,00,000
    Other Income                          ৳ 1,00,000
    ----------------------------------------
    TOTAL INCOME                          ৳ 66,00,000
  
  EXPENSES
    Salaries & Benefits                   ৳ 20,00,000
    Commissions                           ৳ 8,00,000
    Rent                                  ৳ 3,00,000
    Marketing                             ৳ 5,00,000
    Utilities                             ৳ 1,00,000
    Office Supplies                       ৳ 50,000
    Professional Fees                     ৳ 1,00,000
    Banking & Finance Charges             ৳ 50,000
    Other Expenses                        ৳ 2,00,000
    ----------------------------------------
    TOTAL EXPENSES                        ৳ 41,00,000
  
  NET PROFIT                              ৳ 25,00,000
  Profit Margin                           37.88%
  ```
- Date Range: Monthly, Quarterly, Yearly, Custom
- Comparison: This Period vs Last Period, vs Same Period Last Year
- Branch-wise P&L (side-by-side columns)

**2. Cash Flow Statement**
- Categorized:
  - Operating Activities: Revenue collection, expense payments
  - Investing Activities: Asset purchases (equipment, furniture)
  - Financing Activities: Loans, owner withdrawals/contributions
- Net Cash Flow
- Opening Cash Balance + Net Cash Flow = Closing Cash Balance

**3. Branch Profitability Report**
- Each branch as separate P&L
- Shows which branches are profitable
- Contribution margin analysis

**D. Commission Reports**
- Already detailed in Section 8.7

**E. Tax/VAT Reports**

**1. VAT Summary Report**
- Period: Selector
- Shows:
  - Total Revenue Subject to VAT: ৳ X
  - VAT Collected (15%): ৳ Y
  - VAT Paid on Expenses: ৳ Z
  - Net VAT Payable: ৳ Y - Z
- Detailed transaction list (invoice-wise)
- Export format: Compatible with Bangladesh VAT filing requirements

**2. Tax Deducted at Source (TDS) Report** (if applicable)
- Shows TDS deducted from vendor payments (if agency required to deduct)
- Vendor-wise summary
- Export for government filing

**F. Account Balances & Ledgers**

**1. Trial Balance**
- Lists all accounts with debit and credit balances
- Ensures books balance (total debits = total credits)
- As of date: Selector

**2. General Ledger**
- Account-wise transaction detail
- Select account, date range
- Shows: Date, Transaction Type, Reference, Debit, Credit, Running Balance

**3. Account Statement**
- Similar to ledger but formatted like bank statement
- For any account: Cash, Bank, Receivables, Payables

### 11.3 Custom Report Builder

**Page:** Reports → Custom Report Builder

**Interface:**

**Step 1: Select Data Source**
- Entity: Dropdown (Invoices, Payments, Expenses, Students, Commissions, etc.)

**Step 2: Select Columns**
- Multi-select checklist: All available fields for selected entity
- Example for Invoices: Invoice #, Date, Student Name, Amount, Status, Branch, etc.
- Drag-and-drop to reorder columns

**Step 3: Apply Filters**
- Add filter rules (similar to list view filters)
- Example: Status = Paid AND Date Range = Last Quarter AND Branch = Dhaka

**Step 4: Grouping & Aggregation**
- Group by: Select field (e.g., Branch, Month)
- Aggregate functions: Sum, Average, Count, Min, Max
- Example: Sum of Amount, Grouped by Branch

**Step 5: Sorting**
- Sort by: Field selector
- Order: Ascending / Descending

**Step 6: Visualization (Optional)**
- Chart Type: Bar, Line, Pie, Table
- X-axis, Y-axis selectors
- Preview chart

**Step 7: Save & Schedule**
- Report Name: Input
- Save as: Private (only me) / Shared (with team/branch/agency)
- Schedule: None / Daily / Weekly / Monthly
  - If scheduled: Email to (multi-select users), format (PDF/Excel)
- Save Report

**Saved Reports:**
- Library of saved custom reports
- Click to run instantly
- Edit, duplicate, delete options

---

## 12. REVENUE RECOGNITION

### 12.1 Recognition Methods

**Settings → Finance → Revenue Recognition**

**Method Selection:**

**Option 1: Cash Basis (Simplest)**
- Revenue recognized when payment received
- No deferred/accrued revenue tracking
- Suitable for small agencies, simpler taxes in Bangladesh

**Option 2: Accrual Basis (Standard)**
- Revenue recognized when service delivered or invoice issued
- Tracks receivables, payables accurately
- Required for larger agencies, better financial picture

**Option 3: Milestone-Based (Advanced)**
- Revenue recognized at service delivery milestones:
  - 30% on enrollment (student onboarded)
  - 40% on university offer received
  - 30% on visa approval
- Each milestone triggers revenue recognition entry
- Most accurate for consultancy services

**Implementation (Milestone-Based Example):**

**Service Milestone Configuration:**
- Service: "Study Abroad - Full Service" (৳ 1,50,000)
- Milestones:
  - Enrollment: 30% (৳ 45,000)
  - University Offer: 40% (৳ 60,000)
  - Visa Approval: 30% (৳ 45,000)

**Accounting Entries:**

**When Invoice Issued (before service delivery):**
- Debit: Accounts Receivable ৳ 1,50,000
- Credit: Deferred Revenue ৳ 1,50,000

**When Payment Received (before service delivery):**
- Debit: Bank Account ৳ 50,000
- Credit: Accounts Receivable ৳ 50,000
- (Deferred Revenue unchanged until service milestone)

**When Student Enrolled (Milestone 1 - 30%):**
- Debit: Deferred Revenue ৳ 45,000
- Credit: Service Revenue ৳ 45,000
- (Now ৳ 45,000 is "earned" revenue, rest still deferred)

**When Offer Received (Milestone 2 - 40%):**
- Debit: Deferred Revenue ৳ 60,000
- Credit: Service Revenue ৳ 60,000

**When Visa Approved (Milestone 3 - 30%):**
- Debit: Deferred Revenue ৳ 45,000
- Credit: Service Revenue ৳ 45,000
- (Full revenue now recognized)

**Automatic Triggers:**
- When student status changes (via workflow):
  - Status → "Active": Trigger Milestone 1
  - Application stage → "Offer Received": Trigger Milestone 2
  - Status → "Visa Approved": Trigger Milestone 3
- Each trigger creates revenue recognition entry
- Finance Manager can review and approve (if approval required)

**Deferred Revenue Report:**
- Shows all invoices with unearned (deferred) revenue
- Useful for financial forecasting: "We have ৳ X,XXX,XXX in pipeline to be recognized"

---

## 13. TAX & VAT MANAGEMENT

### 13.1 Bangladesh VAT Context

**Current Rate:** 15% VAT on services (as of 2025, verify with local regulations)

**VAT Settings:**

**Page:** Settings → Finance → Tax/VAT

**Configuration:**
- VAT Applicable: Yes/No toggle
- Default VAT Rate: 15% (editable)
- VAT Registration Number: Input (agency's VAT registration)
- VAT Calculation Method: 
  - Inclusive (amount includes VAT, VAT backed out): Amount / 1.15
  - Exclusive (VAT added on top, default): Amount × 1.15
- Exempted Services: Multi-select (if any services VAT-exempt)
- Exempted Customers: (if government clients, NGOs, etc. VAT-exempt)

**VAT on Invoices:**
- When creating invoice, VAT auto-applied to line items (unless exempted)
- Invoice clearly shows: Subtotal, VAT @ 15%, Total
- VAT amount stored separately for reporting

**VAT on Expenses:**
- When recording expense, if vendor charged VAT (input VAT):
  - VAT amount captured
  - Can be offset against output VAT (VAT collected from students)

### 13.2 VAT Reporting

**VAT Return Report:**

**Page:** Reports → Tax/VAT → VAT Return

**Period:** Select Month/Quarter

**Report Structure:**
```
VAT RETURN FOR JANUARY 2025

OUTPUT VAT (VAT Collected from Customers):
  Total Taxable Revenue:               ৳ 50,00,000
  VAT @ 15%:                           ৳  7,50,000

INPUT VAT (VAT Paid on Expenses):
  Marketing Expenses (VAT paid):       ৳    30,000
  Office Supplies (VAT paid):          ৳    10,000
  Professional Fees (VAT paid):        ৳    15,000
  Total Input VAT:                     ৳    55,000

NET VAT PAYABLE TO GOVERNMENT:         ৳  6,95,000
```

**Detailed Transaction List:**
- Shows all invoices and expenses with VAT amounts
- Exportable to Excel (for submission to Bangladesh NBR - National Board of Revenue)

**Payment of VAT:**
- Record VAT payment as expense:
  - Category: Tax Payable - VAT
  - Amount: ৳ 6,95,000
  - Payment to: Government/NBR
  - Payment Method: Bank challan
  - Attach: Challan copy

**VAT Ledger:**
- Running ledger of VAT liability:
  - Credit: VAT collected (increases liability)
  - Debit: VAT paid on expenses (reduces liability)
  - Debit: VAT payment to government (reduces liability)
  - Balance: Current VAT payable

---

## 14. FINANCIAL YEAR MANAGEMENT

### 14.1 Financial Year Setup

**Settings → Finance → Financial Year**

**Configuration:**
- Financial Year Start Month: Dropdown (July - common in Bangladesh government fiscal year / January - calendar year)
- Current Financial Year: 2024-2025 (if July start) or 2025 (if Jan start)
- Financial Year End Date: Auto-calculated (30 June 2025 or 31 Dec 2025)

**Year-End Closing:**

**Process:** Finance → Year-End Close

**Pre-Closing Checklist:**
- All invoices for the year issued and recorded: ✓
- All payments reconciled: ✓
- All expenses recorded and approved: ✓
- Bank reconciliations completed: ✓
- Commission calculations finalized: ✓
- Deferred revenue accounted: ✓
- Fixed asset depreciation calculated: ✓
- Financial reports reviewed: ✓

**Close Financial Year Button:**
- Confirmation modal: "This will close FY 2024-2025 and create opening balances for FY 2025-2026. This action cannot be undone. Continue?"
- On confirm:
  1. All revenue and expense accounts zeroed out (closed to Retained Earnings)
  2. Net profit/loss for year transferred to Retained Earnings or Owner's Equity
  3. Asset, Liability, Equity accounts carry forward (opening balances for new year)
  4. New financial year created: 2025-2026
  5. Closed year marked read-only (no new transactions can be posted, only view/report)
  6. Notification to all finance team and Agency Owner
  7. Year-end reports auto-generated and archived (P&L, Balance Sheet, Cash Flow for the closed year)

**Accessing Closed Years:**
- Reports can still be run for closed years
- Filter: Financial Year dropdown (2024-2025, 2023-2024, etc.)
- Data preserved indefinitely (never deleted)

---

## 15. ACCOUNTING INTEGRATION FRAMEWORK

### 15.1 Integration Philosophy

**Goal:** Export financial data to external accounting software (Tally, QuickBooks, Wave, etc.) for advanced accounting, tax filing, and audit.

**Why Not Full Accounting in Meridian?**
- Meridian focuses on operational finance (invoicing, payments, expenses)
- Full double-entry bookkeeping, complex journal entries, audit trails are handled by specialized accounting software
- Bangladesh agencies often use Tally (very popular), so export to Tally format is essential

### 15.2 Export Formats

**Page:** Settings → Integrations → Accounting Software

**Supported Exports:**

**1. Tally Export (XML/CSV)**
- Map Meridian accounts to Tally ledgers
- Configuration:
  - Tally Installation: Select version (Tally Prime, Tally ERP 9)
  - Mapping:
    - Meridian Account "Service Revenue - Study Abroad" → Tally Ledger "Service Income"
    - Meridian Account "Cash on Hand" → Tally Ledger "Cash"
  - Date Range: Select period to export
  - Export Transactions: Invoices, Payments, Expenses, Journal Entries
  - "Generate Tally XML" button
- Output: XML file formatted for Tally import
- User downloads file, imports into Tally

**2. QuickBooks Export (IIF/CSV)**
- Similar mapping interface
- Export to IIF (Intuit Interchange Format) for QuickBooks Desktop
- Or CSV for QuickBooks Online import

**3. Generic CSV Export**
- For any accounting software accepting CSV
- Columns: Date, Account, Debit, Credit, Description, Reference
- User can customize column mapping

**4. Excel Export (Detailed Ledger)**
- All transactions exported to Excel with full details
- Accountant can manually enter into any system

### 15.3 API-Based Integration (Advanced, Future)

**For agencies with API-capable accounting software:**
- Two-way sync: Invoices, payments from Meridian → Accounting Software
- Chart of accounts synced from Accounting Software → Meridian
- Real-time or scheduled sync (daily, weekly)
- Requires custom development per software

---

## Human Resource Management - Part A (Employee Lifecycle, Attendance & Leave)

---

## 1. HRM MODULE OVERVIEW

### 1.1 HRM Philosophy for Bangladeshi Consultancy

**Unique HR Characteristics:**

1. **High-Touch Service Industry:** Performance tied to relationship-building, not just metrics
2. **Commission-Heavy Compensation:** Base salary + performance commissions + bonuses
3. **Flexible Work Culture:** Counselors often work evenings/weekends to meet students
4. **Bangladesh Labor Law Compliance:** 
   - 8-hour workday, 48-hour workweek standard
   - Festival bonuses (Eid, Puja) mandatory
   - Provident fund contributions required
   - Maternity leave (16 weeks), paternity leave (10 days)
   - Annual leave, casual leave, sick leave entitlements
5. **Multi-Branch Coordination:** Staff may work across branches or remotely
6. **Skill-Based Deployment:** Counselors specialized by country (USA, UK, Canada, Australia)

### 1.2 HRM Scope

**What the HRM Module Manages:**

✅ **Recruitment & Onboarding:**
- Job postings, applicant tracking
- Interview scheduling, candidate evaluation
- Offer letters, employment contracts
- Onboarding checklists, orientation

✅ **Employee Records:**
- Personal information, documents (NID, certificates, etc.)
- Job history, promotions, transfers
- Skills, certifications, training records
- Emergency contacts, beneficiaries

✅ **Attendance & Time Tracking:**
- Manual punch in/out
- Biometric device integration (import data)
- Shift management, roster scheduling
- Overtime tracking, late/early departure tracking

✅ **Leave Management:**
- Leave types (annual, casual, sick, maternity, etc.)
- Leave balance tracking, accrual rules
- Leave request and approval workflow
- Leave calendar visualization

✅ **Payroll:**
- Salary structure (basic, allowances, deductions)
- Monthly payroll processing
- Commission integration (from Finance module)
- Payslip generation, bank transfer file generation
- Provident fund, tax deductions

✅ **Performance Management:**
- Goal setting, KPI tracking
- Performance review cycles (quarterly, annual)
- 360-degree feedback
- Performance improvement plans

✅ **Training & Development:**
- Training programs, enrollment
- Skill development tracking
- Certification management

✅ **Employee Self-Service (Staff Portal):**
- View payslips, attendance, leave balance
- Apply for leave, update personal info
- View company announcements
- Access HR policies

✅ **HR Analytics & Reporting:**
- Headcount reports, turnover analysis
- Attendance reports, leave utilization
- Payroll summaries, cost analysis
- Performance analytics

**What It Doesn't Do:**
- Replace specialized HRIS for 500+ employees (Meridian optimized for 10-150 employees)
- Complex union negotiations or labor law litigation tracking (outsource to legal)

---

## 2. EMPLOYEE LIFECYCLE MANAGEMENT

### 2.1 Recruitment & Applicant Tracking

**Purpose:** Streamline hiring from job posting to offer acceptance.

**job_postings** Table

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - if agency-wide role)
- `job_title` (e.g., "Senior Study Abroad Counselor - USA")
- `department_id` (FK to departments: Sales, Operations, Marketing, etc.)
- `position_type` (Full-Time, Part-Time, Contractual, Intern)
- `number_of_positions` (1, 2, etc.)
- `job_description` (rich text - responsibilities, requirements)
- `required_qualifications` (rich text)
- `preferred_qualifications` (rich text)
- `salary_range_min`, `salary_range_max`, `currency` (optional, can hide publicly)
- `experience_required_years` (0-2, 2-5, 5+)
- `employment_type` (Permanent, Contract, Temporary)
- `posting_status` (Draft, Open, Closed, On Hold, Filled)
- `posted_date`, `application_deadline`
- `is_published_on_website` (boolean - show on careers page)
- `is_published_on_bdjobs` (boolean - Bangladesh's top job portal)
- `external_posting_url` (if posted on BdJobs, LinkedIn, etc.)
- `hiring_manager_user_id` (FK to users)
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**job_applications** Table

**Schema:**
- `id`, `job_posting_id` (FK)
- `applicant_name`, `applicant_email`, `applicant_phone`
- `resume_document_id` (FK to documents)
- `cover_letter_document_id` (nullable)
- `current_company`, `current_designation`, `total_experience_years`
- `expected_salary`, `notice_period_days`
- `source` (Website, BdJobs, LinkedIn, Referral, Walk-in, Other)
- `referrer_employee_id` (nullable FK to users - if referred by current employee)
- `application_status` (New, Screening, Shortlisted, Interview Scheduled, Interviewed, Offered, Rejected, Hired, Withdrawn)
- `applied_date`, `last_updated_status_date`
- `rejection_reason` (if rejected)
- `notes` (internal HR notes)
- `rating` (1-5 stars, assigned by hiring manager after review)
- `created_at`, `updated_at`, `deleted_at`

**interview_schedules** Table

**Schema:**
- `id`, `job_application_id` (FK)
- `interview_round` (1, 2, 3 - Screening, Technical, Final)
- `interview_type` (Phone, Video, In-Person)
- `interview_datetime`, `duration_minutes` (default 60)
- `interview_location` (office address or video link)
- `interviewer_user_ids` (JSON array - multiple interviewers)
- `interview_status` (Scheduled, Completed, Cancelled, No Show, Rescheduled)
- `feedback` (rich text - interviewer notes after interview)
- `rating` (1-5)
- `recommendation` (Proceed, Reject, On Hold)
- `created_at`, `updated_at`

### 2.2 Job Posting Creation

**Page:** HRM → Recruitment → "Post New Job"

**Form:**

**Step 1: Job Details**

**Basic Information:**
- Job Title: Input (required)
- Department: Dropdown (Sales, Counseling, Operations, Marketing, Finance, HR, IT, Admin)
- Branch: Dropdown (Dhaka, Chittagong, All Branches, Remote)
- Position Type: Dropdown (Full-Time, Part-Time, Contractual, Intern)
- Number of Positions: Number input (default 1)
- Reporting To: User selector (immediate supervisor)
- Employment Type: Permanent / Contract / Temporary

**Job Description:**
- Rich text editor
- Template option: "Load Template" (pre-defined job description templates)
  - Template: "Counselor - Study Abroad"
  - Template: "Tele-Counselor"
  - Template: "Application Manager"
  - Template: "Marketing Executive"
- Sections:
  - Role Overview
  - Key Responsibilities (bullet points)
  - Day-to-Day Activities

**Qualifications:**
- Required Qualifications: Rich text (education, experience, skills)
- Preferred Qualifications: Rich text
- Experience Required: Dropdown (0-1 years, 1-2 years, 2-5 years, 5+ years, Not Required)

**Step 2: Compensation & Benefits**

**Salary Information:**
- Display Salary Range on Posting: Yes/No toggle
- If Yes:
  - Salary Range (Min): Number input
  - Salary Range (Max): Number input
  - Currency: BDT (default)
  - Display As: Dropdown (Per Month, Per Year, Negotiable)
- Benefits Description: Rich text (mention festival bonuses, commission structure, provident fund, insurance, etc.)

**Step 3: Publication Settings**

**Posting Timeline:**
- Posting Start Date: Date picker (defaults to today)
- Application Deadline: Date picker (optional)
- Auto-close posting after deadline: Checkbox (default checked)

**Publication Channels:**
- Publish on Company Website (Careers Page): Checkbox
- Publish on BdJobs.com: Checkbox (would require BdJobs API integration or manual posting with link)
  - If checked: "After posting, We'll need to manually post on BdJobs and paste the link here"
  - External URL: Input (link to BdJobs posting)
- Publish on LinkedIn: Checkbox
- Internal Posting Only: Checkbox (only show to current employees, for internal transfers/promotions)

**Application Collection:**
- Application Method: Email (applications sent to recruitment@agency.com) / Online Form (integrated form on website) / Both
- Application Form Fields: Customizable (Name, Email, Phone required; add custom fields like "Why do you want to work with us?")

**Step 4: Hiring Team**

**Assign Hiring Manager:** User selector (default: HR Manager)

**Interview Panel:** Multi-select users
- These users will receive notifications for new applications
- Can review applications and schedule interviews

**Step 5: Review & Post**

- Preview job posting (shows exactly how it appears on website)
- Actions:
  - Save as Draft (can edit later)
  - Post Job (publishes immediately)

**On Posting:**
1. Job posting created, status = Open
2. If "Publish on Website": Job appears on `https://agency.com/careers`
3. Application form (if enabled) goes live
4. Hiring manager and panel notified: "New job posted: {Job Title}"
5. If employee referral program active: Internal announcement "We're hiring! Refer someone and earn ৳ X"

### 2.3 Application Management

**Page:** HRM → Recruitment → Applications

**View Options:**
- **By Job Posting:** Grouped view (expandable job postings, applications nested)
- **All Applications:** Flat list (filterable)
- **Kanban Board:** Columns by status (New, Screening, Shortlisted, Interview, Offered, Hired)

**Filters:**
- Job Posting: Dropdown
- Status: Multi-select
- Application Date Range
- Rating: 1-5 stars
- Source: Website, BdJobs, Referral, etc.
- Experience Range

**Application List Table:**

| Applicant | Applied For | Applied On | Source | Experience | Expected Salary | Rating | Status | Actions |
|-----------|-------------|------------|--------|------------|-----------------|--------|--------|---------|
| Rahim Ahmed | Sr. Counselor - USA | 20 Jan | BdJobs | 5 years | ৳ 50,000 | ⭐⭐⭐⭐ | Shortlisted | View / Schedule Interview / Reject |

**Kanban View:**
- Drag-and-drop applications between status columns
- Visual workflow management
- Quick status updates

### 2.4 Application Detail View

**Page:** `/hrm/applications/{id}`

**Header:**
- Applicant Name + Photo (if uploaded)
- Applied for: {Job Title}
- Application Date
- Status Badge (color-coded)
- Rating: ⭐⭐⭐⭐ (editable, click to rate)

**Actions Bar:**
- Download Resume
- Download Cover Letter
- Schedule Interview
- Send Email (opens email composer with applicant email)
- Move to Status (dropdown: Shortlisted, Rejected, etc.)
- Convert to Employee (if status = Offered and accepted)

**Main Content (Two Columns):**

**Left Column: Applicant Information**

**Personal Details:**
- Full Name
- Email, Phone
- Current Location
- LinkedIn Profile (if provided)

**Professional Background:**
- Current Company: {Name}
- Current Designation: {Title}
- Total Experience: X years
- Relevant Experience: (parsed from resume or manually entered)
- Notice Period: 30 days
- Expected Salary: ৳ 50,000/month

**Education:**
- Degree, Institution, Graduation Year (parsed from resume or entered)

**Skills:**
- List of skills (tags: Counseling, USA Visa, Communication, Sales, etc.)

**Documents:**
- Resume: [Download] [Preview]
- Cover Letter: [Download] [Preview]
- Additional Documents: (if applicant uploaded certificates, etc.)

**Application Source:**
- Source: BdJobs
- Referred By: (if employee referral) Employee Name (link to employee profile)
  - "Referral Bonus Eligible: ৳ 5,000 (if hired and completes probation)"

**Right Column: Hiring Workflow**

**Application Timeline:**
- Application received: 20 Jan 2025 10:30 AM
- Moved to Screening: 21 Jan by HR Manager
- Shortlisted: 22 Jan by Hiring Manager
- Interview scheduled: 25 Jan for 28 Jan 2:00 PM
- Interview completed: 28 Jan, Rating: 4/5, Recommended: Yes
- Offer extended: 30 Jan
- Offer accepted: 2 Feb
- Converted to Employee: 5 Feb (Joining Date: 15 Feb)

**Interview History:**
- List of all interview rounds
- Each interview:
  - Round: 1 (Screening Call)
  - Date/Time: 28 Jan 2025, 2:00 PM
  - Interviewer: Sadia Islam (HR Manager)
  - Type: Phone
  - Status: Completed
  - Feedback: "Strong communication skills, 5 years exp with USA students, good cultural fit. Recommend proceeding to final round."
  - Rating: 4/5
  - Recommendation: Proceed
  - "View Full Feedback" link

**Internal Notes:**
- Comment section (similar to student timeline)
- HR team can add notes: "@Fahim please review this candidate's resume, strong background"
- @mentions notify relevant users

**Actions:**

**Schedule Interview Button:**
- Opens modal:
  - Interview Round: Dropdown (Round 1 - Screening, Round 2 - Technical, Round 3 - Final)
  - Interview Type: Phone / Video / In-Person
  - Date & Time: Date-time picker
  - Duration: Dropdown (30 min, 60 min, 90 min)
  - Interviewers: Multi-select users
  - Location/Link: Input (office address or Zoom/Google Meet link)
  - Send Interview Invite Email to Candidate: Checkbox (checked)
  - Email Template: Dropdown (pre-defined templates)
  - "Schedule Interview" button
- On schedule:
  - Interview record created
  - Calendar event created for interviewers
  - Email sent to candidate with details
  - Notification to interviewers

**Reject Application Button:**
- Opens modal:
  - Rejection Reason: Dropdown (Not Qualified, Overqualified, Position Filled, Compensation Mismatch, Failed Interview, Other)
  - Personalized Message: Text area (optional, included in rejection email)
  - Send Rejection Email: Checkbox (checked)
  - Email Template: Dropdown
  - "Confirm Rejection" button
- On reject:
  - Application status = Rejected
  - Rejection email sent to applicant (professional, polite)
  - Application moves to "Rejected" column in Kanban
  - Timeline updated

**Offer Letter Generation:**
- After final interview success, hiring manager clicks "Generate Offer Letter"
- Offer Letter Form:
  - Position: Auto-filled
  - Joining Date: Date picker
  - Probation Period: Dropdown (3 months, 6 months, None)
  - Salary Components:
    - Basic Salary: Input
    - House Rent Allowance: Input (or auto-calculate: 50% of basic - Bangladesh standard)
    - Medical Allowance: Input (or auto-calculate: 10% of basic)
    - Conveyance Allowance: Input
    - Total Gross Salary: Auto-calculated
  - Benefits:
    - Festival Bonuses: Checkbox (2 bonuses per year as per Bangladesh labor law)
    - Provident Fund: Checkbox (company contributes X%)
    - Health Insurance: Checkbox
    - Other Benefits: Text area
  - Employment Type: Permanent / Contract (duration input)
  - Work Location: Branch selector
  - Reporting To: User selector
  - Terms & Conditions: Rich text (pre-filled from template, editable)
  - "Preview Offer Letter" button → Shows PDF preview
  - "Generate & Send" button
- On Generate:
  - Offer letter PDF created (professional template with company letterhead)
  - Email sent to applicant with PDF attachment
  - Subject: "Job Offer - {Position} at {Agency Name}"
  - Body: "Congratulations! We're pleased to offer you the position of..."
  - Application status = Offered
  - Timeline updated
  - Hiring manager notified

**Offer Acceptance Tracking:**
- Offer letter email includes: "Please reply to this email with your acceptance by {deadline}"
- HR Manager manually updates:
  - From application detail, "Mark Offer as Accepted" button
  - Input: Acceptance Date
  - Or "Mark Offer as Declined" button
    - Input: Decline Reason (optional feedback from candidate)
- If accepted: Status = Hired, ready to convert to employee

### 2.5 Converting Applicant to Employee

**Trigger:** Application status = Hired, HR Manager clicks "Convert to Employee"

**Employee Creation Wizard (Pre-filled from Application):**

**Step 1: Personal Information**
- Pre-filled: Name, Email, Phone, DOB (if collected)
- Additional fields (if not in application):
  - Date of Birth: Date picker
  - Gender: Dropdown
  - Marital Status: Dropdown
  - Blood Group: Dropdown
  - National ID (NID) Number: Input
  - Passport Number: Input (optional)
  - Present Address: Text area
  - Permanent Address: Text area
  - Emergency Contact Name: Input
  - Emergency Contact Phone: Input
  - Emergency Contact Relationship: Input

**Step 2: Employment Details**
- Pre-filled from offer letter: Position, Branch, Joining Date, Salary, Reporting To
- Additional:
  - Employee Code: Auto-generated (EMP-DKA-0045) or manual override
  - Department: Dropdown
  - Designation: Input (job title, e.g., "Senior Counselor - USA Specialization")
  - Employment Type: Full-Time / Part-Time / Contractual
  - Employment Status: Active (default on creation)
  - Probation Period: 3 months (from offer letter)
  - Confirmation Date: Auto-calculated (joining date + probation period)
  - Work Shift: Dropdown (General 9-6, Morning 8-5, Flexible, etc.)

**Step 3: Compensation**
- Salary Structure (from offer letter, editable):
  - Basic Salary: ৳ X
  - House Rent Allowance (HRA): ৳ Y
  - Medical Allowance: ৳ Z
  - Conveyance Allowance: ৳ A
  - Other Allowances: (add rows, custom)
  - **Gross Salary: ৳ Total**
- Deductions (optional, can be set during payroll):
  - Provident Fund Contribution: % (employee's contribution)
  - Tax: TDS (Tax Deducted at Source) - auto-calculated based on Bangladesh tax slabs
- Payment Details:
  - Bank Name: Input
  - Bank Account Number: Input
  - Bank Branch: Input
  - Payment Method: Bank Transfer / Cash / bKash

**Step 4: Access & Permissions**
- Role: Dropdown (Counselor, Tele-Counselor, Application Manager, etc.) - determines system permissions
- Can Login to System: Checkbox (checked by default)
- Temporary Password: Auto-generated or custom input
- Send Welcome Email with Credentials: Checkbox (checked)

**Step 5: Documents to Collect**
- Checklist (auto-populated from onboarding template):
  - [ ] Resume (already attached from application)
  - [ ] NID Copy (front & back)
  - [ ] Educational Certificates
  - [ ] Experience Letters
  - [ ] Passport Size Photos (2 copies)
  - [ ] Bank Account Details (copy of cheque/statement)
  - [ ] Signed Offer Letter
  - [ ] Signed Employment Contract
  - Custom: Add more items

**Step 6: Onboarding Workflow**
- Assign Onboarding Buddy: User selector (a senior employee to mentor new hire)
- Apply Onboarding Checklist Template: Dropdown
  - Template: "Employee Onboarding - General"
  - Creates tasks:
    - HR: Collect all documents by {Joining Date}
    - HR: Create email account by {Joining Date - 1 day}
    - IT: Setup workstation, laptop by {Joining Date}
    - HR: Conduct orientation on {Joining Date} 10:00 AM
    - Manager: Assign initial tasks/goals by {Week 1}
    - HR: Schedule 1-month probation review on {Joining Date + 30 days}
    - HR: Schedule 3-month confirmation review on {Confirmation Date}

**Step 7: Review & Create**
- Summary of all entered information
- "Create Employee" button

**On Creation:**
1. **Employee Record Created:**
   - User record in `users` table with all details
   - Employee code assigned
   - Status: Active, Employment Status: Active

2. **Linked to Application:**
   - `job_application.hired_employee_id` = new employee ID
   - Application status = Hired (Converted)

3. **Onboarding Tasks Created:**
   - Project created: "Onboarding - {Employee Name}"
   - All checklist tasks created and assigned
   - Due dates calculated relative to joining date

4. **System Access Created:**
   - Login credentials generated
   - Email/password set
   - Forced password change on first login

5. **Welcome Email Sent:**
   - Template: "Welcome to {Agency Name}!"
   - Includes: Login credentials, Joining date, First-day instructions, Documents checklist, Point of contact
   - Attachments: Employee handbook, Policies PDF

6. **Notifications:**
   - HR Manager: "New employee added: {Name}, Joining: {Date}"
   - Reporting Manager: "New team member joining: {Name}, Please prepare onboarding plan"
   - IT Team: "New employee setup required for {Name}"
   - Onboarding Buddy: "You've been assigned as buddy for {Name}"

7. **Referral Bonus (if applicable):**
   - If employee was referred by current staff:
     - Referral bonus record created (pending probation completion)
     - Notification to referrer: "Your referral {Name} has joined! Bonus of ৳ X will be processed after 3-month probation."

8. **User Redirected:**
   - To new employee's profile page
   - Success message: "Employee created successfully! Onboarding tasks assigned."

### 2.6 Onboarding Management

**Page:** HRM → Onboarding

**Active Onboarding Projects:**
- List view: Employee Name, Joining Date, Days Since Joined, Onboarding Progress (%), Status
- Filter: Joining This Week, This Month, Probation Period, All

**Onboarding Detail (Employee Profile → Onboarding Tab):**

**Progress Overview:**
- Circular progress indicator: 60% Complete
- Tasks: 9/15 Completed
- Documents: 7/10 Submitted
- Days to Confirmation: 45 days

**Onboarding Checklist (Task List):**
- Each task: Checkbox, Title, Assigned To, Due Date, Status
- Tasks grouped by category: Pre-Joining, Day 1, Week 1, Month 1, Probation End
- Completed tasks: Strikethrough, collapsed

**Documents Checklist:**
- List of required documents
- Status: Submitted ✓ / Pending / Approved / Rejected
- Upload interface (HR can upload on behalf of employee, or employee uploads via portal)

**Probation Reviews:**
- 1-Month Review: Scheduled for {Date}, assigned to {Manager}
- 3-Month Review (Confirmation): Scheduled for {Date}
- Click to conduct review (opens review form - covered in Performance Management)

**First Week Timeline:**
- Day 1: Orientation, Office tour, IT setup, Meet team
- Day 2: Product/Service training, Shadow senior counselor
- Day 3: System training (Meridian Unison walkthrough)
- Day 4: Mock counseling session, Role-play
- Day 5: Assigned first real leads (supervised)

**Buddy/Mentor:**
- Assigned Buddy: {Name} (link to profile)
- Contact: Email, Phone
- Buddy's checklist:
  - [ ] Welcome on Day 1
  - [ ] Lunch on Day 1
  - [ ] Daily check-ins Week 1
  - [ ] Weekly check-ins Month 1

**Onboarding Survey (Auto-triggered after 1 month):**
- Link sent to new employee
- Questions:
  - How would you rate your onboarding experience? (1-5)
  - What went well?
  - What could be improved?
  - Do you have the tools/resources you need?
  - Do you feel welcomed and supported?
- Responses visible to HR Manager
- Helps improve onboarding process

---

## 3. ATTENDANCE MANAGEMENT

### 3.1 Attendance Philosophy & Methods

**Attendance Tracking Methods Supported:**

1. **Manual Punch (Web-based):** Employee logs into Meridian, clicks "Punch In" / "Punch Out" from dashboard
2. **Manual Entry by Admin:** Receptionist/HR enters attendance for employees (for those without system access)
3. **Biometric Device Import:** Agency has biometric fingerprint/RFID device, data exported and imported to Meridian
4. **Mobile Punch (Future):** Via mobile app with GPS location tracking (for remote/field staff)

**Attendance Rules (Configurable):**
- Standard work hours: 9:00 AM - 6:00 PM (8 hours + 1-hour lunch break)
- Grace period for late arrival: 15 minutes (arrive by 9:15 AM = on time)
- Half-day threshold: < 4 hours worked = half-day absence
- Overtime eligibility: Work > 8 hours = overtime (for non-exempt employees)
- Weekend: Friday (optional Saturday), some agencies Saturday-Sunday

### 3.2 Attendance Data Structure

**attendance_records** Table

**Schema:**
- `id`, `agency_id`, `branch_id`, `user_id` (FK - employee)
- `attendance_date` (date of attendance)
- `shift_id` (nullable FK to shifts - if employee has assigned shift)

**Punch Times:**
- `punch_in_time` (datetime)
- `punch_out_time` (nullable datetime - null if not yet punched out)
- `punch_in_method` (Web, Mobile, Biometric, Manual Entry, Admin Override)
- `punch_out_method`
- `punch_in_location` (nullable - GPS coordinates if mobile punch)
- `punch_out_location`
- `punch_in_ip_address`, `punch_out_ip_address` (for security audit)

**Calculated Fields:**
- `total_work_hours` (calculated: punch_out - punch_in - break_duration)
- `break_duration_minutes` (default 60, can be adjusted)
- `overtime_hours` (if total_work_hours > standard_hours)
- `late_arrival_minutes` (if punch_in > shift_start + grace_period)
- `early_departure_minutes` (if punch_out < shift_end)

**Status:**
- `attendance_status` (Present, Absent, Half Day, Late, On Leave, Holiday, Week Off)
- `is_overtime_approved` (boolean - if overtime worked, needs manager approval)
- `overtime_approved_by_user_id`, `overtime_approved_at`

**Overrides & Adjustments:**
- `is_manual_override` (boolean - if admin manually edited)
- `override_reason` (text)
- `override_by_user_id`, `override_at`

**Leave Integration:**
- `leave_id` (nullable FK to leave_requests - if employee on leave this day)

**Notes:**
- `notes` (internal HR notes, e.g., "Punch in forgot, manually added")

**Metadata:**
- `created_at`, `updated_at`

**Indexes:**
- Composite index on (`user_id`, `attendance_date`) - unique constraint, one attendance record per employee per day
- Index on `attendance_date` for date-range queries
- Index on `branch_id` for branch-wise reports

### 3.3 Manual Punch (Employee Self-Service)

**Location:** Employee Dashboard (logged-in staff user)

**Attendance Widget (Prominent on Dashboard):**

**Display:**
- Current Date: "Monday, 20 January 2025"
- Current Time: "09:05 AM" (live clock)
- Shift: "General Shift (9:00 AM - 6:00 PM)"
- Today's Status: 
  - If not punched in: "Not Punched In" (red/gray)
  - If punched in: "Punched In at 09:05 AM" (green) + "Working for 2h 30m" (live counter)
  - If punched out: "Punched Out at 6:15 PM" (blue) + "Total Work: 8h 10m"

**Action Button:**
- If not punched in: **"Punch In"** button (large, green, prominent)
- If punched in: **"Punch Out"** button (large, red)
- If already punched out today: Button disabled, "Day Complete" message

**Punch In Flow:**
1. Employee clicks "Punch In" button
2. Confirmation modal (optional, can be disabled for speed):
   - "Punch In at {Current Time}?"
   - Current location: (if browser geolocation enabled, show address)
   - Checkbox: "I'm at office location" (optional verification)
   - "Confirm" button
3. On confirm:
   - Attendance record created: `attendance_date = today`, `punch_in_time = now`, `punch_in_method = Web`
   - If geolocation captured: `punch_in_location` stored
   - Widget updates: "Punched In at 09:05 AM ✓"
   - Work hour counter starts (live, updates every minute)
   - Success notification: "Punched in successfully!"
   - Optional: Play subtle sound/animation

**Late Punch In Alert:**
- If current time > shift start + grace period (e.g., 9:16 AM)
- Warning message on punch in modal: "⚠️ You're punching in late by 16 minutes. This will be recorded."
- Still allows punch in (doesn't block)
- `late_arrival_minutes = 16` recorded

**Punch Out Flow:**
1. Employee clicks "Punch Out" button
2. Confirmation modal:
   - "Punch Out at {Current Time}?"
   - Total work duration calculated: "You worked for 8 hours 10 minutes today"
   - If overtime: "You worked 10 minutes overtime. Request overtime approval?" (checkbox)
   - "Confirm" button
3. On confirm:
   - `punch_out_time = now` updated
   - `total_work_hours` calculated
   - If overtime and approval requested: `is_overtime_approved = null` (pending), notification to manager
   - Widget updates: "Punched Out at 6:15 PM ✓"
   - Success notification: "Have a great evening!"

**Forgot to Punch In/Out:**
- Employee realizes they forgot to punch in/out earlier in the day
- Widget shows: "Forgot to punch in/out? Request correction"
- Click "Request Correction"
- Modal:
  - Type: Dropdown (Forgot to Punch In, Forgot to Punch Out, Both)
  - Actual Punch In Time: Time picker (employee enters approximate time)
  - Actual Punch Out Time: Time picker
  - Reason: Text area (required)
  - "Submit Request" button
- On submit:
  - Attendance correction request created (similar to leave request workflow)
  - Notification to HR Manager or Reporting Manager
  - Manager reviews (can see punch history, IP logs for verification)
  - Manager approves or rejects:
    - If approved: Attendance record created/updated with corrected times, `is_manual_override = true`, `override_reason = "Employee forgot, approved by manager"`
    - If rejected: Employee notified, marked as absent for that day

**Weekly Attendance Summary (Widget):**
- Shows current week (Mon-Fri or Sat-Thu based on agency settings)
- Visual calendar:
  ```
  Mon: ✓ Present (8h 15m)
  Tue: ✓ Present (8h 5m)
  Wed: ✓ Present (7h 45m) - Left Early
  Thu: ⚠️ Late (9h 20m) - Late by 25 min, OT 1h 20m
  Fri: 🏖️ On Leave (Casual Leave)
  ```
- Click on any day → Opens attendance detail for that day

### 3.4 Manual Attendance Entry (HR/Admin)

**Page:** HRM → Attendance → Manual Entry

**Use Case:** For employees without system access (support staff, cleaners, drivers, or for bulk entry)

**Bulk Entry Interface:**

**Date Selector:** Date picker (select date for attendance entry)

**Employee List (Table):**

| Employee | Shift | Status | Punch In | Punch Out | Work Hours | Notes | Actions |
|----------|-------|--------|----------|-----------|------------|-------|---------|
| Rahim Ahmed | 9-6 | Dropdown | Time picker | Time picker | Auto-calc | Input | Save |
| Sadia Islam | 9-6 | Dropdown | Time picker | Time picker | Auto-calc | Input | Save |

**Status Dropdown (per employee):**
- Present
- Absent
- Half Day
- On Leave (links to leave record if exists)
- Holiday
- Week Off

**If Status = Present:**
- Punch In/Out time pickers become editable (required)
- Work hours auto-calculate
- Can manually adjust if needed

**If Status = Absent/Half Day:**
- Punch times not required
- Optional: Absence reason note

**Save Button (per row or bulk save all):**
- Creates/updates attendance records
- `punch_in_method = Manual Entry`, `override_by_user_id = HR Manager ID`

**Import from Excel:**
- "Import Attendance" button
- Upload Excel/CSV file
- Template: Employee Code, Date, Punch In, Punch Out, Status
- System validates and imports
- Shows preview before final import
- Useful for bulk entry at end of month

### 3.5 Biometric Device Integration

**Page:** HRM → Attendance → Biometric Import

**Setup (One-time):**
- Settings → Integrations → Biometric Devices
- Device Type: Dropdown (ZKTeco, Realtime, Virdi, Generic)
- Connection Method: 
  - **File Import (Recommended):** Manually export data from device software, upload to Meridian
  - **API Integration (Advanced):** If device supports API, configure endpoint and credentials
- Employee Mapping:
  - Each employee has biometric device ID (e.g., employee enrolled in device with ID 001, 002, etc.)
  - Map: Biometric ID → Meridian Employee Code
  - Page: HRM → Employees → {Employee} → Edit → Biometric ID field

**Import Workflow (File-Based):**

**Step 1: Export from Biometric Device**
- HR Manager uses device software (e.g., ZKTeco Attendance Management Software)
- Selects date range, exports to Excel/CSV
- File format example:
  ```
  Device ID | Employee ID | Date       | Time     | Punch Type
  001       | 001         | 2025-01-20 | 08:55:00 | IN
  001       | 001         | 2025-01-20 | 18:10:00 | OUT
  002       | 002         | 2025-01-20 | 09:05:00 | IN
  002       | 002         | 2025-01-20 | 18:00:00 | OUT
  ```

**Step 2: Upload to Meridian**
- Navigate to HRM → Attendance → Biometric Import
- "Upload Biometric Data" button
- Upload file
- Map columns:
  - System Column → File Column
  - Employee ID → "Employee ID"
  - Date → "Date"
  - Punch In Time → "Time (where Punch Type = IN)"
  - Punch Out Time → "Time (where Punch Type = OUT)"
- "Preview Import" button

**Step 3: Preview & Validate**
- Shows table of parsed data:
  - Employee Name (matched from Biometric ID), Date, Punch In, Punch Out, Calculated Hours
  - Validation errors highlighted:
    - "Employee ID 999 not found in system" (red row)
    - "Duplicate punch in for Rahim Ahmed on 20 Jan" (yellow row)
    - "Punch out before punch in for Sadia Islam" (red row)
- Options:
  - "Skip Errors" (import only valid rows)
  - "Fix Errors" (edit inline before import)
  - "Cancel Import"

**Step 4: Import**
- Click "Import Attendance Data"
- System processes:
  - Creates attendance records for each employee/date
  - Calculates work hours
  - Marks attendance status (Present, Late, etc.)
  - Flags overtime if applicable
- Shows summary: "150 records imported successfully, 5 errors skipped"
- Detailed log downloadable (shows which records imported, which failed)

**Post-Import:**
- Attendance records now visible in attendance reports
- Employees see their attendance in dashboard
- Any discrepancies (late arrivals, early departures) flagged for review

**Conflict Resolution:**
- If employee already has manual punch for a day, and biometric data imported:
  - System detects conflict
  - Options (configurable in settings):
    - Biometric takes precedence (overwrites manual)
    - Manual takes precedence (ignores biometric)
    - Create duplicate and flag for HR review (safest)

### 3.6 Attendance Reports & Monitoring

**Page:** HRM → Attendance → Reports

**Daily Attendance Report:**
- Date: Selector (defaults to today)
- Branch: Dropdown (All, Dhaka, Chittagong)
- Department: Dropdown (All, Sales, Operations, etc.)
- Status: All / Present / Absent / Late / On Leave

**Report Table:**

| Employee | Department | Shift | Punch In | Punch Out | Work Hours | Status | Late By | Overtime | Actions |
|----------|------------|-------|----------|-----------|------------|--------|---------|----------|---------|
| Rahim Ahmed | Sales | 9-6 | 08:55 AM | 06:10 PM | 8h 15m | Present | - | 15 min | View |
| Sadia Islam | Operations | 9-6 | 09:20 AM | 06:05 PM | 7h 45m | Late | 20 min | - | View |
| Fahim Khan | Sales | 9-6 | - | - | - | Absent | - | - | Mark Present |

**Summary Cards (Top):**
- Total Employees: 45
- Present: 40 (88.9%) - green
- Absent: 3 (6.7%) - red
- On Leave: 2 (4.4%) - blue
- Late Arrivals: 5 (11.1%) - yellow

**Export:** Excel, PDF

**Monthly Attendance Report:**
- Date Range: Month selector (January 2025)
- Employee: All or specific employee
- Shows calendar grid:
  - Rows: Employees
  - Columns: Days of month (1-31)
  - Cells: P (Present), A (Absent), L (Leave), H (Holiday), W (Week Off), HD (Half Day)
  - Color-coded
  - Hoverable: Shows punch times, work hours

**Summary Columns (Right side of grid):**
- Total Days: 26 (working days in month)
- Present: 23
- Absent: 1
- Leave: 2
- Late Count: 5
- Total Work Hours: 184h
- Average Work Hours/Day: 8.0h

**Attendance Shortage Alert:**
- If employee present days < required days (e.g., < 80% attendance):
  - Row highlighted red
  - Alert icon
  - Manager notified: "Rahim Ahmed attendance below threshold (75%)"

**Export:** Excel (attendance sheet for payroll), PDF

**Late Arrival Report:**
- Shows all late arrivals in selected period
- Sortable by employee, frequency, total late minutes
- Identifies chronic late-comers
- Action: Send warning, deduct from leave balance (configurable policy)

**Overtime Report:**
- Lists all overtime worked
- Columns: Employee, Date, Overtime Hours, Approved (Yes/No), Paid (Yes/No)
- Filter: Approved, Pending Approval, Rejected
- Action: Bulk approve, approve individually
- Export for payroll processing

**Absenteeism Report:**
- Employees with high absence rate
- Trend analysis (monthly absence count)
- Helps identify attendance issues early

---

## 4. LEAVE MANAGEMENT

### 4.1 Leave Types & Policies (Bangladesh Context)

**Standard Leave Types (Predefined, Configurable):**

**leave_types** Table

**Schema:**
- `id`, `agency_id`
- `leave_type_name` (e.g., Annual Leave, Casual Leave, Sick Leave, Maternity Leave)
- `leave_type_code` (AL, CL, SL, ML, PL, etc.)
- `leave_category` (Paid, Unpaid, Half-Pay)
- `is_active`

**Accrual Settings:**
- `accrual_method` (Fixed Annual Quota, Monthly Accrual, Unlimited, No Accrual)
- `annual_quota` (number - e.g., 14 days for Annual Leave as per Bangladesh labor law)
- `monthly_accrual_rate` (number - e.g., 1.17 days per month for 14 days annual)
- `accrual_starts_from` (Joining Date, Confirmation Date, Financial Year Start)
- `max_balance` (max days that can be accumulated, e.g., 42 days - 3 years of annual leave)
- `carry_forward_allowed` (boolean - can unused leave carry to next year?)
- `carry_forward_max_days` (e.g., max 7 days can carry forward)
- `encashment_allowed` (boolean - can employee cash out unused leave on exit?)

**Eligibility:**
- `applicable_to_roles` (JSON - which roles get this leave: all, or specific)
- `applicable_to_gender` (All, Male, Female - e.g., Maternity Leave only for Female)
- `minimum_service_months` (e.g., Annual Leave only after 6 months service)

**Request Rules:**
- `requires_approval` (boolean - most leaves require manager approval)
- `approval_hierarchy` (Reporting Manager, HR Manager, Branch Manager, Multi-level)
- `min_notice_days` (e.g., Annual Leave requires 7 days advance notice)
- `max_consecutive_days` (e.g., max 10 consecutive days annual leave at once)
- `max_applications_per_year` (e.g., casual leave max 10 applications per year, even if quota is 10 days)
- `requires_document` (boolean - e.g., Sick Leave > 3 days requires medical certificate)

**Calendar Settings:**
- `exclude_weekends` (boolean - if applying for 5 days Mon-Fri, weekends in between not counted)
- `exclude_holidays` (boolean - if applying over a public holiday, holiday not counted against quota)
- `half_day_allowed` (boolean - can employee take half-day leave of this type?)

**Metadata:**
- `description`, `created_at`, `updated_at`

**Predefined Leave Types for Bangladeshi Consultancy:**

**1. Annual Leave (Earned Leave) - AL**
- Category: Paid
- Quota: 14 days per year (as per Bangladesh Labour Act for agencies with 5+ employees, 1 day per 18 days worked)
  - Agency can set higher (e.g., 18 days, 21 days)
- Accrual: Monthly (1.17 days per month)
- Carry Forward: Yes, max 42 days (3 years accumulation)
- Encashment: Yes (on resignation/termination)
- Requires Approval: Yes (Manager)
- Min Notice: 7 days advance
- Max Consecutive: 15 days (to ensure coverage)

**2. Casual Leave - CL**
- Category: Paid
- Quota: 10 days per year (common in Bangladesh, not legally mandated but industry practice)
- Accrual: Fixed annual quota on Jan 1 (or fiscal year start)
- Carry Forward: No (use it or lose it)
- Encashment: No
- Requires Approval: Yes (Manager)
- Min Notice: 1 day (short notice allowed)
- Max Consecutive: 3 days at once

**3. Sick Leave - SL**
- Category: Paid
- Quota: 14 days per year (as per Bangladesh Labour Act)
- Accrual: Fixed annual
- Carry Forward: No
- Requires Document: Yes, if > 2 consecutive days (medical certificate required)
- Requires Approval: Yes, but can be applied retroactively (after returning from sick leave)
- Min Notice: 0 days (can apply on same day or after recovery)

**4. Maternity Leave - ML**
- Category: Paid
- Quota: 16 weeks (112 days - as per Bangladesh Labour Act 2006, amended 2018)
  - 8 weeks before expected delivery date
  - 8 weeks after delivery
- Applicable To: Female employees
- Minimum Service: 6 months continuous service
- Requires Document: Yes (medical certificate confirming pregnancy, expected delivery date)
- Requires Approval: Yes (HR Manager)
- Frequency: As needed (typically once per pregnancy)
- Note: Agency can offer more (some offer 6 months)

**5. Paternity Leave - PL**
- Category: Paid
- Quota: 10 working days (not legally mandated in Bangladesh, but progressive agencies offer)
- Applicable To: Male employees
- Requires Document: Yes (birth certificate of child)
- Requires Approval: Yes
- Frequency: Per child birth

**6. Unpaid Leave - UL**
- Category: Unpaid
- Quota: Unlimited (at management discretion)
- Use Case: When all other leave exhausted, or for personal reasons (extended travel, family emergency, etc.)
- Requires Approval: Yes (Manager + HR Manager)
- Min Notice: 14 days
- Note: Unpaid leave > 30 days may affect benefits, provident fund

**7. Compensatory Off - CO**
- Category: Paid (compensatory)
- Quota: Earned by working on holidays/weekends
- Accrual: Dynamic (when employee works on off-day, earns 1 CO)
- Carry Forward: Yes, max 10 days
- Expiry: Must be used within 3 months of earning
- Requires Approval: Yes
- Use Case: Counselor worked on Friday (weekly off) during education fair, earns 1 CO to take off on a weekday

**8. Festival Leave**
- Category: Paid (not deducted from quota, additional)
- Quota: Typically 2-3 days for major festivals (Eid-ul-Fitr, Eid-ul-Adha, Durga Puja, Christmas)
- Accrual: Granted by agency, not accrued
- Applicable: Based on religion (Muslim employees get Eid, Hindu employees get Durga Puja, etc.) or all employees get all festivals (inclusive policy)
- Requires Approval: No (automatic, company holiday)
- Note: This is often handled as "Public Holidays" not individual leave

**Leave Type Configuration Page:**

**Page:** Settings → HRM → Leave Types

**List View:**
- Table: Leave Type, Code, Category (Paid/Unpaid), Quota, Carry Forward, Status (Active/Inactive)
- Actions: Edit, Deactivate, View Usage Report

**Add/Edit Leave Type:**
- Form with all fields mentioned above
- User-friendly interface with tooltips explaining each setting
- Preview: "Based on these settings, an employee joining on 1 Jan 2025 will have X.X days of Annual Leave available by 31 Dec 2025"

---

## 4.2 Leave Balance & Accrual Tracking

**leave_balances** Table

**Schema:**
- `id`, `user_id` (FK - employee), `leave_type_id` (FK)
- `financial_year` (2024-2025, 2025-2026, etc.)
- `opening_balance` (carried forward from previous year)
- `accrued_balance` (total accrued this year)
- `used_balance` (total used this year)
- `pending_balance` (total pending approval requests)
- `available_balance` (accrued - used - pending)
- `encashed_balance` (if any leave encashed)
- `expired_balance` (if carry-forward limit exceeded, expired days)
- `last_accrual_date`, `next_accrual_date` (for monthly accrual types)
- `created_at`, `updated_at`

**Accrual Calculation Logic:**

**For Fixed Annual Quota (e.g., Casual Leave - 10 days):**
- On financial year start (or joining date if mid-year):
  - If employee joined before year start: `accrued_balance = 10 days`
  - If employee joined mid-year: Pro-rated
    - Joined 1 July, FY starts 1 Jan: `accrued_balance = 10 × 6/12 = 5 days`
- No monthly accrual, just one-time grant

**For Monthly Accrual (e.g., Annual Leave - 14 days per year):**
- Accrual rate: 14 / 12 = 1.17 days per month
- Cron job runs on 1st of every month:
  - For each active employee:
    - Add 1.17 days to Annual Leave `accrued_balance`
    - Update `last_accrual_date = today`
    - If `accrued_balance > max_balance (42 days)`: Cap at 42, log `expired_balance`
- Pro-rated for first month:
  - Employee joins on 15th: Accrual for that month = 1.17 × 0.5 = 0.58 days

**For Compensatory Off (Earned Dynamically):**
- No automatic accrual
- When employee works on holiday/weekend and admin approves:
  - "Grant Compensatory Off" action from attendance record
  - `accrued_balance` increased by 1 (or number of days worked)
  - Activity logged: "1 CO earned for working on 19 Jan 2025 (Friday)"

**Carry Forward Logic (Year-End):**
- Cron job runs on financial year end date (e.g., 30 June):
  - For each employee, for each leave type where `carry_forward_allowed = true`:
    - Calculate unused: `available_balance` (accrued - used)
    - If unused > `carry_forward_max_days`: 
      - Carry forward: `carry_forward_max_days`
      - Expire: unused - carry_forward_max_days
      - Log: "7 days Annual Leave carried forward to FY 2025-26, 3 days expired"
    - Else: Carry forward all unused
    - New year record created:
      - `opening_balance = carried forward amount`
      - `accrued_balance = 0` (will accrue throughout year)
  - For leave types where `carry_forward_allowed = false`:
    - Unused balance lost
    - Log: "5 days Casual Leave expired (not carried forward)"
  - Notification to employees: "Your leave balances have been updated for FY 2025-26. You carried forward X days of Annual Leave."

**Encashment on Exit:**
- When employee resigns/terminates:
  - HR Manager navigates to Employee → Exit Process
  - Shows leave balances
  - For leave types where `encashment_allowed = true`:
    - Calculate encashment amount:
      - Annual Leave unused: 10 days
      - Daily salary: Gross Salary / 30 = ৳ 50,000 / 30 = ৳ 1,667
      - Encashment: 10 × ৳ 1,667 = ৳ 16,670
    - Add to final settlement
    - Leave balance record updated: `encashed_balance = 10`, `available_balance = 0`

**Leave Balance Display (Employee View):**

**Employee Dashboard Widget: "My Leave Balance"**

```
📅 Leave Balances (FY 2024-25)

Annual Leave:     12.5 / 14 days    [Progress Bar 89%]    [Apply]
Casual Leave:      3 / 10 days      [Progress Bar 30%]    [Apply]
Sick Leave:       14 / 14 days      [Progress Bar 100%]   [Apply]
Compensatory Off:  2 / - days       [No limit]            [Apply]

Total Leave Used This Year: 11.5 days
Pending Requests: 2 days (awaiting approval)

[View Leave History] [Apply for Leave]
```

**Detailed Leave Balance Page:**

**Page:** Employee Portal → My Leave → Balances

**Table:**

| Leave Type | Opening Balance | Accrued | Used | Pending | Available | Expires On |
|------------|-----------------|---------|------|---------|-----------|------------|
| Annual Leave | 7.0 | 14.0 | 8.5 | 0 | 12.5 | 30 Jun 2026 (can carry 14 days) |
| Casual Leave | 0 | 10.0 | 7.0 | 0 | 3.0 | 31 Dec 2025 (no carry forward) |
| Sick Leave | 0 | 14.0 | 0 | 2.0 | 12.0 | 31 Dec 2025 (no carry forward) |
| Comp Off | 0 | 2.0 | 0 | 0 | 2.0 | 20 Apr 2025 (expires 3 months after earning) |

**Accrual History:**
- Expandable section showing monthly accrual log
- Example:
  - 1 Jan 2025: +1.17 days Annual Leave (monthly accrual)
  - 1 Feb 2025: +1.17 days Annual Leave
  - 15 Feb 2025: +1 day Compensatory Off (worked on 14 Feb holiday)

---

## Human Resource Management - Part B (Leave Workflow, Payroll, Performance & Exit)

---

## 4.3 Leave Request & Approval Workflow

### 4.3.1 Leave Request Submission

**leave_requests** Table

**Schema:**
- `id`, `agency_id`, `branch_id`, `user_id` (FK - employee requesting leave)
- `leave_type_id` (FK)
- `request_code` (auto-generated: LR-DKA-2025-00234)

**Leave Period:**
- `start_date`, `end_date`
- `start_day_type` (Full Day, First Half, Second Half)
- `end_day_type` (Full Day, First Half, Second Half)
- `total_days` (calculated, considering half-days, weekends, holidays)
- `working_days_count` (actual days deducted from balance)

**Request Details:**
- `reason` (text - why leave needed)
- `contact_number_during_leave` (optional)
- `emergency_contact` (optional)
- `address_during_leave` (optional - for extended leaves)
- `work_handover_notes` (text - who will cover responsibilities)
- `handover_to_user_id` (nullable FK - colleague covering work)

**Attachments:**
- `supporting_document_id` (nullable FK to documents - medical certificate, flight tickets, etc.)

**Approval Workflow:**
- `approval_status` (Pending, Approved, Rejected, Cancelled, Withdrawn)
- `submitted_at`, `approved_at`, `rejected_at`
- `approved_by_user_id` (FK - approving manager)
- `rejection_reason` (text)
- `approver_comments` (text)

**Multi-Level Approval (if configured):**
- `approval_level` (1, 2, 3 - for sequential approvals)
- `current_approval_level` (tracks which level currently pending)

**Status After Approval:**
- `is_active` (boolean - is leave currently happening? true if today is between start_date and end_date)
- `actual_start_date`, `actual_end_date` (in case employee returns early or extends)
- `early_return_date` (if employee returned before planned end_date)
- `extension_days` (if leave extended beyond original end_date)

**Integration:**
- `attendance_marked` (boolean - has attendance been marked for leave days?)
- `balance_deducted` (boolean - has leave been deducted from balance?)

**Metadata:**
- `notes` (internal HR notes)
- `created_at`, `updated_at`, `deleted_at`

### 4.3.2 Leave Application Form (Employee)

**Access:** Employee Dashboard → "Apply for Leave" button or Widget → [Apply]

**Leave Application Form (Modal or Full Page):**

**Step 1: Leave Type Selection**

- Leave Type: Dropdown (shows only applicable leave types)
  - Each option shows: 
    - Leave Type Name
    - Available Balance (e.g., "Annual Leave - 12.5 days available")
    - Icon indicating paid/unpaid
  - If balance = 0: Option disabled with tooltip "No balance available"

**Step 2: Leave Period**

**Date Selection:**
- Start Date: Date picker
  - Min date: Today (or +X days based on min_notice_days setting)
    - If Annual Leave requires 7 days notice: Min date = Today + 7 days
    - If Casual Leave requires 1 day notice: Min date = Tomorrow
    - If Sick Leave (retroactive allowed): Min date = 30 days ago (can apply for past dates)
  - Calendar visualization shows:
    - Weekends (grayed out)
    - Public holidays (highlighted)
    - Already approved leaves (for this employee, marked)
    - Team members on leave (small indicator dots)

- End Date: Date picker
  - Min date: Same as start date (can apply for 1 day)
  - Max date: Based on max_consecutive_days (if 10 days max, end date ≤ start + 10)

**Day Type (for Start & End):**
- Radio buttons: Full Day / First Half (9 AM - 1 PM) / Second Half (2 PM - 6 PM)
- Useful for: Medical appointments, personal errands

**Total Days Calculation (Live Preview):**
- As user selects dates, system calculates:
  - Calendar Days: 5 (if Mon-Fri selected)
  - Weekends Excluded: 0 (if no weekend in between)
  - Holidays Excluded: 1 (if a public holiday falls in between)
  - Half-Day Adjustment: -0.5 (if second half selected)
  - **Total Leave Days: 3.5 days**
  - Visual: "You are applying for 3.5 working days of leave from Monday, 20 Jan to Friday, 24 Jan 2025"

**Balance Check:**
- Display: "Your Available Annual Leave: 12.5 days"
- If total_days > available_balance:
  - Warning: "⚠️ You don't have sufficient balance. You're requesting 5 days but have only 3 days available."
  - Options:
    - "Apply anyway (will go negative, subject to approval)"
    - "Switch to Unpaid Leave for excess days" (auto-suggests: 3 days Annual + 2 days Unpaid)
    - "Reduce leave duration"

**Step 3: Leave Details**

**Reason for Leave:**
- Text area (required for most leave types)
- Placeholder: "e.g., Family function, Medical treatment, Personal matter"
- Character limit: 500

**Contact Details During Leave:**
- Phone Number: Input (defaults to employee's phone, editable)
- Address During Leave: Text input (optional, useful for long leaves)
- Emergency Contact: Name + Phone (optional)

**Work Handover:**
- I have completed/planned handover of my responsibilities: Checkbox (optional but recommended)
- Handover To: User selector (colleague who will handle work)
  - Dropdown shows: Team members, same department
- Handover Notes: Text area (what needs to be covered, pending tasks, important deadlines)
  - Example: "Please follow up with Rahim Ahmed (STD-DKA-2025-0089) regarding his visa interview on 22nd. His counseling session is scheduled for 23rd, kindly reschedule or assign to someone else."

**Supporting Documents:**
- Upload Document: File upload (if leave type requires_document or employee wants to attach)
  - Use cases:
    - Sick Leave > 2 days: Medical certificate (required)
    - Maternity Leave: Doctor's note with expected delivery date (required)
    - Paternity Leave: Birth certificate (required)
    - Annual Leave for visa application: Flight tickets, visa appointment letter (optional but helpful)
- Multiple files supported

**Step 4: Review & Submit**

**Summary Panel:**
- Leave Type: Annual Leave
- Period: 20 Jan 2025 - 24 Jan 2025 (3.5 working days)
- Reason: Family wedding in Chittagong
- Handover To: Fahim Ahmed
- Supporting Document: Attached ✓
- Available Balance Before: 12.5 days
- **Balance After: 9.0 days**

**Automatic Approver:**
- System determines approver based on approval hierarchy:
  - Default: Reporting Manager (user's reports_to_user_id)
  - If Reporting Manager on leave: Escalates to Branch Manager
  - If leave > 10 days: May require multi-level (Manager + HR Manager)
- Display: "This request will be sent to: {Approver Name} ({Role})"

**Actions:**
- "Submit Request" button (primary, green)
- "Save as Draft" button (can complete later)
- "Cancel" button

**On Submit:**

1. **Leave Request Created:**
   - Status: Pending
   - `submitted_at = now`

2. **Balance Temporarily Reserved:**
   - `leave_balances.pending_balance` increased by 3.5 days
   - `available_balance` decreased by 3.5 (so employee can't double-apply)

3. **Notifications Sent:**
   - **To Approver (Manager):**
     - Email: "Leave Request Pending Approval: {Employee Name} - {Leave Type} - {Dates}"
     - In-app notification with quick approve/reject actions
     - SMS (optional): "Leave approval needed for {Employee}"
   - **To Handover Person (Fahim Ahmed):**
     - Email: "{Employee} will be on leave from {Dates}. You're assigned to cover. Details: {Handover Notes}"
     - In-app notification
   - **To Employee:**
     - Confirmation: "Your leave request has been submitted successfully. You'll be notified once it's reviewed."

4. **Team Calendar Updated:**
   - Leave shows as "Pending" on team calendar (transparent/dotted to indicate not yet approved)

5. **Workflow Trigger (if configured):**
   - If leave during critical period (e.g., peak admission season): Send alert to Branch Manager
   - If multiple team members on leave same dates: Alert "3 counselors on leave 20-24 Jan, coverage may be thin"

6. **User Redirected:**
   - To leave request detail page or back to dashboard
   - Success message: "Leave request submitted! Request ID: LR-DKA-2025-00234"

### 4.3.3 Leave Approval Interface (Manager)

**Access:** Manager Dashboard → "Pending Approvals" widget or HRM → Leave → Approvals

**Pending Leave Requests Dashboard:**

**Summary Cards:**
- Pending Approvals: 5 requests
- Approved This Month: 12
- Rejected This Month: 1
- Team on Leave Today: 2 employees

**List View (Table):**

| Employee | Leave Type | Period | Days | Reason | Applied On | Handover To | Actions |
|----------|------------|--------|------|--------|------------|-------------|---------|
| Rahim Ahmed | Annual Leave | 20-24 Jan | 3.5 | Family wedding | 15 Jan | Fahim Ahmed | View / Approve / Reject |
| Sadia Islam | Sick Leave | 17-18 Jan | 2 | Fever | 16 Jan | - | View / Approve / Reject |

**Filters:**
- Status: Pending (default), All, Approved, Rejected
- Leave Type: All, Annual, Casual, Sick, etc.
- Department: All, Sales, Operations, etc.
- Date Range: Applied in last 7 days, Last month, Custom

**Quick Actions (from list):**

**Approve (Quick):**
- Click "Approve" button
- Inline approval (instant, no modal for routine approvals)
- Or if manager wants to add comment:
  - Small popover: "Approver Comments (optional)" + "Confirm Approve" button
- On approve:
  - `approval_status = Approved`
  - `approved_by = manager_user_id`
  - `approved_at = now`
  - `pending_balance` moved to `used_balance`
  - Attendance records auto-created for leave days (status = On Leave, `leave_id` linked)
  - Employee notified: "Your leave request has been approved ✓"
  - Handover person notified: "Leave confirmed: Please cover for {Employee} on {Dates}"
  - Team calendar updated (leave now solid/confirmed)

**Reject:**
- Click "Reject" button
- Rejection modal (required fields):
  - Rejection Reason: Dropdown
    - Insufficient staffing during this period
    - Critical project/deadline conflict
    - Insufficient notice period
    - Leave balance exhausted (if applicable)
    - Other (free text)
  - Explanation: Text area (required, will be sent to employee)
    - Placeholder: "Please explain the reason professionally so employee understands"
  - Suggest Alternative Dates: Checkbox (opens date picker if checked)
  - "Confirm Rejection" button
- On reject:
  - `approval_status = Rejected`
  - `rejection_reason` and `approver_comments` saved
  - `pending_balance` released (returned to available)
  - Employee notified: Email + In-app
    - "Your leave request has been declined. Reason: {Reason}. {Manager Comment}"
    - If alternative dates suggested: "Your manager suggests: {Dates}. You may reapply."
  - Activity logged

**View Details:**
- Click "View" or employee name
- Opens detailed leave request page

### 4.3.4 Leave Request Detail View

**Page:** `/hrm/leave-requests/{id}`

**Header:**
- Request Code: LR-DKA-2025-00234
- Status Badge: Pending / Approved / Rejected (color-coded)
- Employee: {Name} + Avatar (clickable to profile)
- Leave Type Badge

**Actions Bar (context-dependent):**

**If Pending & User is Approver:**
- Approve button (green)
- Reject button (red)
- Request More Info button (sends notification to employee asking for clarification)

**If Pending & User is Employee:**
- Withdraw Request button (cancels request, balance released)
- Edit Request button (only if within certain time after submission, e.g., 1 hour)

**If Approved & User is Employee:**
- Cancel Approved Leave button (with reason, may require manager re-approval)
- Request Extension button (extend end date)
- Report Early Return button (if returning before planned end)

**Main Content (Two Columns):**

**Left Column: Leave Details**

**Leave Information Card:**
- Leave Type: Annual Leave (14 days available)
- Start Date: Monday, 20 Jan 2025 (Full Day)
- End Date: Friday, 24 Jan 2025 (Second Half)
- Total Duration: 3.5 working days
- Calendar Days: 5 days
- Excluded: 1 public holiday (22 Jan - Martyrs' Day), 0 weekends
- Applied On: 15 Jan 2025, 10:30 AM

**Reason:**
- Display full reason text
- Expandable if long

**Contact Information:**
- Phone: 01712345678
- Address During Leave: Chittagong, Bangladesh
- Emergency Contact: Father - 01898765432

**Work Handover:**
- Handover To: Fahim Ahmed (link to profile)
- Handover Notes: {Full notes displayed}
- "Notify Handover Person" button (resend notification if needed)

**Supporting Documents:**
- Medical Certificate.pdf [Download] [Preview]

**Impact Analysis (Automatic):**
- Visual indicator of team availability:
  - "⚠️ 2 other counselors on leave during this period: Sadia (20-21 Jan), Tasnia (23-25 Jan)"
  - "Team coverage: 7/10 counselors available (70%)"
  - Helps manager make informed decision

**Right Column: Approval & Activity**

**Approval Workflow Card:**

**If Pending:**
- Submitted By: Rahim Ahmed
- Submitted On: 15 Jan 2025, 10:30 AM
- Pending With: Fahim Khan (Branch Manager)
- Notification Sent: Yes (15 Jan, 10:31 AM)
- Reminder Sent: Yes (16 Jan, 10:00 AM - auto-reminder after 24h)

**If Approved:**
- Submitted By: Rahim Ahmed on 15 Jan
- Approved By: Fahim Khan (Branch Manager) on 16 Jan, 11:45 AM
- Approver Comments: "Approved. Please ensure all pending student applications are handed over to Sadia."
- Approval Duration: 1 day 1 hour (from submission to approval)

**If Rejected:**
- Rejected By: Fahim Khan on 16 Jan
- Rejection Reason: Insufficient staffing during this period
- Manager Comments: "Hi Rahim, we have 3 counselors already on leave during this week and admission season is at peak. Can you please reschedule to the following week (27-31 Jan)? Thanks for understanding."
- Suggested Dates: 27-31 Jan 2025

**Timeline:**
- Leave request created
- Submitted for approval
- Notification sent to approver
- Reminder sent to approver (if pending > 24h)
- Approved by {User} (or Rejected)
- Attendance marked for leave days
- Balance deducted
- (If applicable) Leave started (on start_date)
- (If applicable) Leave ended (on end_date)
- (If applicable) Employee returned early
- (If applicable) Leave cancelled

**Related Information:**
- Employee's Leave History: "View all leaves" link
- Employee's Current Balance: Display all leave balances
- Team Calendar: "View team availability" link

**Comments/Discussion:**
- Internal comments section (similar to student timeline)
- Manager and employee can discuss if clarification needed
- @mention supported

### 4.3.5 Leave Modifications

**Leave Cancellation (Post-Approval):**

**Scenario:** Employee's leave approved for 20-24 Jan, but on 18 Jan, emergency at office, employee needs to cancel.

**Process:**
1. Employee navigates to approved leave request
2. Clicks "Cancel Leave" button
3. Cancellation modal:
   - Reason for Cancellation: Text area (required)
   - Notify Manager: Checkbox (checked)
   - "Confirm Cancellation" button
4. On confirm:
   - Leave status: Approved → Cancelled
   - Balance restored (3.5 days returned to available)
   - Attendance records for leave days deleted (if leave hasn't started yet)
   - Notifications: Manager, Handover person, HR
   - Manager may need to approve cancellation (configurable): If required, status = Cancellation Pending Approval

**Leave Extension:**

**Scenario:** Employee on leave 20-24 Jan, on 23rd realizes needs to extend till 25th.

**Process:**
1. Employee (while on leave, via mobile or portal) clicks "Request Extension"
2. Extension form:
   - New End Date: Date picker (only dates after current end date)
   - Extension Days: Auto-calculated
   - Reason: Text area
   - Supporting Document: Upload (if applicable, e.g., extended medical treatment)
3. Submit
4. Extension request sent to manager for approval (treated as mini leave request)
5. If approved:
   - Original leave `end_date` updated
   - `extension_days` recorded
   - Additional attendance records created
   - Balance deducted for extension days
6. If rejected:
   - Employee expected back on original end date

**Early Return:**

**Scenario:** Leave approved till 24th, employee returns on 23rd.

**Process:**
1. Employee clicks "Report Early Return"
2. Form:
   - Actual Return Date: 23 Jan (before planned 24th)
   - Reason: Optional ("Finished work early", "Family plan changed")
3. Submit
4. System updates:
   - `actual_end_date = 23 Jan` (instead of 24th)
   - `early_return_date = 23 Jan`
   - Unused leave days (0.5 day) credited back to balance
   - Attendance for 24th not marked as leave (employee can punch in normally)
5. Notifications to manager and HR

---

## 4.4 Leave Calendar & Team Availability

### 4.4.1 Team Leave Calendar

**Page:** HRM → Leave → Team Calendar

**View Modes:**
- Month View (default): Calendar grid showing all team members' leaves
- List View: Chronological list of upcoming leaves
- Timeline View: Gantt-style timeline showing overlapping leaves

**Month View Visualization:**

**Calendar Grid:**
- Days as columns (1-31)
- Rows can be:
  - Option A: One row per employee (vertically scrollable)
  - Option B: Each day shows count of employees on leave (click to expand)

**Visual Indicators:**
- Color-coded by leave type:
  - Annual Leave: Blue
  - Casual Leave: Green
  - Sick Leave: Orange
  - Maternity: Pink
  - Unpaid: Gray
- Pending leaves: Dotted/transparent overlay
- Approved leaves: Solid color block
- Public holidays: Highlighted background (all rows)
- Weekends: Gray background

**Hover Interaction:**
- Hover over leave block: Tooltip shows
  - Employee Name
  - Leave Type
  - Duration
  - Status (Approved/Pending)
  - Click for details

**Filters (Sidebar):**
- Branch: Multi-select (Dhaka, Chittagong, All)
- Department: Multi-select
- Team/Pod: Select specific team (e.g., "USA Counseling Team")
- Leave Type: Multi-select
- Status: Approved only / Include Pending / All
- Employee: Search/select specific employee

**Summary Panel (Top):**
- Selected Period: January 2025
- Total Employees: 45
- On Leave Today: 3 employees (6.7%)
- On Leave This Week: 7 employees
- Pending Approvals: 5 requests
- Peak Leave Days: 22-24 Jan (8 employees) ⚠️ Coverage Alert

**Coverage Alert System:**
- If > X% of department on leave on same day (e.g., >30%):
  - Visual alert on those days (red border on date cell)
  - "⚠️ Coverage Alert: 5/10 counselors on leave on 23 Jan"
- Helps managers plan approvals to ensure sufficient staffing

**Export Options:**
- Export Calendar to PDF (printable monthly leave calendar)
- Export to Excel (list of all leaves with details)
- Sync to Google Calendar (iCal feed for personal calendar apps)

### 4.4.2 Public Holidays Management

**Page:** Settings → HRM → Public Holidays

**Purpose:** Define national and optional holidays for the agency.

**Public Holidays List (Year Selector: 2025):**

**Predefined Bangladesh Holidays (Seeded, Editable):**

| Date | Holiday Name | Type | Optional | Branches |
|------|-------------|------|----------|----------|
| 21 Feb | International Mother Language Day | National | No | All |
| 17 Mar | Birthday of Sheikh Mujibur Rahman | National | No | All |
| 26 Mar | Independence Day | National | No | All |
| 14 Apr | Pohela Boishakh (Bengali New Year) | National | No | All |
| 1 May | May Day | National | No | All |
| 16 Dec | Victory Day | National | No | All |
| TBD | Eid-ul-Fitr | Religious (Lunar) | No | All |
| TBD | Eid-ul-Adha | Religious (Lunar) | No | All |
| TBD | Durga Puja | Religious | Yes (Hindu employees) | All |
| 25 Dec | Christmas | Religious | Yes (Christian employees) | All |

**Adding Public Holiday:**
- "Add Holiday" button
- Form:
  - Holiday Name: Input
  - Date: Date picker (or recurring rule for lunar calendar holidays)
  - Type: National / Religious / Regional / Company-Specific
  - Is Optional: Checkbox (if yes, only applicable employees get off)
    - Applicable To: Role/Religion/Department selector
  - Applicable Branches: All or select specific
  - Description: Text area
- Save

**Lunar Calendar Holidays (Eid, etc.):**
- Date changes every year (lunar calendar)
- HR Manager updates actual dates when announced by government
- System sends reminder: "Please update Eid-ul-Fitr 2025 dates (expected late March)"

**Holiday Impact:**
- Holidays auto-excluded from leave calculations
- Attendance not required on holidays (attendance_status = Holiday)
- If employee works on holiday: Eligible for Compensatory Off (configurable)

---

## 5. PAYROLL MANAGEMENT

### 5.1 Salary Structure & Components

**Purpose:** Define how employee compensation is structured, following Bangladesh practices.

**salary_structures** Table

**Schema:**
- `id`, `user_id` (FK - employee)
- `effective_from_date` (when this structure became active)
- `effective_to_date` (nullable - when it ended, for historical tracking)
- `is_active` (boolean - current active structure)

**Earnings Components:**
- `basic_salary` (base salary, typically 40-50% of gross in Bangladesh)
- `house_rent_allowance` (HRA - typically 50% of basic, can be up to 60%)
- `medical_allowance` (typically 10% of basic or fixed amount)
- `conveyance_allowance` (transport, typically 5-10% of basic)
- `special_allowance` (catchall for other benefits)
- `performance_bonus` (monthly performance incentive, variable)
- `commission` (integrated from commission module, variable)
- `overtime_pay` (calculated from overtime hours, variable)
- `other_earnings` (JSON - custom earning components)
- `gross_salary` (sum of all earnings)

**Deductions:**
- `provident_fund_employee` (employee's contribution, typically 8-10% of basic)
- `provident_fund_employer` (employer's contribution, typically matches employee, not deducted but tracked)
- `tax_deduction` (TDS - Tax Deducted at Source, based on Bangladesh tax slabs)
- `loan_deduction` (if employee has loan from company)
- `advance_deduction` (salary advance recovery)
- `absent_deduction` (deduction for absent days, if applicable)
- `late_deduction` (penalty for late arrivals, if policy exists)
- `other_deductions` (JSON - custom deduction components)
- `total_deductions` (sum)

**Net Calculation:**
- `net_salary` (gross_salary - total_deductions)

**Payment Details:**
- `payment_mode` (Bank Transfer, Cash, bKash, Cheque)
- `bank_name`, `bank_account_number`, `bank_branch` (for bank transfer)
- `bkash_number` (if paid via bKash)

**Metadata:**
- `created_at`, `updated_at`

### 5.2 Salary Structure Configuration

**Page:** HRM → Employees → {Employee} → Salary tab

**Salary Structure Form:**

**Earnings Breakdown:**

**Basic Salary:**
- Amount: ৳ 30,000 (input field)
- Description: "Base salary component"

**Allowances (Auto-calculated or Manual):**
- House Rent Allowance (HRA):
  - Calculation Method: Dropdown (% of Basic, Fixed Amount)
  - If % of Basic: Percentage input (50%) → Auto-calculates: ৳ 15,000
  - If Fixed: Amount input
- Medical Allowance:
  - Calculation: % of Basic (10%) → ৳ 3,000
  - Or Fixed: ৳ 3,000
- Conveyance Allowance:
  - Calculation: % of Basic (10%) → ৳ 3,000
  - Or Fixed: ৳ 3,000
- Special Allowance:
  - Fixed Amount: ৳ 2,000 (for role-specific allowances)

**Variable Components:**
- Commission Eligible: Checkbox (Yes for counselors, application managers)
  - If Yes: "Commission calculated based on Finance module settings"
- Overtime Eligible: Checkbox (Yes for hourly workers, No for managers)
  - If Yes: Overtime Rate: Dropdown (1.5x hourly, 2x hourly, Fixed per hour)
- Performance Bonus Eligible: Checkbox
  - If Yes: Max Monthly Bonus: ৳ 10,000

**Gross Salary:**
- Auto-calculated: Basic + HRA + Medical + Conveyance + Special = ৳ 53,000
- Display: "Gross Monthly Salary: ৳ 53,000"

**Deductions:**

**Provident Fund:**
- Employee Contribution: Dropdown (%, Fixed, None)
  - If %: 10% of Basic → ৳ 3,000 per month
- Employer Contribution (Matching): Checkbox
  - If checked: Employer contributes ৳ 3,000 (not deducted from employee, but company expense)
- Provident Fund Account: (tracked separately, accumulated over time)

**Tax (TDS):**
- Tax Calculation Method: Auto (based on Bangladesh tax slabs) / Manual Override
- If Auto: "Estimated Monthly Tax: ৳ 450 (based on annual income ৳ 6,36,000)"
  - Bangladesh Tax Slabs 2024-25 (for reference, system uses latest):
    - First ৳ 3,00,000: 0% (tax-free)
    - Next ৳ 1,00,000 (3L-4L): 5%
    - Next ৳ 3,00,000 (4L-7L): 10%
    - Next ৳ 4,00,000 (7L-11L): 15%
    - Next ৳ 5,00,000 (11L-16L): 20%
    - Above ৳ 16,00,000: 25%
  - Calculation: Annual Gross ৳ 6,36,000
    - Tax-free: ৳ 3,00,000 → ৳ 0
    - Next ৳ 1,00,000 @ 5% → ৳ 5,000
    - Next ৳ 2,36,000 @ 10% → ৳ 23,600
    - Annual Tax: ৳ 28,600
    - Monthly TDS: ৳ 28,600 / 12 = ৳ 2,383 (rounded)
- If Manual: Input field (for special cases, investment rebate adjustments)

**Other Deductions:**
- Loan Installment: ৳ 5,000 per month (if employee has active loan)
- Advance Salary Recovery: (if advance taken)
- Late/Absence Penalty: (if applicable, calculated during payroll)

**Total Deductions:**
- Auto-calculated: ৳ 3,000 (PF) + ৳ 2,383 (Tax) + ৳ 5,000 (Loan) = ৳ 10,383

**Net Salary:**
- **Gross ৳ 53,000 - Deductions ৳ 10,383 = Net ৳ 42,617**
- Display prominently in large font

**Effective Date:**
- Effective From: Date picker (when this structure starts)
- "Save Salary Structure" button

**On Save:**
- Previous structure (if exists): `effective_to_date` set to day before new effective date, `is_active = false`
- New structure: `is_active = true`
- Activity logged: "Salary structure updated for {Employee}"
- Used for payroll calculation from effective date onwards

**Salary Revision History:**
- Shows all past salary structures with effective dates
- Useful for tracking increments, promotions
- Example:
  - 1 Jan 2024 - 31 Dec 2024: Basic ৳ 25,000, Gross ৳ 45,000
  - 1 Jan 2025 - Present: Basic ৳ 30,000, Gross ৳ 53,000
  - Increment: 20% (displayed)

### 5.3 Payroll Processing

**payroll_runs** Table (Monthly Payroll Batch)

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - can be agency-wide or per branch)
- `payroll_month` (e.g., '2025-01' for January 2025)
- `payroll_period_start`, `payroll_period_end` (1 Jan - 31 Jan)
- `payroll_status` (Draft, Processing, Approved, Paid, Closed)
- `total_employees` (count)
- `total_gross_amount`, `total_deductions`, `total_net_amount`
- `processed_by_user_id`, `processed_at`
- `approved_by_user_id`, `approved_at`
- `payment_date` (when salary transferred)
- `notes`, `created_at`, `updated_at`

**payroll_items** Table (Individual Employee Payslips)

**Schema:**
- `id`, `payroll_run_id` (FK), `user_id` (FK - employee)
- `employee_code`, `employee_name` (denormalized for frozen snapshot)
- `designation`, `department`, `bank_account_number` (denormalized)

**Attendance & Leave Data (for calculation):**
- `total_working_days` (in month)
- `days_present`, `days_absent`, `days_on_leave`, `days_holiday`, `days_weekend`
- `late_count`, `total_late_minutes`
- `overtime_hours`, `overtime_amount`

**Earnings (from salary structure + variable components):**
- `basic_salary`, `hra`, `medical_allowance`, `conveyance_allowance`, `special_allowance`
- `commission_amount` (fetched from commission module)
- `performance_bonus`, `overtime_pay`
- `festival_bonus` (if applicable, Eid bonus, etc.)
- `arrears` (if any pending salary from previous months)
- `other_earnings` (JSON)
- `gross_salary` (total earnings)

**Deductions:**
- `provident_fund_employee`, `provident_fund_employer`
- `tax_deduction`, `loan_deduction`, `advance_deduction`
- `absent_deduction` (days_absent × per_day_salary)
- `late_penalty` (if policy exists)
- `other_deductions` (JSON)
- `total_deductions`

**Net Calculation:**
- `net_salary` (gross - deductions)
- `net_payable` (net_salary - any adjustments)

**Payment:**
- `payment_status` (Pending, Paid, On Hold, Failed)
- `payment_mode`, `payment_reference`, `paid_date`

**Payslip:**
- `payslip_pdf_path` (generated PDF file path)
- `payslip_sent_at` (when emailed to employee)

**Metadata:**
- `notes` (internal notes, adjustments explanation)
- `created_at`, `updated_at`

### 5.4 Payroll Processing Workflow

**Page:** HRM → Payroll → Process Payroll

**Monthly Payroll Cycle (Typical: Process on last week of month, pay on 1st of next month):**

**Step 1: Initiate Payroll Run**

**Form:**
- Payroll Month: Dropdown (January 2025, February 2025, etc.)
- Branch: All Branches / Select Specific (if processing per branch)
- Employees: All Active Employees / Select Specific (if processing ad-hoc for some)
- Payment Date: Date picker (when salary will be transferred, e.g., 1 Feb 2025)

**"Generate Payroll" Button**

**On Generate (Background Process):**

1. **Fetch Eligible Employees:**
   - Query all users where `employment_status = Active` (or `Resigned` with `last_working_date` in this month)
   - For selected branch(es)

2. **For Each Employee, Calculate:**

   **A. Attendance Data:**
   - Query `attendance_records` for month
   - Calculate:
     - `total_working_days` = Working days in month (exclude weekends, public holidays)
       - Jan 2025: 31 days - 9 Fridays - 2 holidays = 20 working days (example)
     - `days_present` = Count of Present + Late attendance records
     - `days_absent` = Count of Absent records (where no leave)
     - `days_on_leave` = Count of On Leave (approved leaves)
     - `days_holiday` = Count of holidays
     - `late_count` = Count of late arrivals
     - `overtime_hours` = Sum of approved overtime

   **B. Leave Deductions (if policy exists):**
   - Absent Days: days_absent
   - Unpaid Leave Days: (if employee took unpaid leave)
   - Per Day Salary: basic_salary / total_working_days
   - Absent Deduction: days_absent × per_day_salary
   - (Paid leaves don't affect salary)

   **C. Earnings:**
   - Fetch `salary_structure` where `is_active = true`
   - Basic Salary: From structure
   - Allowances: From structure (HRA, Medical, Conveyance, etc.)
   - Commission: Query `commission_splits` where `payment_status = Approved` and `paid_date IS NULL` for this employee
     - Sum `payable_amount`
     - Mark these commissions as `paid_via = Salary`, `paid_date = payroll_payment_date` (after payroll approved)
   - Overtime Pay: `overtime_hours × overtime_rate`
   - Performance Bonus: Manual entry or from performance module
   - Festival Bonus: (if applicable this month, e.g., Eid month)
     - Bangladesh: 2 festival bonuses per year (1 month basic salary each as per labor law for companies with 50+ employees)
     - Calculate: basic_salary (if Eid month)
   - Gross Salary: Sum of all earnings

   **D. Deductions:**
   - Provident Fund: `basic_salary × employee_pf_percentage`
   - Tax (TDS): Monthly tax amount from salary structure (or recalculated based on YTD income)
   - Loan Deduction: Query `employee_loans` where `is_active = true`, fetch monthly installment
   - Advance Recovery: Query `salary_advances` pending recovery
   - Absent Deduction: Calculated above
   - Late Penalty: (if policy: X BDT per late arrival × late_count)
   - Total Deductions: Sum

   **E. Net Salary:**
   - `gross_salary - total_deductions = net_salary`

3. **Create Payroll Item Record:**
   - All calculated data stored in `payroll_items` table

4. **After All Employees Processed:**
   - `payroll_run` record created
   - `total_employees`, `total_gross_amount`, `total_net_amount` calculated
   - Status: Draft

5. **User Redirected:**
   - To payroll review page
   - Processing summary: "Payroll generated for 45 employees. Total Payable: ৳ 25,00,000"

**Step 2: Review & Adjust Payroll**

**Page:** HRM → Payroll → Payroll Run {Month}

**Summary Panel:**
- Payroll Month: January 2025
- Payment Date: 1 February 2025
- Total Employees: 45
- Total Gross: ৳ 30,00,000
- Total Deductions: ৳ 5,00,000
- **Total Net Payable: ৳ 25,00,000**
- Status: Draft

**Payroll Items Table:**

| Employee | Designation | Days Present | Gross | Deductions | Net | Status | Actions |
|----------|-------------|--------------|-------|------------|-----|--------|---------|
| Rahim Ahmed | Sr. Counselor | 18/20 | ৳ 55,000 | ৳ 10,500 | ৳ 44,500 | ✓ | View / Edit |
| Sadia Islam | Counselor | 20/20 | ৳ 48,000 | ৳ 8,200 | ৳ 39,800 | ✓ | View / Edit |
| Fahim Khan | Manager | 19/20 | ৳ 75,000 | ৳ 15,300 | ৳ 59,700 | ⚠️ On Hold | View / Edit |

**Status Indicators:**
- ✓ Ready for Payment (green)
- ⚠️ On Hold (yellow) - requires review (e.g., employee resigned mid-month, attendance discrepancy)
- ❌ Error (red) - data issue (e.g., missing bank account)

**Actions:**

**View Payslip (from table):**
- Click "View" → Opens detailed payslip (PDF preview or HTML)

**Edit Payroll Item:**
- Click "Edit" → Opens edit modal
- Allows manual adjustments:
  - Add/Edit Bonus: ৳ 5,000 (with reason: "Exceptional performance")
  - Add Deduction: ৳ 1,000 (with reason: "Phone bill recovery")
  - Hold Payment: Checkbox "Put on hold" (with reason)
  - Adjust Days: If attendance data incorrect
- "Save Adjustments" button
- Adjustment logged in payroll item notes

**Bulk Actions:**
- Select multiple employees (checkboxes)
- "Add Bonus to Selected" (e.g., give ৳ 2,000 festival bonus to all)
- "Export Selected" (Excel)

**Export Options:**
- Export Payroll Summary (Excel with all details)
- Export Bank Transfer File (CSV formatted for bank salary upload)
  - Format: Account Number, Employee Name, Amount
  - Used for bulk salary transfer

**Validate Payroll:**
- "Validate Payroll" button
- System checks:
  - All employees have bank account details (if payment_mode = Bank Transfer)
  - No items on hold or error (or acknowledge)
  - Total payable matches available funds (optional budget check)
- Shows validation report
- If errors: Highlights issues, prevents proceeding

**Step 3: Approve Payroll**

**Approval Required:** Branch Manager or Agency Owner approves before payment processing

**"Submit for Approval" Button:**
- Changes status: Draft → Pending Approval
- Notification to approver (typically Agency Owner or Finance Manager)

**Approver Review:**
- Approver navigates to HRM → Payroll → Pending Approvals
- Reviews summary, can drill down to individual payslips
- Actions: Approve / Reject / Request Revision

**Approve:**
- Status: Approved
- Locked (no further edits allowed without unlocking)
- Ready for payment processing

**Reject:**
- Status back to Draft
- HR Manager notified with rejection reason
- Can make corrections and resubmit

**Step 4: Process Payment**

**After Approval:**

**Payment Processing Options:**

**Option A: Bank Transfer (Bulk):**
1. Click "Generate Bank Transfer File"
2. System generates CSV file with format required by bank:
   ```
   Account Number, Employee Name, Amount
   1234567890, Rahim Ahmed, 44500
   9876543210, Sadia Islam, 39800
   ...
   ```
3. HR/Finance uploads this file to bank's salary processing portal
4. Bank processes on payment date
5. HR confirms payment in Meridian:
   - "Mark as Paid" button
   - Upload bank transaction confirmation file (optional)
   - Payment Reference: Input (transaction ID from bank)
   - Paid Date: Date picker (defaults to payment_date)
6. On confirm:
   - All payroll items: `payment_status = Paid`, `paid_date = selected_date`
   - Payroll run: `payroll_status = Paid`
   - Accounting entry created:
     - Debit: Salary Expense ৳ 25,00,000
     - Credit: Bank Account ৳ 25,00,000
   - Commission records linked to this payroll marked as paid

**Option B: Individual Payments (Cash, bKash, etc.):**
1. For each employee (or select multiple):
   - "Record Payment" button
   - Modal: Payment Mode (Cash, bKash, Cheque), Payment Reference, Date
   - Save
2. Each payment marked individually
3. Useful for: Employees paid differently (some cash, some bank)

**Option C: Integration with Payment Gateway:**
- If bKash Business API integrated:
  - "Pay via bKash" button
  - System sends bulk payout API request to bKash
  - bKash transfers to employees' bKash numbers
  - Webhook confirms payment
  - Auto-marked as paid

**Step 5: Generate & Distribute Payslips**

**After Payment:**

**Generate Payslips:**
- "Generate All Payslips" button
- System creates PDF for each employee
- Template: Professional payslip with company letterhead

**Payslip Content (Bangladesh Standard Format):**

```
[Company Logo]                    MERIDIAN CONSULTANCY
                                  Dhaka, Bangladesh
                                  TIN: XXXXXXXXXXXX

==================================================================
                            SALARY SLIP
                         JANUARY 2025
==================================================================

Employee Details:
Name: Rahim Ahmed                    Employee Code: EMP-DKA-0042
Designation: Senior Counselor        Department: Sales
Bank Account: 1234567890             Payment Date: 1 Feb 2025

Attendance Summary:
Total Working Days: 20               Days Present: 18
Days Absent: 0                       Days on Leave: 2 (Annual Leave)
Late Arrivals: 3                     Overtime Hours: 5

------------------------------------------------------------------
EARNINGS                                              AMOUNT (BDT)
------------------------------------------------------------------
Basic Salary                                             30,000.00
House Rent Allowance (50% of Basic)                      15,000.00
Medical Allowance                                         3,000.00
Conveyance Allowance                                      3,000.00
Special Allowance                                         2,000.00
Commission (Student: STD-XXX, STD-YYY)                    5,000.00
Performance Bonus                                         2,000.00
Overtime Pay (5 hours @ 150/hr)                             750.00
------------------------------------------------------------------
GROSS SALARY                                             60,750.00
------------------------------------------------------------------

DEDUCTIONS                                            AMOUNT (BDT)
------------------------------------------------------------------
Provident Fund (10% of Basic)                             3,000.00
Tax Deducted at Source (TDS)                              2,500.00
Loan Installment                                          5,000.00
Absent Deduction (0 days)                                     0.00
Late Penalty (3 × 100)                                      300.00
------------------------------------------------------------------
TOTAL DEDUCTIONS                                         10,800.00
------------------------------------------------------------------

NET SALARY                                               49,950.00
==================================================================
Amount in Words: Forty Nine Thousand Nine Hundred Fifty Taka Only

Employer's Contribution:
Provident Fund (Employer)                                 3,000.00

------------------------------------------------------------------
This is a system-generated payslip. For queries, contact HR.

Generated on: 1 Feb 2025
```

**Distribution:**
- "Send All Payslips" button
- Email sent to each employee with PDF attached
- Subject: "Salary Slip - January 2025"
- Body: "Dear {Name}, Please find attached your salary slip for January 2025. Net Amount Credited: ৳ 49,950. Regards, HR Team"
- `payslip_sent_at` timestamp recorded

**Employee Access:**
- Employees can also download payslips from Employee Portal → My Payslips
- All historical payslips available

**Step 6: Close Payroll**

**Final Step:**
- After all payments processed and payslips sent
- "Close Payroll" button
- Status: Closed
- Payroll run archived (read-only, for historical reference)
- Provident fund balances updated (employee + employer contributions)
- Tax YTD balances updated for each employee (for annual tax calculation)
- Commission records marked as paid
- Loan installments deducted from loan balances

---

## 5.5 Provident Fund Management

**employee_provident_fund** Table

**Schema:**
- `id`, `user_id` (FK - employee)
- `financial_year`
- `opening_balance` (carried from previous year)
- `employee_contributions_ytd` (year-to-date employee contributions)
- `employer_contributions_ytd` (year-to-date employer contributions)
- `interest_earned` (if PF earns interest, calculated annually)
- `withdrawals` (if employee withdrew, rare)
- `closing_balance` (opening + employee + employer + interest - withdrawals)
- `created_at`, `updated_at`

**provident_fund_transactions** Table

**Schema:**
- `id`, `user_id`, `transaction_date`, `transaction_type` (Contribution, Interest, Withdrawal)
- `employee_contribution`, `employer_contribution`, `interest_amount`, `withdrawal_amount`
- `balance_after`, `payroll_run_id` (nullable FK - linked to payroll if contribution)
- `notes`, `created_at`

**Monthly Updates:**
- Each payroll run creates PF transaction
- Employee contribution deducted from salary
- Employer contribution (company expense, not deducted from employee)
- Both credited to employee's PF account

**Annual Interest Calculation:**
- At financial year end, system calculates interest (if applicable)
- Bangladesh: PF typically earns ~10% annual interest (varies)
- Calculation: Average balance × interest rate
- Interest credited to PF account

**PF Statement (Employee View):**
- Employee Portal → My Provident Fund
- Shows:
  - Opening Balance: ৳ 50,000
  - Contributions This Year:
    - Employee: ৳ 36,000 (12 months × ৳ 3,000)
    - Employer: ৳ 36,000
  - Interest Earned: ৳ 5,000
  - Closing Balance: ৳ 1,27,000
- Transaction history (monthly contributions)
- Downloadable statement (PDF)

**PF Withdrawal (On Resignation):**
- When employee resigns and completes exit process:
  - Final settlement includes PF balance
  - HR generates "PF Settlement Request"
  - Approved by management
  - Amount transferred to employee (minus any tax, if applicable)
  - PF account closed

---

## 5.6 Festival Bonus Management

**Bangladesh Context:** 
- Companies typically give 2 festival bonuses per year (Eid-ul-Fitr, Eid-ul-Adha)
- Amount: Usually 1 month's basic salary per bonus (legally mandated for companies with 50+ workers, but good practice for all)

**Implementation:**

**Settings → HRM → Festival Bonuses**

**Configuration:**
- Festival 1:
  - Name: Eid-ul-Fitr Bonus
  - Calculation: 1 × Basic Salary
  - Payable Month: Variable (lunar calendar, HR sets each year)
  - Eligible Employees: All (or based on service duration, e.g., completed 6 months)
  - Pro-rated for new joiners: Yes (if joined mid-year, pro-rated)
- Festival 2:
  - Name: Eid-ul-Adha Bonus
  - Calculation: 1 × Basic Salary
  - Payable Month: Variable
  - Eligibility: Same

**Processing:**
- When processing payroll for bonus month (e.g., April for Eid-ul-Fitr):
  - System auto-adds bonus to earnings
  - Or HR manually adds via "Add Festival Bonus to Payroll" button
  - All eligible employees get bonus in that month's salary
  - Bonus shown separately in payslip

**Pro-ration Example:**
- Employee joined 1 Jan 2025
- Eid-ul-Fitr in April 2025 (4 months service)
- Bonus: Basic Salary × 4/12 = 33% of one month basic
- Fair distribution for new employees

---

## Human Resource Management - Part B (Continued)

---

## 6. PERFORMANCE MANAGEMENT

### 6.1 Performance Management Philosophy

**Purpose:** Structured approach to evaluate, develop, and reward employee performance in a consultancy context.

**Key Principles:**
- **Goal-Oriented:** Employees have clear, measurable goals aligned with business objectives
- **Continuous Feedback:** Not just annual reviews, but ongoing check-ins
- **Pod-Based Evaluation:** Recognizes collaborative work (stewardship contributions)
- **Development-Focused:** Identifies growth opportunities, not just criticism
- **Fair & Transparent:** Criteria known upfront, objective measurement where possible

**Performance Cycle:**
- **Quarterly Reviews:** Lightweight check-ins, goal progress review (for probationers and junior staff)
- **Bi-Annual Reviews:** Mid-year performance review (all staff)
- **Annual Reviews:** Comprehensive performance evaluation (salary increment, promotion decisions)
- **Probation Reviews:** 1-month and 3-month reviews for new employees

### 6.2 Goal Setting & KPIs

**goals** Table

**Schema:**
- `id`, `agency_id`, `user_id` (FK - employee whose goal this is)
- `goal_title` (e.g., "Enroll 15 students for Fall 2025 intake")
- `goal_description` (rich text - detailed objective)
- `goal_category` (Revenue, Student Satisfaction, Process Improvement, Skill Development, Team Collaboration)
- `goal_type` (Individual, Team, Company-wide)

**Measurement:**
- `measurement_type` (Quantitative - number, Qualitative - subjective assessment)
- `target_metric` (if quantitative: target number, e.g., 15 students)
- `current_value` (progress tracking, e.g., 8 students enrolled so far)
- `unit` (students, applications, revenue BDT, hours, etc.)
- `success_criteria` (text - how success is defined if qualitative)

**Timeline:**
- `start_date`, `end_date` (goal period)
- `review_frequency` (Monthly, Quarterly, At End Date)
- `last_reviewed_date`, `next_review_date`

**Status:**
- `goal_status` (Not Started, In Progress, On Track, At Risk, Achieved, Not Achieved, Cancelled)
- `completion_percentage` (0-100%, auto-calculated for quantitative, manual for qualitative)

**Ownership:**
- `created_by_user_id` (manager who set goal or employee if self-set)
- `assigned_by_user_id` (manager)
- `is_collaborative` (boolean - if goal shared by multiple employees, e.g., team goal)
- `collaborator_user_ids` (JSON array if collaborative)

**Weight & Priority:**
- `weight_percentage` (how much this goal contributes to overall performance, e.g., 30%)
- `priority` (High, Medium, Low)

**Alignment:**
- `parent_goal_id` (nullable FK - links to higher-level goal, e.g., individual goal → team goal → company goal)
- `okr_key_result` (if using OKR framework, this is a Key Result under an Objective)

**Metadata:**
- `notes`, `created_at`, `updated_at`, `deleted_at`

**goal_updates** Table (Progress Tracking)

**Schema:**
- `id`, `goal_id` (FK)
- `update_date`, `updated_by_user_id`
- `previous_value`, `new_value` (progress update)
- `completion_percentage`, `status_change` (if status changed)
- `update_notes` (what was done, challenges, next steps)
- `created_at`

### 6.3 Goal Setting Workflow

**Timing:** Beginning of quarter/year, or at employee joining/probation start

**Page:** HRM → Performance → Goals

**Creating a Goal (Manager assigns to Employee):**

**Form:**

**Goal Details:**
- Employee: Dropdown (select employee)
- Goal Title: Input (concise, action-oriented)
  - Example: "Achieve 90% student visa success rate"
- Goal Description: Rich text
  - Template prompts:
    - What: Clear description of objective
    - Why: Alignment with business goals
    - How: Suggested approach or resources
- Category: Dropdown (Revenue, Student Satisfaction, Process Improvement, Skill Development, Team)
- Priority: High / Medium / Low

**Measurement:**
- Is this goal measurable with numbers? Yes / No
- If Yes:
  - Target Metric: Number input (e.g., 15)
  - Unit: Dropdown or input (students, applications, %, hours, BDT)
  - Current Value: 0 (default, will update as progress)
  - Success Criteria: ≥ Target (default) or custom (e.g., "Between 10-15 students")
- If No (Qualitative):
  - Success Criteria: Rich text (describe how achievement will be assessed)
    - Example: "Receive positive feedback from at least 10 students, no complaints, maintain professionalism in all interactions"

**Timeline:**
- Start Date: Date picker
- End Date: Date picker (defaults to end of quarter/year)
- Review Frequency: Monthly / Quarterly / At End Date

**Weight:**
- Weight in Overall Performance: Slider or input (0-100%)
  - Guidance: "All goals for this employee should total 100%"
  - System shows: "Current total weight for {Employee}: 70% (30% remaining)"

**Alignment (Optional):**
- Link to Higher-Level Goal: Dropdown (shows team/company goals)
  - Example: Individual goal "Enroll 15 students" → Team goal "Enroll 150 students" → Company goal "Achieve ৳ 2 Crore revenue"
- Visual: Goal hierarchy tree

**Collaborative Goal:**
- Is this a team goal? Checkbox
- If yes: Select team members (multi-select)
  - All selected employees share this goal

**Actions:**
- Save & Assign (sends to employee)
- Save as Draft (can assign later)

**On Assign:**
- Goal created, status = Not Started
- Notification to employee: "New goal assigned: {Goal Title}. Review and acknowledge."
- Employee receives email with goal details
- Employee must acknowledge (optional workflow):
  - Employee views goal, clicks "Acknowledge" button
  - Can add comments: "I understand this goal and will work towards it"
  - Manager notified of acknowledgment

**Employee Self-Setting Goals (Bottom-Up):**
- Employee can propose their own goals
- Navigate to My Goals → "Propose New Goal"
- Fill same form
- Submit for Manager Approval
- Manager reviews, approves/rejects/modifies
- If approved: Goal becomes active

### 6.4 Goal Tracking & Updates

**Employee View: My Goals**

**Page:** Employee Portal → My Goals

**Dashboard:**
- Summary Cards:
  - Total Goals: 5
  - On Track: 3 (green)
  - At Risk: 1 (yellow)
  - Achieved: 1 (green checkmark)
- Overall Progress: 68% (weighted average of all goals)

**Goal List:**

Each goal card shows:
- Goal Title
- Progress Bar: 8/15 students (53%)
- Status Badge: In Progress / On Track
- Due Date: 31 Mar 2025 (15 days remaining)
- Weight: 30% of overall performance
- Last Updated: 5 days ago
- "Update Progress" button

**Update Progress (Employee Action):**
- Click "Update Progress" on goal
- Modal:
  - Current Value: Input (e.g., increase from 8 to 10 students)
  - Completion %: Auto-calculated or manual input (if qualitative)
  - Status: Dropdown (In Progress, On Track, At Risk, Achieved)
    - If "At Risk": Reason/Challenges: Text area (required)
      - Example: "2 students visa rejected, finding replacements difficult this month"
  - Update Notes: Rich text
    - What I accomplished since last update
    - Challenges faced
    - Next steps
  - Evidence/Attachments: Upload (e.g., screenshot of student enrollments, commission report)
  - "Submit Update" button

**On Submit:**
- `goal_updates` record created
- `current_value` updated
- `completion_percentage` recalculated
- `last_reviewed_date = today`
- If status changed to "At Risk": Manager notified for support
- If status = "Achieved": Manager notified for acknowledgment
- Activity logged

**Manager Review of Updates:**
- Manager receives notification: "{Employee} updated goal: {Title}"
- Manager views update in Goals dashboard
- Can comment on update: "Great progress! Keep it up." or "Let's discuss the challenges in our 1-on-1"
- Can adjust goal if needed (e.g., increase/decrease target based on changing circumstances)

**Automated Progress Tracking (for System-Linked Goals):**

Some goals can be auto-tracked:
- Goal: "Enroll 15 students for Fall 2025"
- System integration: Query students table
  - Count students where `primary_counselor_id = employee_id` AND `intake = Fall 2025` AND `student_status = Active or Visa Approved`
  - Auto-update `current_value` daily (cron job)
  - Employee sees real-time progress without manual updates

**Other Auto-Trackable Goals:**
- "Process 50 applications" → Count applications stewarded
- "Achieve ৳ 5L in commission" → Sum from commission module
- "Maintain 95% attendance" → Calculate from attendance records
- "Complete 3 training courses" → Count from training enrollments

**Goal Detail View:**

**Page:** `/hrm/goals/{id}`

**Displays:**
- Full goal information
- Progress chart (line chart showing value over time)
- Timeline of all updates (chronological)
- Comments/discussion between employee and manager
- Linked higher-level goal (if any)
- Related achievements (students enrolled, applications processed, etc.)

### 6.5 Performance Review Cycles

**performance_reviews** Table

**Schema:**
- `id`, `agency_id`, `user_id` (FK - employee being reviewed)
- `review_cycle_id` (FK to review_cycles table - batch of reviews)
- `review_type` (Probation - 1 Month, Probation - 3 Month, Quarterly, Mid-Year, Annual)
- `review_period_start`, `review_period_end` (period being evaluated)
- `review_code` (auto-generated: PR-DKA-2025-Q1-0042)

**Participants:**
- `reviewer_user_id` (FK - primary reviewer, usually reporting manager)
- `secondary_reviewers` (JSON array - if multiple reviewers, e.g., 360-degree)
- `self_review_completed` (boolean - has employee completed self-assessment?)
- `manager_review_completed` (boolean)

**Review Sections (Scores):**
- `job_knowledge_score` (1-5 rating)
- `quality_of_work_score` (1-5)
- `productivity_score` (1-5)
- `communication_score` (1-5)
- `teamwork_collaboration_score` (1-5)
- `initiative_proactiveness_score` (1-5)
- `attendance_punctuality_score` (1-5)
- `goal_achievement_score` (1-5, based on goals)
- `overall_rating` (1-5 or calculated average)

**Qualitative Feedback:**
- `strengths` (rich text - what employee does well)
- `areas_for_improvement` (rich text - constructive feedback)
- `achievements_this_period` (rich text - notable accomplishments)
- `training_development_needs` (rich text - skills to develop)
- `career_aspirations` (rich text - employee's career goals, from self-review)
- `manager_recommendations` (rich text - promotion, increment, training, PIP, etc.)

**Action Items:**
- `action_items` (JSON array of follow-up actions)
  - Example: [{action: "Enroll in Advanced Excel training", owner: "HR", due_date: "30 Apr 2025"}]

**Review Status:**
- `review_status` (Not Started, Employee Self-Review Pending, Manager Review Pending, Completed, Acknowledged)
- `self_review_submitted_at`, `manager_review_submitted_at`
- `review_meeting_date` (date of face-to-face review discussion)
- `employee_acknowledged_at` (employee signs off on review)
- `employee_comments` (employee can add comments/rebuttals)

**Outcomes:**
- `increment_recommended` (boolean), `increment_percentage` (if applicable)
- `promotion_recommended` (boolean), `promoted_to_designation` (if applicable)
- `bonus_recommended` (boolean), `bonus_amount`
- `performance_improvement_plan_required` (boolean - if underperforming)

**Metadata:**
- `notes`, `created_at`, `updated_at`

### 6.6 Performance Review Workflow

**review_cycles** Table (Batch Management)

**Schema:**
- `id`, `agency_id`, `cycle_name` (e.g., "Q1 2025 Performance Review", "Annual Review 2024-25")
- `review_type` (Quarterly, Mid-Year, Annual), `financial_year`
- `review_period_start`, `review_period_end`
- `self_review_deadline`, `manager_review_deadline`
- `cycle_status` (Planning, Active, Completed, Closed)
- `eligible_employees` (JSON array or all active employees)
- `created_by_user_id`, `created_at`, `updated_at`

**Initiating a Review Cycle (HR Manager):**

**Page:** HRM → Performance → Review Cycles → "Launch New Cycle"

**Form:**
- Cycle Name: Input (e.g., "Annual Performance Review 2024-25")
- Review Type: Dropdown (Quarterly, Mid-Year, Annual, Probation)
- Review Period: Date range (1 Jan 2024 - 31 Dec 2024)
- Eligible Employees: 
  - All Active Employees (default)
  - Filter by: Branch, Department, Role, Employment Type
  - Exclude: Probationers, New joiners < 3 months (configurable)
- Deadlines:
  - Self-Review Deadline: Date picker (e.g., 15 Jan 2025)
  - Manager Review Deadline: Date picker (e.g., 31 Jan 2025)
  - Review Meeting Completion: Date picker (e.g., 15 Feb 2025)
- Review Template: Dropdown (select evaluation criteria template)
  - Template: "Standard Annual Review" (all sections)
  - Template: "Probation Review - 3 Month" (simplified)
  - Template: "Quarterly Check-in" (lightweight)
- Auto-Link Goals: Checkbox (automatically pull goals from review period for evaluation)
- "Launch Review Cycle" button

**On Launch:**
1. Review cycle created, status = Active
2. For each eligible employee:
   - `performance_reviews` record created
   - Status: Employee Self-Review Pending
   - Goals from review period linked
3. Notifications sent:
   - **To All Employees:** "Performance review cycle started. Please complete your self-review by {deadline}."
   - **To All Managers:** "Performance review cycle started. {X} of your direct reports require review. Self-reviews due by {deadline}, your reviews due by {deadline}."
4. Email reminders scheduled (7 days before deadline, 1 day before deadline)

**Employee Self-Review:**

**Access:** Employee Portal → My Performance → Current Review

**Self-Review Form:**

**Section 1: Goal Achievement**
- Lists all goals for review period
- For each goal:
  - Goal Title, Target, Achieved Value
  - Self-Assessment: Dropdown (Exceeded, Met, Partially Met, Not Met)
  - Comments: Text area (explain achievement or challenges)
  - Evidence: Attachments

**Section 2: Self-Rating**
- For each competency:
  - Job Knowledge & Skills: Rating (1-5 stars)
    - 1 = Needs Significant Improvement
    - 2 = Needs Improvement
    - 3 = Meets Expectations
    - 4 = Exceeds Expectations
    - 5 = Far Exceeds Expectations
  - Quality of Work: Rating (1-5)
  - Productivity: Rating (1-5)
  - Communication: Rating (1-5)
  - Teamwork & Collaboration: Rating (1-5)
  - Initiative & Proactiveness: Rating (1-5)
  - Attendance & Punctuality: Rating (1-5)
- Each rating has comment box: "Why did you rate yourself this way? Examples?"

**Section 3: Accomplishments**
- Major Achievements This Period: Rich text
  - Prompt: "What are you most proud of? What impact did you make?"
  - Example: "Successfully enrolled 18 students (target was 15), achieving 120% of goal. Maintained 95% visa success rate. Received 5-star feedback from 12 students."

**Section 4: Challenges & Support Needed**
- Challenges Faced: Rich text
- Support/Resources Needed: Rich text
  - Example: "Need training on new Canadian visa regulations. Would benefit from shadowing senior counselor for complex cases."

**Section 5: Development & Career**
- Skills I Want to Develop: Text area
- Training/Courses Interested In: Text area
- Career Aspirations: Text area
  - Short-term (1 year): "Become team lead for USA counseling"
  - Long-term (3-5 years): "Branch Manager or specialized in immigration law"

**Section 6: Feedback for Management**
- What's working well in the company/team?: Text area
- What could be improved?: Text area
- Any other comments: Text area

**Actions:**
- Save Draft (can complete later)
- Submit Self-Review

**On Submit:**
- Self-review locked (can't edit)
- `self_review_completed = true`, `self_review_submitted_at = now`
- Manager notified: "{Employee} has completed self-review. Please proceed with your review."
- Review status: Manager Review Pending

**Manager Review:**

**Access:** HRM → Performance → My Reviews / Pending Reviews

**Manager Review Interface:**

**Split-Screen View:**
- Left: Employee's self-review (read-only)
- Right: Manager's review form

**Manager Review Form:**

**Section 1: Goal Evaluation**
- Lists same goals
- Manager Assessment for each:
  - Dropdown: Exceeded, Met, Partially Met, Not Met
  - Manager Comments: Text area (provide context, feedback)
  - Can override employee's self-assessment with justification

**Section 2: Manager Rating**
- Same competencies as self-review
- Manager rates independently (1-5)
- Comment box for each (required if rating differs significantly from self-rating, e.g., >1 point difference)

**Section 3: Qualitative Feedback**
- Key Strengths: Rich text
  - Prompt: "What does this employee do exceptionally well?"
- Areas for Improvement: Rich text
  - Prompt: "What specific behaviors/skills should they focus on developing? Be constructive."
- Notable Achievements: Rich text
- Collaboration Score (Unique to Meridian):
  - System calculates: "This employee was part of {X} stewardship pods, received positive feedback from {Y} pod members"
  - Manager comments on teamwork

**Section 4: Development Plan**
- Training Recommendations: Text area
  - Suggested courses, certifications, workshops
- Development Actions: Add multiple action items
  - Action: Input, Owner: Dropdown (Employee, Manager, HR), Due Date: Picker
  - Examples:
    - "Complete online course on Canadian immigration" - Owner: Employee - Due: 30 Apr
    - "Shadow senior counselor for 2 weeks" - Owner: Manager (arrange) - Due: 15 Mar
    - "Attend leadership workshop" - Owner: HR (organize) - Due: 30 Jun

**Section 5: Career Discussion**
- Employee's Career Aspirations: Display (from self-review)
- Manager's Assessment of Career Readiness: Text area
  - Is employee ready for promotion? If not, what's needed?
- Career Path Recommendation: Text area

**Section 6: Performance Outcome**
- Overall Performance Rating: Dropdown or calculated average (1-5)
  - 1: Unsatisfactory (may lead to PIP or termination)
  - 2: Needs Improvement
  - 3: Meets Expectations (solid performer)
  - 4: Exceeds Expectations (high performer)
  - 5: Outstanding (top 10% performer)
- Recommendations:
  - Salary Increment: Checkbox
    - If yes: Percentage: Input (e.g., 10%, 15%, 20%)
    - Effective Date: Date picker
  - Promotion: Checkbox
    - If yes: New Designation: Input
    - New Salary: Input
    - Effective Date: Date picker
  - Performance Bonus: Checkbox
    - If yes: Amount: Input
  - Performance Improvement Plan (PIP): Checkbox (if overall rating ≤ 2)
    - If yes: PIP template auto-loads (90-day improvement plan)
  - No Change / Status Quo: Radio (if solid performance, no increment due to budget)

**Actions:**
- Save Draft
- Submit Review

**On Submit:**
- Manager review locked
- `manager_review_completed = true`, `manager_review_submitted_at = now`
- Review status: Completed (awaiting review meeting)
- Notification to employee: "Your performance review is ready. Your manager will schedule a meeting to discuss."
- Notification to HR: "Review completed for {Employee} by {Manager}"

**Review Meeting (Face-to-Face Discussion):**

**Manager schedules 1-on-1 meeting:**
- Duration: 45-60 minutes
- Private, confidential setting

**Meeting Agenda:**
1. Manager shares review (employee sees manager's ratings and feedback)
2. Discuss strengths, achievements
3. Discuss areas for improvement (constructive)
4. Compare self-review vs. manager review (discuss any significant gaps)
5. Discuss development plan and action items
6. Discuss career aspirations and path
7. Announce increment/promotion/bonus (if applicable)
8. Employee can ask questions, provide additional context
9. Employee can add comments/rebuttals (if they disagree with aspects of review)

**After Meeting:**
- Manager marks review as "Meeting Completed" in system
- `review_meeting_date = date_of_meeting`
- Employee receives copy of review (PDF)
- Employee must acknowledge:
  - "I have reviewed and discussed my performance evaluation"
  - Employee Signature (digital): Checkbox "I acknowledge"
  - Employee Comments (optional): Text area (if they want to add anything)
  - "Submit Acknowledgment" button
- On acknowledge:
  - `review_status = Acknowledged`, `employee_acknowledged_at = now`
  - Review finalized
  - If increment/promotion recommended: HR processes (updates salary structure, designation)
  - If PIP required: PIP process initiated
  - Review archived for historical record

**360-Degree Feedback (Advanced, Optional):**

For senior roles (managers, team leads):
- Multi-rater feedback
- Feedback solicited from:
  - Reporting Manager (as usual)
  - Peers (3-5 colleagues)
  - Direct Reports (if manager)
  - Self
- Aggregated feedback (anonymous peer feedback)
- More comprehensive view of performance
- Configuration:
  - Manager selects reviewers when setting up review
  - Reviewers receive notification, fill simplified feedback form
  - Manager sees aggregated feedback (not individual peer names for objectivity)

### 6.7 Performance Improvement Plan (PIP)

**performance_improvement_plans** Table

**Schema:**
- `id`, `agency_id`, `user_id` (FK - employee on PIP)
- `performance_review_id` (FK - linked review that triggered PIP)
- `pip_code` (PIP-DKA-2025-0001)
- `start_date`, `end_date` (typically 90 days)
- `triggered_reason` (Unsatisfactory Performance, Behavioral Issues, Attendance Issues, etc.)
- `areas_of_concern` (rich text - specific performance gaps)
- `improvement_expectations` (rich text - clear, measurable expectations)
- `support_provided` (rich text - training, mentoring, resources)
- `review_checkpoints` (JSON - dates for check-ins, e.g., Day 30, Day 60, Day 90)
- `pip_status` (Active, Successfully Completed, Not Improved - Termination, Cancelled)
- `manager_user_id`, `hr_user_id`
- `final_outcome`, `outcome_date`
- `created_at`, `updated_at`

**pip_checkpoints** Table

**Schema:**
- `id`, `pip_id`, `checkpoint_date`, `checkpoint_number` (1, 2, 3)
- `manager_assessment` (rich text - progress evaluation)
- `employee_response` (rich text)
- `status` (On Track, Needs More Effort, Not Improving)
- `conducted_by_user_id`, `conducted_at`

**PIP Workflow:**

**Initiation (from Performance Review):**
1. If review rating ≤ 2 and manager checks "PIP Required"
2. HR Manager receives notification
3. HR creates PIP record
4. PIP Meeting scheduled (employee, manager, HR present)

**PIP Meeting:**
- Explain performance concerns (specific examples)
- Outline improvement expectations (SMART goals)
- Define support: Training, mentoring, resources
- Set check-in dates (30, 60, 90 days)
- Employee signs PIP acknowledgment (serious, formal)
- Timeline: 90 days to improve or face termination

**PIP Document (Generated):**
- Employee details
- Period: {Start Date} - {End Date} (90 days)
- Areas of Concern:
  - Example: "Consistently missing enrollment targets (achieved 60% of goal for 2 consecutive quarters)"
  - Example: "Poor communication with students (3 complaints received about unresponsiveness)"
- Expected Improvements:
  - "Achieve at least 90% of enrollment target in next 90 days"
  - "Respond to all student queries within 24 hours"
  - "Receive zero complaints"
- Support Provided:
  - "Weekly 1-on-1 coaching with senior counselor"
  - "Enrollment in communication skills workshop"
  - "Reduced target (from 15 to 10 students) to allow focus on quality"
- Check-in Schedule: Day 30 (30 Mar), Day 60 (29 Apr), Day 90 (29 May)
- Consequences: "Failure to demonstrate improvement may result in employment termination"

**Check-in Process:**
- On checkpoint date, manager and employee meet
- Manager evaluates progress, documents in system
- If improving: Encouragement, continue
- If not improving: Final warning, discuss next steps
- At Day 90:
  - If improved: PIP successfully completed, employee back to normal status
  - If not improved: Termination proceedings begin

---

## 7. TRAINING & DEVELOPMENT

### 7.1 Training Management

**training_programs** Table

**Schema:**
- `id`, `agency_id`, `program_name` (e.g., "Canadian Immigration Regulations - 2025 Update")
- `program_category` (Technical Skills, Soft Skills, Compliance, Product Knowledge, Leadership)
- `description` (rich text)
- `training_provider` (Internal, External Vendor, Online Platform)
- `instructor_name` (if internal), `instructor_user_id` (if staff)
- `duration_hours`, `mode` (In-Person, Online, Hybrid)
- `max_participants`, `cost_per_participant`
- `training_materials_path` (uploaded files: PDFs, videos)
- `is_mandatory` (boolean - required for specific roles)
- `applicable_roles` (JSON - if mandatory, which roles)
- `is_active`, `created_at`, `updated_at`

**training_sessions** Table (Scheduled Instances)

**Schema:**
- `id`, `training_program_id` (FK)
- `session_code` (TS-2025-001)
- `session_date`, `session_time`, `duration_hours`
- `location` (office address, room number, or online link)
- `instructor_user_id`, `max_participants`, `enrolled_count`
- `session_status` (Scheduled, Ongoing, Completed, Cancelled)
- `created_at`, `updated_at`

**training_enrollments** Table

**Schema:**
- `id`, `training_session_id`, `user_id` (FK - enrolled employee)
- `enrollment_date`, `enrollment_status` (Enrolled, Waitlisted, Attended, Completed, No Show, Cancelled)
- `attendance_marked` (boolean), `attended_date`
- `completion_status` (Not Started, In Progress, Completed)
- `assessment_score` (if training has test/quiz)
- `certificate_issued` (boolean), `certificate_path`
- `feedback_rating` (1-5 stars, employee rates training)
- `feedback_comments` (text)
- `created_at`, `updated_at`

### 7.2 Training Workflow

**Creating Training Program (HR Manager/Training Coordinator):**

**Page:** HRM → Training → Programs → "Add Program"

**Form:**
- Program Name, Category, Description
- Provider: Internal / External (if external, vendor details)
- Duration, Mode, Max Participants
- Cost: (tracked for budget)
- Mandatory: If yes, select applicable roles
- Upload Materials: Slides, handouts, videos
- Save

**Scheduling Session:**
- From program detail, "Schedule Session" button
- Date, Time, Location/Link, Instructor, Max Participants
- Save → Session created, status = Scheduled

**Employee Enrollment:**

**Method 1: Self-Enrollment (if not mandatory):**
- Employee portal → Training → Available Programs
- Browse catalog, click "Enroll" on desired program
- Select session date (if multiple sessions)
- Submit enrollment request
- If max participants not reached: Enrolled
- If full: Waitlisted (auto-enrolled if someone cancels)

**Method 2: Manager/HR Assigns:**
- Manager selects employee(s), assigns training
- Notification: "You've been enrolled in {Training}"

**Method 3: Automatic (if mandatory):**
- New employee joins with role "Counselor"
- Mandatory trainings for Counselor role auto-assigned
- HR notified to schedule

**Attendance Tracking:**
- On session date, instructor/HR marks attendance
- Page: Training → Sessions → {Session} → Attendance
- List of enrolled employees with checkboxes
- Mark as Attended / No Show
- Save attendance

**Completion & Certification:**
- After training, if assessment required:
  - Quiz/test administered (can be in-system or external)
  - Score recorded
- If passed (or no assessment):
  - Enrollment status = Completed
  - Certificate auto-generated (PDF with template)
  - Employee can download from portal
- Training completion tracked in employee profile

**Training Effectiveness:**
- Post-training survey (auto-sent after completion)
- Questions:
  - How would you rate the training? (1-5)
  - What did you learn?
  - How will you apply this?
  - Suggestions for improvement?
- Feedback aggregated for training quality improvement

### 7.3 Employee Training Record

**Employee Profile → Training Tab:**

**Displays:**
- Training Completed: List with dates, certificates
- Training In Progress: Current enrollments
- Training Recommended: From performance reviews
- Mandatory Training Pending: Alerts if overdue

**Training History Table:**

| Program | Date Completed | Duration | Score | Certificate |
|---------|----------------|----------|-------|-------------|
| Canadian Immigration - 2025 | 15 Jan 2025 | 8 hours | 85% | [Download] |
| Communication Skills | 10 Dec 2024 | 4 hours | N/A | [Download] |
| Product Knowledge - Meridian | 1 Nov 2024 | 2 hours | 100% | [Download] |

---

## 8. EMPLOYEE SELF-SERVICE PORTAL

### 8.1 Employee Portal Overview

**Access:** Separate URL or section: `/portal/employee` (distinct from student portal)

**After Login (Staff user credentials):**
- Redirects to Employee Dashboard (if role is not administrative)

**Portal Features:**

### 8.2 Employee Dashboard

**Widgets (Customizable):**

**1. Attendance Summary:**
- This Month: 18/20 days present
- Late Arrivals: 2
- Today's Status: Punched In at 9:05 AM (working for 3h 25m)
- Punch In/Out buttons

**2. Leave Balance:**
- Annual Leave: 12.5/14 days
- Casual Leave: 3/10 days
- Sick Leave: 14/14 days
- "Apply for Leave" button

**3. My Goals:**
- Active Goals: 4
- On Track: 3
- At Risk: 1
- Overall Progress: 68%

**4. Upcoming Events:**
- Review Meeting: 25 Jan, 2:00 PM with Manager
- Training: Canadian Immigration - 28 Jan
- Company Holiday: 21 Feb (Language Martyrs' Day)

**5. Recent Payslips:**
- January 2025: ৳ 49,950 [View] [Download]
- December 2024: ৳ 48,500 [View] [Download]

**6. Notifications:**
- Leave request approved
- New goal assigned
- Payslip available for January
- Training enrollment confirmation

**7. My Team (if Manager):**
- Direct Reports: 5
- Pending Approvals: 2 leave requests, 1 attendance correction
- Team on Leave Today: 1 employee

### 8.3 Portal Navigation Menu

**My Profile:**
- Personal Information (view/edit limited fields)
- Employment Details (view only)
- Documents (view, upload if requested)
- Change Password

**Attendance:**
- Punch In/Out
- My Attendance (calendar view, monthly report)
- Request Correction

**Leave:**
- My Leave Balance
- Apply for Leave
- My Leave Requests (pending, approved, history)
- Team Calendar (view team availability)

**Performance:**
- My Goals (view, update progress)
- Performance Reviews (view past reviews, complete current self-review)
- Training & Development
  - My Training (completed, in-progress)
  - Available Programs (browse, enroll)
  - Certificates

**Payroll:**
- My Payslips (downloadable PDFs for all months)
- Salary Structure (view current structure)
- Provident Fund Statement
- Tax (YTD tax deducted, Form 16 equivalent - Bangladesh tax certificate)

**My Tasks:**
- Tasks assigned to me (from task module, if employee has tasks)
- Onboarding tasks (if new employee)

**Company:**
- Announcements (company-wide announcements, broadcast from HRM)
- Policies (employee handbook, HR policies, downloadable PDFs)
- Directory (employee directory, search colleagues, contact info)
- Org Chart (visual organizational structure)

**Help & Support:**
- FAQs
- Submit HR Query (ticketing system or email to HR)
- System Guide

### 8.4 Key Portal Functions

**Update Personal Information:**
- Can edit: Phone, Present Address, Emergency Contact
- Cannot edit: Name, DOB, NID, Bank Account (must request HR)
- Upload photo
- Submit changes → HR approves → Profile updated

**View Payslips:**
- List of all payslips since joining
- Click to view/download PDF
- No ability to edit (read-only)
- Confidential (only own payslips visible)

**Provident Fund Statement:**
- Opening balance, monthly contributions (employee + employer), interest, current balance
- Downloadable PDF statement
- Historical view (year-wise)

**Tax Statement:**
- YTD tax deducted (for filing annual tax return)
- Downloadable certificate (employer provides, required for tax filing in Bangladesh)

**Team Directory:**
- Search by name, department, branch
- View colleague profiles: Name, designation, department, email, phone, office extension
- Direct actions: Send email, call (if system integrated with VOIP)

**Submit HR Query:**
- Form: Subject, Category (Payroll, Leave, Benefits, Other), Description
- Submit → Creates ticket for HR Manager
- HR responds via email or in-system message
- Tracking: "My Queries" shows status (Open, In Progress, Resolved)

---

## 9. HR REPORTS & ANALYTICS

### 9.1 HR Dashboard (HR Manager/Agency Owner)

**Page:** HRM → Dashboard

**Summary Cards:**
- Total Employees: 45 (↑ 3 this month)
- Active: 43
- On Probation: 2
- On Leave Today: 4
- Resigned This Month: 1

**Charts:**

**1. Headcount Trend:**
- Line chart: Total employees over last 12 months
- Shows growth/decline trend

**2. Department Distribution:**
- Pie chart: Employees by department
- Sales: 15, Operations: 10, Marketing: 5, Finance: 3, HR: 2, IT: 2, Admin: 8

**3. Attendance Overview:**
- This month average attendance: 92%
- Late arrivals: 25 (across all employees)
- Absenteeism rate: 3.5%

**4. Leave Utilization:**
- Bar chart: Leave types usage
- Annual Leave: 65% utilized, Casual Leave: 80%, Sick Leave: 30%

**5. Performance Distribution:**
- Last review cycle ratings:
  - Outstanding (5): 5 employees (11%)
  - Exceeds Expectations (4): 15 (33%)
  - Meets Expectations (3): 20 (44%)
  - Needs Improvement (2): 4 (9%)
  - Unsatisfactory (1): 1 (2%)

**6. Training Completion:**
- Mandatory trainings: 95% completed
- Average training hours per employee: 18 hours/year

**Alerts & Notifications:**
- 3 probation reviews due this week
- 5 performance reviews pending manager submission
- 2 employees on PIP (check-ins due)
- 8 leave requests pending approval
- 1 employee attendance < 75% this month

### 9.2 Pre-Built HR Reports

**Page:** HRM → Reports

**Report Categories:**

**A. Employee Reports**

**1. Employee Master List:**
- Filters: Branch, Department, Status, Employment Type
- Columns: Employee Code, Name, Designation, Department, Branch, Joining Date, Status
- Export: Excel, PDF

**2. New Hires Report:**
- Date Range selector
- Lists all employees joined in period
- Metrics: Total hires, by department, by branch
- Average time to hire (from job posting to joining)

**3. Resignation/Turnover Report:**
- Date Range
- Lists all employees who left
- Resignation reasons (if captured)
- Turnover rate: (Resignations / Total Employees) × 100
- Department-wise turnover
- Identifies high-turnover departments

**4. Employee Demographics:**
- Age distribution, Gender distribution
- Education levels, Experience levels
- Helps with diversity analytics

**5. Probation Status Report:**
- Employees currently on probation
- Probation end date approaching (alerts)
- Overdue probation reviews

**B. Attendance Reports**

**1. Monthly Attendance Sheet:**
- Calendar grid (covered earlier)
- Export-friendly for payroll processing

**2. Attendance Summary:**
- Date Range, Branch, Department
- Per employee: Total days, Present, Absent, Leave, Late count, Overtime hours
- Summary: Average attendance %, late arrival %, absenteeism %

**3. Late Arrival Report:**
- Chronic late-comers (>5 lates per month)
- Trend analysis

**4. Overtime Report:**
- Total overtime hours by employee
- Cost calculation (overtime pay)
- Department-wise overtime

**C. Leave Reports**

**1. Leave Utilization Report:**
- By leave type: How much used vs. available
- Identifies leave hoarding (high unused balances)
- Helps plan coverage

**2. Leave Trend Report:**
- Monthly leave applications over time
- Peak leave months (helps with planning)

**3. Leave Balance Report:**
- All employees' current leave balances
- Export for reference

**D. Payroll Reports**

**1. Monthly Payroll Summary:**
- Total gross, total deductions, total net for month
- By branch, by department
- Comparison with previous month

**2. Payroll Register:**
- Detailed breakdown per employee
- All components (basic, allowances, deductions)
- Export for accounting

**3. Provident Fund Report:**
- Total PF contributions (employee + employer)
- By employee, YTD, financial year
- For PF filing

**4. Tax Report (TDS):**
- Total tax deducted
- By employee
- For tax filing/remittance to government

**E. Performance Reports**

**1. Performance Review Summary:**
- Last review cycle: Average rating, distribution
- By department, by manager
- Identifies high/low performers

**2. Goal Achievement Report:**
- All goals, achievement %
- Identifies top achievers
- Goals at risk (alerts)

**3. Training Effectiveness Report:**
- Training programs, attendance, completion rate
- Feedback ratings
- ROI on training (if measurable)

**F. Recruitment Reports**

**1. Recruitment Pipeline:**
- Active job postings, applications received, shortlisted, interviewed, offered, hired
- Conversion rates at each stage
- Average time to hire

**2. Source Effectiveness:**
- Applications by source (BdJobs, LinkedIn, Website, Referral)
- Hire rate by source
- Identifies best recruitment channels

**3. Offer Acceptance Rate:**
- Offers made vs. accepted
- Rejection reasons

### 9.3 Custom HR Report Builder

**Similar to financial custom report builder:**
- Select entity: Employees, Attendance, Leave, Performance, Payroll
- Select fields, filters, grouping
- Save as custom report
- Schedule email delivery

---

## 10. EMPLOYEE EXIT MANAGEMENT

### 10.1 Exit Process Overview

**Resignation/Termination Workflow:**

**employee_exits** Table

**Schema:**
- `id`, `user_id` (FK - exiting employee)
- `exit_type` (Resignation, Termination, Retirement, End of Contract, Absconding)
- `resignation_date` (date resignation submitted)
- `notice_period_days` (standard notice period from contract, e.g., 30 days)
- `last_working_date` (actual last day)
- `notice_buyout` (boolean - did employee/company buy out notice period?)
- `resignation_reason` (dropdown: Better Opportunity, Higher Salary, Personal Reasons, Relocation, Further Studies, Health Reasons, Retirement, Other)
- `resignation_reason_details` (rich text)
- `exit_interview_conducted` (boolean), `exit_interview_date`
- `exit_interview_feedback` (rich text - confidential)
- `exit_checklist_completed` (boolean)
- `full_and_final_settlement_amount`, `settlement_date`, `settlement_paid` (boolean)
- `rehire_eligible` (boolean - would company rehire this person?)
- `exit_status` (Notice Period, Exit Processing, Completed)
- `processed_by_user_id` (HR Manager)
- `created_at`, `updated_at`

### 10.2 Resignation Submission

**Employee Initiates Resignation:**

**Method 1: Via Portal**
- Employee Portal → My Profile → "Submit Resignation"
- Form:
  - Resignation Date: Today (auto-filled)
  - Intended Last Working Date: Date picker (calculated: today + notice period, e.g., 30 days)
  - Reason: Dropdown + Details text area
  - Upload Resignation Letter: PDF/DOC
  - "Submit Resignation" button

**Method 2: Physical Letter**
- Employee submits physical resignation letter to HR
- HR Manager manually enters in system (HRM → Employees → {Employee} → "Record Resignation")

**On Submission:**
1. Exit record created, status = Notice Period
2. Employee's `employment_status` changed to "Resigned"
3. `last_working_date` calculated and stored
4. Notifications:
   - To Reporting Manager: "{Employee} has resigned. Last working date: {Date}. Please plan handover."
   - To HR Manager: "Resignation submitted by {Employee}"
   - To IT/Admin: "Prepare for exit processing"
5. Exit checklist auto-created (project with tasks)

**Manager Actions:**
- Manager acknowledges resignation
- Can initiate counter-offer (if company wants to retain):
  - "Make Counter Offer" button
  - Modal: Proposed increment, promotion, other benefits
  - If employee accepts: Resignation withdrawn, exit record cancelled
  - If employee declines: Proceed with exit

### 10.3 Exit Checklist

**Automatically created project: "Exit Process - {Employee Name}"**

**Tasks (assigned to various teams):**

**HR Tasks:**
- [ ] Conduct exit interview (due: 5 days before LWD)
- [ ] Collect resignation letter (original)
- [ ] Calculate final settlement (due: 3 days before LWD)
- [ ] Process final payroll (including pro-rated salary, leave encashment)
- [ ] Issue experience letter (after LWD)
- [ ] Issue relieving letter (after LWD)
- [ ] Update employee status to Inactive

**Manager Tasks:**
- [ ] Plan knowledge transfer/handover (due: 10 days before LWD)
- [ ] Identify replacement/reassign responsibilities
- [ ] Collect all work-in-progress reports
- [ ] Transfer stewarded students to other counselors

**IT Tasks:**
- [ ] Revoke system access (on LWD)
- [ ] Disable email account (after 7 days for email forwarding)
- [ ] Collect laptop/equipment (on LWD)

**Admin/Finance Tasks:**
- [ ] Collect ID card, access card, keys (on LWD)
- [ ] Collect company assets (mobile, SIM, etc.)
- [ ] Clear pending dues (loans, advances)
- [ ] Process final settlement payment

**Employee Tasks:**
- [ ] Complete handover documentation
- [ ] Return all company property
- [ ] Provide forwarding address and contact for future correspondence

**Checklist Completion:**
- Each task marked as done
- Cannot process final settlement until all tasks complete
- On full completion: Exit status = Exit Processing

### 10.4 Exit Interview

**Purpose:** Understand why employee is leaving, gather feedback to improve retention.

**Conducted By:** HR Manager (confidential, honest feedback encouraged)

**Timing:** 3-7 days before last working date

**Exit Interview Form (in system or face-to-face, then entered):**

**Questions:**
1. What is your primary reason for leaving?
2. What did you like most about working here?
3. What did you like least?
4. How would you rate your relationship with your manager? (1-5)
5. Did you feel valued and recognized for your contributions?
6. Were you satisfied with your compensation and benefits?
7. What could the company have done to retain you?
8. Would you recommend this company to others? (1-10, NPS-style)
9. Any suggestions for improving the work environment?
10. Where are you going next? (optional, for tracking)

**HR Notes:**
- Confidential observations
- Patterns identified (if multiple exits for similar reasons)

**Actionable Insights:**
- If multiple exits due to "low salary": Management alerted to review compensation
- If multiple exits due to "poor management": Manager flagged for review/training
- If "Better opportunity": Acceptable, less concerning
- If "Toxic culture" or "Harassment": Immediate investigation

### 10.5 Full & Final Settlement

**Calculation (Auto-generated by system):**

**Page:** HRM → Employees → {Exiting Employee} → Exit → "Calculate Settlement"

**Settlement Components:**

**A. Dues to Employee:**

1. **Salary for Last Month (Pro-rated):**
   - Worked days: 15 days (if last working date is 15th)
   - Per day salary: Gross Salary / Total days in month
   - Amount: ৳ 25,000

2. **Leave Encashment:**
   - Unused Annual Leave: 10 days
   - Per day rate: Basic Salary / 30 (standard formula)
   - Encashment: 10 × (৳ 30,000 / 30) = ৳ 10,000

3. **Provident Fund (PF) Settlement:**
   - Employee's PF balance: ৳ 80,000
   - Employer's PF contribution: ৳ 80,000
   - Total PF: ৳ 1,60,000
   - (Transferred to employee's bank or PF account as per law)

4. **Notice Pay (if company waives notice period):**
   - If company asks employee to leave before notice period end:
   - Notice pay: Remaining days × per day salary

5. **Pending Reimbursements:**
   - Any approved expenses not yet paid: ৳ 2,000

6. **Bonus/Commission (if due):**
   - Pro-rated performance bonus: ৳ 5,000

**B. Deductions from Employee:**

1. **Short Notice (if employee didn't serve full notice):**
   - Notice period: 30 days
   - Served: 20 days
   - Short by: 10 days
   - Deduction: 10 × per day salary = ৳ 10,000

2. **Pending Loan Recovery:**
   - Outstanding loan: ৳ 15,000

3. **Salary Advance Not Recovered:**
   - Amount: ৳ 5,000

4. **Unreturned Assets:**
   - Laptop not returned: ৳ 50,000 (deducted until returned)

**C. Net Settlement:**
- Total Dues: ৳ 2,82,000
- Total Deductions: ৳ 80,000
- **Net Payable: ৳ 2,02,000**

**Settlement Document (PDF):**
- Professional format
- All components detailed
- Employee signature (acknowledgment that this is final)

**Payment:**
- Via bank transfer or cheque
- Payment reference recorded
- Settlement status: Paid
- Settlement date: Date of payment
- Employee receives copy of settlement statement

### 10.6 Post-Exit

**On Last Working Date:**
1. Employee's `employment_status = Inactive`
2. `last_working_date` confirmed
3. System access revoked (login disabled)
4. Email account set to forward to manager for 7 days, then disabled
5. Removed from all stewardship pods (students reassigned)
6. Attendance tracking stopped

**After Exit:**
1. Experience Letter Issued:
   - Template: Company letterhead
   - Content: "{Employee} worked with us from {Joining Date} to {Last Working Date} as {Designation}. During this tenure, they worked on {brief description}. We wish them success in future endeavors."
   - Signed by HR Manager/Branch Manager
   - Provided on request (usually within 7 days of LWD)

2. Relieving Letter Issued:
   - Confirms employee is relieved of duties
   - No pending dues
   - Useful for joining new company

3. Tax Documents:
   - Form 16 equivalent (tax deduction certificate for the year)
   - Provided by January of next year for tax filing

**Rehire Eligibility:**
- HR Manager marks: Rehire Eligible - Yes/No
- If Yes: Employee data retained, can be considered for future openings
- If No: Flagged (reason noted internally)

**Exit Analysis (Periodic):**
- HR runs exit reports quarterly
- Identifies trends: High turnover departments, common exit reasons
- Presents to management with recommendations (increase salaries, improve management, better work-life balance, etc.)

## Integration Hub, Workflow Automation & Communication Suite

---

## 1. INTEGRATION HUB ARCHITECTURE

### 1.1 Integration Philosophy

**Core Principle:** Enable the agency to connect Meridian Unison with any external service without developer intervention, using a visual, GUI-only configuration interface.

**Supported Integration Types:**

1. **Inbound Webhooks:** Receive data from external systems (Facebook Lead Ads, contact forms, Zapier, etc.)
2. **Outbound Webhooks:** Send data to external systems when events occur in Meridian
3. **API Integrations:** Two-way communication with external services (SMS providers, email services, payment gateways - already covered in Response 6-A)
4. **File-Based Imports:** Manual or scheduled imports (CSV, Excel for leads, attendance, etc.)

### 1.2 Integration Database Schema

**integrations** Table (Master Registry)

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - can be agency-wide)
- `integration_code` (unique: INT-FBADS-001, INT-SMTP-001)
- `integration_name` (e.g., "Facebook Lead Ads - Dhaka Campaign", "BulkSMSBD Gateway")
- `integration_type` (Webhook - Inbound, Webhook - Outbound, API, Email, SMS, Payment, Social Media, File Import)
- `integration_category` (Lead Capture, Communication, Payment, Marketing, Other)
- `provider` (facebook, google, zapier, custom, smtp, sms_provider, etc.)

**Status & Configuration:**
- `is_active` (boolean - enable/disable integration)
- `is_test_mode` (boolean - sandbox mode for testing)
- `configuration` (JSON - stores all settings, API keys, field mappings)
- `authentication_type` (None, API Key, OAuth, Basic Auth, Token)
- `authentication_credentials` (JSON encrypted - API keys, tokens, secrets)

**Webhook-Specific:**
- `webhook_url` (auto-generated unique URL: `https://agency.meridian.com/webhooks/inbound/{unique_token}`)
- `webhook_secret` (for signature verification)
- `webhook_events` (JSON array - which events trigger this webhook)

**Rate Limiting & Security:**
- `rate_limit_per_minute` (max requests per minute, default 60)
- `rate_limit_per_hour` (max requests per hour, default 1000)
- `ip_whitelist` (JSON array - restrict to specific IPs if needed)

**Logging:**
- `last_sync_at` (last successful data exchange)
- `last_error_at`, `last_error_message`
- `total_requests_count`, `total_success_count`, `total_error_count`

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**integration_logs** Table (Activity Audit)

**Schema:**
- `id`, `integration_id` (FK)
- `log_type` (Request Received, Response Sent, Data Processed, Error)
- `direction` (Inbound, Outbound)
- `request_payload` (JSON - full request data)
- `response_payload` (JSON - response sent)
- `processed_data` (JSON - transformed data after mapping)
- `status` (Success, Failed, Partial Success)
- `error_message` (if failed)
- `processing_time_ms` (performance tracking)
- `ip_address`, `user_agent`
- `created_entity_type` (Lead, Student, Payment, etc. - if data created)
- `created_entity_id` (ID of created record)
- `created_at`

**Indexes:**
- Index on `integration_id`, `created_at` for log queries
- Index on `status` for error monitoring

---

## 2. WEBHOOK RECEIVER SYSTEM

### 2.1 Inbound Webhook Architecture

**Purpose:** Receive data from external systems in real-time and automatically create/update records in Meridian.

**Webhook Endpoint Pattern:**
```
POST https://agency.meridian.com/webhooks/inbound/{integration_token}
```

**Security Layers:**
1. **Unique Token:** Each integration has a unique, unguessable token (32-char random string)
2. **Signature Verification:** Validates request came from legitimate source
3. **IP Whitelisting:** Optional restriction to known IPs
4. **Rate Limiting:** Prevents abuse (max 60 requests/min per integration)

### 2.2 Facebook Lead Ads Integration (Detailed Example)

**Use Case:** Automatically capture leads from Facebook Lead Ads campaigns and create Lead records in Meridian in real-time.

**Setup Workflow:**

**Page:** Settings → Integrations → Add Integration → Select "Facebook Lead Ads"

**Step 1: Basic Configuration**

**Form Fields:**
- Integration Name: Input (e.g., "Facebook Lead Ads - Dhaka Spring Campaign")
- Branch: Dropdown (Dhaka, Chittagong, All)
- Default Lead Source: Auto-set to "Facebook Lead Ads"
- Campaign Identifier: Input (optional, for tracking, e.g., "SPRING2025-DKA")

**Step 2: Facebook Connection**

**Option A: Via Facebook Business Integration (Recommended)**
- "Connect to Facebook" button
- OAuth flow:
  1. Redirects to Facebook login
  2. User authorizes Meridian app to access Lead Ads
  3. Facebook returns access token
  4. System stores encrypted token
  5. Fetches list of Facebook Pages and Lead Forms
- Select Facebook Page: Dropdown (shows pages user manages)
- Select Lead Form: Dropdown (shows active lead forms on selected page)
- Preview: Shows sample lead data from selected form

**Option B: Manual Webhook Setup (for advanced users or unsupported regions)**
- Webhook URL (Generated): Display read-only URL
  ```
  https://agency.meridian.com/webhooks/inbound/fb_abc123xyz789def456ghi
  ```
- Instructions:
  - "Copy this URL"
  - "Go to Facebook Business Manager → Lead Ads → Webhooks"
  - "Paste URL and subscribe to 'leadgen' events"
  - "Set Verify Token to: {auto-generated token, displayed}"
- Verification: "Test Webhook" button (sends test payload)

**Step 3: Field Mapping (Visual Mapper)**

**Purpose:** Map Facebook Lead Ad fields to Meridian Lead fields.

**Interface: Two-Column Drag-and-Drop Mapper**

**Left Column: Facebook Fields (Source)**
- Lists all fields from selected lead form
- Auto-detected from Facebook API or sample data
- Example fields:
  - `full_name`
  - `email`
  - `phone_number`
  - `country` (if asked in form)
  - `city`
  - `degree` (custom field in FB form)
  - `interested_program` (custom)
  - `preferred_country` (custom)

**Right Column: Meridian Fields (Destination)**
- Lists all fields in `leads` table
- Standard fields:
  - `first_name`
  - `last_name`
  - `email`
  - `phone`
  - `whatsapp_number`
  - `city`
  - `country`
  - `highest_education`
  - `interested_countries` (JSON array)
  - `interested_intake`
  - `interested_course_level`
  - Custom fields (if any created by agency)

**Mapping Interaction:**

**Simple 1:1 Mapping:**
- Drag Facebook field to Meridian field
- Or use dropdowns: For each Meridian field, select corresponding Facebook field
- Example:
  - Facebook `email` → Meridian `email`
  - Facebook `phone_number` → Meridian `phone`

**Name Splitting (Common Scenario):**
- Facebook has `full_name`: "Rahim Ahmed Khan"
- Meridian has `first_name` and `last_name` (separate fields)
- Mapping option: "Split full_name"
  - Algorithm: 
    - First word → `first_name` ("Rahim")
    - Remaining → `last_name` ("Ahmed Khan")
  - Or: First + Second → first_name, Rest → last_name
  - Configurable split logic

**Conditional Mapping:**
- Facebook field: `interested_program` (values: "USA", "UK", "Canada", "Australia")
- Meridian field: `interested_countries` (JSON array)
- Mapping: `interested_program` → `interested_countries`
  - Transformation: Wrap in array: ["USA"]
- Or: Multiple Facebook fields → Single Meridian field
  - Facebook: `country_choice_1`, `country_choice_2`, `country_choice_3`
  - Meridian: `interested_countries`
  - Mapping: Combine into array: ["USA", "UK", "Canada"]

**Default Values (for unmapped fields):**
- Meridian requires `lead_source`: Not in Facebook data
- Set default: "Facebook Lead Ads" (auto-filled)
- Meridian `branch_id`: Set to selected branch from Step 1

**Data Transformation Rules:**
- Phone formatting: Facebook may return +8801712345678, Meridian stores 01712345678
  - Transformation: "Remove country code if Bangladesh (+880)"
- Email lowercase: Force email to lowercase
- Trim whitespace: Remove leading/trailing spaces

**Validation Rules:**
- Required fields: Email OR Phone (at least one must be present)
- If missing: Log error, send alert, discard or flag for manual review

**Mapping Preview:**
- "Preview Mapping" button
- Uses sample lead from Facebook (or test data)
- Shows:
  - Facebook Data (JSON)
  - Mapped Meridian Data (JSON)
  - Highlighting: Green = mapped successfully, Red = validation error, Yellow = using default
- Allows testing before going live

**Step 4: Lead Assignment**

**Auto-Assignment Rules:**
- Assign to Pod: Dropdown
  - Default Intake Pod (from branch settings)
  - Specific Pod (select users)
  - Round Robin (distribute among selected users)
- Notification: 
  - Notify pod members: Checkbox (checked)
  - Send SMS alert: Checkbox (for high-value campaigns)

**Step 5: Auto-Responder (Optional)**

**Send Immediate Reply to Lead:**
- Enable Auto-Reply: Checkbox
- If enabled:
  - Reply Method: Email / SMS / Both
  - Email Template: Dropdown (select pre-defined template)
    - Template: "Thank you for your interest! We'll contact you within 24 hours."
  - SMS Template: Dropdown
    - Template: "Thanks for contacting {Agency}! Our counselor will call you soon."
  - Reply Delay: Immediate / 5 minutes / 30 minutes (to seem more human)

**Step 6: Testing & Activation**

**Test Integration:**
- "Send Test Lead" button
- System simulates Facebook webhook with test payload
- Shows processing in real-time:
  - Webhook received ✓
  - Data mapped ✓
  - Lead created: LD-00345 (link to view)
  - Pod assigned ✓
  - Notification sent ✓
- If errors: Shows error message with fix suggestions

**Activate:**
- Toggle: "Activate Integration" (green switch)
- Once activated:
  - Webhook is live
  - Real leads from Facebook will be captured
- Status indicator: Active (green), Inactive (gray), Error (red)

**Save Integration**

**On Save:**
1. Integration record created with all configuration
2. Webhook URL generated (if not already)
3. If Facebook OAuth: Subscription created via Facebook Graph API
4. Integration listed in Integrations dashboard
5. Activity logged: "Facebook Lead Ads integration created by {User}"

### 2.3 Webhook Request Processing (Technical Flow)

**When Webhook Endpoint Receives Request:**

```
POST /webhooks/inbound/fb_abc123xyz789def456ghi
Headers:
  X-Hub-Signature: sha256=abc123...
  Content-Type: application/json
Body:
  {
    "object": "page",
    "entry": [{
      "id": "123456789",
      "time": 1674123456,
      "changes": [{
        "value": {
          "form_id": "987654321",
          "leadgen_id": "lead_123abc",
          "created_time": 1674123456,
          "page_id": "123456789",
          "adgroup_id": "456789123"
        },
        "field": "leadgen"
      }]
    }]
  }
```

**Processing Steps:**

**Step 1: Security Validation**
- Extract `integration_token` from URL (fb_abc123xyz789def456ghi)
- Look up integration in database
- If not found: Return 404 Not Found
- If `is_active = false`: Return 403 Forbidden, log "Integration disabled"
- Verify signature (X-Hub-Signature):
  - Compute HMAC-SHA256 of request body using `webhook_secret`
  - Compare with provided signature
  - If mismatch: Return 401 Unauthorized, log "Invalid signature"
- Check rate limit:
  - Query integration_logs for this integration in last 1 minute
  - If count > `rate_limit_per_minute`: Return 429 Too Many Requests
- Check IP whitelist (if configured):
  - If request IP not in whitelist: Return 403 Forbidden

**Step 2: Parse Payload**
- Extract `leadgen_id` from payload
- Check duplicate (to prevent re-processing):
  - Query integration_logs: WHERE `integration_id` AND `request_payload` contains `leadgen_id`
  - If exists: Return 200 OK "Already processed" (idempotent)
- For Facebook: Make API call to fetch full lead data
  ```
  GET https://graph.facebook.com/v12.0/{leadgen_id}
    ?access_token={stored_access_token}
  Response:
    {
      "id": "lead_123abc",
      "created_time": "2025-01-20T10:30:00+0000",
      "field_data": [
        {"name": "full_name", "values": ["Rahim Ahmed Khan"]},
        {"name": "email", "values": ["rahim@email.com"]},
        {"name": "phone_number", "values": ["+8801712345678"]},
        {"name": "interested_program", "values": ["USA"]}
      ]
    }
  ```

**Step 3: Data Transformation (Apply Field Mapping)**
- Retrieve `configuration.field_mapping` from integration record
- For each Meridian field in mapping:
  - Find corresponding Facebook field
  - Apply transformation rules:
    - Name splitting: "Rahim Ahmed Khan" → first_name: "Rahim", last_name: "Ahmed Khan"
    - Phone formatting: "+8801712345678" → "01712345678"
    - Array wrapping: "USA" → ["USA"]
  - Apply default values for unmapped fields:
    - `lead_source` = "Facebook Lead Ads"
    - `branch_id` = configured branch
    - `source_details` = {campaign_id, ad_id, form_id} (JSON)
- Validate required fields:
  - `first_name` and `last_name`: Present ✓
  - `email` OR `phone`: Present ✓ (email: rahim@email.com)
- Build Lead data object:
  ```json
  {
    "first_name": "Rahim",
    "last_name": "Ahmed Khan",
    "email": "rahim@email.com",
    "phone": "01712345678",
    "whatsapp_number": "01712345678",
    "interested_countries": ["USA"],
    "lead_source": "Facebook Lead Ads",
    "source_details": {
      "facebook_lead_id": "lead_123abc",
      "form_id": "987654321",
      "campaign_id": "456789123"
    },
    "branch_id": 1,
    "lead_status": "New"
  }
  ```

**Step 4: Duplicate Detection**
- Check if lead already exists:
  - Query leads WHERE `email` = "rahim@email.com" OR `phone` = "01712345678"
  - If found:
    - **Option A (Default):** Skip creation, update existing lead with new source_details, log "Duplicate lead, updated existing LD-00123"
    - **Option B (Configurable):** Create new lead anyway (user preference)
    - **Option C:** Merge/append to existing lead notes

**Step 5: Create Lead**
- If not duplicate (or config allows):
  - Create lead record in `leads` table
  - `lead_code` auto-generated: LD-00345
  - All mapped fields saved
  - `created_at` = now

**Step 6: Assign Stewardship**
- Based on assignment rules:
  - If "Default Intake Pod": Query pod members, create stewardships
  - If "Round Robin": 
    - Query last assignment from this integration
    - Assign to next user in rotation
    - Create stewardship with role "Primary Curator"
  - For each steward: Create `stewardships` record

**Step 7: Trigger Workflows**
- Event: "Lead Created from Facebook Lead Ads"
- Query active workflows with this trigger
- Execute actions (covered in Section 3: Workflow Automation)
  - Example: Send auto-reply email
  - Example: Send SMS to lead
  - Example: Notify pod members

**Step 8: Send Notifications**
- If "Notify pod members" enabled:
  - Email to each pod member: "New lead assigned: Rahim Ahmed Khan from Facebook campaign"
  - In-app notification
  - If "SMS alert" enabled: SMS to primary curator

**Step 9: Auto-Responder**
- If auto-reply enabled:
  - Queue email job: Send template email to rahim@email.com
  - Queue SMS job: Send template SMS to 01712345678
  - Log in communications table

**Step 10: Logging**
- Create `integration_logs` record:
  - `integration_id` = current integration
  - `log_type` = "Data Processed"
  - `direction` = "Inbound"
  - `request_payload` = full Facebook payload (JSON)
  - `processed_data` = mapped Lead data (JSON)
  - `status` = "Success"
  - `created_entity_type` = "Lead"
  - `created_entity_id` = 345 (LD-00345)
  - `processing_time_ms` = 450ms
  - `created_at` = now
- Update integration record:
  - `last_sync_at` = now
  - `total_requests_count` += 1
  - `total_success_count` += 1

**Step 11: Return Response**
- HTTP 200 OK
- Body: `{"status": "success", "lead_id": "LD-00345", "message": "Lead created successfully"}`
- Facebook/external system receives confirmation

**Error Handling:**
- If any step fails:
  - Log error in integration_logs with `status = Failed`, `error_message`
  - Update integration: `last_error_at` = now, `last_error_message`, `total_error_count` += 1
  - Send alert to admin: "Facebook integration error: {error}"
  - Return HTTP 500 or appropriate error code (but still 200 to prevent Facebook retries if already logged)

**Performance:**
- Target: Process webhook in < 500ms
- Queue heavy tasks (email sending, SMS) as background jobs
- Return response immediately after creating lead

---

## 2.4 Generic Webhook Integration (Custom Sources)

**Use Case:** Integrate with any webhook-enabled service (Zapier, custom website forms, other CRMs, etc.)

**Setup: Settings → Integrations → Add Integration → "Custom Webhook"**

**Configuration:**

**Step 1: Basic Info**
- Integration Name: "Zapier Lead Integration"
- Entity to Create: Dropdown (Lead, Student - direct, Task, etc.)

**Step 2: Webhook URL Generation**
- System auto-generates unique URL: `https://agency.meridian.com/webhooks/inbound/custom_xyz789abc123`
- Display with copy button
- Instructions: "Configure your external system to POST data to this URL"

**Step 3: Request Format**
- Expected Content-Type: JSON (default) / Form URL-Encoded / XML
- Sample request structure: User provides or system shows template
  ```json
  {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "01712345678",
    "country_interest": "Canada",
    "message": "I want to study MBA"
  }
  ```

**Step 4: Field Mapping (Same Visual Mapper)**
- Left: External fields (user defines or auto-detected from sample)
  - User can manually add field names: `name`, `email`, `phone`, `country_interest`, `message`
- Right: Meridian fields
- Drag to map
- Transformation options:
  - Split name: `name` → `first_name` + `last_name`
  - Text to array: `country_interest` = "Canada" → `interested_countries` = ["Canada"]
  - Default values, validations

**Step 5: Authentication (Optional)**
- Require Authentication: Checkbox
- If yes:
  - Auth Type: API Key / Basic Auth / Token
  - If API Key: 
    - Expected Header: Input (e.g., "X-API-Key")
    - Valid Key Value: Input (e.g., "secret_key_abc123")
    - Webhook will reject requests without matching key
  - If Basic Auth: Username, Password
  - If Token: Expected token value

**Step 6: Test & Activate**
- "Send Test Request" button
- User can POST test data via curl or tool
- System shows received payload, mapped data, created entity
- Activate integration

**Usage:**
- External system sends POST to webhook URL
- Meridian processes same as Facebook (security, mapping, entity creation, notifications)

---

## 2.5 Outbound Webhooks (Event Broadcasting)

**Purpose:** Send data from Meridian to external systems when specific events occur.

**Use Case:** When a student's visa is approved, send data to external CRM, accounting software, or trigger Zapier workflow.

**Setup: Settings → Integrations → Add Integration → "Outbound Webhook"**

**Configuration:**

**Step 1: Trigger Event**
- Select Event: Dropdown
  - Lead Created
  - Lead Status Changed
  - Visitor Checked In
  - Student Converted
  - Student Status Changed to "Visa Approved"
  - Invoice Paid
  - Payment Received
  - Application Submitted
  - Commission Calculated
  - Employee Joined
  - (100+ events available)

**Step 2: Destination**
- Webhook URL: Input (external system's endpoint, e.g., https://external-crm.com/webhooks/student)
- HTTP Method: POST (default) / PUT / PATCH
- Content-Type: JSON / XML / Form URL-Encoded
- Custom Headers (optional):
  - Add header: Key-Value pairs
  - Example: "Authorization: Bearer token_abc123", "X-Custom-Header: value"

**Step 3: Payload Configuration**
- Payload Template: JSON editor with variable insertion
- Variables available: All fields of triggered entity
- Example for "Student Visa Approved" event:
  ```json
  {
    "event": "student_visa_approved",
    "timestamp": "{{now}}",
    "student": {
      "id": "{{student.student_code}}",
      "name": "{{student.first_name}} {{student.last_name}}",
      "email": "{{student.email}}",
      "phone": "{{student.phone}}",
      "destination_country": "{{student.destination_country}}",
      "visa_approved_date": "{{student.status_changed_at}}",
      "counselor": "{{student.primary_counselor.name}}"
    },
    "agency": {
      "name": "{{agency.name}}",
      "branch": "{{student.branch.name}}"
    }
  }
  ```
- Variable insertion: Dropdown or autocomplete (start typing `{{` and suggestions appear)

**Step 4: Conditions (Optional)**
- Send webhook only if: Add conditions
  - Example: Only if `student.destination_country = "USA"`
  - Example: Only if `invoice.amount > 50000`
- Condition builder: Field, Operator (=, !=, >, <, contains, in), Value

**Step 5: Retry Logic**
- Retry on Failure: Checkbox (checked by default)
- Max Retries: 3 (default), configurable 0-5
- Retry Delay: Exponential backoff (1 min, 5 min, 15 min)
- Failure Action: 
  - Log and Alert Admin (default)
  - Mark Entity with Flag (e.g., flag student record "Webhook failed")

**Step 6: Test**
- "Send Test Webhook" button
- Select a sample entity (e.g., pick a student)
- System sends test payload to configured URL
- Shows response from external system
- Logs test request

**Step 7: Activate**

**When Event Occurs:**
1. System detects event (e.g., student status changed to "Visa Approved")
2. Query active outbound webhooks for this event type
3. For each webhook:
   - Check conditions (if any)
   - Build payload using template and entity data
   - Queue webhook job (background, non-blocking)
4. Worker processes job:
   - HTTP POST to configured URL with payload
   - Headers, authentication included
   - Timeout: 30 seconds
   - If success (HTTP 200-299): Log success
   - If failure: Retry based on config, log error, alert if max retries exceeded

---

## 2.6 Integration Dashboard & Monitoring

**Page:** Settings → Integrations

**List View:**

| Integration | Type | Status | Last Sync | Success Rate | Actions |
|-------------|------|--------|-----------|--------------|---------|
| Facebook Lead Ads - Dhaka | Inbound Webhook | Active ✓ | 2 min ago | 98% (245/250) | View / Edit / Logs / Deactivate |
| BulkSMSBD Gateway | SMS API | Active ✓ | 5 min ago | 100% (1230/1230) | View / Edit / Test |
| Student Visa Approved → Zapier | Outbound Webhook | Active ✓ | 1 hour ago | 95% (19/20) | View / Edit / Logs |
| Custom Website Form | Inbound Webhook | Error ⚠️ | 3 days ago | 60% (12/20) | View / Fix / Logs |

**Status Indicators:**
- Active ✓ (green): Working normally
- Error ⚠️ (red): Recent errors, needs attention
- Inactive (gray): Disabled
- Test Mode (yellow): In testing, not processing real data

**Quick Actions:**
- Test: Send test request
- View Logs: Last 100 requests
- Edit: Modify configuration
- Deactivate/Activate: Toggle
- Delete: Remove integration (confirmation)

**Integration Detail Page:**

**Summary Cards:**
- Total Requests (This Month): 1,245
- Successful: 1,220 (98%)
- Failed: 25 (2%)
- Avg Response Time: 320ms
- Last Error: 2 days ago

**Charts:**
- Request Volume: Line chart (last 30 days)
- Success/Failure Rate: Pie chart
- Response Time Trend: Line chart

**Recent Logs (Last 20):**

| Time | Type | Status | Entity Created | Processing Time | Actions |
|------|------|--------|----------------|-----------------|---------|
| 2 min ago | Inbound | Success ✓ | Lead LD-00456 | 280ms | View Details |
| 5 min ago | Inbound | Success ✓ | Lead LD-00455 | 310ms | View Details |
| 10 min ago | Inbound | Failed ✗ | - | 150ms | View Error |

**Log Detail (Click "View Details"):**
- Request timestamp
- Request payload (JSON formatted)
- Mapped data
- Validation results
- Created entity (link to Lead/Student/etc.)
- Response sent
- Processing steps with timing
- Error stack (if failed)

**Export Logs:**
- Date range selector
- Export to CSV (for analysis)

**Error Alerts:**
- If error rate > 10% in last hour: Email alert to admin
- If integration inactive > 24 hours: Weekly reminder
- Dashboard shows "Integrations Needing Attention" widget

---

## 3. WORKFLOW AUTOMATION ENGINE (THE "BETTER THAN ZAPIER")

### 3.1 Workflow Philosophy

**Purpose:** Automate repetitive tasks and business processes without code, using a visual builder.

**Capabilities:**
- Trigger workflows based on events in Meridian
- Execute multiple actions in sequence
- Conditional logic (if/then/else)
- Delays (wait X hours/days before action)
- Loops (for each item in list, do action)
- Integration with all Meridian modules (leads, students, finance, HRM, etc.)

**Comparison to Zapier:**
- Zapier: External service, costs per task, limited to integrations
- Meridian Workflows: Built-in, unlimited, deep integration with all data

### 3.2 Workflow Database Schema

**workflows** Table

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - can be agency-wide)
- `workflow_code` (WF-001, WF-002)
- `workflow_name` (e.g., "Student Onboarding Automation", "Lead Nurture Sequence", "Payment Follow-up")
- `workflow_description` (rich text - what this workflow does)
- `workflow_category` (Lead Management, Student Management, Finance, HRM, Marketing, Operations)

**Trigger Configuration:**
- `trigger_type` (Event-Based, Scheduled, Manual)
- `trigger_event` (if event-based: Lead Created, Student Converted, Invoice Overdue, etc.)
- `trigger_schedule` (if scheduled: cron expression, e.g., "0 9 * * *" = daily at 9 AM)
- `trigger_conditions` (JSON - conditions to check before running, e.g., only if lead_source = "Facebook")

**Workflow Definition:**
- `workflow_steps` (JSON array - ordered list of steps/actions)
  - Each step: {type, config, order}
- `is_active` (boolean)
- `is_template` (boolean - if this is a reusable template)

**Execution Settings:**
- `run_once_per_entity` (boolean - prevent duplicate runs on same entity)
- `max_executions_per_day` (limit, e.g., max 1000 executions/day to prevent runaway)
- `execution_mode` (Immediate, Queued - background job)

**Statistics:**
- `total_executions`, `successful_executions`, `failed_executions`
- `last_executed_at`, `last_error_at`, `last_error_message`

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**workflow_executions** Table (Execution History)

**Schema:**
- `id`, `workflow_id` (FK)
- `execution_code` (WF-001-EXE-12345)
- `trigger_entity_type` (Lead, Student, Invoice, etc.)
- `trigger_entity_id` (ID of triggering entity)
- `execution_status` (Running, Completed, Failed, Cancelled)
- `started_at`, `completed_at`, `duration_seconds`
- `steps_executed` (JSON array - each step's result)
  - Each step: {step_number, action, status, output, error}
- `error_step_number` (if failed, which step)
- `error_message`
- `created_at`

### 3.3 Workflow Builder Interface

**Page:** Settings → Automation → Workflows → "Create Workflow"

**Builder Layout: Visual Canvas (Like Zapier/n8n)**

**Left Sidebar: Components Palette**

**Triggers (Start Point):**
- 📋 Lead Created
- 📋 Lead Status Changed
- 👥 Visitor Checked In
- 🎓 Student Converted
- 🎓 Student Status Changed
- 💰 Invoice Created
- 💰 Payment Received
- 💰 Invoice Overdue
- 📄 Application Stage Changed
- 📄 Document Uploaded
- 📄 Document Approved
- ✅ Task Completed
- 👤 Employee Joined
- 🗓️ Scheduled (Time-based)
- ✋ Manual Trigger
- (50+ trigger types)

**Actions (What to Do):**
- ✉️ Send Email
- 📱 Send SMS
- 📝 Create Task
- 📝 Create Project
- 👥 Assign to Pod (Add steward)
- 🔄 Change Status
- 🔄 Change Stage (Kanban)
- 💰 Create Invoice
- 💰 Record Payment
- 📄 Create Document Request
- 📢 Post Internal Notification
- 📢 Post to Broadcast Channel
- 🎨 Apply Tag
- 🔗 Call Webhook (external)
- ⏰ Wait/Delay
- 🔀 Conditional Branch (If/Then/Else)
- 🔁 Loop (For Each)
- 🧮 Calculate Value
- 📊 Update Field
- (100+ action types)

**Center Canvas: Workflow Designer**
- Drag-and-drop interface
- Nodes connected by arrows (flow direction)
- Zoom in/out, pan
- Grid snap for alignment

**Right Sidebar: Step Configuration**
- When node selected, shows configuration form
- Context-aware fields based on step type

### 3.4 Building a Workflow (Example: Student Onboarding Automation)

**Use Case:** When a visitor converts to student, automatically:
1. Generate onboarding fee invoice
2. Create document checklist project
3. Assign stewardship pod
4. Send welcome email to student
5. Send notification to counselor
6. Add student to pre-departure preparation segment (for future campaigns)

**Step-by-Step Build:**

**Step 1: Add Trigger**
- Click "Add Trigger" on canvas
- Select "Student Converted" from palette
- Trigger node appears on canvas
- Configuration (right sidebar):
  - Trigger Event: Visitor Converted to Student ✓
  - Conditions (optional):
    - Add condition: "Only run if destination_country = USA" (checkbox with dropdown)
    - Or: "Run for all students" (default)
  - Description: "Triggers when visitor becomes student"
- Save trigger config

**Step 2: Add Action - Generate Invoice**
- Click "+" on trigger node or drag "Create Invoice" action from palette
- Invoice node appears, connected to trigger
- Configuration:
  - Invoice Type: Service Fee - Onboarding
  - Bill To: {{student}} (variable from trigger)
  - Line Items:
    - Add Item:
      - Description: "Onboarding Fee - {{student.destination_country}}"
      - Amount: Insert variable or fixed
        - Fixed: ৳ 50,000
        - Or: "Use service catalog price for 'Onboarding - {{student.destination_country}}'"
      - Quantity: 1
      - Tax: Apply VAT 15% (checkbox)
  - Payment Terms: Net 7 (Due in 7 days)
  - Auto-send Email: Checkbox (checked)
  - Assign to Pod: 
    - Option: "Same as student's pod" (auto-selects student's counselors)
    - Or: Specific users (select)
- Variable insertion: Click field, dropdown shows available variables:
  - {{student.first_name}}, {{student.last_name}}, {{student.email}}, {{student.destination_country}}, etc.
  - {{trigger_date}}, {{current_user}}, {{agency.name}}, etc.
- Save action config

**Step 3: Add Action - Create Document Checklist Project**
- Drag "Create Project" action
- Connect previous action → this action (automatic sequence)
- Configuration:
  - Project Type: Student Onboarding
  - Project Name: "Document Collection - {{student.first_name}} {{student.last_name}}"
  - Associate with: {{student}} (links project to student)
  - Apply Template: Dropdown "Document Checklist - {{student.destination_country}}"
    - If USA selected: Loads "USA Document Checklist" template with 15 tasks
  - Assign to Pod:
    - Application Manager (from student pod)
    - Primary Counselor (from student pod)
  - Due Date: Calculated field
    - "{{student.enrollment_date}} + 14 days" (complete checklist within 2 weeks)
- Save

**Step 4: Add Action - Assign Stewardship Pod**
- Drag "Assign to Pod" action
- Configuration:
  - Entity: {{student}} (already in student context)
  - Add Stewards:
    - User: Select from dropdown or variable
      - Option 1: Select specific user (e.g., "Sadia Islam - Application Manager")
      - Option 2: "Use role": Application Manager (system finds user with this role in student's branch)
    - Role: "Application Manager"
    - Add another:
      - User: Finance Manager (role-based)
      - Role: "Finance Contact"
  - Notify New Stewards: Checkbox (checked)
- Save

**Step 5: Add Action - Send Welcome Email**
- Drag "Send Email" action
- Configuration:
  - Send To: 
    - {{student.email}}
    - Or multiple: {{student.email}}, {{student.emergency_contact_email}}
  - From: {{agency.email}} or specific (e.g., "welcome@agency.com")
  - Subject: "Welcome to {{agency.name}} - Your Study Abroad Journey Begins!"
  - Email Template: Dropdown (select pre-designed template)
    - Template: "Student Welcome Email"
    - Preview button (shows rendered template with sample data)
  - Or: Custom Email (rich text editor)
    - Insert variables: {{student.first_name}}, {{student.student_code}}, {{agency.name}}
    - Insert buttons: "View Student Portal" (auto-generates link)
  - Attachments:
    - Option: "Attach invoice generated in step 2" (reference previous step)
    - Upload static files: "Student Handbook.pdf", "Welcome Guide.pdf"
  - Send Time: Immediate (default) / Delay (wait X hours)
- Save

**Step 6: Add Action - Send SMS to Student**
- Drag "Send SMS" action
- Configuration:
  - Send To: {{student.phone}} or {{student.whatsapp_number}}
  - SMS Template: Dropdown
    - Template: "Welcome SMS"
    - Preview: "Hi {{student.first_name}}, welcome to {{agency.name}}! Your student code is {{student.student_code}}. Portal: {{portal_link}}"
  - Or: Custom message (160 chars max per SMS, shows character count)
  - Send Time: Immediate
- Save

**Step 7: Add Action - Notify Counselor**
- Drag "Post Internal Notification" action
- Configuration:
  - Notify: 
    - {{student.primary_counselor}} (variable from student's pod)
    - Or: All student pod members
  - Notification Type: In-App / Email / Both
  - Message: "New student enrolled: {{student.first_name}} {{student.last_name}} ({{student.student_code}}). Onboarding tasks assigned."
  - Link To: {{student}} (clicking notification opens student detail)
  - Priority: Normal / High
- Save

**Step 8: Add Action - Add to Segment**
- Drag "Add to Segment" action (for future marketing campaigns)
- Configuration:
  - Segment: Dropdown "Pre-Departure Preparation - {{student.destination_country}}"
    - Segments are groups for email/SMS campaigns (covered in Section 4)
  - Entity: {{student}}
- Save

**Step 9: Conditional Logic (Optional Advanced)**
- If want to add different actions based on conditions:
  - Drag "Conditional Branch" action after a step
  - Configuration:
    - Condition: {{student.destination_country}} = "USA"
    - If True: Connect to "Send USA-specific resources email"
    - If False: Connect to "Send general resources email"
  - Creates branching flow (visual fork in canvas)

**Step 10: Review & Test**
- Canvas now shows complete flow:
  ```
  [Trigger: Student Converted]
          ↓
  [Create Invoice]
          ↓
  [Create Document Project]
          ↓
  [Assign Pod]
          ↓
  [Send Welcome Email]
          ↓
  [Send SMS]
          ↓
  [Notify Counselor]
          ↓
  [Add to Segment]
  ```
- Click "Test Workflow" button
  - Select a test student (recently converted) or use sample data
  - Click "Run Test"
  - System simulates workflow execution (dry run mode, no actual emails sent but shows "would send")
  - Shows step-by-step results:
    - Step 1: Invoice created ✓ (INV-TEST-001)
    - Step 2: Project created ✓ (PRJ-TEST-001)
    - Step 3: Pod assigned ✓ (2 stewards added)
    - Step 4: Email would be sent to rahim@email.com ✓
    - Step 5: SMS would be sent to 01712345678 ✓
    - Step 6: Notification posted ✓
    - Step 7: Added to segment "Pre-Departure - USA" ✓
  - If errors: Shows which step failed and why
  - Fix errors, re-test

**Step 11: Save & Activate**
- Workflow Name: "Student Onboarding Automation"
- Description: "Automates onboarding tasks when visitor converts to student"
- Category: Student Management
- Active: Toggle ON
- Save Workflow

**On Save:**
- Workflow stored in database with all steps (JSON)
- Status: Active
- Workflow ID: WF-001
- Listed in workflows dashboard

**When Trigger Fires (Real Scenario):**
- Counselor converts visitor to student
- System detects "Student Converted" event
- Queries active workflows with this trigger
- Finds WF-001
- Checks conditions: Passes (or runs for all)
- Queues workflow execution (background job to prevent blocking)
- Worker processes workflow:
  - Step 1: Creates invoice → Success
  - Step 2: Creates project → Success
  - Step 3: Assigns pod → Success
  - Step 4: Sends email → Queued (email job)
  - Step 5: Sends SMS → Queued (SMS job)
  - Step 6: Posts notification → Success
  - Step 7: Adds to segment → Success
- Total time: < 2 seconds
- Execution logged in `workflow_executions`
- If any step fails: Error logged, admin alerted, execution stops (or continues based on config)

---

### 3.5 Pre-Built Workflow Templates

**To accelerate adoption, Meridian includes ready-made templates:**

**Templates Library: Settings → Automation → Templates**

**Template 1: Lead Nurture Sequence**
- Trigger: Lead Created from any source
- Actions:
  1. Send immediate auto-reply email ("Thanks for contacting us")
  2. Wait 1 day
  3. Send follow-up email ("Did you receive our information?")
  4. Wait 3 days
  5. If lead status still "New": Send SMS reminder
  6. Wait 7 days
  7. If no response: Change status to "Needs Follow-up" and notify tele-counselor

**Template 2: Appointment Reminder**
- Trigger: Appointment Scheduled (Visitor created)
- Actions:
  1. Wait until 24 hours before appointment
  2. Send email reminder to visitor
  3. Send SMS reminder
  4. Wait until 1 hour before appointment
  5. Send final SMS: "Your appointment is in 1 hour"

**Template 3: Invoice Overdue Follow-up**
- Trigger: Invoice Overdue (scheduled workflow runs daily)
- Conditions: Invoice due_date < today AND amount_due > 0
- Actions:
  1. If overdue by 1 day: Send polite reminder email
  2. If overdue by 7 days: Send urgent email + SMS + add Branch Manager to invoice stewardship
  3. If overdue by 15 days: Mark invoice as "Critical Overdue", create task for Finance Manager

**Template 4: Visa Approval Celebration**
- Trigger: Student Status changed to "Visa Approved"
- Actions:
  1. Send congratulations email to student with confetti animation
  2. Post celebratory message to #wins internal channel
  3. Send notification to entire pod
  4. Create task for Finance team: "Claim commission from {{student.university}}"
  5. Add student to "Pre-Departure Briefing" segment
  6. Trigger outbound webhook to external CRM (if configured)

**Template 5: Employee Onboarding (HR)**
- Trigger: Employee Created
- Actions:
  1. Create onboarding project with checklist
  2. Assign IT team to setup tasks
  3. Send welcome email to new employee
  4. Notify HR Manager and Reporting Manager
  5. Wait until 1 day before joining
  6. Send "First Day" reminder email with instructions

**Using Templates:**
- Click "Use Template" on any template
- System creates a copy (can customize before activating)
- Edit as needed (change emails, timings, etc.)
- Activate

---

### 3.6 Workflow Management

**Workflows List Page:**

| Workflow | Trigger | Status | Executions (This Month) | Success Rate | Actions |
|----------|---------|--------|-------------------------|--------------|---------|
| Student Onboarding Automation | Student Converted | Active ✓ | 45 | 100% | View / Edit / Logs / Deactivate |
| Lead Nurture Sequence | Lead Created | Active ✓ | 1,234 | 98% | View / Edit / Logs |
| Invoice Overdue Follow-up | Scheduled Daily | Active ✓ | 876 | 95% | View / Edit / Logs |
| Appointment Reminder | Appointment Scheduled | Inactive | 0 | - | View / Edit / Activate |

**Workflow Detail Page:**

**Summary:**
- Workflow Name, Description
- Trigger type and configuration
- Total Executions: 1,234
- Success Rate: 98%
- Avg Execution Time: 1.2 seconds
- Last Executed: 5 minutes ago

**Visual Flow Display:**
- Read-only view of workflow canvas
- Shows all steps connected

**Recent Executions (Last 20):**

| Time | Triggered By | Entity | Status | Duration | Actions |
|------|--------------|--------|--------|----------|---------|
| 5 min ago | Student Converted | Student STD-DKA-2025-0089 | Completed ✓ | 1.1s | View Log |
| 15 min ago | Student Converted | Student STD-DKA-2025-0088 | Completed ✓ | 1.3s | View Log |
| 1 hour ago | Student Converted | Student STD-DKA-2025-0087 | Failed ✗ | 0.8s | View Error |

**Execution Log Detail:**
- Execution ID: WF-001-EXE-12345
- Triggered at: 20 Jan 2025, 10:30:45
- Entity: Student STD-DKA-2025-0089 (link)
- Steps executed:
  - Step 1 - Create Invoice: ✓ Success (0.3s) - Created INV-DKA-2025-00234
  - Step 2 - Create Project: ✓ Success (0.2s) - Created PRJ-2025-045
  - Step 3 - Assign Pod: ✓ Success (0.1s) - Added 2 stewards
  - Step 4 - Send Email: ✓ Success (0.3s) - Email queued to rahim@email.com
  - Step 5 - Send SMS: ✓ Success (0.2s) - SMS queued to 01712345678
  - Step 6 - Notify Counselor: ✓ Success (0.1s) - Notification posted
  - Step 7 - Add to Segment: ✓ Success (0.1s) - Added to segment ID 5
- Total Duration: 1.3s
- Status: Completed Successfully

**Error Log (if failed):**
- Step Failed: Step 4 - Send Email
- Error: SMTP connection timeout
- Error Details: Could not connect to smtp.gmail.com:587
- Action Taken: Workflow stopped, admin alerted
- Retry: Manual retry button available

**Analytics:**
- Chart: Executions over time (last 30 days)
- Chart: Success vs. Failure rate
- Most common errors

## Communication Suite, Configuration & System Management

---

## 4. BROADCAST & COMMUNICATION SUITE

### 4.1 Communication Suite Overview

**Purpose:** Eliminate dependence on Mailchimp, SendGrid, Twilio, etc. by providing built-in email and SMS campaign management.

**Capabilities:**
- Email campaigns with drag-and-drop builder
- SMS campaigns with template management
- Smart segmentation (dynamic recipient lists)
- Campaign scheduling and automation
- Analytics (open rates, click rates, conversions)
- Internal communication channels (team chat alternative)

### 4.2 Email Campaign System

**campaigns** Table

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - can be agency-wide)
- `campaign_code` (CAMP-EMAIL-001, CAMP-SMS-001)
- `campaign_name` (e.g., "Fall 2025 Intake Promotion", "Payment Reminder - January")
- `campaign_type` (Email, SMS, Combined)
- `campaign_category` (Marketing, Transactional, Announcement, Reminder)

**Target Audience:**
- `recipient_type` (Students, Alumni, Leads, Employees, Custom Segment)
- `segment_id` (nullable FK to segments table)
- `recipient_count` (calculated - how many will receive)
- `manual_recipients` (JSON array - if manually selected specific contacts)

**Email Configuration:**
- `subject_line` (email subject)
- `preview_text` (email preheader)
- `from_name` (e.g., "Meridian Consultancy" or "Sadia Islam")
- `from_email` (e.g., "info@agency.com" or user's email)
- `reply_to_email` (where replies go)
- `email_template_id` (nullable FK to templates)
- `email_content` (HTML content)

**SMS Configuration:**
- `sms_content` (plain text, max 160 chars per segment)
- `sms_sender_id` (sender name shown on SMS, e.g., "MERIDIAN")
- `character_count`, `sms_segments` (calculated - how many SMS parts)

**Scheduling:**
- `send_type` (Immediate, Scheduled, Drip - automated sequence)
- `scheduled_send_at` (datetime if scheduled)
- `timezone` (for scheduled sends)

**Status & Tracking:**
- `campaign_status` (Draft, Scheduled, Sending, Sent, Paused, Cancelled, Failed)
- `sending_started_at`, `sending_completed_at`
- `total_sent`, `total_delivered`, `total_failed`
- `total_opened` (email only), `total_clicked` (email only)
- `total_bounced`, `total_unsubscribed`

**Analytics:**
- `open_rate` (percentage), `click_rate`, `conversion_rate`
- `revenue_generated` (if campaign tracked conversions)

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**campaign_recipients** Table (Who Received)

**Schema:**
- `id`, `campaign_id` (FK)
- `recipient_type` (Student, Lead, Alumni, Employee)
- `recipient_id` (ID of entity)
- `recipient_email` or `recipient_phone` (denormalized for snapshot)
- `sent_at`, `delivered_at`, `opened_at`, `clicked_at`, `bounced_at`, `unsubscribed_at`
- `status` (Pending, Sent, Delivered, Opened, Clicked, Bounced, Failed, Unsubscribed)
- `bounce_reason`, `error_message` (if failed)
- `unique_open_count`, `unique_click_count` (tracks multiple opens/clicks)
- `created_at`

**Indexes:**
- Composite on (`campaign_id`, `recipient_id`, `recipient_type`)
- Index on `status` for analytics
- Index on `opened_at`, `clicked_at` for reports

### 4.3 Segmentation System

**Purpose:** Create dynamic, auto-updating lists of recipients based on criteria.

**segments** Table

**Schema:**
- `id`, `agency_id`, `segment_name` (e.g., "USA Applicants - Fall 2025", "Payment Overdue Students")
- `segment_type` (Static - manual selection, Dynamic - criteria-based, Smart - ML-based future)
- `segment_category` (Students, Leads, Alumni, Employees, Mixed)
- `description` (rich text)

**Segment Criteria (for Dynamic Segments):**
- `criteria_rules` (JSON - filter conditions)
  - Example for "USA Applicants - Fall 2025":
    ```json
    {
      "entity_type": "Student",
      "conditions": [
        {"field": "destination_country", "operator": "equals", "value": "USA"},
        {"field": "intake", "operator": "equals", "value": "Fall 2025"},
        {"field": "student_status", "operator": "in", "value": ["Active", "Application in Progress"]}
      ],
      "logic": "AND"
    }
    ```
  - Supports complex logic: AND/OR groups, nested conditions

**Static Segment:**
- `member_count` (for static segments, manually updated)
- Members stored in separate table

**Auto-Update:**
- `auto_update` (boolean - for dynamic segments, recalculate on each use)
- `last_calculated_at`, `cached_member_count`

**Metadata:**
- `is_active`, `created_by_user_id`, `created_at`, `updated_at`

**segment_members** Table (for Static Segments)

**Schema:**
- `id`, `segment_id` (FK)
- `member_type` (Student, Lead, Alumni, Employee)
- `member_id` (entity ID)
- `added_at`, `added_by_user_id`
- `removed_at` (nullable - if removed from segment)

### 4.4 Creating an Email Campaign

**Page:** Marketing → Campaigns → "Create Email Campaign"

**Step 1: Campaign Basics**

**Form:**
- Campaign Name: Input (internal name, e.g., "Fall 2025 Intake Promotion - USA")
- Campaign Category: Dropdown (Marketing, Transactional, Announcement)
- Description: Text area (internal notes)

**Step 2: Select Recipients**

**Audience Builder:**

**Option A: Select Segment (Recommended)**
- Use Existing Segment: Dropdown
  - Shows all active segments
  - Preview: "USA Applicants - Fall 2025 (348 members)"
  - Click to select
- Or: Create New Segment (inline)
  - Opens segment builder (covered in 4.5)

**Option B: Build Custom Audience (Ad-hoc)**
- Entity Type: Dropdown (Students, Leads, Alumni)
- Add Filters:
  - Filter builder (similar to list filters throughout app)
  - Example filters for Students:
    - Destination Country: Multi-select (USA, UK, Canada)
    - Intake: Fall 2025
    - Student Status: Active, Application in Progress
    - Branch: Dhaka
    - Enrollment Date: Last 30 days
  - Logic: AND/OR toggle
- Preview Count: Live updating "348 students match these criteria"
- Save as Segment: Checkbox (save for future use)

**Option C: Manual Selection**
- Select Individuals: Search and select specific students/leads
- Upload CSV: Upload list of email addresses
- Use case: One-off campaign to specific people

**Recipient Preview:**
- Shows first 10 recipients with names, emails
- "View All Recipients" button (paginated list)
- Export recipient list (CSV)

**Step 3: Email Design**

**From Details:**
- From Name: Input (defaults to agency name, can personalize: "{{user.first_name}} from {{agency.name}}")
- From Email: Dropdown (verified sending emails: info@agency.com, admissions@agency.com)
  - Note: Must verify email domain first (SPF/DKIM setup instructions provided)
- Reply-To Email: Input (defaults to from email)

**Subject Line:**
- Input field (max 100 chars recommended)
- Insert Variables: Dropdown button
  - {{recipient.first_name}}, {{recipient.last_name}}, {{recipient.destination_country}}, etc.
  - Example: "{{recipient.first_name}}, your USA study dream starts here!"
- Preview: Shows sample with variables replaced
- Emoji Picker: Add emojis to subject (optional)
- Character count indicator

**Preview Text (Preheader):**
- Input (text shown in inbox preview, 100 chars)
- Example: "Apply now for Fall 2025 intake. Scholarships available!"

**Email Content Builder:**

**Option A: Use Template**
- Select Template: Dropdown (pre-designed email templates)
  - Templates:
    - "Promotional - Fall Intake"
    - "Reminder - Payment Due"
    - "Announcement - New Services"
    - "Welcome - New Student"
  - Preview thumbnail
- On select: Template loads in editor (customizable)

**Option B: Drag-and-Drop Builder**
- Visual email builder (like Mailchimp, Beefree)
- Left Palette: Content Blocks
  - Text Block
  - Image Block
  - Button (CTA)
  - Divider
  - Spacer
  - Video Embed
  - Social Media Icons
  - Footer (Unsubscribe link, Address)
- Drag blocks into canvas
- Each block configurable:
  - Text: Rich text editor, font, size, color, alignment
  - Image: Upload, alt text, link, alignment
  - Button: Text, link, background color, border, alignment
  - Styling: Padding, margin, background color per block

**Option C: HTML Editor (Advanced)**
- Code editor for full HTML control
- Syntax highlighting
- Preview pane (split view)

**Variable Insertion in Content:**
- Place cursor in text, click "Insert Variable"
- Dropdown: {{recipient.first_name}}, {{recipient.destination_country}}, {{agency.name}}, {{portal_link}}, etc.
- Example usage: "Hi {{recipient.first_name}}, ready to study in {{recipient.destination_country}}?"

**Dynamic Content Blocks (Advanced):**
- Show different content based on recipient data
- Example: If recipient.destination_country = "USA" → Show USA-specific content
- If recipient.destination_country = "UK" → Show UK-specific content
- Block-level conditional logic

**Unsubscribe Link (Mandatory):**
- Auto-inserted in footer (required for compliance)
- Link: {{unsubscribe_link}}
- Text: "Unsubscribe from these emails"

**Preview Email:**
- "Send Test Email" button
  - Enter email address (own email)
  - System sends real email using actual SMTP
  - Check inbox, verify rendering, links, variables
- "Preview for Different Recipients" button
  - Select sample recipients from list
  - Shows how email looks with their data

**Mobile Preview:**
- Toggle: Desktop / Mobile view
- Responsive design preview

**Step 4: Scheduling & Send Options**

**Send Timing:**
- Send Immediately: Radio (as soon as campaign created)
- Schedule for Later: Radio
  - Date Picker: Select date
  - Time Picker: Select time
  - Timezone: Dropdown (agency timezone default)
  - Schedule button

**Send Optimization (Optional):**
- Send Time Optimization: Checkbox
  - "Send at the best time for each recipient" (based on past open history - advanced feature, can skip for MVP)
- Throttle Sending: Checkbox
  - Max emails per hour: Input (to avoid triggering spam filters, e.g., 500/hour)
  - Useful for large campaigns (10,000+ recipients)

**Tracking:**
- Track Opens: Checkbox (checked - inserts tracking pixel)
- Track Clicks: Checkbox (checked - wraps links with tracking redirects)
- Conversion Tracking: Checkbox
  - Conversion Goal: Dropdown (Lead Created, Student Enrolled, Payment Made, Portal Login)
  - Tracks if recipient takes action after clicking email

**Step 5: Review & Send**

**Campaign Summary:**
- Campaign Name: Fall 2025 Intake Promotion - USA
- Recipients: 348 students
- Segment: USA Applicants - Fall 2025
- Subject: "{{recipient.first_name}}, your USA study dream starts here!"
- Send Type: Scheduled for 25 Jan 2025, 10:00 AM BDT
- Tracking: Opens ✓, Clicks ✓, Conversions ✓

**Preview Checklist:**
- ✓ Subject line set
- ✓ From email verified
- ✓ Email content complete
- ✓ Unsubscribe link present
- ✓ Test email sent and verified
- ✓ Recipients confirmed (348)

**Actions:**
- Save as Draft (can edit later)
- Schedule Campaign (if scheduled send)
- Send Now (if immediate)

**Confirmation Modal:**
- "You're about to send this campaign to 348 recipients. This cannot be undone. Continue?"
- Buttons: Cancel, Confirm Send

**On Send/Schedule:**
1. Campaign status = Sending (if immediate) or Scheduled
2. If immediate:
   - Background job queued
   - Processes recipients in batches (100 at a time)
   - For each recipient:
     - Renders email with personalized variables
     - Sends via configured SMTP
     - Tracks delivery status
     - Logs in campaign_recipients
   - Updates campaign statistics in real-time
3. If scheduled:
   - Cron job at scheduled time triggers send process above
4. User redirected to campaign detail page
5. Success message: "Campaign scheduled for 25 Jan, 10:00 AM" or "Campaign sending started!"

### 4.5 Segment Builder (Detailed)

**Page:** Marketing → Segments → "Create Segment"

**Segment Builder Interface:**

**Step 1: Basic Info**
- Segment Name: Input (e.g., "High-Value Leads - UK")
- Description: Text area
- Segment Type: Static / Dynamic
  - Static: Manually add/remove members
  - Dynamic: Auto-updates based on criteria

**Step 2: Criteria (for Dynamic Segments)**

**Visual Query Builder:**

**Entity Selection:**
- Base Entity: Dropdown (Students, Leads, Alumni, Employees)

**Condition Builder:**
- Add Condition: Button
- Each condition has:
  - Field: Dropdown (all fields of selected entity)
    - For Students: destination_country, intake, student_status, enrollment_date, total_paid, etc.
  - Operator: Dropdown (context-aware based on field type)
    - Text fields: equals, not equals, contains, starts with, ends with, is empty, is not empty
    - Number fields: equals, not equals, >, <, >=, <=, between
    - Date fields: equals, before, after, between, is in last X days, is in next X days
    - Array fields (JSON): contains, not contains
    - Boolean: is true, is false
  - Value: Input (context-aware)
    - Text input for text fields
    - Number input for numbers
    - Date picker for dates
    - Dropdown for predefined options (e.g., country dropdown)
    - Checkbox for boolean
  - Remove Condition: Button (X icon)

**Example Conditions:**
- destination_country equals "UK"
- intake equals "Fall 2025"
- student_status is in ["Active", "Application in Progress"]
- enrollment_date is in last 30 days
- total_paid < 50000

**Condition Groups:**
- Add Condition Group: Button (for complex AND/OR logic)
- Visual grouping with indentation
- Logic operator per group: AND / OR toggle
- Example:
  ```
  (destination_country = "UK" AND intake = "Fall 2025")
  OR
  (destination_country = "USA" AND intake = "Spring 2025")
  ```

**Live Preview:**
- As conditions added, "Matching Records: 348" updates in real-time
- "Preview Members" button: Shows first 20 matching entities

**Step 3: Save Segment**
- Auto-Update: Checkbox (for dynamic segments)
  - If checked: Segment recalculated every time used in campaign
  - If unchecked: Snapshot taken now, static thereafter
- Save button

**On Save:**
- Segment created
- If dynamic + auto-update: Criteria saved, count calculated on-demand
- If static or snapshot: Members cached in segment_members table
- Listed in segments library

**Using Segment in Campaign:**
- When creating campaign, select this segment
- System runs query (if dynamic) or fetches members (if static)
- Recipients populated

**Pre-Built Segments (Seeded):**
- All Active Students
- Students Enrolled This Month
- Payment Overdue Students (total_due > 0 AND invoice overdue)
- Leads Not Contacted (lead_status = "New" AND created > 7 days ago)
- Alumni (student_status = "Alumni")
- High-Value Students (total_paid > 1,00,000)

### 4.6 SMS Campaign System

**Similar to Email Campaigns, with SMS-specific features:**

**Page:** Marketing → Campaigns → "Create SMS Campaign"

**Step 1-2: Same as Email (Name, Recipients)**

**Step 3: SMS Content**

**SMS Composer:**
- Message: Text area (plain text only)
- Character Counter: Live count (160 chars per SMS segment)
  - 1 segment: 160 chars
  - 2 segments: 306 chars (overhead for concatenation)
  - Shows: "Your message will be sent as 2 SMS (costs 2 credits per recipient)"
- Variable Insertion: Same as email
  - {{recipient.first_name}}, {{recipient.phone}}, {{agency.name}}, etc.
  - Example: "Hi {{recipient.first_name}}, your payment of ৳{{invoice.amount_due}} is due on {{invoice.due_date}}. Pay now: {{payment_link}}"
- Link Shortening: Auto-shortens long URLs to save characters
  - Original: https://agency.meridian.com/portal/invoices/INV-00123
  - Shortened: https://mrdn.co/p/abc123 (trackable)

**Sender ID:**
- Sender Name: Input (6-11 alpha chars, e.g., "MERIDIAN")
  - Note: Requires registration with SMS provider (instructions provided)
- Or: Sender Number: Dropdown (if using long code/short code)

**Preview SMS:**
- Shows how SMS will appear on phone screen
- Test SMS: Send to own number

**Step 4: Scheduling**
- Same as email (Immediate, Scheduled)
- Throttling: Max SMS per minute (to avoid telecom blocks)

**Step 5: Review & Send**
- Recipients: 348
- Message: "Hi {{recipient.first_name}}, apply for Fall 2025..."
- SMS Segments: 1 per recipient
- Total SMS to Send: 348
- Estimated Cost: ৳ 1,740 (if ৳5 per SMS - calculated from SMS provider pricing in settings)
- Send Now / Schedule

**On Send:**
- Similar to email
- Queues SMS jobs
- Sends via configured SMS provider (BulkSMSBD, etc.)
- Tracks delivery status (delivered, failed, bounced)
- Updates campaign analytics

### 4.7 Campaign Analytics Dashboard

**Page:** Marketing → Campaigns → {Campaign} → Analytics

**Summary Cards:**
- Total Sent: 348
- Delivered: 345 (99.1%)
- Opened: 178 (51.6%) - Email only
- Clicked: 45 (13.0%) - Email only
- Bounced: 3 (0.9%)
- Unsubscribed: 2 (0.6%)
- Conversions: 8 (2.3%) - If tracking enabled

**Charts:**

**1. Delivery Funnel:**
- Visual funnel chart:
  - Sent: 348
  - Delivered: 345
  - Opened: 178
  - Clicked: 45
  - Converted: 8

**2. Opens Over Time:**
- Line chart showing opens by hour/day after send
- Shows peak open times (helps optimize future send times)

**3. Click Heatmap:**
- Email rendered with click overlay
- Each link shows: Click count, Click rate
- Identifies most engaging content

**4. Geographic Distribution (if tracking):**
- Map showing where recipients opened (by IP geolocation)
- Bangladesh: 320 opens, India: 5, USA: 2

**5. Device Breakdown:**
- Pie chart: Desktop 45%, Mobile 50%, Tablet 5%
- Helps optimize design for device

**Recipient Details Table:**

| Recipient | Email/Phone | Sent | Delivered | Opened | Clicked | Converted | Actions |
|-----------|-------------|------|-----------|--------|---------|-----------|---------|
| Rahim Ahmed | rahim@email.com | ✓ | ✓ | ✓ (2 times) | ✓ (1 link) | ✓ | View Activity |
| Sadia Islam | sadia@email.com | ✓ | ✓ | ✗ | ✗ | ✗ | Resend |
| Fahim Khan | fahim@email.com | ✓ | Bounced | - | - | ✗ | Update Email |

**Filters:**
- Status: All, Opened, Clicked, Bounced, Unsubscribed
- Export: CSV with all recipient-level data

**Individual Recipient Activity:**
- Click "View Activity" on recipient
- Timeline:
  - Email sent: 25 Jan, 10:05 AM
  - Email delivered: 25 Jan, 10:06 AM
  - Email opened: 25 Jan, 11:30 AM (Device: iPhone, Location: Dhaka)
  - Email opened again: 25 Jan, 3:45 PM
  - Link clicked: "Apply Now" button, 25 Jan, 3:46 PM
  - Conversion: Student enrolled, 26 Jan, 10:00 AM (if tracked)

**Export Analytics:**
- Download full report (PDF/Excel)
- Includes all metrics, charts, recipient list

**A/B Testing (Future Enhancement - Optional for MVP):**
- Create variant campaigns (different subject lines, content)
- System sends to split audiences
- Tracks which variant performs better
- Auto-sends winning variant to remaining audience

### 4.8 Email/SMS Templates Library

**Purpose:** Reusable templates for common communications.

**templates** Table

**Schema:**
- `id`, `agency_id`, `template_name`, `template_type` (Email, SMS)
- `template_category` (Marketing, Transactional, Reminder, Welcome, Notification)
- `subject_line` (email only), `content` (HTML for email, plain text for SMS)
- `variables_used` (JSON array - which variables this template uses)
- `preview_image_path` (screenshot of template for email)
- `is_active`, `created_by_user_id`, `created_at`, `updated_at`

**Template Management Page:** Marketing → Templates

**Pre-Built Templates (Seeded):**

**Email Templates:**
1. **Welcome - New Student**
   - Subject: "Welcome to {{agency.name}}, {{recipient.first_name}}!"
   - Content: Welcome message, next steps, portal login, contact info
2. **Reminder - Payment Due**
   - Subject: "Payment Reminder: Invoice {{invoice.invoice_number}} Due in 3 Days"
   - Content: Invoice details, payment link, payment methods
3. **Promotional - Fall Intake**
   - Subject: "Apply Now for Fall 2025 - Limited Seats!"
   - Content: Promotional design, CTA buttons, benefits, testimonials
4. **Announcement - New Service**
   - Subject: "Exciting News: We Now Offer {{service.name}}!"
   - Content: Service details, benefits, book appointment CTA
5. **Follow-Up - Lead Nurture**
   - Subject: "Still Interested in Studying Abroad, {{recipient.first_name}}?"
   - Content: Gentle follow-up, resources, contact CTA

**SMS Templates:**
1. **Welcome SMS:** "Hi {{recipient.first_name}}, welcome to {{agency.name}}! Your student code: {{student.student_code}}. Portal: {{portal_link}}"
2. **Payment Reminder:** "Payment due: ৳{{invoice.amount_due}} by {{invoice.due_date}}. Pay: {{payment_link}}"
3. **Appointment Reminder:** "Reminder: Your appointment is tomorrow at {{appointment.time}}. Location: {{branch.address}}"
4. **Visa Approved:** "Congratulations {{recipient.first_name}}! Your visa is APPROVED! 🎉 Next steps: {{portal_link}}"

**Creating Custom Template:**
- Click "Create Template"
- Template Name, Category, Type (Email/SMS)
- Design (email builder or text editor for SMS)
- Insert variables
- Save
- Template available in campaigns

### 4.9 Unsubscribe Management

**Purpose:** Allow recipients to opt-out of marketing emails (legal requirement).

**unsubscribes** Table

**Schema:**
- `id`, `agency_id`, `email` or `phone`, `unsubscribe_type` (Email, SMS, All)
- `entity_type` (Student, Lead, Alumni), `entity_id` (if known)
- `unsubscribed_at`, `unsubscribe_reason` (optional - from form)
- `ip_address` (of unsubscribe action)

**Unsubscribe Flow:**
- Every campaign email includes {{unsubscribe_link}}
- Link format: `https://agency.meridian.com/unsubscribe/{encrypted_token}`
- User clicks link → Lands on unsubscribe page
- Unsubscribe Page:
  - "You're about to unsubscribe {{email}} from {{agency.name}} emails."
  - Reason (optional): Dropdown (Too many emails, Not relevant, Other)
  - Checkbox: "Unsubscribe from all emails" or "Unsubscribe from marketing only (still receive transactional)"
  - "Confirm Unsubscribe" button
- On confirm:
  - Unsubscribe record created
  - Email added to global unsubscribe list
  - Confirmation: "You've been unsubscribed. You won't receive marketing emails."
- Future campaigns: System checks unsubscribe list before sending, skips unsubscribed emails

**Transactional Emails (Exempt from Unsubscribe):**
- Certain emails cannot be opted out (legal/operational):
  - Invoice notifications
  - Payment receipts
  - Appointment confirmations
  - Password reset emails
  - System alerts
- These bypass unsubscribe list

**Re-subscribe Option:**
- Unsubscribed users can re-subscribe via portal settings
- Or: Send email to support requesting re-subscription

**Unsubscribe Report:**
- Marketing → Reports → Unsubscribes
- Lists all unsubscribed contacts
- Filter by date, reason
- Insights: Spike in unsubscribes after specific campaign (helps identify problematic content)

---

## 5. INTERNAL COMMUNICATION CHANNELS

### 5.1 Internal Channels Overview

**Purpose:** Replace Slack/WhatsApp for internal team communication within Meridian.

**Benefits:**
- Keep communication context-aware (linked to students, leads, etc.)
- Searchable, archivable
- No need for external chat apps
- Integrated with notifications

**channels** Table

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable - agency-wide or branch-specific)
- `channel_name` (e.g., "#general", "#dhaka-branch", "#wins", "#urgent")
- `channel_type` (Public - all can see, Private - invite only, Direct Message)
- `channel_description` (purpose of channel)
- `created_by_user_id`, `is_archived`
- `created_at`, `updated_at`

**channel_members** Table

**Schema:**
- `id`, `channel_id` (FK), `user_id` (FK)
- `role` (Admin, Member)
- `joined_at`, `last_read_at` (for unread count)
- `muted` (boolean - user can mute notifications from channel)

**channel_messages** Table

**Schema:**
- `id`, `channel_id` (FK), `user_id` (FK - sender)
- `message_content` (text, supports markdown)
- `parent_message_id` (nullable - for threaded replies)
- `mentions` (JSON array - user IDs mentioned with @)
- `attachments` (JSON array - file paths)
- `is_edited`, `edited_at`
- `is_deleted`, `deleted_at`
- `created_at`

### 5.2 Channel Interface

**Access:** Main Navigation → Channels (or icon in top bar)

**Channel Sidebar (Left):**

**Channel List:**
- **Public Channels:**
  - # general (unread: 5 - badge)
  - # dhaka-branch
  - # wins 🎉
  - # urgent
  - # marketing-team
  - # counselors
- **Private Channels:**
  - 🔒 management
  - 🔒 hr-confidential
- **Direct Messages:**
  - Sadia Islam (online - green dot)
  - Fahim Ahmed (away - yellow dot)
  - Rahim Khan (offline - gray dot)

**Actions:**
- "+" button to create new channel or start DM
- Search channels

**Main Chat Area (Center):**

**Channel Header:**
- Channel Name: # general
- Channel Description: "General company discussions"
- Members: 45 (click to view list)
- Actions: Pin important messages, Channel settings, Invite members

**Message Thread:**
- Chronological list of messages (newest at bottom, scrollable)
- Each message:
  - User avatar
  - User name + timestamp
  - Message content (markdown rendered: **bold**, *italic*, `code`, [links](url))
  - Reactions: Emoji reactions (👍 ❤️ 😂 - hover to add)
  - Actions: Reply in thread, Edit (if own), Delete (if own)

**Example Messages:**
```
Sadia Islam - 10:30 AM
Great news! @Rahim Ahmed just got a visa approval for his student Kamal! 🎉

👍 5  ❤️ 3  🎉 8

  Rahim Ahmed - 10:32 AM (in thread)
  Thanks Sadia! It was a team effort. @Fahim thanks for helping with the SOP!

  Fahim Ahmed - 10:35 AM
  Congrats team! 🚀


Tasnia Sultana - 11:00 AM
Reminder: Monthly meeting at 3 PM today. Agenda: Q1 targets review.

📌 (pinned message icon)


System - 11:30 AM
New lead assigned: LD-00567 - Maria Ahmed (from Facebook) → @Counseling Team
[View Lead](link)
```

**Message Composer (Bottom):**
- Text input: "Message #general"
- Supports:
  - @mentions: Type @ and autocomplete shows team members
  - Emoji picker
  - Attach files: Paperclip icon (upload documents, images)
  - Markdown formatting toolbar
  - Send button (or Enter to send, Shift+Enter for new line)

**Threaded Replies:**
- Click "Reply" on message → Opens thread sidebar (right)
- Conversation focused on that message
- Keeps main channel clean

**Notifications:**
- When mentioned (@): In-app notification + optional email/SMS
- When DM received: Immediate notification
- Channel activity: Badge count on unread channels
- User can customize notification preferences per channel

### 5.3 Creating Channels

**Create Channel Button:**
- Modal: "Create New Channel"
- Form:
  - Channel Name: Input (auto-adds # prefix)
  - Description: Text area
  - Type: Public (anyone can join) / Private (invite only)
  - Branch-Specific: Checkbox (if checked, only branch members see it)
  - Initial Members: Multi-select (for private channels)
- Create button

**On Create:**
- Channel created
- Creator added as admin
- If public: Appears in everyone's channel list
- If private: Only invited members see it
- Announcement posted in #general (if public): "New channel created: #marketing-team"

**Pre-Created Channels (Seeded):**
- #general: Company-wide discussions
- #wins: Celebrate successes (visa approvals, enrollments)
- #urgent: Time-sensitive matters
- #random: Off-topic, fun
- Per branch: #dhaka-branch, #chittagong-branch
- Per department: #sales-team, #operations-team, #hr-team

### 5.4 Direct Messages (DMs)

**Starting a DM:**
- Click user name anywhere in system (profile, mention, team list)
- "Send Message" button
- Or: Channels sidebar → "+" → "Direct Message" → Select user

**DM Interface:**
- Same as channel, but just two participants
- Supports: Text, files, links
- Searchable

**Group DMs:**
- Create DM with multiple users (up to 10)
- Quick ad-hoc discussion without creating formal channel

---

## 6. SYSTEM CONFIGURATION & SETTINGS

### 6.1 Settings Architecture

**Organization: Settings → [Category]**

**Categories:**

1. **General**
   - Agency Information
   - Branch Management
   - Business Hours
   - Localization (Language, Timezone, Currency, Date Format)

2. **Users & Permissions**
   - Roles & Permissions Management
   - User Defaults
   - Session Settings

3. **Finance**
   - Chart of Accounts
   - Tax/VAT Settings
   - Revenue Recognition
   - Payment Gateways (covered in Response 6-A)
   - Exchange Rates

4. **HRM**
   - Leave Types
   - Holidays
   - Attendance Settings
   - Payroll Settings
   - Performance Review Cycles

5. **Lead & Student Management**
   - Lead Sources
   - Student Stages
   - Custom Fields
   - Default Stewardship Pods

6. **Integrations**
   - Webhooks (Inbound/Outbound)
   - Social Media (Facebook, LinkedIn)
   - Email (SMTP)
   - SMS Providers
   - Payment Gateways
   - Biometric Devices

7. **Communication**
   - Email Templates
   - SMS Templates
   - Notification Preferences
   - Signature Settings

8. **Automation**
   - Workflows
   - Scheduled Tasks

9. **System**
   - Audit Logs
   - Backups
   - System Health
   - API Access (for future)

### 6.2 Agency Information Settings

**Page:** Settings → General → Agency Information

**Form:**
- Agency Name: Input (e.g., "Meridian Study Abroad Consultancy")
- Short Name: Input (e.g., "Meridian")
- Tagline: Input (e.g., "Your Gateway to Global Education")
- Logo: Upload (used in emails, invoices, letterheads)
  - Recommended: PNG, 200x200px min
  - Preview: Shows how logo appears in various places
- Primary Color: Color picker (brand color, used in portal, emails)
- Secondary Color: Color picker

**Contact Information:**
- Primary Email: Input (info@agency.com)
- Primary Phone: Input (+880 1700-000000)
- Website: Input (https://agency.com)
- Address: Text area (used in invoices, contracts)

**Tax & Legal:**
- Tax Identification Number (TIN): Input
- VAT Registration Number: Input
- Business License Number: Input
- Incorporation Date: Date picker

**Save Changes Button**

### 6.3 Branch Management

**Page:** Settings → General → Branches

**Branch List:**

| Branch | Code | Location | Manager | Employees | Status | Actions |
|--------|------|----------|---------|-----------|--------|---------|
| Dhaka Office | DKA | Dhaka | Tasnia Sultana | 25 | Active | Edit / Deactivate |
| Chittagong Office | CTG | Chittagong | Fahim Ahmed | 15 | Active | Edit / Deactivate |
| Sylhet Office | SYL | Sylhet | - | 5 | Inactive | Edit / Activate |

**Add Branch Button:**
- Modal: "Add New Branch"
- Form:
  - Branch Name: Input (e.g., "Dhaka Office")
  - Branch Code: Input (3-letter code, e.g., "DKA" - used in employee codes, student codes)
  - Location: City, Country
  - Address: Full address
  - Phone, Email
  - Opening Hours: Time pickers (e.g., 9:00 AM - 6:00 PM)
  - Working Days: Checkboxes (Sat, Sun, Mon, Tue, Wed, Thu, Fri)
  - Manager: User dropdown
  - Is Headquarter: Checkbox (one branch should be HQ)
- Save

**On Save:**
- Branch created
- Available in dropdowns throughout system (lead assignment, employee assignment, etc.)

### 6.4 Localization Settings

**Page:** Settings → General → Localization

**Language:**
- Default Language: Dropdown (English, বাংলা - Bengali)
  - Affects: System UI, emails, reports
  - Users can override in personal preferences
- Supported Languages: Multi-select (enable/disable languages)

**Timezone:**
- Agency Timezone: Dropdown (Asia/Dhaka - GMT+6)
  - Used for: Scheduled campaigns, reports, timestamps
  - Users can have personal timezone preference

**Currency:**
- Base Currency: BDT (Bangladeshi Taka)
- Currency Format: 
  - Symbol Position: Before / After amount
  - Decimal Separator: . or ,
  - Thousands Separator: , or . or space
  - Preview: ৳ 1,50,000.00

**Date & Time Format:**
- Date Format: Dropdown
  - DD/MM/YYYY (Bangladesh standard)
  - MM/DD/YYYY (USA)
  - YYYY-MM-DD (ISO)
  - Preview: 20/01/2025
- Time Format: 12-hour (9:30 AM) / 24-hour (09:30)

**Number Format:**
- Decimal Places: 2 (default for money)

**Fiscal Year:**
- Start Month: July (Bangladesh government fiscal year) or January (calendar year)
- Current Fiscal Year: 2024-2025

### 6.5 Custom Fields

**Purpose:** Allow agencies to add custom fields to core entities without coding.

**Page:** Settings → Lead & Student Management → Custom Fields

**Custom Field List:**

| Entity | Field Name | Field Type | Required | Active | Actions |
|--------|------------|------------|----------|--------|---------|
| Lead | IELTS Target Score | Number | No | Yes | Edit / Delete |
| Student | Passport Expiry Date | Date | Yes | Yes | Edit |
| Student | Reference Source Details | Text | No | Yes | Edit |

**Add Custom Field Button:**
- Modal: "Add Custom Field"
- Form:
  - Entity Type: Dropdown (Lead, Student, Application, Employee)
  - Field Name: Input (e.g., "IELTS Target Score")
  - Field Label: Input (displayed to users, e.g., "What IELTS score are you targeting?")
  - Field Type: Dropdown
    - Text (single line)
    - Text Area (multi-line)
    - Number
    - Date
    - Dropdown (select one)
    - Checkbox (multi-select)
    - File Upload
  - If Dropdown/Checkbox: Options
    - Add option: Input (e.g., "6.0", "6.5", "7.0", "7.5", "8.0+")
  - Is Required: Checkbox
  - Display Order: Number (where to show in form)
  - Is Searchable: Checkbox (include in search indexes)
- Save

**On Save:**
- Custom field created in `custom_fields` table
- Immediately available in entity forms
- When creating/editing Lead/Student: Custom fields appear in form
- Data stored in `custom_field_values` table (flexible JSON storage)

**Usage:**
- Lead form: Shows "IELTS Target Score" field (number input)
- Student profile: Shows custom fields in "Additional Information" tab
- Reports: Can filter/export by custom fields
- Workflows: Can use custom fields in conditions

---

## 7. NOTIFICATION SYSTEM

### 7.1 Notification Architecture

**notifications** Table

**Schema:**
- `id`, `user_id` (FK - recipient)
- `notification_type` (System, Lead Assignment, Task Due, Payment Received, Leave Request, Document Uploaded, etc.)
- `notification_title` (e.g., "New Lead Assigned")
- `notification_message` (e.g., "You've been assigned lead LD-00345 - Rahim Ahmed")
- `notification_priority` (Low, Normal, High, Urgent)
- `related_entity_type` (Lead, Student, Task, Invoice, etc.)
- `related_entity_id` (ID of related entity)
- `action_url` (deep link to relevant page, e.g., /leads/345)
- `is_read` (boolean), `read_at`
- `delivery_channels` (JSON array - ["in_app", "email", "sms"])
- `delivered_at`, `created_at`

**Indexes:**
- Composite on (`user_id`, `is_read`, `created_at`)
- Index on `notification_type`

### 7.2 Notification Delivery Channels

**1. In-App Notifications:**
- Bell icon in top navigation bar
- Badge count of unread notifications
- Click bell → Dropdown showing recent notifications (last 10)
  - Each notification:
    - Icon (based on type)
    - Title + message (truncated)
    - Time (relative: "2 min ago", "1 hour ago")
    - Unread: Bold, blue background
    - Read: Normal text, white background
    - Click → Marks as read, navigates to action_url
- "View All Notifications" link → Full notifications page

**Full Notifications Page:**
- List of all notifications (paginated)
- Filters: All, Unread, By Type
- Bulk actions: Mark all as read, Delete all read
- Each notification expandable (full message, action button)

**2. Email Notifications:**
- For important notifications (configurable per type)
- Template: Professional email with notification details
- Subject: Notification title
- Body: Message + "View in Meridian" button (links to action_url)
- Frequency: Immediate or Digest (daily summary, configurable)

**3. SMS Notifications:**
- For urgent notifications only (configurable)
- Example: "Urgent: Invoice INV-00123 overdue by 15 days. Action required."
- Opt-in per user (SMS can be expensive)

### 7.3 Notification Preferences

**Page:** User Profile → Settings → Notifications

**Preference Matrix:**

| Notification Type | In-App | Email | SMS | Priority |
|-------------------|--------|-------|-----|----------|
| New Lead Assigned | ✓ | ✓ | ✗ | Normal |
| Task Due Soon | ✓ | ✓ | ✗ | Normal |
| Task Overdue | ✓ | ✓ | ✓ | High |
| Payment Received | ✓ | ✓ | ✗ | Normal |
| Invoice Overdue | ✓ | ✓ | ✓ | High |
| Leave Request (Manager) | ✓ | ✓ | ✗ | Normal |
| Document Uploaded | ✓ | ✗ | ✗ | Low |
| Student Visa Approved | ✓ | ✓ | ✓ | High |
| System Announcements | ✓ | ✓ | ✗ | Normal |
| Mentions in Channels | ✓ | ✓ | ✗ | Normal |

**Checkboxes:** User toggles notification channels per type

**Email Digest:**
- Frequency: Dropdown (Immediate, Daily at 9 AM, Weekly on Monday)
- If Daily/Weekly: Batches notifications into summary email

**Do Not Disturb:**
- Quiet Hours: Time range (e.g., 10 PM - 8 AM)
  - During quiet hours: No SMS/email, only in-app (viewable when user logs in)
- Days Off: "Don't notify on weekends" checkbox

**Save Preferences Button**

### 7.4 Notification Triggers

**System-Wide Notification Events:**

**Lead Management:**
- New lead assigned to you → Notify assignee
- Lead status changed by pod member → Notify other pod members
- Lead inactive for 7 days → Notify primary curator

**Student Management:**
- Student converted → Notify all pod members
- Student status changed → Notify pod
- Student uploaded document → Notify pod
- Student on your watchlist updated → Notify you

**Tasks:**
- Task assigned to you → Notify immediately
- Task due in 24 hours → Notify assignee
- Task overdue → Notify assignee + manager (escalation)
- Task completed → Notify creator

**Finance:**
- Payment received for your student → Notify counselor
- Invoice overdue → Notify collection responsible + manager (after 7 days)
- Commission calculated → Notify recipient
- Your payslip is ready → Notify employee

**HRM:**
- Leave request submitted → Notify manager
- Leave request approved/rejected → Notify employee
- Performance review due → Notify manager and employee
- Onboarding task assigned → Notify assignee

**System:**
- New company announcement → Notify all employees
- System maintenance scheduled → Notify all users
- Integration error → Notify admin

**Custom (Workflow-Triggered):**
- Workflows can create notifications as actions
- Example: When visa approved → Notify entire pod with celebratory message

---

## 8. ACTIVITY LOGS & AUDIT TRAILS

### 8.1 Activity Logging System

**Purpose:** Track all significant actions in the system for security, compliance, and troubleshooting.

**activity_logs** Table (Expanded from Response 2)

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable)
- `log_type` (Entity Created, Entity Updated, Entity Deleted, User Login, User Logout, Permission Changed, Settings Changed, Financial Transaction, etc.)
- `entity_type` (Lead, Student, Invoice, User, etc.)
- `entity_id` (ID of affected entity)
- `action_description` (human-readable: "Sadia Islam updated Lead LD-00345")
- `causer_type` (User, System, Workflow)
- `causer_id` (user ID if user action, workflow ID if workflow, null if system)
- `properties` (JSON - detailed change log)
  - Old values, new values for updates
  - Full data snapshot for creates
- `ip_address`, `user_agent` (for security tracking)
- `created_at`

**Indexes:**
- Composite on (`entity_type`, `entity_id`, `created_at`)
- Index on `causer_id`, `created_at`
- Index on `log_type`, `created_at`

### 8.2 What Gets Logged

**Comprehensive Logging:**

**Entity Operations:**
- Create: Lead created, Student enrolled, Invoice generated
- Update: Any field change (with old/new values)
- Delete: Soft deletes logged
- Status changes: Lead status, Student status, etc.

**Security Events:**
- User login (successful and failed attempts)
- User logout
- Password changed
- Password reset requested
- 2FA enabled/disabled (if implemented)
- Permission changes (role assigned, permission granted)

**Financial Events:**
- Invoice created, updated, cancelled
- Payment recorded
- Refund issued
- Commission calculated, paid
- Salary processed

**Sensitive Operations:**
- Settings changed (especially financial settings)
- Integration added/modified
- User created, deactivated
- Document approved/rejected
- Data export (who exported what data)

**System Events:**
- Backup completed
- Workflow executed
- Scheduled job run
- Email sent (campaign or transactional)
- SMS sent

### 8.3 Audit Log Viewer

**Page:** Settings → System → Audit Logs (Admin only)

**Filters:**
- Date Range: Last 24 hours, Last 7 days, Last 30 days, Custom
- Log Type: Dropdown (multi-select)
- Entity Type: Dropdown
- User: Search/select (who performed action)
- IP Address: Input (filter by specific IP)
- Branch: Dropdown

**Log Table:**

| Timestamp | User | Action | Entity | IP Address | Details |
|-----------|------|--------|--------|------------|---------|
| 20 Jan, 10:30:45 | Sadia Islam | Updated | Lead LD-00345 | 103.15.x.x | Changed status: New → Contacted |
| 20 Jan, 10:25:12 | System | Created | Invoice INV-DKA-2025-00234 | - | Via Workflow: Student Onboarding |
| 20 Jan, 10:20:33 | Fahim Ahmed | Login | User | 103.15.x.x | Successful login from Dhaka |
| 20 Jan, 10:15:00 | Tasnia Sultana | Deleted | Task TSK-00567 | 103.15.x.x | Deleted task (reason: duplicate) |

**Click "Details" on any log:**
- Full log entry
- Old values vs. New values (for updates)
  ```json
  {
    "old": {"lead_status": "New", "last_contacted_at": null},
    "new": {"lead_status": "Contacted", "last_contacted_at": "2025-01-20 10:30:00"}
  }
  ```
- Full context: Who, what, when, where, why (if reason provided)
- Related entity link (click to view Lead/Student/etc.)

**Export Logs:**
- CSV/Excel export for compliance/audit
- Date range, filters applied

### 8.4 Entity-Specific Activity Timeline

**Embedded in Entity Detail Pages:**

**Example: Student Detail → Timeline Tab**
- Shows all activities related to this specific student
- Filtered view from activity_logs WHERE entity_type = 'Student' AND entity_id = this student
- Chronological, newest first
- Mixed with communications, comments (unified timeline as described in Response 4)

**Example Entries:**
- Student created from Visitor V-00234 by Sadia Islam (20 Jan, 10:00 AM)
- Status changed: Active → Application in Progress by Fahim Ahmed (21 Jan, 2:00 PM)
- Invoice INV-00234 generated by System via Workflow (20 Jan, 10:01 AM)
- Payment ৳50,000 received, recorded by Tasnia Sultana (22 Jan, 11:00 AM)
- Document "Passport" uploaded by Student (23 Jan, 9:00 AM)
- Document "Passport" approved by Sadia Islam (23 Jan, 10:00 AM)
- Application APP-STD-001 created for University of Toronto by Fahim Ahmed (24 Jan, 3:00 PM)

**Benefits:**
- Complete audit trail per entity
- Compliance: Know who did what, when
- Troubleshooting: Trace back errors
- Transparency: Students can see some activities in portal (filtered view)

### 8.5 Security Monitoring

**Security Dashboard:** Settings → System → Security

**Failed Login Attempts (Last 24 hours):**
- Table: Email, IP Address, Timestamp, Failure Reason
- If > 5 failed attempts from same IP: Flag as suspicious
- Option: Block IP (add to blacklist)

**Unusual Activity Alerts:**
- Login from new location: "User X logged in from New York (unusual location)"
- Multiple users logged in from same IP (possible shared account violation)
- Mass data export (> 1000 records exported)
- Permission escalation (user granted admin role)

**Active Sessions:**
- List of all currently logged-in users
- User, Login Time, IP Address, Device, Last Activity
- Action: Force Logout (revoke session)

**Data Access Log (for sensitive data):**
- Track who viewed/edited sensitive records (students with high profile, VIP clients, financial data >৳1L)
- Helps with GDPR/data protection compliance

## Reporting, Analytics & Business Intelligence

---

## 1. REPORTING & ANALYTICS FRAMEWORK

### 1.1 Analytics Philosophy

**Purpose:** Transform operational data into actionable insights for decision-making at all levels.

**Core Principles:**
- **Real-Time:** Data refreshes in near real-time (max 5-minute lag for heavy calculations)
- **Role-Based:** Each role sees relevant metrics (counselor sees their performance, owner sees everything)
- **Actionable:** Every metric should lead to a decision or action
- **Visual-First:** Charts and graphs preferred over raw numbers
- **Drill-Down:** Click any metric to see underlying details
- **Export-Ready:** All reports exportable to Excel, PDF for offline analysis

**Data Scope:**
- **Operational Metrics:** Lead conversion, student enrollment, application success rates
- **Financial Metrics:** Revenue, expenses, profit margins, commission payouts
- **Performance Metrics:** Individual/team performance, goal achievement
- **Efficiency Metrics:** Time-to-convert, processing times, bottlenecks
- **Quality Metrics:** Student satisfaction, visa success rates, service quality

### 1.2 Reporting Database Architecture

**saved_reports** Table

**Schema:**
- `id`, `agency_id`, `report_code` (RPT-001)
- `report_name` (e.g., "Monthly Revenue Summary", "Counselor Performance - Q1")
- `report_category` (Finance, Students, Leads, HR, Applications, Custom)
- `report_type` (Pre-Built, Custom, System)
- `is_system_report` (boolean - pre-built reports, cannot be deleted)

**Report Configuration:**
- `data_source` (entity type: students, leads, invoices, etc.)
- `columns` (JSON array - which fields to include)
- `filters` (JSON - filter conditions)
- `grouping` (JSON - group by fields)
- `aggregations` (JSON - sum, count, average, etc.)
- `sorting` (JSON - sort order)
- `chart_type` (Table, Line, Bar, Pie, Area, Scatter, Funnel, None)
- `chart_config` (JSON - X-axis, Y-axis, series, colors)

**Access Control:**
- `visibility` (Private - creator only, Shared - specific users, Public - all with permission)
- `shared_with_user_ids` (JSON array)
- `shared_with_roles` (JSON array - roles that can access)

**Scheduling:**
- `is_scheduled` (boolean)
- `schedule_frequency` (Daily, Weekly, Monthly, Quarterly)
- `schedule_time` (time to run)
- `schedule_recipients` (JSON array - user IDs to email report)
- `last_run_at`, `next_run_at`

**Metadata:**
- `created_by_user_id`, `created_at`, `updated_at`, `deleted_at`

**report_snapshots** Table (Historical Data)

**Schema:**
- `id`, `saved_report_id` (FK)
- `snapshot_date`, `snapshot_data` (JSON - report results at this time)
- `created_at`
- Purpose: Compare performance over time (this month vs. last month)

---

## 2. DASHBOARD SYSTEM

### 2.1 Multi-Level Dashboard Architecture

**Dashboard Hierarchy:**

1. **Executive Dashboard** (Agency Owner)
2. **Branch Dashboard** (Branch Manager)
3. **Departmental Dashboards** (Sales, Operations, Finance, HR, Marketing)
4. **Personal Dashboard** (Individual employees)

**Each dashboard is:**
- **Customizable:** Users can add/remove widgets, rearrange layout
- **Context-Aware:** Shows data relevant to user's role and branch
- **Interactive:** Click widgets to drill down to details
- **Real-Time:** Auto-refreshes every 5 minutes (configurable)

### 2.2 Executive Dashboard (Agency Owner)

**Page:** `/dashboard` (default for Agency Owner role)

**Layout: Grid System (Draggable Widgets)**

**Row 1: Key Performance Indicators (KPIs)**

**Widget 1: Revenue Overview**
- **This Month Revenue:** ৳ 45,00,000
  - Change: +15% vs. last month (green ↑ arrow)
  - Progress bar: 75% of monthly target (৳ 60L)
- **Year-to-Date Revenue:** ৳ 3,50,00,000
  - Change: +22% vs. last year
- **Quick Breakdown:**
  - Service Fees: ৳ 38,00,000 (84%)
  - Commissions: ৳ 7,00,000 (16%)
- **Chart:** Sparkline (mini line chart) showing daily revenue trend this month
- **Actions:** View Details → Redirects to detailed revenue report

**Widget 2: Student Enrollment**
- **This Month Enrollments:** 45 students
  - Change: +8 students vs. last month
  - Progress: 90% of target (50 students)
- **Year-to-Date:** 380 students
- **Breakdown by Country:**
  - USA: 18 (40%)
  - UK: 12 (27%)
  - Canada: 10 (22%)
  - Australia: 5 (11%)
- **Chart:** Horizontal bar chart (country distribution)
- **Actions:** View Students, View Funnel

**Widget 3: Cash Flow**
- **Cash In (This Month):** ৳ 52,00,000
  - Payments received: ৳ 48,00,000
  - Other income: ৳ 4,00,000
- **Cash Out (This Month):** ৳ 38,00,000
  - Salaries: ৳ 20,00,000
  - Commissions: ৳ 8,00,000
  - Operating Expenses: ৳ 10,00,000
- **Net Cash Flow:** +৳ 14,00,000 (green, positive)
- **Chart:** Stacked bar chart (cash in vs. cash out)
- **Actions:** View Cash Flow Report

**Widget 4: Outstanding Receivables**
- **Total Due:** ৳ 25,00,000
- **Breakdown by Age:**
  - Current (0-30 days): ৳ 15,00,000 (60%)
  - 31-60 days: ৳ 6,00,000 (24%)
  - 61-90 days: ৳ 3,00,000 (12%)
  - 90+ days: ৳ 1,00,000 (4%) - Red alert
- **Chart:** Aging donut chart
- **Actions:** View Overdue Invoices, Send Reminders

**Row 2: Operational Metrics**

**Widget 5: Lead Pipeline**
- **Total Active Leads:** 1,234
- **Funnel Visualization:**
  - New: 456 (37%)
  - Contacted: 298 (24%)
  - Qualified: 234 (19%)
  - Appointment Scheduled: 156 (13%)
  - Converted: 90 (7%)
- **Conversion Rate:** 7.3% (lead to student)
- **Avg. Time to Convert:** 21 days
- **Chart:** Funnel chart (visual funnel with dropoffs)
- **Actions:** View Pipeline, View Stuck Leads

**Widget 6: Application Success Rate**
- **Applications This Month:** 120
- **Status Breakdown:**
  - Offers Received: 78 (65%)
  - Pending: 30 (25%)
  - Rejected: 12 (10%)
- **Visa Success Rate:** 92% (of offers accepted)
- **Top Universities (by applications):**
  1. University of Toronto: 15 applications
  2. University of Manchester: 12
  3. Arizona State University: 10
- **Chart:** Success rate trend (last 6 months)
- **Actions:** View Applications, View Rejections Analysis

**Widget 7: Team Performance**
- **Top Performers (This Month):**
  1. Sadia Islam: 12 enrollments, ৳ 8,50,000 revenue
  2. Fahim Ahmed: 10 enrollments, ৳ 7,20,000 revenue
  3. Rahim Khan: 8 enrollments, ৳ 6,00,000 revenue
- **Commission Pending:** ৳ 15,00,000 (to be paid)
- **Average Enrollments per Counselor:** 5.2
- **Chart:** Leaderboard bar chart
- **Actions:** View Full Performance Report, Pay Commissions

**Widget 8: HR Snapshot**
- **Total Employees:** 45 (Active: 43, On Leave: 2)
- **This Month:**
  - New Hires: 3
  - Resignations: 1
  - On Probation: 2
- **Attendance:** 94% (this month average)
- **Pending Approvals:**
  - Leave Requests: 5
  - Performance Reviews: 3
- **Actions:** View HR Dashboard, Approve Requests

**Row 3: Branch Comparison & Geographic Performance**

**Widget 9: Branch Performance Comparison**
- **Table:**
  | Branch | Students | Revenue | Profit | Efficiency |
  |--------|----------|---------|--------|------------|
  | Dhaka | 25 | ৳ 25L | ৳ 10L | 92% |
  | Chittagong | 15 | ৳ 18L | ৳ 8L | 88% |
  | Sylhet | 5 | ৳ 7L | ৳ 2L | 75% |
  | **Total** | **45** | **৳ 50L** | **৳ 20L** | **88%** |
- **Chart:** Multi-series bar chart (students, revenue, profit by branch)
- **Actions:** View Branch Detail

**Widget 10: Geographic Student Distribution**
- **Map Visualization:** Bangladesh map with pins showing student concentration
  - Dhaka: 850 students
  - Chittagong: 420 students
  - Sylhet: 180 students
  - Other: 150 students
- **Destination Countries (This Year):**
  - USA: 450 students (28%)
  - UK: 380 students (24%)
  - Canada: 320 students (20%)
  - Australia: 280 students (18%)
  - Others: 170 students (10%)
- **Chart:** World map with heatmap (destination countries)
- **Actions:** View Geographic Report

**Row 4: Alerts & Action Items**

**Widget 11: Critical Alerts**
- **Financial Alerts:**
  - 🔴 12 invoices overdue > 30 days (Total: ৳ 3,50,000) → Action Required
  - 🟡 5 students with payment plans due this week
- **Operational Alerts:**
  - 🔴 8 applications pending submission (deadline < 7 days)
  - 🟡 15 documents pending approval > 3 days
- **HR Alerts:**
  - 🟡 5 leave requests pending approval
  - 🟡 2 probation reviews overdue
- **System Alerts:**
  - 🟢 All systems operational
  - 🟡 Email integration: 95% delivery rate (5% bounced - investigate)
- **Actions:** View All Alerts, Dismiss

**Widget 12: Upcoming Events & Milestones**
- **This Week:**
  - Mon: Monthly P&L review meeting
  - Wed: 15 visa interviews scheduled
  - Fri: Payroll processing day
- **This Month:**
  - Spring intake deadline: 15 Feb (20 days away)
  - Quarterly performance reviews due
  - Annual general meeting: 25 Jan
- **Actions:** View Calendar

**Row 5: Trends & Analytics**

**Widget 13: Revenue Trend (Last 12 Months)**
- **Line Chart:** Monthly revenue over last 12 months
  - Shows seasonality (peaks in May, Oct - intake seasons)
  - Trend line showing growth trajectory
- **Annotations:** Mark significant events (new branch opened, peak admission period)
- **Compare:** Toggle to overlay last year's data
- **Actions:** View Detailed Revenue Report, Export Data

**Widget 14: Student Acquisition Cost (SAC) & Lifetime Value (LTV)**
- **SAC (This Quarter):** ৳ 8,500 per student
  - Calculation: Total Marketing Spend / Students Enrolled
  - Trend: Down 12% from last quarter (good - more efficient)
- **LTV (Average):** ৳ 1,35,000 per student
  - Calculation: Avg. service fee paid
- **LTV:SAC Ratio:** 15.9:1 (healthy ratio, industry standard 3:1+)
- **Chart:** Dual-axis chart (SAC and LTV over time)
- **Actions:** View Marketing ROI Report

**Widget 15: Customer Satisfaction**
- **NPS (Net Promoter Score):** 68 (based on post-visa surveys)
  - Promoters: 72%
  - Passives: 20%
  - Detractors: 8%
- **Recent Testimonials:** Scrolling ticker of 5-star reviews
- **Complaint Resolution:** 95% resolved within 48 hours
- **Chart:** NPS trend over quarters
- **Actions:** View All Feedback, View Complaints

**Dashboard Customization:**
- **Edit Dashboard** button (top-right)
- Drag-and-drop to rearrange widgets
- "Add Widget" button → Opens widget library
- "Remove Widget" button on each widget
- Save layout → Persisted per user

**Auto-Refresh:**
- Data refreshes every 5 minutes (configurable: 1 min, 5 min, 15 min, Manual)
- Last updated timestamp shown
- Manual refresh button

**Export Dashboard:**
- "Export Dashboard" → Generates PDF snapshot of current dashboard (all widgets as images)
- Scheduled email delivery: "Email me this dashboard every Monday at 9 AM"

---

### 2.3 Branch Dashboard (Branch Manager)

**Page:** `/dashboard` (default for Branch Manager role)

**Similar structure to Executive Dashboard, but scoped to branch:**

**Key Differences:**

**Widget: Branch Overview (Replaces Executive KPIs)**
- **Branch Name:** Dhaka Office
- **This Month Performance:**
  - Students Enrolled: 25 (Target: 30, 83% achieved)
  - Revenue: ৳ 25,00,000 (Target: ৳ 28L, 89% achieved)
  - Active Leads: 456
  - Active Students: 380
- **Team Strength:** 25 employees (22 active, 2 on leave, 1 resigned this month)

**Widget: Team Workload**
- **Counselor Utilization:**
  - Sadia Islam: 18 active students (90% capacity)
  - Fahim Ahmed: 15 active students (75% capacity)
  - Rahim Khan: 20 active students (100% capacity - at capacity)
- **Visual:** Horizontal bar chart per counselor (capacity utilization)
- **Alert:** "Rahim Khan at 100% capacity. Consider load balancing."
- **Actions:** Reassign Students, Hire New Counselor

**Widget: Daily Operations**
- **Today's Schedule:**
  - Appointments: 8 (5 completed, 3 upcoming)
  - Visitors Checked In: 5
  - Currently Waiting: 1 (waiting 12 minutes)
- **Follow-ups Due Today:** 23 leads
- **Tasks Due Today:** 15 (12 completed, 3 pending)
- **Actions:** View Schedule, View Tasks

**Widget: Branch Financial Health**
- **This Month P&L (Branch):**
  - Revenue: ৳ 25,00,000
  - Direct Costs: ৳ 5,00,000 (application fees, courier, etc.)
  - Gross Profit: ৳ 20,00,000 (80% margin)
  - Operating Expenses: ৳ 12,00,000 (salaries, rent, utilities)
  - Net Profit: ৳ 8,00,000 (32% net margin)
- **Chart:** Waterfall chart (revenue to net profit breakdown)
- **Actions:** View Detailed P&L

**Widget: Quality Metrics**
- **Visa Success Rate (This Quarter):** 94%
- **Student Satisfaction:** 4.6/5 (from post-service surveys)
- **Avg. Processing Time:** 
  - Lead to Visitor: 5 days
  - Visitor to Student: 1 day (same-day conversion common)
  - Document Collection: 12 days (target: 14 days)
  - Application Submission: 35 days (target: 30 days - slightly behind)
- **Actions:** View Quality Report, Identify Bottlenecks

**No branch comparison widget (only relevant for multi-branch owners)**

---

### 2.4 Personal Dashboard (Individual Employee)

**Page:** `/dashboard` (default for Counselor, Tele-Counselor, etc.)

**Personalized View:**

**Row 1: My Performance (This Month)**

**Widget: My Enrollments**
- **Students Enrolled:** 8
  - Target: 10 (80% achieved)
  - Ranking: #3 in team
- **Revenue Generated:** ৳ 6,00,000
- **Commission Earned:** ৳ 48,000 (pending)
- **Chart:** Daily enrollments this month (bar chart)

**Widget: My Pipeline**
- **My Active Leads:** 45
- **My Active Students:** 18 (capacity: 20, 90% utilized)
- **My Applications:** 25 (15 pending, 10 offers received)
- **Conversion Rate:** 18% (lead to student - personal rate)

**Row 2: My Tasks & Schedule**

**Widget: My Tasks**
- **Due Today:** 5 tasks
  - Follow up with Lead LD-00234 (High Priority)
  - Review SOP for Student STD-DKA-2025-0089
  - Submit application to University of Toronto
  - Collect final documents from 2 students
  - Attend team meeting at 3 PM
- **Overdue:** 2 tasks (highlighted red)
- **Upcoming This Week:** 12 tasks
- **Actions:** View All Tasks, Mark Complete

**Widget: My Schedule**
- **Today's Appointments:**
  - 10:00 AM: Rahim Ahmed (Lead consultation)
  - 2:00 PM: Sadia Khan (Student check-in - document review)
  - 4:00 PM: Team meeting
- **Tomorrow:** 3 appointments
- **Actions:** View Calendar, Add Appointment

**Row 3: My Stewardships**

**Widget: Students Needing Attention**
- **Action Required:**
  - 3 students with payment overdue
  - 5 students with document approvals pending
  - 2 students with application deadlines < 7 days
  - 1 student visa interview tomorrow (needs prep call)
- **Sorted by urgency**
- **Actions:** View Student, Take Action

**Widget: My Goals & Progress**
- **Active Goals:**
  - Enroll 10 students for Fall 2025: 8/10 (80% - On Track)
  - Achieve ৳ 8L revenue: ৳ 6L/8L (75% - On Track)
  - Maintain 95% visa success rate: 96% (Achieved ✓)
  - Complete Advanced USA Visa Training: 70% (In Progress)
- **Overall Goal Achievement:** 81%
- **Chart:** Progress bars per goal
- **Actions:** Update Progress, View Performance Review

**Row 4: Team & Communication**

**Widget: Team Activity**
- **Recent Pod Activity:**
  - Fahim Ahmed approved document for your student STD-0089
  - Tasnia Sultana recorded payment for your student STD-0078
  - System: New lead LD-00567 assigned to your pod
- **Team Wins (This Week):**
  - 5 visa approvals in your team 🎉
  - Team exceeded target by 10%
- **Actions:** View Team Dashboard

**Widget: Notifications & Messages**
- **Unread Notifications:** 8
  - New lead assigned
  - Task due soon
  - Payment received for your student
  - Document uploaded by student
- **Unread Messages:** 3 (from internal channels)
- **Actions:** View All Notifications, View Messages

**Dashboard Customization:**
- Employees can customize their personal dashboard
- Add/remove widgets relevant to their role
- Cannot access widgets with data they don't have permission to see

---

## 3. PRE-BUILT REPORTS

### 3.1 Report Categories & Library

**Page:** Reports → [Category]

**Report Library Organization:**

**Categories:**
1. **Executive Reports** (Agency Owner only)
2. **Financial Reports** (Finance Manager, Branch Manager, Owner)
3. **Student Reports** (All staff with student access)
4. **Lead Reports** (Sales team, Managers)
5. **Application Reports** (Application Managers, Counselors)
6. **HR Reports** (HR Manager, Branch Manager, Owner)
7. **Commission Reports** (Counselors, Finance, Managers)
8. **Marketing Reports** (Marketing Manager, Owner)

**Each category contains 10-20 pre-built reports**

---

### 3.2 Executive Reports (Sample - 10 Key Reports)

**Report 1: Executive Summary Dashboard (Monthly)**

**Description:** Comprehensive monthly performance overview for Agency Owner board presentation.

**Sections:**
1. **Financial Performance:**
   - Revenue: Actual vs. Target vs. Last Month vs. Last Year
   - Expenses: Breakdown by category
   - Profit: Gross and Net
   - Cash Flow: Inflow, Outflow, Net
   - Outstanding Receivables: Aging analysis

2. **Operational Performance:**
   - Students Enrolled: By country, by branch, trend
   - Lead Generation: Sources, conversion rates
   - Application Success: Offers, rejections, visa approvals
   - Employee Productivity: Enrollments per counselor, revenue per employee

3. **Strategic Metrics:**
   - Market Share: Growth in key student source areas
   - Customer Acquisition Cost
   - Customer Lifetime Value
   - Net Promoter Score

4. **Key Highlights & Lowlights:**
   - Wins: Top achievements this month
   - Concerns: Issues requiring attention

**Format:** Multi-page PDF (8-10 pages) with charts, tables, executive commentary
**Frequency:** Generated automatically on 1st of each month, emailed to Owner
**Export:** PDF, PowerPoint (for presentations)

---

**Report 2: P&L Statement (Profit & Loss)**

**Description:** Standard accounting P&L statement.

**Structure:**
```
PROFIT & LOSS STATEMENT
Period: January 2025 | Branch: All Branches | Currency: BDT

REVENUE
  Service Revenue - Study Abroad            45,00,000
  Service Revenue - Visa Consultation        8,00,000
  Service Revenue - IELTS Preparation        3,00,000
  Commission Revenue                         7,00,000
  Other Income                               1,00,000
  ------------------------------------------------
  TOTAL REVENUE                             64,00,000

COST OF REVENUE
  University Application Fees                3,00,000
  Courier & Documentation Costs              1,00,000
  ------------------------------------------------
  TOTAL COST OF REVENUE                      4,00,000

GROSS PROFIT                                60,00,000
Gross Margin                                   93.8%

OPERATING EXPENSES
  Salaries & Wages                          20,00,000
  Employee Commissions                       8,00,000
  Rent                                       3,00,000
  Utilities                                  1,00,000
  Marketing Expenses                         5,00,000
  Office Supplies                              50,000
  Professional Fees                          1,00,000
  Bank Charges                                 50,000
  Depreciation                               1,00,000
  Other Expenses                             2,00,000
  ------------------------------------------------
  TOTAL OPERATING EXPENSES                  42,00,000

OPERATING PROFIT                            18,00,000
Operating Margin                               28.1%

OTHER INCOME/EXPENSES
  Interest Income                               20,000
  Interest Expense                             (30,000)
  ------------------------------------------------
  NET OTHER                                    (10,000)

NET PROFIT BEFORE TAX                       17,90,000
Income Tax                                  (2,50,000)

NET PROFIT                                  15,40,000
Net Margin                                     24.1%
```

**Features:**
- Compare columns: This Month | Last Month | This Month Last Year | YTD
- Drill-down: Click any line item to see transaction details
- Branch filter: View for specific branch or consolidated
- Export: Excel, PDF

**Frequency:** Monthly (auto-generated on month end)

---

**Report 3: Cash Flow Statement**

**Description:** Track cash movements (operating, investing, financing activities).

**Structure:** Standard cash flow format (indirect method)
- Operating Activities: Cash from students, cash to suppliers/employees
- Investing Activities: Equipment purchases, disposals
- Financing Activities: Loans, owner withdrawals

**Key Metrics:**
- Net Cash Flow: +৳ 12,00,000 this month
- Cash Balance: Opening ৳ 25,00,000 → Closing ৳ 37,00,000
- Runway: 8.8 months (at current burn rate)

---

**Report 4: Branch Profitability Comparison**

**Description:** Side-by-side comparison of all branches' financial performance.

**Table:**
| Metric | Dhaka | Chittagong | Sylhet | Total |
|--------|-------|------------|--------|-------|
| Revenue | ৳ 35L | ৳ 22L | ৳ 7L | ৳ 64L |
| Direct Costs | ৳ 3L | ৳ 1.5L | ৳ 0.5L | ৳ 5L |
| Gross Profit | ৳ 32L | ৳ 20.5L | ৳ 6.5L | ৳ 59L |
| Operating Exp. | ৳ 18L | ৳ 12L | ৳ 5L | ৳ 35L |
| Net Profit | ৳ 14L | ৳ 8.5L | ৳ 1.5L | ৳ 24L |
| Net Margin | 40% | 38.6% | 21.4% | 37.5% |
| Students Enrolled | 25 | 15 | 5 | 45 |
| Avg Revenue/Student | ৳ 1,40,000 | ৳ 1,47,000 | ৳ 1,40,000 | ৳ 1,42,000 |
| Employees | 15 | 10 | 5 | 30 |
| Revenue/Employee | ৳ 2,33,000 | ৳ 2,20,000 | ৳ 1,40,000 | ৳ 2,13,000 |

**Charts:**
- Clustered column chart: Revenue, Profit by branch
- Pie chart: Revenue contribution by branch

**Insights:**
- Dhaka is most profitable in absolute terms
- Chittagong has highest avg revenue per student
- Sylhet has lowest efficiency (revenue per employee)
- Recommendation: Investigate Sylhet's lower margin, consider staffing optimization

---

**Report 5: Student Acquisition Funnel Analysis**

**Description:** Visualize and analyze the entire student acquisition journey.

**Funnel Stages with Data:**
```
Prospects (Website Visitors)        10,000
         ↓ (15% conversion)
Leads (Captured Contacts)           1,500
         ↓ (40% contacted)
Contacted Leads                        600
         ↓ (50% qualified)
Qualified Leads                        300
         ↓ (60% appointment)
Visitors (Appointments)                180
         ↓ (50% conversion)
Students Enrolled                       90
         ↓ (92% visa success)
Visa Approved                           83
```

**Conversion Rates:**
- Prospect to Lead: 15%
- Lead to Contacted: 40% (60% not contacted - ACTION NEEDED)
- Contacted to Qualified: 50%
- Qualified to Appointment: 60%
- Appointment to Student: 50%
- **Overall: Prospect to Student: 0.9%**
- **Lead to Student: 6%**

**Benchmark Comparison:**
- Industry average Lead to Student: 8-10%
- Analysis: Below industry average, bottleneck at "contacted" stage

**Recommendations:**
- Improve lead contact rate (automate initial outreach)
- Improve appointment show-up rate (send reminders)

**Chart:** Visual funnel with dropoff percentages

---

**Report 6: Revenue by Service Type**

**Description:** Breakdown of revenue sources.

**Table:**
| Service Type | Revenue | % of Total | Students | Avg Fee |
|--------------|---------|------------|----------|---------|
| Study Abroad - USA | ৳ 18L | 28% | 18 | ৳ 1,00,000 |
| Study Abroad - UK | ৳ 15L | 23% | 15 | ৳ 1,00,000 |
| Study Abroad - Canada | ৳ 12L | 19% | 12 | ৳ 1,00,000 |
| Study Abroad - Australia | ৳ 8L | 13% | 8 | ৳ 1,00,000 |
| Visitor Visa | ৳ 5L | 8% | 25 | ৳ 20,000 |
| IELTS Preparation | ৳ 3L | 5% | 30 | ৳ 10,000 |
| Migration Services | ৳ 2L | 3% | 2 | ৳ 1,00,000 |
| Commission (University) | ৳ 7L | 11% | - | - |
| **Total** | **৳ 64L** | **100%** | **110** | **-** |

**Chart:** Pie chart of revenue distribution

**Insights:**
- Study abroad services: 83% of revenue
- USA is top destination (28% of revenue)
- Commission revenue is significant (11%) - strengthen university partnerships
- IELTS prep has low avg fee but high volume (30 students) - upsell opportunity

---

**Report 7: Top Performers (Counselors/Branches)**

**Description:** Leaderboard of top performers across various metrics.

**Top 10 Counselors by Revenue (This Month):**
| Rank | Counselor | Branch | Students | Revenue | Commission | Conversion Rate |
|------|-----------|--------|----------|---------|------------|-----------------|
| 1 | Sadia Islam | Dhaka | 12 | ৳ 12L | ৳ 96,000 | 25% |
| 2 | Fahim Ahmed | Dhaka | 10 | ৳ 10L | ৳ 80,000 | 22% |
| 3 | Rahim Khan | Chittagong | 8 | ৳ 8.5L | ৳ 68,000 | 18% |
| ... | ... | ... | ... | ... | ... | ... |

**Top 5 Counselors by Conversion Rate:**
| Rank | Counselor | Leads Handled | Students Enrolled | Conversion Rate |
|------|-----------|---------------|-------------------|-----------------|
| 1 | Tasnia Sultana | 45 | 15 | 33% |
| 2 | Sadia Islam | 48 | 12 | 25% |
| ... | ... | ... | ... | ... |

**Top Branch by Net Profit Margin:**
| Rank | Branch | Revenue | Net Profit | Margin |
|------|--------|---------|------------|--------|
| 1 | Dhaka | ৳ 35L | ৳ 14L | 40% |

**Charts:**
- Bar chart: Revenue by counselor
- Medal icons for top 3

**Use:** Recognition, performance incentives, identify best practices to replicate

---

**Report 8: Geographic Expansion Analysis**

**Description:** Student source and destination geographic analysis for expansion planning.

**Student Source Cities (Bangladesh):**
| City | Students | % of Total | Revenue | Avg Fee |
|------|----------|------------|---------|---------|
| Dhaka | 850 | 53% | ৳ 850L | ৳ 1L |
| Chittagong | 420 | 26% | ৳ 420L | ৳ 1L |
| Sylhet | 180 | 11% | ৳ 180L | ৳ 1L |
| Rajshahi | 80 | 5% | ৳ 80L | ৳ 1L |
| Khulna | 70 | 4% | ৳ 70L | ৳ 1L |
| Others | 20 | 1% | ৳ 20L | ৳ 1L |

**Insights:**
- 53% from Dhaka (saturated market)
- Rajshahi and Khulna combined 9% (untapped potential)
- **Recommendation:** Consider opening satellite office in Rajshahi

**Destination Countries (Student Preferences):**
| Country | Students (YTD) | Growth vs. Last Year | Avg Processing Time | Visa Success Rate |
|---------|----------------|----------------------|---------------------|-------------------|
| USA | 450 | +15% | 65 days | 88% |
| UK | 380 | +22% | 45 days | 95% |
| Canada | 320 | +30% | 55 days | 92% |
| Australia | 280 | -5% | 40 days | 97% |
| Germany | 50 | +100% | 60 days | 90% |

**Insights:**
- Canada fastest growing (+30% YoY)
- Australia declining (-5%) - investigate why
- Germany emerging market (small but doubled)
- **Recommendation:** Develop Canada specialization, investigate Australia decline

**Map Visualization:** Heatmap of student sources (darker = more students)

---

**Report 9: Customer Lifetime Value (LTV) Analysis**

**Description:** Understand long-term value of students and optimize acquisition strategies.

**Cohort Analysis (Students Enrolled in 2024):**
| Cohort Month | Students | Avg Initial Fee | Avg Add-on Services | Avg Referrals | Total LTV |
|--------------|----------|-----------------|---------------------|---------------|-----------|
| Jan 2024 | 38 | ৳ 1,20,000 | ৳ 15,000 | 0.5 | ৳ 1,42,500 |
| Feb 2024 | 42 | ৳ 1,25,000 | ৳ 18,000 | 0.7 | ৳ 1,51,750 |
| ... | ... | ... | ... | ... | ... |
| **2024 Average** | **450** | **৳ 1,22,000** | **৳ 16,000** | **0.6** | **৳ 1,46,000** |

**LTV Components:**
- Initial Service Fee: ৳ 1,22,000 (84%)
- Add-on Services: ৳ 16,000 (11%) - Visa extensions, additional applications, IELTS prep
- Referral Value: ৳ 8,000 (5%) - 0.6 referrals × ৳ 1,22,000 × 10% attribution

**Customer Acquisition Cost (CAC):** ৳ 8,500
**LTV:CAC Ratio:** 17.2:1 (excellent - target is 3:1+)
**Payback Period:** 0.7 months (very fast)

**Insights:**
- High LTV justifies aggressive customer acquisition spend
- Referrals contribute 5% to LTV - strengthen referral program
- Add-on services contribute 11% - upsell opportunity

---

**Report 10: Predictive Revenue Forecast (Next 3 Months)**

**Description:** Data-driven forecast of expected revenue based on current pipeline.

**Methodology:**
- Uses historical conversion rates at each funnel stage
- Applies to current pipeline (leads, visitors, applications in progress)
- Accounts for seasonality (intake cycles)

**Forecast:**
| Month | Predicted Students | Predicted Revenue | Confidence |
|-------|-------------------|-------------------|------------|
| February 2025 | 48 | ৳ 55L | High (85%) |
| March 2025 | 52 | ৳ 62L | Medium (70%) |
| April 2025 | 45 | ৳ 52L | Low (60%) |
| **Q1 Total** | **145** | **৳ 1.69Cr** | **Medium (72%)** |

**Pipeline Strength:**
- Strong: 380 qualified leads (enough for 48-52 enrollments)
- Appointments Scheduled: 180 (conversion rate 50% = 90 students over 3 months)
- Applications in Progress: 250 (90% success = 225 offers = revenue in next 2-3 months)

**Seasonality Adjustment:**
- Feb-Mar: High season (Spring intake applications)
- April: Slowdown expected (post-intake dip)

**Scenario Analysis:**
- **Best Case (+20%):** ৳ 2.03Cr (if conversion rates improve)
- **Base Case:** ৳ 1.69Cr (current trends continue)
- **Worst Case (-20%):** ৳ 1.35Cr (if market softens)

**Chart:** Line chart with confidence intervals (shaded area)

**Use:** Cash flow planning, hiring decisions, inventory management

---

### 3.3 Student Reports (Sample - 5 Key Reports)

**Report 1: Student Master List**

**Description:** Comprehensive list of all students with key details.

**Columns (Customizable):**
- Student Code, Name, Email, Phone
- Branch, Destination Country, Intake
- Enrollment Date, Student Status, Current Stage
- Service Fee, Amount Paid, Amount Due
- Primary Counselor, Application Manager
- Visa Status, Visa Approval Date
- University, Course

**Filters:**
- Date Range (enrollment date)
- Branch, Destination Country, Intake, Status, Stage
- Counselor, Application Manager
- Payment Status (Paid, Partially Paid, Overdue)

**Actions:**
- Export: Excel, CSV, PDF
- Send Email: Bulk email to filtered students
- Bulk Update: Change stage, assign pod (for selected students)

**Total Records:** Shows total students matching filters (e.g., 1,250 students)

---

**Report 2: Student Visa Success Rate Analysis**

**Description:** Detailed breakdown of visa outcomes.

**Overall Metrics:**
- Total Applications (This Year): 1,200
- Visa Approved: 1,104 (92%)
- Visa Rejected: 72 (6%)
- Pending/In Process: 24 (2%)

**By Country:**
| Country | Applications | Approved | Rejected | Success Rate | Avg Processing Time |
|---------|--------------|----------|----------|--------------|---------------------|
| Australia | 280 | 272 | 8 | 97.1% | 40 days |
| UK | 380 | 361 | 19 | 95.0% | 45 days |
| Canada | 320 | 294 | 26 | 91.9% | 55 days |
| USA | 220 | 177 | 43 | 80.5% | 65 days |

**Insights:**
- USA has lowest success rate (80.5%) - investigate common rejection reasons
- Australia has highest success rate (97.1%) and fastest processing
- UK and Canada performing well (>90%)

**Rejection Reason Analysis (for USA):**
| Reason | Count | % of Rejections |
|--------|-------|-----------------|
| Financial Insufficiency | 18 | 42% |
| Incomplete Documentation | 12 | 28% |
| Intent to Immigrate (Section 214b) | 8 | 19% |
| Academic Qualification Issues | 5 | 12% |

**Actionable Insight:** 42% of USA rejections due to financial insufficiency - improve financial counseling and documentation for USA applicants

**By Counselor:**
| Counselor | Applications | Visa Success Rate |
|-----------|--------------|-------------------|
| Sadia Islam | 120 | 95% |
| Fahim Ahmed | 100 | 93% |
| Rahim Khan | 80 | 88% |

**Identify:** Rahim Khan has lower success rate - provide additional training or pair with senior counselor

---

**Report 3: Student Revenue Recognition Report**

**Description:** Track when revenue should be recognized based on milestones (for accrual accounting).

**Structure (Milestone-Based Recognition):**
| Student Code | Name | Total Fee | Recognized to Date | Pending Recognition | Next Milestone | Expected Recognition Date |
|--------------|------|-----------|-------------------|---------------------|----------------|---------------------------|
| STD-DKA-2025-0089 | Rahim Ahmed | ৳ 1,50,000 | ৳ 45,000 (30%) | ৳ 1,05,000 | Offer Received (40%) | 15 Feb 2025 (Est.) |
| STD-DKA-2025-0088 | Sadia Khan | ৳ 1,20,000 | ৳ 1,20,000 (100%) | ৳ 0 | - | Fully Recognized |

**Milestones (Configured in Settings):**
- Enrollment: 30% recognized
- University Offer: 40% recognized
- Visa Approval: 30% recognized

**Summary:**
- Total Revenue (Contracts): ৳ 1.5Cr (from all active students)
- Recognized to Date: ৳ 90L (60%)
- Deferred Revenue: ৳ 60L (40%) - liability on balance sheet
- Expected Recognition This Month: ৳ 25L (from pending milestones)

**Use:** Accurate financial reporting, GAAP compliance

---

**Report 4: Student Retention & Dropout Analysis**

**Description:** Identify students who withdrew and analyze reasons.

**Summary:**
- Total Students Enrolled (This Year): 1,200
- Active/Completed: 1,150 (95.8%)
- Withdrawn/Dropped Out: 50 (4.2%)

**Dropout Reasons:**
| Reason | Count | % |
|--------|-------|---|
| Financial Constraints | 18 | 36% |
| Changed Mind / Lost Interest | 12 | 24% |
| Visa Rejected (After Multiple Attempts) | 8 | 16% |
| Switched to Competitor | 7 | 14% |
| Family Issues | 5 | 10% |

**Dropout Timing:**
| Stage at Dropout | Count | Avg Refund Issued |
|------------------|-------|-------------------|
| Document Collection | 15 | ৳ 80,000 |
| University Application | 20 | ৳ 50,000 |
| Post-Offer, Pre-Visa | 10 | ৳ 20,000 |
| Post-Visa Rejection | 5 | ৳ 10,000 |

**Financial Impact:**
- Potential Revenue Lost: ৳ 60L (50 students × ৳ 1.2L avg)
- Refunds Issued: ৳ 28L
- Net Revenue Lost: ৳ 32L

**Insights:**
- 36% dropout due to financial constraints - offer payment plans or financial aid info earlier
- 14% switched to competitor - improve service differentiation and retention

**Retention Strategies:**
- Identify at-risk students early (e.g., payment delays, communication drop-off)
- Proactive counseling and support
- Flexible payment options

---

**Report 5: Student Satisfaction Survey Results**

**Description:** Post-service survey feedback analysis.

**Survey Response Rate:**
- Surveys Sent (to Alumni): 500
- Responses Received: 300 (60% response rate)

**Net Promoter Score (NPS):** 68
- Promoters (9-10): 216 (72%)
- Passives (7-8): 60 (20%)
- Detractors (0-6): 24 (8%)
- Calculation: (72% - 8%) = 64 NPS (Note: Typo above, should be 64, not 68, or recalculate)

**Satisfaction Ratings (1-5 scale):**
| Aspect | Avg Rating |
|--------|------------|
| Overall Service Quality | 4.6/5 |
| Counselor Expertise | 4.7/5 |
| Communication & Responsiveness | 4.5/5 |
| Application Process Support | 4.6/5 |
| Visa Preparation | 4.4/5 |
| Value for Money | 4.3/5 |

**Common Positive Feedback (Top Themes):**
1. "Excellent counselor support, always available" (82 mentions)
2. "Fast visa approval, smooth process" (67 mentions)
3. "Detailed guidance on documents" (54 mentions)

**Common Negative Feedback (Top Themes):**
1. "High service fees compared to competitors" (15 mentions)
2. "Slow response sometimes via email" (12 mentions)
3. "Lack of follow-up after visa approval" (8 mentions)

**Actionable Insights:**
- Strength: Counselor support is highly rated - maintain and promote
- Concern: Price sensitivity - justify value or introduce budget tiers
- Improvement: Email response time - set SLA (24-hour response guarantee)
- Opportunity: Post-visa follow-up - create alumni engagement program

---

### 3.4 Financial Reports (Already covered extensively in Response 6-B)

**Quick Reference:**
- P&L Statement
- Cash Flow Statement
- Invoice Aging Report
- Revenue by Service Type
- Expense Summary Report
- Commission Reports
- Tax/VAT Reports
- Bank Reconciliation Reports

(Details in Response 6-B, Section 11)

---

### 3.5 HR Reports (Already covered in Response 7-B)

**Quick Reference:**
- Employee Master List
- Attendance Reports (Monthly, Late Arrivals, Overtime)
- Leave Utilization Report
- Payroll Summary
- Provident Fund Reports
- Performance Review Reports
- Turnover/Resignation Analysis
- Recruitment Pipeline Report

(Details in Response 7-B, Section 9)

---

## 4. CUSTOM REPORT BUILDER

### 4.1 Report Builder Interface

**Page:** Reports → Custom Reports → "Build New Report"

**Builder Layout: Step-by-Step Wizard**

**Step 1: Select Data Source**

**Choose Entity:**
- Radio buttons with icons:
  - 📋 Leads
  - 👥 Visitors
  - 🎓 Students
  - 📄 Applications
  - 💰 Invoices
  - 💵 Payments
  - 💼 Expenses
  - 👤 Employees
  - 📧 Communications
  - ✅ Tasks

**Join Related Data (Advanced):**
- Checkbox: "Include related data"
- If Students selected: Options to join:
  - ✓ Applications (student's applications)
  - ✓ Invoices (student's invoices)
  - ✓ Payments (student's payments)
  - ✓ Communications (emails/SMS to student)
  - ✓ Pod Members (stewardship data)
- Allows cross-entity reporting (e.g., "Students with their payment history")

**Step 2: Select Columns**

**Available Fields Panel (Left):**
- All fields of selected entity, organized by category
- For Students:
  - **Basic Info:** Student Code, First Name, Last Name, Email, Phone
  - **Academic:** Highest Education, Institution, GPA, English Test Score
  - **Application Info:** Destination Country, Intake, Course Level, University
  - **Dates:** Enrollment Date, Expected Departure, Actual Departure
  - **Financial:** Total Service Fee, Amount Paid, Amount Due, Payment Status
  - **Status:** Student Status, Current Stage
  - **Stewardship:** Primary Counselor, Application Manager, Pod Members
  - If joined Applications: Application Status, University Name, Offer Received, etc.

**Selected Columns Panel (Right):**
- Drag fields from left to right
- Reorder by dragging
- Column settings (click gear icon):
  - Display Name: Rename column header
  - Format: For dates (DD/MM/YYYY), numbers (currency, percentage)
  - Aggregate: For numeric fields (Sum, Average, Count, Min, Max)
  - Conditional Formatting: Color-code based on value (e.g., Amount Due > 0 = Red)

**Quick Templates:**
- "Select All" button
- "Select Commonly Used Fields" (pre-selects top 10 fields)
- "Load from Template" (import column selection from saved report)

**Step 3: Apply Filters**

**Filter Builder (Visual Query Builder - same as Segment Builder):**

**Add Condition:**
- Field: Dropdown (all fields)
- Operator: Context-aware (equals, contains, >, <, between, is null, is not null, etc.)
- Value: Input (text, number, date picker, dropdown for predefined values)

**Example Filters:**
- Destination Country equals "USA"
- AND Intake equals "Fall 2025"
- AND Student Status in ["Active", "Application in Progress"]
- AND Enrollment Date is between 1 Jan 2025 and 31 Jan 2025

**Condition Groups:**
- Add Group button (for complex AND/OR logic)
- Example:
  ```
  (Destination Country = "USA" AND Intake = "Fall 2025")
  OR
  (Destination Country = "UK" AND Intake = "Spring 2026")
  ```

**Dynamic Filters (Parameters):**
- Checkbox: "Make this filter dynamic"
- When running report, user prompted to enter value
- Use case: Create one report template, filter by different countries each time

**Step 4: Group & Aggregate**

**Group By:**
- Select fields to group by (e.g., Destination Country, Intake, Branch)
- Creates summary rows

**Example:**
- Group By: Destination Country
- Result: One row per country with aggregated data

**Aggregations:**
- For each numeric column, select aggregation:
  - Count (count of students)
  - Sum (total service fee)
  - Average (avg payment)
  - Min, Max
- Example: Group by Country, Sum of Total Service Fee, Count of Students

**Result Preview:**
| Destination Country | Student Count | Total Revenue |
|---------------------|---------------|---------------|
| USA | 18 | ৳ 21,60,000 |
| UK | 15 | ৳ 18,00,000 |
| Canada | 12 | ৳ 14,40,000 |
| **Total** | **45** | **৳ 54,00,000** |

**Step 5: Sort & Limit**

**Sort Order:**
- Add Sort Rule: Select column, Order (Ascending/Descending)
- Multiple sort levels (primary, secondary, tertiary)
- Example: Sort by Destination Country (A-Z), then by Enrollment Date (newest first)

**Limit Results:**
- Top N Results: Input (e.g., Top 10 Students by Revenue)
- Or: No limit (show all matching records)

**Step 6: Visualization (Optional)**

**Add Chart:**
- Chart Type: Dropdown
  - Table Only (no chart)
  - Bar Chart
  - Column Chart
  - Line Chart
  - Pie Chart
  - Donut Chart
  - Area Chart
  - Stacked Bar
  - Grouped Bar

**Chart Configuration (if chart selected):**
- X-Axis: Select field (e.g., Destination Country)
- Y-Axis: Select metric (e.g., Student Count, Total Revenue)
- Series: (for multi-series charts) Select field (e.g., Intake - shows Fall 2025 vs Spring 2026 side-by-side)
- Colors: Palette selector or custom colors
- Labels: Show data labels on chart (Yes/No)
- Legend: Position (Top, Bottom, Left, Right, None)

**Preview Chart:**
- Real-time preview updates as configuration changes
- Shows sample data

**Step 7: Review & Save**

**Report Summary:**
- Data Source: Students (with Invoices)
- Filters: Destination Country = USA, Enrollment Date = January 2025
- Columns: 8 selected
- Grouping: By Destination Country
- Chart: Bar chart (Student Count by Country)
- Estimated Rows: 45 (based on current data)

**Report Settings:**
- Report Name: Input (e.g., "USA Students - January 2025")
- Description: Text area
- Category: Dropdown (Student Reports, Financial, Custom)
- Visibility: Private / Shared with Roles / Public
  - If Shared: Select roles (Branch Manager, Counselor, etc.)
- Schedule: Checkbox "Run automatically"
  - If checked:
    - Frequency: Daily, Weekly, Monthly
    - Day & Time: Selectors
    - Email To: Multi-select users
    - Format: PDF, Excel, Both

**Actions:**
- Save & Run Now: Saves report and executes immediately
- Save as Draft: Saves for later editing
- Cancel

**On Save & Run:**
1. Report configuration saved in `saved_reports` table
2. Query executed against database
3. Results rendered (table + chart if configured)
4. "Report Generated Successfully" message
5. Redirected to report results page

---

### 4.2 Running & Viewing Custom Reports

**Page:** Reports → Custom Reports → {Report Name}

**Report Display:**

**Header:**
- Report Name
- Last Run: 5 minutes ago
- Actions:
  - Refresh (re-run report with latest data)
  - Edit (modify report configuration)
  - Export (Excel, PDF, CSV)
  - Schedule (set up automated runs)
  - Share (send link to colleagues)
  - Duplicate (create copy to modify)
  - Delete

**Filters Panel (if dynamic filters configured):**
- Prompt inputs for dynamic filter values
- Example: "Select Destination Country: [Dropdown]"
- "Apply Filters" button → Re-runs report

**Results Table:**
- Displays data in table format
- Pagination: 50 rows per page (configurable: 25, 50, 100, All)
- Sortable columns: Click header to sort
- Search: Quick search box (filters visible rows)
- Export: Button to export current view

**Chart (if configured):**
- Rendered above or beside table
- Interactive: Hover for tooltips, click legend to toggle series
- Full-screen mode: Expand chart to full screen

**Summary Row (if aggregations):**
- Totals row at bottom (or top) of table
- Shows: Total Count, Sum, Average as configured

**Drill-Down (Advanced Feature):**
- Click any row to see underlying records
- Example: In grouped report showing "USA: 18 students", click to see list of those 18 students
- Opens modal or new page with detail view

**Schedule Management:**
- "Schedule This Report" button
- Configure frequency, recipients, format
- View scheduled reports: Reports → Scheduled → Shows all scheduled reports with next run time

## System Configuration, Monitoring & Administration

---

## 5. DATA IMPORT/EXPORT SYSTEMS

### 5.1 Bulk Data Import Architecture

**Purpose:** Enable agencies to migrate existing data from spreadsheets, legacy systems, or perform bulk operations without manual entry.

**import_jobs** Table

**Schema:**
- `id`, `agency_id`, `branch_id` (nullable)
- `import_code` (IMP-LEADS-2025-001)
- `import_type` (Leads, Students, Employees, Invoices, Attendance, Universities, Courses)
- `import_method` (CSV Upload, Excel Upload, API, Manual Entry)
- `file_path` (uploaded file location)
- `original_filename`

**Import Configuration:**
- `column_mapping` (JSON - maps file columns to system fields)
- `import_options` (JSON - skip duplicates, update existing, validation rules)
- `validation_rules` (JSON - required fields, format checks)

**Processing Status:**
- `status` (Pending, Validating, Processing, Completed, Failed, Partially Completed)
- `total_rows`, `processed_rows`, `successful_rows`, `failed_rows`
- `started_at`, `completed_at`, `processing_time_seconds`

**Results:**
- `success_log` (JSON array - successfully imported records with IDs)
- `error_log` (JSON array - failed rows with error reasons)
- `error_file_path` (CSV of failed rows for user to fix and re-upload)

**Metadata:**
- `imported_by_user_id`, `created_at`, `updated_at`

### 5.2 Lead Import Workflow

**Page:** Leads → Import Leads

**Step 1: Download Template**

**Template Options:**
- "Download CSV Template" button
- "Download Excel Template" button

**Template Structure (CSV/Excel):**
```
first_name*, last_name*, email*, phone*, whatsapp_number, city, country, highest_education, interested_countries, interested_intake, interested_course_level, interested_field, lead_source, notes

(* = Required fields)

Example Row:
Rahim,Ahmed,rahim@email.com,01712345678,01712345678,Dhaka,Bangladesh,Bachelor's,"USA,Canada",Fall 2025,Master's,Computer Science,Education Fair,Met at Dhaka University fair
```

**Template includes:**
- Header row with field names
- Sample data rows (2-3 examples)
- Instructions sheet (in Excel): Field descriptions, valid values, format requirements
- Validation sheet (in Excel): Dropdown lists for countries, education levels, etc.

**Step 2: Prepare Your Data**

**Instructions Displayed:**
1. Fill the template with your lead data
2. Required fields must be filled (marked with *)
3. Use exact values for dropdowns (e.g., "USA" not "United States")
4. For multi-value fields (interested_countries), use comma-separated: "USA,UK,Canada"
5. Date format: DD/MM/YYYY
6. Phone format: 01712345678 (without country code for Bangladesh)
7. Save as CSV or keep as Excel (.xlsx)

**Common Pitfalls Warning:**
- ⚠️ Don't use special characters in names (é, ñ, etc.) - may cause encoding issues
- ⚠️ Ensure email format is valid (contains @)
- ⚠️ Phone numbers should be 11 digits for Bangladesh

**Step 3: Upload File**

**Upload Interface:**
- Drag-and-drop zone: "Drag your CSV/Excel file here or click to browse"
- File size limit: 10 MB (approx. 50,000 rows)
- Supported formats: .csv, .xlsx, .xls
- Progress bar during upload

**After Upload:**
- File validated (format check, size check)
- Preview: First 10 rows displayed in table
- Row count: "Your file contains 1,234 rows"

**Step 4: Map Columns (if not using template)**

**If file doesn't match template exactly:**

**Visual Column Mapper:**
- Left column: File columns (auto-detected from first row)
  - Column 1: "Full Name"
  - Column 2: "Email Address"
  - Column 3: "Mobile"
  - Column 4: "Country Preference"
  - Column 5: "Notes"

- Right column: System fields
  - Dropdowns to map:
    - "Full Name" → Map to: Dropdown (first_name + last_name split, first_name only, last_name only, ignore)
    - "Email Address" → Map to: email
    - "Mobile" → Map to: phone
    - "Country Preference" → Map to: interested_countries
    - "Notes" → Map to: notes

**Special Mapping Options:**
- **Name Splitting:** 
  - "Full Name" column contains "Rahim Ahmed"
  - Option: "Split into first_name and last_name"
  - Preview: first_name = "Rahim", last_name = "Ahmed"
- **Array Conversion:**
  - "Country Preference" = "USA, UK"
  - Option: "Convert to array (split by comma)"
  - Result: interested_countries = ["USA", "UK"]
- **Default Values:**
  - If file missing a required field (e.g., lead_source)
  - Set default: lead_source = "Import" or specific value

**Preview Mapped Data:**
- Shows how first 5 rows will be imported after mapping
- Highlights errors (missing required fields, invalid formats)

**Step 5: Configure Import Options**

**Duplicate Handling:**
- Radio buttons:
  - **Skip Duplicates:** If email/phone exists, skip this row (default)
  - **Update Existing:** If email/phone exists, update existing lead with new data
  - **Create Anyway:** Import as new lead even if duplicate (not recommended)

**Duplicate Detection Method:**
- Checkbox: Match by Email
- Checkbox: Match by Phone
- (Either or both can be selected)

**Validation Options:**
- **Strict Mode:** Reject entire import if any row fails validation (recommended for first-time imports)
- **Lenient Mode:** Import valid rows, skip invalid ones (generates error report)

**Assignment:**
- Assign imported leads to: Dropdown
  - Default Intake Pod (from branch settings)
  - Specific User (select)
  - Round Robin (distribute among selected users)
  - Don't Assign (manual assignment later)
- Branch: Dropdown (if multi-branch agency, which branch do these leads belong to?)
- Lead Source: Dropdown (Education Fair, Import, Other) or "Use value from file"

**Notification:**
- Checkbox: "Notify assigned users" (send email notification about new leads)

**Step 6: Validate & Preview**

**Click "Validate Import" button:**

**Validation Process (runs in background, shows progress bar):**
1. Check required fields present
2. Validate email formats (regex check)
3. Validate phone formats
4. Check for duplicates (if skip duplicates selected)
5. Validate dropdown values (country codes, education levels)
6. Check data types (dates are valid dates, etc.)

**Validation Results:**
- ✅ **Valid Rows:** 1,180 (95.6%)
- ❌ **Invalid Rows:** 54 (4.4%)
- **Ready to Import:** 1,180 rows

**Error Summary Table:**
| Row # | Error | Field | Value | Suggested Fix |
|-------|-------|-------|-------|---------------|
| 23 | Invalid email format | email | "rahim.email.com" | Add @ symbol |
| 45 | Missing required field | phone | - | Provide phone number |
| 67 | Invalid country | interested_countries | "United States" | Use "USA" |
| 89 | Duplicate detected | email | "sadia@email.com" | Will be skipped |

**Actions:**
- "Download Error Report" → CSV with only failed rows for fixing
- "Proceed with Valid Rows" → Import 1,180 valid rows, skip 54 invalid
- "Cancel Import" → Fix errors and re-upload

**Step 7: Import Execution**

**Click "Start Import" button:**

**Processing:**
- Background job queued (large imports don't block UI)
- Progress indicator: "Importing... 234 / 1,180 rows (20%)"
- Real-time updates via WebSocket or polling
- Estimated time remaining: "~3 minutes"

**During Import (for each row):**
1. Create lead record
2. Apply column mapping
3. Set default values (branch, lead_source, status = "New")
4. Create stewardship (if assignment configured)
5. Log in success_log or error_log
6. Increment counters

**After Completion:**
- Status: Completed
- Summary:
  - Total Rows: 1,180
  - Successfully Imported: 1,175 (99.6%)
  - Failed: 5 (0.4%) - due to database errors (unexpected issues)
- Success notification: "Import completed! 1,175 leads imported successfully."
- Email sent to importer with detailed report

**Import Results Page:**
- Success: List of created lead IDs (LD-00345, LD-00346, ...)
  - Click to view lead
- Errors: List of failed rows with reasons
  - "Row 567: Database error - duplicate email constraint"
- Actions:
  - "View Imported Leads" → Filtered lead list (created_at = today, created_by = import job)
  - "Download Full Report" → Excel with all results
  - "Import More Leads" → Start new import

**Step 8: Post-Import Actions**

**Automatic Triggers (if workflows configured):**
- "Lead Created" event fires for each imported lead
- Workflows execute (e.g., send welcome email, assign to pod, create tasks)
- Can be disabled: Checkbox during import "Skip workflow triggers for this import" (for bulk migrations)

**Audit Trail:**
- All imported leads tagged: source_details = {import_job_id: IMP-LEADS-2025-001}
- Activity log: "Lead imported from file 'education_fair_contacts.csv' by User X"

### 5.3 Student Import Workflow

**Similar to Lead Import, with Student-specific fields:**

**Template Fields:**
- Personal: first_name*, last_name*, email*, phone, date_of_birth, gender, nid_or_passport_number
- Academic: highest_education, institution_name, graduation_year, gpa, english_test_type, english_test_score
- Application: destination_country*, intake_season*, intake_year*, course_level, preferred_field
- Service: service_type, enrollment_date*, total_service_fee*
- Financial: payment_status, amount_paid, amount_due
- Stewardship: primary_counselor_email (system looks up user by email and assigns)

**Additional Validation:**
- Enrollment date cannot be in future
- Total service fee > 0
- Amount paid ≤ Total service fee
- If primary_counselor_email provided, user must exist in system

**Post-Import:**
- Student codes auto-generated (STD-DKA-2025-0001, STD-DKA-2025-0002, ...)
- Student portal accounts auto-created (if email provided)
- Activation emails sent (optional, can be disabled for bulk imports)

### 5.4 Employee Import Workflow

**Use Case:** Migrate employee data from previous HR system or Excel.

**Template Fields:**
- Personal: first_name*, last_name*, email*, phone, date_of_birth, gender, nid_number
- Employment: branch_code*, role*, designation*, joining_date*, employment_status*
- Salary: basic_salary, hra, medical_allowance, conveyance_allowance
- Bank: bank_name, bank_account_number, bank_branch

**Special Handling:**
- Employee codes auto-generated based on branch
- Roles validated (must match existing role slugs: counselor, tele_counselor, etc.)
- Salary structures created automatically
- No auto-login creation (for security) - admin must activate accounts manually
- No welcome email sent (to avoid confusion during bulk migration)

**Post-Import Actions:**
- Admin reviews imported employees
- Activates accounts individually: "Send Welcome Email & Credentials"

### 5.5 Attendance Import (from Biometric Devices)

**(Already covered in Response 7-A, Section 3.5 - Biometric Device Integration)**

**Quick Summary:**
- Export attendance data from biometric device (CSV)
- Upload to Meridian
- Map columns: Employee ID, Date, Punch In Time, Punch Out Time
- Validate and import
- Attendance records created, linked to employees

### 5.6 University & Course Import

**Use Case:** Bulk populate university database.

**Template Fields:**
- University: name*, country*, city*, website, ranking_qs, is_partner, commission_rate
- Course: course_name*, course_level*, field_of_study, duration_years, tuition_fee, intake_seasons

**Special Feature:**
- Nested import: One Excel file, two sheets
  - Sheet 1: Universities
  - Sheet 2: Courses (with university_name column to link)
- System matches courses to universities by name
- Creates relationships automatically

### 5.7 Data Export System

**Purpose:** Extract data for analysis, reporting, archiving, or migration.

**Export Options (Available throughout the system):**

**1. Quick Export (from List Views):**
- Every list view (Leads, Students, Invoices, etc.) has "Export" button
- Dropdown: Export Current View (visible rows) / Export All (matching filters)
- Format: CSV, Excel, PDF
- Applies current filters and sorting
- Columns: All visible columns or select specific

**Example (Student List):**
- Applied filters: Branch = Dhaka, Status = Active, Enrollment Date = Jan 2025
- Click Export → Excel
- File generated: students_dhaka_active_jan2025.xlsx
- Contains: All filtered students with all visible columns
- Download starts automatically

**2. Advanced Export (Custom Selection):**
- "Advanced Export" button → Opens modal
- **Select Columns:** Checkboxes for all available fields (including hidden ones)
  - Nested checkboxes: "Select All Personal Info", "Select All Financial Fields"
- **Format Options:**
  - Include headers: Yes/No
  - Date format: DD/MM/YYYY, MM/DD/YYYY, YYYY-MM-DD
  - Number format: 1,50,000 or 150,000 or 150000
- **Export Settings:**
  - Max rows: Input (prevent accidental export of 100,000 rows crashing Excel)
  - Include audit info: Checkbox (created_by, created_at, updated_at)
- **Generate Export**

**3. Scheduled Exports (Automation):**
- Settings → Data Management → Scheduled Exports
- Create scheduled export:
  - Entity: Students
  - Filters: Active students only
  - Columns: All or specific
  - Schedule: Daily at 11 PM, Weekly on Sunday, Monthly on 1st
  - Format: CSV
  - Delivery: Email to finance@agency.com, Upload to FTP (optional)
- Use case: Daily export of active students for backup, weekly export for external accountant

**4. Bulk Export (All Data - Full Backup):**
- Settings → Data Management → Full Data Export
- "Export Entire Database" button
- **Confirmation warning:** "This will export ALL data from your account. This may take several minutes for large datasets."
- Export includes:
  - All leads, students, employees, invoices, payments, expenses (all primary entities)
  - Relationships preserved (stewardships, comments, documents metadata)
  - Configuration data (settings, custom fields, workflows)
- Format: 
  - Multiple CSV files in ZIP (one CSV per table)
  - Or: Single Excel file with multiple sheets
  - Or: JSON dump (for technical users/migration)
- Excludes: 
  - Uploaded files (too large) - separate download option
  - System logs (too large) - separate download
- Use case: Annual backup, migration to another system, compliance audit

**Export Security:**
- All exports logged in audit trail
- Sensitive data exports require additional authentication (re-enter password)
- Exports > 10,000 rows require manager approval (configurable)
- Exported files auto-deleted from server after 7 days (user must download)

---

## 6. SYSTEM HEALTH & MONITORING

### 6.1 System Health Dashboard

**Page:** Settings → System → Health Dashboard (Admin only)

**Purpose:** Real-time overview of system performance, resource usage, and potential issues.

**Layout: Monitoring Cards**

**Card 1: System Status**
- **Overall Health:** 🟢 Healthy / 🟡 Warning / 🔴 Critical
  - Calculated from: Uptime, error rate, response time, queue health
- **Uptime:** 99.8% (Last 30 days)
  - Current uptime: 15 days, 4 hours (since last restart)
- **Last Incident:** 10 Jan 2025 - Database connection timeout (resolved in 5 min)
- **Current Version:** Meridian Unison v1.2.5
- **Last Updated:** 15 Jan 2025

**Card 2: Performance Metrics**
- **Avg Response Time:** 285ms (target: < 500ms)
  - Trend: 📈 +15ms vs. last week (investigate if continues)
- **Peak Response Time (Last 24h):** 1,250ms (at 10:30 AM - likely heavy report generation)
- **Slowest Endpoints (Last 24h):**
  1. /reports/executive-summary: 2.3s avg
  2. /students/export: 1.8s avg
  3. /dashboard (Agency Owner): 850ms avg
- **Action:** Click endpoint to see detailed performance breakdown

**Card 3: Database Health**
- **Database Size:** 2.4 GB (of 50 GB allocated)
  - Growth rate: +150 MB/month
  - Projected full in: 26 months
- **Query Performance:**
  - Avg query time: 45ms
  - Slow queries (>1s): 12 queries (last 24h)
  - "View Slow Queries" link → Shows query text, execution time, frequency
- **Connections:**
  - Active: 8 / 100 (healthy)
  - Peak (Last 24h): 35
- **Indexes:** All tables indexed ✓
- **Optimization Status:** Last optimized 3 days ago
  - "Run Optimization Now" button (OPTIMIZE TABLE command)

**Card 4: Queue Health**
- **Job Queue Status:** 🟢 Healthy
- **Pending Jobs:** 23
  - Email Queue: 15 jobs
  - SMS Queue: 5 jobs
  - Report Generation: 2 jobs
  - Workflow Execution: 1 job
- **Processing Rate:** 45 jobs/minute
- **Failed Jobs (Last 24h):** 3
  - Email send failed (SMTP timeout): 2
  - SMS send failed (provider error): 1
  - "Retry Failed Jobs" button
- **Average Wait Time:** 8 seconds (time from queued to processing)

**Card 5: Storage Usage**
- **Total Storage Used:** 12.5 GB (of 100 GB allocated)
  - Documents: 10.2 GB (82%)
  - Database: 2.4 GB (19%)
  - Backups: 8.5 GB (separate allocation)
  - System Files: 1.5 GB
- **Breakdown by Type:**
  - Student Documents: 7.8 GB
  - Employee Documents: 1.2 GB
  - Invoice PDFs: 0.8 GB
  - Email Attachments: 0.4 GB
- **Storage Trend:** +500 MB/month
- **Projected Full In:** 14 months
- **Action:** "Cleanup Old Files" (archive/delete files >2 years old)

**Card 6: Error Monitoring**
- **Error Rate (Last 24h):** 0.15% (38 errors / 25,000 requests)
  - Target: < 0.5% (healthy)
- **Error Breakdown:**
  - 5xx Server Errors: 12 (0.05%)
  - 4xx Client Errors: 26 (0.10%)
- **Top Errors:**
  1. 500 Internal Server Error (8 occurrences) - "SMTP connection timeout"
  2. 404 Not Found (15 occurrences) - "Deleted resource access attempts"
  3. 403 Forbidden (10 occurrences) - "Unauthorized access attempts"
- **Action:** "View Error Logs" → Detailed error log viewer

**Card 7: Integration Health**
- **Active Integrations:** 8
- **Integration Status:**
  - ✅ Facebook Lead Ads: Healthy (last sync 5 min ago, 245/250 successful)
  - ✅ BulkSMSBD: Healthy (delivery rate 98%)
  - ✅ SSLCommerz Payment: Healthy (100% uptime)
  - ⚠️ SMTP Email: Warning (5% bounce rate - investigate)
  - ✅ Custom Webhook (Website Form): Healthy
- **Failed Requests (Last 24h):**
  - Facebook API: 5 (rate limit exceeded - normal)
  - SMTP: 12 (bounced emails)
- **Action:** Click integration to see detailed logs

**Card 8: User Activity**
- **Active Users (Right Now):** 15 users online
  - Agency Owner: 1
  - Branch Managers: 2
  - Counselors: 8
  - Other Staff: 4
- **Peak Concurrent Users (Last 24h):** 28 (at 10:30 AM)
- **Total Sessions (Last 24h):** 245
- **Avg Session Duration:** 2h 15m
- **Most Active Users (Today):**
  1. Sadia Islam - 4h 30m
  2. Fahim Ahmed - 3h 45m
  3. Rahim Khan - 3h 20m

**Card 9: Security Alerts**
- **Failed Login Attempts (Last 24h):** 8
  - 5 from same IP (103.15.x.x) - possible brute force attempt
  - "Block IP" button
- **Suspicious Activity:** None detected ✓
- **Last Security Scan:** 18 Jan 2025, 2:00 AM
  - Vulnerabilities: 0 critical, 0 high, 2 medium (patch available)
  - "View Security Report"

**Card 10: Scheduled Tasks Status**
- **Cron Jobs (Last 24h):**
  - ✅ Daily Backup: Completed at 2:00 AM (duration: 8 min)
  - ✅ Email Campaigns: 5 campaigns sent (1,245 emails)
  - ✅ Attendance Accrual: Completed at 12:01 AM
  - ✅ Invoice Overdue Check: Completed at 9:00 AM (flagged 12 invoices)
  - ✅ Leave Balance Update: Completed at 11:59 PM
  - ⚠️ External API Sync: Failed at 6:00 AM (retry successful at 6:15 AM)
- **Next Scheduled Tasks:**
  - Daily Backup: Today, 2:00 AM
  - Payroll Reminder: 25 Jan, 9:00 AM
  - Monthly Report Generation: 1 Feb, 12:00 AM

**Refresh Rate:**
- Auto-refreshes every 60 seconds
- "Pause Auto-Refresh" toggle
- "Refresh Now" button (manual refresh)

**Alerts & Notifications:**
- Critical issues trigger immediate email/SMS to admin
- Daily health summary email (if any warnings/errors)
- Weekly health report (comprehensive)

---

### 6.2 Application Performance Monitoring (APM)

**Page:** Settings → System → Performance

**Purpose:** Identify slow pages, optimize database queries, improve user experience.

**Section 1: Endpoint Performance**

**Table: Slowest Endpoints (Last 24 hours)**
| Endpoint | Avg Response Time | 95th Percentile | Max Time | Request Count | Slow Requests (>1s) |
|----------|-------------------|-----------------|----------|---------------|---------------------|
| POST /reports/custom/generate | 2,350ms | 4,200ms | 8,500ms | 45 | 35 (78%) |
| GET /students/export | 1,850ms | 3,100ms | 5,200ms | 23 | 18 (78%) |
| GET /dashboard (Owner) | 850ms | 1,200ms | 1,800ms | 120 | 8 (7%) |
| POST /invoices/bulk-send | 720ms | 1,050ms | 1,500ms | 15 | 3 (20%) |
| GET /leads (list) | 320ms | 450ms | 680ms | 1,234 | 0 (0%) |

**Actions:**
- Click endpoint → Drill-down analysis
  - Query breakdown (database time, PHP execution time, external API time)
  - Sample slow request details
  - Recommendations (add index, cache result, optimize query)

**Section 2: Database Query Performance**

**Table: Slowest Queries**
| Query | Avg Execution Time | Executions | Total Time | Optimization Needed |
|-------|-------------------|------------|------------|---------------------|
| SELECT * FROM students WHERE... (full table scan) | 850ms | 45 | 38.25s | ⚠️ Add index on `destination_country` |
| Complex JOIN (students + applications + invoices) | 620ms | 120 | 74.4s | ⚠️ Consider denormalization |
| Aggregation query (SUM revenue by branch) | 340ms | 200 | 68s | ✓ Already optimized |

**Recommendations:**
- System auto-suggests indexes to create
- "Apply Recommended Indexes" button (runs ALTER TABLE ADD INDEX)
- Warning: "Index creation may lock table for 1-2 minutes on large tables. Schedule during off-hours."

**Section 3: Memory Usage**
- **PHP Memory Usage:** 128 MB / 512 MB allocated (25%)
- **Peak Memory:** 256 MB (during large export)
- **Memory Leaks Detected:** None ✓

**Section 4: Cache Performance**
- **Cache Hit Rate:** 87% (good, target > 80%)
- **Cache Size:** 45 MB
- **Most Cached Items:**
  - Settings: 5 MB
  - Dropdown data (countries, roles): 2 MB
  - User permissions: 8 MB
  - Report results: 30 MB
- **Actions:**
  - "Clear All Cache" button
  - "Clear Specific Cache" (settings, views, routes, config)

---

### 6.3 Error Tracking & Debugging

**Page:** Settings → System → Error Logs

**Error Log Viewer:**

**Filters:**
- Date Range: Last 24 hours, Last 7 days, Last 30 days, Custom
- Log Level: All, Emergency, Alert, Critical, Error, Warning, Notice, Info, Debug
- Module: All, Authentication, Lead Management, Finance, HRM, Integrations, etc.
- User: All or specific user (errors during their session)
- Search: Keyword search in error message

**Error List Table:**
| Timestamp | Level | Message | User | URL | IP | Actions |
|-----------|-------|---------|------|-----|----|----|
| 20 Jan, 10:45:23 | Error | SMTP connection timeout after 30s | Sadia Islam | /campaigns/send | 103.15.x.x | View Details |
| 20 Jan, 09:30:12 | Warning | Slow query detected (>1s): SELECT FROM students... | System | /reports/generate | - | View Query |
| 20 Jan, 08:15:45 | Error | Payment gateway returned error: Invalid API key | - | /invoices/123/pay | 103.24.x.x | View Stack |

**Error Detail View (click "View Details"):**
- **Error Information:**
  - Error ID: ERR-2025-01-20-00345
  - Level: Error
  - Message: "SMTP connection timeout after 30 seconds"
  - Exception Class: Swift_TransportException
  - File: /vendor/swiftmailer/lib/classes/Swift/Transport/StreamBuffer.php:269
- **Context:**
  - User: Sadia Islam (Counselor, Dhaka Branch)
  - URL: https://agency.meridian.com/campaigns/send
  - Request Method: POST
  - IP Address: 103.15.12.45 (Dhaka, Bangladesh)
  - Browser: Chrome 120.0.0.0 / Windows 10
  - Timestamp: 20 Jan 2025, 10:45:23 AM
- **Request Data:**
  - POST parameters: {campaign_id: 25, recipients: [...]}
  - Session data: {user_id: 12, branch_id: 1}
- **Stack Trace:**
  - Full stack trace with file paths, line numbers
  - Click to expand each frame
  - Highlighting user code vs. vendor code
- **Similar Errors:**
  - "5 similar errors in last 24 hours"
  - Link to filtered view
- **Actions:**
  - Mark as Resolved (hides from active errors)
  - Ignore Future Occurrences (suppresses this error type)
  - Create Bug Report (if integrated with issue tracker)
  - Copy Error Details (for support ticket)

**Error Statistics:**
- Chart: Errors over time (last 7 days)
- Top 5 Most Frequent Errors
- Error Rate by Hour (identify peak error times)

---

## 7. BACKUP & RECOVERY SYSTEM

### 7.1 Automated Backup Configuration

**Page:** Settings → System → Backups

**Backup Strategy (3-2-1 Rule):**
- **3** copies of data (original + 2 backups)
- **2** different media types (local disk + cloud storage)
- **1** off-site backup (cloud)

**Backup Schedule Configuration:**

**Daily Backups:**
- **Frequency:** Every day at 2:00 AM (configurable time)
- **What's Backed Up:**
  - Database (full MySQL dump)
  - Uploaded files (documents, images, PDFs)
  - Configuration files (.env, custom configs)
  - Logs (last 7 days only, to save space)
- **Retention:** Keep last 7 daily backups (rolling)
- **Storage Location:**
  - Local: `/storage/backups/daily/`
  - Cloud: Uploaded to configured cloud storage (AWS S3, Google Cloud Storage, Dropbox, or local FTP)

**Weekly Backups:**
- **Frequency:** Every Sunday at 3:00 AM
- **What's Backed Up:** Same as daily
- **Retention:** Keep last 4 weekly backups (1 month)
- **Storage:** Local + Cloud

**Monthly Backups:**
- **Frequency:** 1st of every month at 4:00 AM
- **What's Backed Up:** Same as daily
- **Retention:** Keep last 12 monthly backups (1 year)
- **Storage:** Cloud only (to save local space)
- **Compression:** Higher compression for long-term storage

**Backup Configuration Form:**
- **Enable Automated Backups:** Toggle (On/Off)
- **Backup Time:** Time picker (select low-traffic time, typically 2-4 AM)
- **What to Include:**
  - Checkboxes: Database ✓, Files ✓, Logs ✓, Configuration ✓
- **Retention Policy:**
  - Daily: Dropdown (Keep last 7, 14, 30 days)
  - Weekly: Dropdown (Keep last 4, 8, 12 weeks)
  - Monthly: Dropdown (Keep last 12, 24, 36 months)
- **Cloud Storage Settings:**
  - Provider: Dropdown (AWS S3, Google Cloud Storage, Dropbox Business, FTP/SFTP, None)
  - If AWS S3:
    - Access Key ID: Input
    - Secret Access Key: Password input
    - Bucket Name: Input
    - Region: Dropdown
    - "Test Connection" button
  - If FTP/SFTP:
    - Host, Port, Username, Password
    - Directory Path
    - "Test Connection"
- **Notification:**
  - Email on Backup Completion: Checkbox ✓
  - Email on Backup Failure: Checkbox ✓ (critical)
  - Notification Email: Input (admin@agency.com)
- **Save Settings**

**Backup Monitoring:**
- Last Backup: 20 Jan 2025, 2:05 AM (Successful ✓)
- Duration: 8 minutes 23 seconds
- Size: 2.8 GB (compressed)
- Next Backup: 21 Jan 2025, 2:00 AM
- Backup History (Last 30 backups):
  - Table: Date, Type (Daily/Weekly/Monthly), Status, Size, Duration, Location, Actions

### 7.2 Manual Backup (On-Demand)

**Use Case:** Before major system update, data migration, or testing.

**Manual Backup Button:**
- "Create Backup Now" button (prominent, top-right)
- Confirmation: "This will create a full backup of your system. Continue?"
- Progress indicator: "Creating backup... 35% (Database exported, compressing files...)"
- Estimated time: 5-10 minutes (depending on data size)

**On Completion:**
- Success message: "Backup created successfully!"
- Backup details:
  - Backup ID: BKP-MANUAL-2025-01-20-001
  - Created: 20 Jan 2025, 11:45 AM
  - Size: 2.9 GB
  - Storage: Local + Cloud ✓
- Actions:
  - Download Backup (downloads ZIP file to local computer)
  - Delete Backup (if needed to free space)

### 7.3 Backup List & Management

**Page:** Settings → System → Backups → Backup History

**Backup List Table:**
| Backup ID | Date & Time | Type | Status | Size | Location | Actions |
|-----------|-------------|------|--------|------|----------|---------|
| BKP-DAILY-2025-01-20 | 20 Jan, 2:05 AM | Daily | Completed ✓ | 2.8 GB | Local + Cloud | Download / Restore / Delete |
| BKP-MANUAL-2025-01-19 | 19 Jan, 3:45 PM | Manual | Completed ✓ | 2.7 GB | Local + Cloud | Download / Restore / Delete |
| BKP-WEEKLY-2025-01-19 | 19 Jan, 3:00 AM | Weekly | Completed ✓ | 2.9 GB | Cloud Only | Download / Restore / Delete |
| BKP-DAILY-2025-01-18 | 18 Jan, 2:04 AM | Daily | Failed ✗ | - | - | View Error Log |

**Filters:**
- Type: All, Daily, Weekly, Monthly, Manual
- Status: All, Completed, Failed, In Progress
- Date Range: Last 7 days, Last 30 days, Last 90 days, All Time

**Storage Summary:**
- Total Backup Storage Used: 18.5 GB (Local: 8.5 GB, Cloud: 18.5 GB)
- Oldest Backup: 12 months ago (Monthly backup, Jan 2024)
- Quota: 50 GB / 100 GB allocated (18.5% used)

**Actions:**
- "Delete Old Backups" button (opens modal to select backups to delete, with warnings)
- "Cleanup Backups" (auto-deletes backups older than retention policy, frees space)

### 7.4 Restore Procedures

**Restore from Backup:**

**WARNING: CRITICAL OPERATION**
- Restoring a backup will **overwrite current data**
- All data created after the backup date will be **lost**
- This action **cannot be undone**
- Recommended: Create manual backup of current state before restore

**Restore Workflow:**

**Step 1: Select Backup**
- From Backup List, click "Restore" button on desired backup
- Confirmation modal: "⚠️ WARNING: You are about to restore from backup..."
- Display backup details:
  - Backup Date: 19 Jan 2025, 3:45 PM
  - Current Date: 20 Jan 2025, 11:00 AM
  - Data Loss Window: Last 19 hours 15 minutes
  - "I understand the risks" checkbox (required to proceed)

**Step 2: Restore Options**
- **Full Restore:** Everything (Database + Files)
- **Database Only:** Restore database, keep current files
- **Files Only:** Restore files, keep current database
- **Selective Restore (Advanced):**
  - Choose specific tables to restore (e.g., only restore `leads` table if corruption detected)
  - Choose specific file directories

**Step 3: Pre-Restore Backup**
- Checkbox: "Create backup of current state before restore" (strongly recommended, checked by default)
- If checked: System creates BKP-PREREST-2025-01-20-001 before proceeding

**Step 4: Confirmation**
- Final confirmation: "Type 'RESTORE' to confirm"
- Input field (must type exactly "RESTORE")
- "Restore Now" button (red, prominent)

**Step 5: Restore Execution**
- **Maintenance Mode Activated:** Site placed in maintenance mode (users see "System under maintenance" page)
- Progress indicator:
  1. Creating pre-restore backup... ✓ (2 min)
  2. Downloading backup from cloud... ✓ (3 min)
  3. Extracting backup archive... ✓ (1 min)
  4. Restoring database... 45% (truncating tables, importing data)
  5. Restoring files... (copying files to storage)
  6. Verifying data integrity... ✓
  7. Clearing cache... ✓
  8. Reactivating system... ✓
- Estimated time: 10-20 minutes (depending on backup size)

**Step 6: Post-Restore**
- **Success Message:** "Restore completed successfully!"
- **Verification:**
  - Database records count: Before: 12,345 students, After: 12,280 students (65 records from last 19 hours lost, as expected)
  - Files count: Before: 5,678 files, After: 5,650 files
- **Maintenance Mode Deactivated:** Site back online
- **Notifications:**
  - Email to all admins: "System restored from backup. Backup date: 19 Jan. Data after this date was lost."
  - In-app notification to all users: "System was restored from a backup. If you created data in the last 19 hours, it may be missing. Contact admin if you notice issues."
- **Audit Log:** Restore operation logged with details (who, when, which backup, what was lost)

**Post-Restore Checklist (Manual):**
- Verify critical data (recent students, invoices, payments)
- Check integrations (may need to re-authenticate APIs if tokens stored in DB)
- Test key workflows (create lead, convert to student, etc.)
- Inform staff about data loss window, ask them to re-enter any critical data from last 19 hours

---

### 7.5 Disaster Recovery Plan (DRP)

**Purpose:** Documented procedure for catastrophic failures.

**Page:** Settings → System → Disaster Recovery Plan (Read-Only Documentation)

**Disaster Scenarios:**

**Scenario 1: Database Corruption**
- **Symptoms:** Errors on all pages, "Table doesn't exist", query failures
- **Recovery Steps:**
  1. Activate maintenance mode
  2. Restore database from latest backup (Database Only restore)
  3. Verify data integrity
  4. Deactivate maintenance mode
  5. Monitor for 24 hours
- **Expected Downtime:** 15-30 minutes
- **Data Loss:** Minimal (since last backup, typically < 24 hours)

**Scenario 2: Server Failure / Hardware Issue**
- **Symptoms:** Site completely unreachable, 504 Gateway Timeout
- **Recovery Steps:**
  1. Spin up new server (cloud provider or backup server)
  2. Install fresh Meridian Unison
  3. Restore latest backup (Full Restore)
  4. Update DNS to point to new server
  5. Test thoroughly
- **Expected Downtime:** 1-4 hours (depending on DNS propagation)
- **Data Loss:** Since last backup (up to 24 hours if daily backups)

**Scenario 3: Ransomware / Security Breach**
- **Symptoms:** Data encrypted, ransom demand, unauthorized access detected
- **Recovery Steps:**
  1. Immediately disconnect server from network (prevent spread)
  2. Notify cyber security team / law enforcement
  3. DO NOT pay ransom
  4. Assess breach extent (which data compromised?)
  5. Provision clean server
  6. Restore from backup (oldest clean backup before infection)
  7. Change all passwords, API keys, secrets
  8. Notify affected users (students, employees) per data breach laws
  9. Implement additional security measures
- **Expected Downtime:** 4-24 hours
- **Data Loss:** Potentially significant (may need to restore from old backup)

**Scenario 4: Accidental Data Deletion**
- **Symptoms:** User reports "All my students disappeared", mass deletion
- **Recovery Steps:**
  1. Identify affected data (which table/records)
  2. Check if soft-deleted (can be restored without backup)
  3. If hard-deleted: Selective restore from backup (restore only affected table)
  4. Verify restored data doesn't conflict with current data
  5. Merge if necessary
- **Expected Downtime:** None (or minimal maintenance mode)
- **Data Loss:** None if backup recent

**Emergency Contacts:**
- **System Admin:** +880 1700-000000 (available 24/7)
- **Hosting Provider Support:** support@hostingprovider.com
- **Database Admin:** dba@agency.com
- **Cyber Security Consultant:** security@consultant.com

**Backup Contact Information:**
- Keep this DRP document offline (printed copy in secure location)
- In case of total system loss, this document guides recovery

---

## 8. ADDITIONAL SYSTEM CONFIGURATION

### 8.1 Email Configuration (SMTP Settings)

**Page:** Settings → Communication → Email Settings

**SMTP Configuration:**

**Email Provider:**
- Provider: Dropdown (Gmail, Outlook, SendGrid, Mailgun, Amazon SES, Custom SMTP)
- If Gmail selected (simplified config):
  - Gmail Address: Input (e.g., info@agency.com)
  - App Password: Password input (not regular password, Google App Password)
  - "Test Connection" button
- If Custom SMTP:
  - **SMTP Settings:**
    - Host: Input (e.g., mail.agency.com, smtp.gmail.com)
    - Port: Input (25, 465 for SSL, 587 for TLS)
    - Encryption: Dropdown (None, SSL, TLS) - Recommended: TLS
    - Username: Input (SMTP username, often same as email)
    - Password: Password input
  - **From Address:**
    - From Email: Input (info@agency.com)
    - From Name: Input (Meridian Consultancy)
  - **Test Email:**
    - Send test email to: Input (admin@agency.com)
    - "Send Test Email" button
    - Success: "Test email sent successfully! Check your inbox."
    - Failure: "Connection failed: {error message}"

**Email Sending Limits:**
- Max Emails per Hour: Input (default 500, to avoid being flagged as spam)
- Max Emails per Campaign: Input (default 5000, splits into batches if exceeded)
- Throttle: Checkbox "Throttle sending" (pause X seconds between each email to avoid spam filters)
  - Pause duration: Input (default 2 seconds)

**Email Tracking:**
- Track Email Opens: Checkbox ✓ (inserts tracking pixel)
- Track Link Clicks: Checkbox ✓ (wraps links with tracking URLs)
- Note: Tracking may not work if recipient's email client blocks images

**Bounce Handling:**
- Bounce Email Address: Input (bounces@agency.com - dedicated mailbox for bounce notifications)
- System periodically checks this mailbox, marks bounced emails
- Auto-suppress: Checkbox "Automatically suppress hard bounces" (don't send to bounced emails again)

**Email Queue:**
- Queue Driver: Dropdown (Database - default, Redis - faster for high volume)
- Max Attempts: Input (if email fails, retry X times, default 3)
- Retry Delay: Input (wait X minutes between retries, default 5)

**Save Settings**

---

### 8.2 SMS Provider Configuration

**Page:** Settings → Communication → SMS Settings

**SMS Provider Selection:**
- Provider: Dropdown (BulkSMSBD, SSL Wireless, Grameenphone MVAS, Nagad, Custom API)
- If BulkSMSBD (popular in Bangladesh):
  - **API Credentials:**
    - API Key: Password input
    - API URL: Auto-filled (https://api.bulksmsbd.com/api/v1/send)
  - **Sender ID:**
    - Sender ID: Input (e.g., "MERIDIAN" - 11 characters max, alphanumeric)
    - Note: Sender ID must be pre-registered with provider
    - "Register New Sender ID" link (opens provider's website)
  - **Pricing:**
    - Cost per SMS: Input (e.g., ৳ 0.25 - for tracking)
    - Masking charge: Input (if applicable)
  - **Balance:**
    - "Check Balance" button → Queries provider API → "Current Balance: ৳ 5,000 (20,000 SMS remaining)"
  - **Test SMS:**
    - Send test to: Input (+880 1700-000000)
    - Message: "This is a test SMS from Meridian Unison"
    - "Send Test SMS" button
    - Success: "SMS sent! Check your phone."

**SMS Sending Limits:**
- Max SMS per Hour: Input (default 500)
- Max SMS per Campaign: Input (default 2000)

**SMS Templates:**
- View SMS Templates → Redirects to Marketing → Templates (SMS)

**Character Set:**
- Use Unicode: Checkbox (allows Bangla text, but costs more - each SMS 70 chars instead of 160)

**Delivery Reports:**
- Enable Delivery Reports: Checkbox (track if SMS was delivered)
- Webhook URL for Delivery Reports: Display (auto-generated)
  - Instructions: "Add this webhook to your SMS provider's settings to receive delivery notifications"

**Save Settings**

---

### 8.3 Storage Configuration

**Page:** Settings → System → Storage Settings

**File Storage Driver:**
- Storage Location: Dropdown
  - Local Server (default)
  - Amazon S3 (cloud)
  - Google Cloud Storage
  - DigitalOcean Spaces
  - FTP/SFTP

**If Local Server:**
- Storage Path: `/storage/app/` (read-only, for info)
- Total Allocated: 100 GB
- Currently Used: 12.5 GB (12.5%)
- Available: 87.5 GB

**If Amazon S3:**
- Access Key ID: Input
- Secret Access Key: Password input
- Bucket Name: Input
- Region: Dropdown (ap-south-1 Mumbai, us-east-1, etc.)
- Public Access: Checkbox "Make files publicly accessible" (not recommended for documents)
- "Test Connection" button

**File Upload Limits:**
- Max File Size per Upload: Dropdown (5 MB, 10 MB, 25 MB, 50 MB, 100 MB)
  - Note: Large files may timeout on slow connections
- Allowed File Types:
  - Documents: PDF, DOC, DOCX, XLS, XLSX ✓
  - Images: JPG, JPEG, PNG, GIF ✓
  - Archives: ZIP, RAR ✓
  - Custom: Add custom MIME types (advanced)
  - Blocked: EXE, BAT, SH (security risk)

**File Organization:**
- Directory Structure: Auto-organized by year/month/entity
  - Example: `/storage/documents/2025/01/students/STD-DKA-2025-0089/passport.pdf`

**File Cleanup:**
- Auto-delete temporary files: Checkbox ✓ (files in `/temp/` older than 24 hours)
- Auto-archive old documents: Checkbox (move documents >2 years old to archive storage - cheaper tier)

**Save Settings**

---

### 8.4 Security Settings

**Page:** Settings → System → Security

**Password Policy:**
- Minimum Length: Input (default 8)
- Require Uppercase: Checkbox ✓
- Require Lowercase: Checkbox ✓
- Require Number: Checkbox ✓
- Require Special Character: Checkbox ✓
- Password Expiry: Checkbox "Force password change every X days"
  - Days: Input (default 90)
- Password History: Checkbox "Prevent reuse of last X passwords"
  - Count: Input (default 3)

**Session Security:**
- Session Lifetime: Input (minutes, default 120 - 2 hours idle timeout)
- Concurrent Sessions: Dropdown (Allow unlimited, Allow 1 per user, Allow 3 per user)
- Force Logout After Business Hours: Checkbox (auto-logout all users at 11 PM)

**IP Security:**
- IP Whitelisting: Checkbox "Restrict access to specific IPs"
  - If checked: Text area (one IP or range per line)
    - Example: 103.15.12.0/24 (office network)
  - Warning: "If you lock yourself out, contact server admin to disable via command line"
- Failed Login Protection:
  - Max Attempts: Input (default 5 attempts per IP in 15 minutes)
  - Lockout Duration: Input (minutes, default 30)
  - Notification: Checkbox "Email admin on repeated failed attempts"

**Two-Factor Authentication (2FA):**
- Enable 2FA: Checkbox (allows users to enable 2FA, doesn't force it)
- Force 2FA for Roles: Multi-select (Agency Owner, Finance Manager - force 2FA for sensitive roles)
- 2FA Method: TOTP (Google Authenticator, Authy)

**Data Encryption:**
- Encrypt Sensitive Fields: Checkbox ✓ (passwords, API keys, bank account numbers auto-encrypted)
- Encryption Key Rotation: "Last rotated 90 days ago" | "Rotate Now" button (advanced, requires maintenance mode)

**Audit Log Retention:**
- Keep Audit Logs for: Dropdown (30 days, 90 days, 1 year, 3 years, Forever)
- Export Logs Before Deletion: Checkbox ✓

**Save Settings**

---

### 8.5 Maintenance Mode

**Page:** Settings → System → Maintenance Mode

**Purpose:** Temporarily disable site access for maintenance, updates, or troubleshooting.

**Maintenance Mode Controls:**

**Status:** Currently: 🟢 Online / 🔴 In Maintenance

**Activate Maintenance Mode:**
- "Enable Maintenance Mode" button
- Modal: "Activate Maintenance Mode"
  - Reason: Text area (e.g., "System update in progress", "Database maintenance")
  - Estimated Duration: Input (e.g., "30 minutes")
  - Message to Users: Rich text editor (customize maintenance page message)
    - Default: "We're currently performing scheduled maintenance. We'll be back shortly. Thank you for your patience."
  - Allowed IPs (Admins can still access): Text area
    - Auto-populated with current IP
    - Add additional IPs (e.g., developer IPs)
  - Retry After: Input (seconds, HTTP Retry-After header, default 1800 = 30 min)
  - "Activate" button

**When Activated:**
- All non-whitelisted IPs see maintenance page (HTTP 503 status code)
- Maintenance page displays:
  - Agency logo
  - "We'll be back soon!"
  - Custom message
  - Estimated time: "We expect to be back online by 11:30 AM"
  - Contact: "For urgent matters, email admin@agency.com"
- Whitelisted IPs: Site works normally + yellow banner at top "⚠️ Site in Maintenance Mode (not visible to users)"

**Deactivate:**
- "Disable Maintenance Mode" button
- Confirmation: "Site will be accessible to all users. Continue?"
- Deactivated → Site back online

**Scheduled Maintenance:**
- "Schedule Maintenance" button
- Select Date & Time to auto-activate
- Select Date & Time to auto-deactivate
- Advance notification: Checkbox "Notify all users 24 hours before scheduled maintenance"

---

## 9. SYSTEM LOGS & DEBUGGING

### 9.1 Application Logs

**Page:** Settings → System → Application Logs

**Log Viewer:**

**Filters:**
- Date Range: Today, Yesterday, Last 7 days, Last 30 days, Custom
- Log Level: All, Emergency, Alert, Critical, Error, Warning, Notice, Info, Debug
- Module: All, Authentication, Database, Integrations, Email, SMS, Queue, etc.
- Search: Keyword search in log messages

**Log Table:**
| Timestamp | Level | Module | Message | Context | Actions |
|-----------|-------|--------|---------|---------|---------|
| 20 Jan, 10:45:23 | ERROR | Email | SMTP connection timeout | {"campaign_id": 25} | View |
| 20 Jan, 10:30:15 | WARNING | Database | Slow query detected: 1.2s | {"query": "SELECT..."} | View |
| 20 Jan, 10:15:08 | INFO | Authentication | User login successful | {"user_id": 12} | View |
| 20 Jan, 10:00:00 | INFO | Queue | Job processed: SendCampaignEmail | {"job_id": 5678} | View |

**Log Detail:**
- Full log entry with JSON-formatted context
- Stack trace (if error)
- Related logs (same request ID, same user session)

**Actions:**
- Download Logs (filtered view as text file)
- Clear Old Logs (delete logs older than X days)
- Email Logs (send filtered logs to admin)

**Log Rotation:**
- Automatic: Logs auto-archived daily
- Retention: Last 30 days kept in database, older archived to files
- Archive location: `/storage/logs/archive/2025/01/`

---

### 9.2 Debug Mode

**Settings → System → Debug Mode**

**⚠️ WARNING: Only enable in development/staging. NEVER in production with real user data.**

**Debug Mode Toggle:**
- Status: Currently Disabled (safe)
- "Enable Debug Mode" button
  - Confirmation: "This will expose sensitive error details. Only enable for troubleshooting. Continue?"
  - If enabled:
    - All errors show detailed stack traces on screen
    - Database queries logged with execution time
    - Var dumps and debug statements shown
    - Performance profiler enabled (shows memory usage, execution time per page)
  - Auto-disables after 1 hour (safety timeout) or manual disable

**When Enabled:**
- Yellow banner on all pages: "⚠️ DEBUG MODE ACTIVE - Disable before going live"
- Bottom debug bar (like Laravel Debugbar):
  - Request info (route, controller, action)
  - Database queries (count, total time, query list)
  - Memory usage
  - Execution time
  - Session data
  - Route parameters

---

## 10. PERFORMANCE OPTIMIZATION

### 10.1 Caching Strategy

**Page:** Settings → System → Cache Management

**Cache Types:**

**1. Application Cache:**
- **What's Cached:** Settings, dropdown data, permissions, roles
- **Driver:** File (default), Redis (recommended for high traffic)
- **TTL (Time To Live):** 24 hours (auto-refreshes)
- **Actions:**
  - Clear Application Cache: Button (forces reload from database)
  - Warm Cache: Button (pre-loads common data)

**2. View Cache:**
- **What's Cached:** Compiled Blade templates
- **Cleared On:** Code deployment, template changes
- **Actions:** Clear View Cache

**3. Route Cache:**
- **What's Cached:** Compiled route definitions (speeds up routing)
- **Cleared On:** Route changes
- **Actions:** Cache Routes, Clear Route Cache

**4. Config Cache:**
- **What's Cached:** Configuration files (faster config access)
- **Actions:** Cache Config, Clear Config Cache

**5. Query Result Cache:**
- **What's Cached:** Expensive database queries (reports, dashboards)
- **TTL:** 5 minutes (frequent data changes)
- **Selective:** Only specific queries marked as cacheable
- **Actions:** Clear Query Cache

**Cache Statistics:**
- Hit Rate: 87% (good)
- Total Size: 45 MB
- Items Cached: 12,345
- Evictions (Last 24h): 234 (items removed to make space)

**Clear All Caches:**
- "Clear All Caches" button (nuclear option, clears everything)
- Use after major updates, when strange behavior occurs

---

### 10.2 Database Optimization

**Page:** Settings → System → Database Optimization

**Optimization Actions:**

**1. Analyze Tables:**
- "Analyze All Tables" button
- Runs ANALYZE TABLE on all tables
- Updates table statistics for query optimizer
- Recommended: Monthly

**2. Optimize Tables:**
- "Optimize All Tables" button
- Runs OPTIMIZE TABLE (reclaims unused space, defrags)
- **Warning:** Locks tables during optimization (5-10 min downtime for large databases)
- Recommended: During off-hours, quarterly

**3. Rebuild Indexes:**
- "Rebuild Indexes" button
- Drops and recreates all indexes (fixes index corruption)
- **Warning:** Locks tables (10-20 min)
- Recommended: Only if database errors occur

**4. Update Statistics:**
- Auto-runs weekly
- Ensures query optimizer has latest data distribution info

**Database Health:**
- Table Fragmentation: 
  - students: 12% (acceptable, <20% is fine)
  - invoices: 5%
  - communications: 25% (⚠️ consider optimizing)
- Index Usage:
  - Unused indexes: 3 (can be dropped to save space, improve insert performance)
  - Missing indexes: 0 ✓

**Slow Query Log:**
- Enable Slow Query Logging: Checkbox
- Threshold: Input (log queries slower than X seconds, default 1s)
- View Slow Queries → Links to Performance Monitoring page

---

### 10.3 Asset Optimization

**Page:** Settings → System → Asset Optimization

**Frontend Performance:**

**1. CSS/JS Minification:**
- Status: Enabled ✓ (production mode)
- Minifies CSS and JavaScript (removes whitespace, comments)
- Reduces file size by ~30%

**2. Asset Versioning:**
- Status: Enabled ✓
- Appends version hash to assets (e.g., app.css?v=abc123)
- Forces browser cache refresh when files change

**3. Image Optimization:**
- Auto-optimize uploaded images: Checkbox ✓
- Compression Quality: Slider (50% - 100%, default 85%)
- Max Image Dimensions: 
  - Width: 2000px
  - Height: 2000px
  - (Larger images auto-resized on upload)
- Format: Auto-convert PNG to JPG (if no transparency, smaller size)

**4. Lazy Loading:**
- Enable lazy loading for images: Checkbox ✓ (images load as user scrolls, speeds up page load)

**5. CDN Configuration (Optional):**
- Use CDN for Assets: Checkbox
- CDN URL: Input (e.g., https://cdn.agency.com)
- Static assets served from CDN (faster, reduces server load)

## Student/Alumni Portal, Mobile Strategy & Localization

---

## 1. STUDENT/ALUMNI PORTAL ARCHITECTURE

### 1.1 Portal Philosophy & Design Principles

**Purpose:** Provide students and alumni with a secure, self-service interface to track their journey, communicate with their pod, and access resources.

**Core Principles:**
- **Transparency:** Students see exactly where they are in the process, what's needed next
- **Self-Service:** Students can complete many tasks without contacting staff (upload documents, view invoices, make payments)
- **Mobile-First:** Most students access from smartphones (Bangladeshi context - high mobile usage)
- **Simplicity:** Not overwhelming, progressively disclose advanced features
- **Trustworthy:** Professional design builds confidence in the agency

**Access Model:**
- **URL:** Separate subdomain or path
  - Option A: `portal.agency.com` (subdomain - recommended for branding)
  - Option B: `agency.com/student-portal` (path-based)
- **Authentication:** Separate from staff login (different guard in Laravel)
- **Responsive:** Works perfectly on mobile (320px width minimum), tablet, desktop

### 1.2 Portal User Authentication

**Student Account Creation:**

**Automatic (During Conversion):**
- When Visitor converts to Student, system auto-creates portal account
- Credentials:
  - Username: Email address or Student Code (student choice)
  - Password: Auto-generated secure password (emailed to student)
  - Activation token: UUID, expires in 7 days

**Activation Flow:**
1. Student receives email: "Welcome to Meridian! Activate Your Student Portal"
2. Email contains:
   - Student Code: STD-DKA-2025-0089
   - Temporary password: (shown once, or activation link)
   - Portal URL: https://portal.agency.com
   - Instructions: "Click below to activate your account"
3. Student clicks activation link
4. Lands on activation page (public, no login required, signed URL)
   - Pre-filled: Email (read-only)
   - Input: New Password (strength meter shown)
   - Input: Confirm Password
   - Checkbox: "I agree to Terms of Service and Privacy Policy" (required)
   - "Activate Account" button
5. On activation:
   - Password set (hashed, secured)
   - `portal_activated_at = now`
   - Auto-login, redirected to portal dashboard
   - Welcome modal: "Welcome {First Name}! Here's a quick tour..." (optional guided tour)

**Login Page:** `portal.agency.com/login`

**Design:** Clean, welcoming, branded

**Login Form:**
- Logo (agency logo, larger)
- Tagline: "Track Your Study Abroad Journey"
- **Login Credentials:**
  - Email or Student Code: Input (flexible)
  - Password: Password input
  - "Remember Me" checkbox
  - "Login" button (primary, prominent)
- **Links:**
  - "Forgot Password?" (triggers reset flow)
  - "Haven't activated yet?" (resend activation email)
  - "Need help? Contact us" (link to agency contact page)
- **Language Selector:** Flags (🇬🇧 English | 🇧🇩 বাংলা)

**Forgot Password Flow:**
1. Click "Forgot Password"
2. Modal or page: Enter email or student code
3. Submit → Email sent with reset link (expires 1 hour)
4. Student clicks link → Reset password page
5. Enter new password (twice)
6. Submit → Password reset, auto-login, redirected to dashboard

**Security:**
- Rate limiting: Max 5 login attempts per IP in 15 minutes
- Captcha after 3 failed attempts (prevent brute force)
- Email alert to student after password change (security notification)

---

## 2. STUDENT PORTAL - DETAILED UI/UX

### 2.1 Portal Dashboard (Student Home)

**URL:** `portal.agency.com/dashboard`

**Layout:** Single-column, card-based (mobile-friendly)

**Welcome Header:**
- Greeting: "Welcome back, Rahim!" (uses first name)
- Subtext: "You're on track for Fall 2025 intake to USA 🇺🇸"
- Profile photo (small, circular, top-right) with dropdown menu

**Dashboard Cards (Stacked Vertically on Mobile, 2-column on Desktop):**

---

**Card 1: Journey Progress (Most Prominent)**

**Visual:** Stepper/Progress indicator

```
✓ Enrolled → ✓ Documents Collected → 🔵 University Application (Current) → ○ Visa Application → ○ Departure
```

**Current Stage:** University Application (highlighted, blue)

**Progress Bar:** 45% Complete

**What's Next:**
- "Your counselor is preparing your application to University of Toronto"
- "Expected submission: 25 Jan 2025"

**Action Button:** "View Full Timeline" (links to Timeline page)

---

**Card 2: Action Items (Urgent Tasks)**

**Header:** "Action Required" (red badge if urgent items exist)

**List:**
1. ⚠️ **Upload Missing Document:** Bank Statement (6 months)
   - Due: 22 Jan 2025 (2 days remaining - orange text)
   - "Upload Now" button
2. ⚠️ **Payment Due:** Installment 2 - ৳ 50,000
   - Due: 25 Jan 2025 (5 days remaining)
   - "Pay Now" button
3. ℹ️ **Review SOP Draft:** Your counselor shared a draft for review
   - "View Document" button

**If No Action Items:**
- ✓ "All caught up! No pending actions." (green checkmark)

---

**Card 3: Your Counseling Team (Stewardship Pod)**

**Header:** "Your Success Team"

**Pod Members (Horizontal Scrollable on Mobile):**

**Primary Counselor:**
- Large circular photo
- Name: Sadia Islam
- Role: "Your Primary Counselor"
- Badge: "Primary" (gold star icon)
- Icons: 
  - 📧 Email button (opens email client: sadia@agency.com)
  - 📞 Call button (tel: link for mobile, or shows number)
  - 💬 WhatsApp button (opens WhatsApp chat)

**Application Manager:**
- Medium photo
- Name: Fahim Ahmed
- Role: "Application Specialist"
- Icons: Email, Phone

**Finance Contact:**
- Medium photo
- Name: Tasnia Sultana
- Role: "Finance Team"
- Icons: Email, Phone

**Description:**
- "Your dedicated team is here to guide you every step of the way."

---

**Card 4: Financial Summary**

**Header:** "Your Finances"

**Summary:**
- Total Service Fee: ৳ 1,50,000
- Paid: ৳ 50,000 (green)
- Outstanding: ৳ 1,00,000 (orange or red if overdue)

**Progress Bar:** 33% paid (visual bar)

**Next Payment:**
- "Installment 2: ৳ 50,000 due on 25 Jan"
- "Pay Now" button (prominent)

**Link:** "View All Invoices & Payments"

---

**Card 5: Recent Activity (Timeline Preview)**

**Header:** "Recent Updates"

**Last 3-5 Activities:**
1. **20 Jan, 10:30 AM:** Sadia Islam approved your Passport document ✓
2. **19 Jan, 3:45 PM:** Payment received: ৳ 50,000 💰
3. **18 Jan, 2:00 PM:** New document request: Bank Statement (6 months) 📄
4. **17 Jan, 11:00 AM:** Your pod posted an update: "Working on your SOP draft" 💬

**Link:** "View Full Timeline"

---

**Card 6: Quick Actions (Shortcut Buttons)**

**Grid of Icon Buttons (4 columns on desktop, 2 on mobile):**
- 📄 Upload Document
- 💰 Make Payment
- 💬 Message Team
- 📊 View Application Status
- 📚 Resource Library
- 👤 Update Profile
- 🔔 Notifications (badge if unread)
- ❓ Help & Support

---

**Card 7: Announcements & News**

**Header:** "Important Updates"

**Announcements (from staff):**
1. 📢 **New Visa Rule for USA Students:** Important changes effective Feb 2025. [Read More]
2. 🎉 **Pre-Departure Session:** Scheduled for 15 Feb. Register now! [Register]
3. ℹ️ **Office Closure:** Office will be closed on 21 Feb (Martyrs' Day).

---

### 2.2 Portal Navigation (Top Menu)

**Mobile:** Hamburger menu (☰) → Slide-out drawer
**Desktop:** Horizontal navigation bar

**Menu Items:**
1. 🏠 **Dashboard** (home)
2. 📊 **My Journey** (timeline, stages, application status)
3. 📄 **Documents** (upload, view, track approval status)
4. 💰 **Payments** (invoices, payment history, make payment)
5. 🎓 **Application** (university applications, status, documents)
6. 💬 **Messages** (communicate with pod, view conversations)
7. 📚 **Resources** (guides, templates, FAQs, videos)
8. 👤 **Profile** (personal info, settings, password change)
9. 🔔 **Notifications** (badge with unread count)

**Top-Right:**
- Language selector: 🇬🇧 EN | 🇧🇩 বাং
- Profile photo (small) with dropdown:
  - View Profile
  - Account Settings
  - Help & Support
  - Logout

---

### 2.3 My Journey (Timeline & Progress Tracking)

**URL:** `portal.agency.com/journey`

**Page Layout:**

**Header:**
- Page Title: "My Study Abroad Journey"
- Subtext: "Track every step from enrollment to departure"

**Visual Timeline (Vertical on Mobile, Horizontal on Desktop):**

**Stage Indicators:**
```
1. ✓ Enrolled (Completed)
   └─ 15 Jan 2025
   
2. ✓ Document Collection (Completed)
   └─ 22 Jan 2025
   
3. 🔵 University Application (In Progress)
   └─ Started: 23 Jan 2025
   └─ Expected Completion: 15 Feb 2025
   
4. ○ Visa Application (Upcoming)
   └─ Expected Start: 20 Feb 2025
   
5. ○ Pre-Departure (Upcoming)
   
6. ○ Travel & Arrival (Upcoming)
```

**Stage Details (Expandable Sections):**

**Click "University Application" stage:**

**Expanded View:**
- **Status:** In Progress
- **Started:** 23 Jan 2025
- **Progress:** 60% (visual progress bar)
- **What's Happening:**
  - ✓ Universities shortlisted (3 universities)
  - ✓ SOP drafted and approved by you
  - 🔵 Application forms being filled (in progress)
  - ○ LORs being requested from professors (pending)
  - ○ Application submission (pending)
- **Documents Submitted for This Stage:**
  - ✓ Passport
  - ✓ Academic Transcripts
  - ✓ English Test Scorecard (IELTS 7.0)
  - ⚠️ Bank Statement (pending - requested)
- **Your Application Manager:** Fahim Ahmed
  - "Fahim is working on your applications. Expected submission in 3 weeks."
  - "Message Fahim" button
- **Action Required:**
  - "Upload Bank Statement by 25 Jan" (with upload button)

**Timeline Feed (Below Stages):**

**Chronological, Scrollable List (All Activities):**

**Filters (Top):**
- All | Documents | Payments | Communications | Updates

**Timeline Items:**

**Item 1 (Most Recent):**
```
[Document Icon]
20 Jan 2025, 10:30 AM

Document Approved ✓
Sadia Islam approved your Passport (Bio Page)

[View Document]
```

**Item 2:**
```
[Payment Icon]
19 Jan 2025, 3:45 PM

Payment Received 💰
Your payment of ৳ 50,000 has been received.

Receipt: RCP-DKA-2025-00456
[Download Receipt]
```

**Item 3:**
```
[Message Icon]
18 Jan 2025, 2:15 PM

Update from Your Team 💬
Sadia Islam: "Hi Rahim, we're working on your SOP. We'll share a draft with you by tomorrow for your review. Keep your documents ready!"

[Reply]
```

**Item 4:**
```
[Document Icon]
18 Jan 2025, 11:00 AM

Document Requested 📄
Your team requested: Bank Statement (Last 6 months)
Due: 25 Jan 2025

[Upload Now]
```

**Load More:** Button at bottom (pagination)

---

### 2.4 Documents Section

**URL:** `portal.agency.com/documents`

**Page Layout:**

**Header:**
- Page Title: "My Documents"
- "Upload Document" button (primary, top-right)

**Document Summary Cards (Top):**
- **Total Uploaded:** 12 documents
- **Approved:** 8 ✓ (green)
- **Pending Review:** 3 ⏳ (orange)
- **Rejected:** 1 ✗ (red, needs re-upload)

**Document Categories (Tabs or Accordion):**

**Tab 1: Required Documents (Default)**

**Checklist View:**

| Document Name | Status | Uploaded On | Actions |
|--------------|--------|-------------|---------|
| Passport (Bio Page) | ✓ Approved | 18 Jan 2025 | [View] [Download] |
| Academic Transcripts (Bachelor's) | ✓ Approved | 18 Jan 2025 | [View] [Download] |
| IELTS Scorecard | ✓ Approved | 19 Jan 2025 | [View] [Download] |
| Bank Statement (6 months) | ⏳ Pending Review | 20 Jan 2025 | [View] [Download] |
| Passport Size Photos | ⏳ Pending Review | 20 Jan 2025 | [View] [Download] |
| Statement of Purpose (SOP) | ✓ Approved | 17 Jan 2025 | [View] [Download] |
| Letter of Recommendation 1 | ⏳ Pending Review | 19 Jan 2025 | [View] [Download] |
| Financial Sponsorship Letter | ✗ Rejected | 16 Jan 2025 | [View Feedback] [Re-upload] |
| Police Clearance Certificate | 🔴 Not Uploaded | - | [Upload Now] |
| Medical Certificate | 🔴 Not Uploaded | - | [Upload Now] |

**Status Icons & Colors:**
- ✓ Green: Approved (ready to use)
- ⏳ Orange: Pending Review (waiting for staff approval)
- ✗ Red: Rejected (needs correction and re-upload)
- 🔴 Red: Not Uploaded (urgent if due date near)

**For Rejected Document:**

**Click "View Feedback":**

**Modal: Rejection Details**
- **Document:** Financial Sponsorship Letter
- **Uploaded:** 16 Jan 2025
- **Reviewed by:** Sadia Islam on 17 Jan 2025
- **Status:** Rejected ✗
- **Reason:** Document quality is poor (blurry, unreadable signature)
- **Feedback:** "Please re-scan the document in higher resolution. Ensure the signature is clearly visible. Also, the date should be within the last 3 months."
- **Actions:**
  - "Re-upload Document" button
  - "Contact Counselor" (if student has questions)

**Tab 2: All Documents**
- Shows all documents uploaded, including extras not on checklist
- Sortable by date, status, category

**Tab 3: Application Documents**
- Documents specific to university applications
- Grouped by university (if applying to multiple)

**Tab 4: Visa Documents**
- Documents for visa application
- Appears only when student reaches visa stage

---

**Upload Document Interface:**

**Click "Upload Document" button:**

**Modal: Upload Document**

**Step 1: Select Document Type**
- Dropdown: Document Category
  - Personal Documents (Passport, NID, Photos)
  - Academic Documents (Transcripts, Degrees, Certificates)
  - Financial Documents (Bank Statements, Sponsorship Letters)
  - Application Documents (SOP, LOR, Resume)
  - Visa Documents (Medical, Police Clearance, etc.)
- Dropdown: Specific Document Type (filtered based on category)
  - If "Personal Documents" selected → Shows: Passport Bio Page, Full Passport, NID, Photos
- **Or:** "This is a new document not in the list" (free text input for document name)

**Step 2: Upload File**
- **Drag-and-drop zone:** "Drag your file here or click to browse"
- **File requirements displayed:**
  - Accepted formats: PDF, JPG, JPEG, PNG
  - Max file size: 10 MB
  - Recommended: Scan at 300 DPI for clarity
- **Preview:** After selecting file, shows thumbnail/preview
- **Multiple files:** Can upload front and back (e.g., passport pages 1-32)

**Step 3: Add Details (Optional)**
- Description/Notes: Text area (e.g., "This is the updated bank statement as requested")
- Version: "This is a new version of..." (if replacing rejected document)

**Step 4: Upload**
- "Upload Document" button
- Progress bar (for large files)
- On success:
  - "Document uploaded successfully! ✓"
  - "Team will review it shortly. Team will be notified once approved."
  - Auto-close modal, document appears in list with "Pending Review" status

**Notifications:**
- When document approved: Email + In-app notification "Your {Document Name} has been approved ✓"
- When document rejected: Email + In-app notification "Your {Document Name} needs revision. View feedback"

---

### 2.5 Payments Section

**URL:** `portal.agency.com/payments`

**Page Layout:**

**Header:**
- Page Title: "Payments & Invoices"

**Financial Summary (Top Cards):**

**Card 1: Total Service Fee**
- Amount: ৳ 1,50,000
- Visual breakdown (horizontal bar):
  - Paid: ৳ 50,000 (33%, green)
  - Outstanding: ৳ 1,00,000 (67%, orange)
- Text: "You've paid ৳ 50,000 (33%)"

**Card 2: Next Payment Due**
- Installment 2: ৳ 50,000
- Due Date: 25 Jan 2025 (5 days remaining - countdown)
- "Pay Now" button (prominent, green)

**Card 3: Payment History**
- Total Payments Made: 1
- Last Payment: ৳ 50,000 on 19 Jan 2025
- "View All" link

---

**Section 1: Invoices**

**Invoice List (Table):**

| Invoice # | Date Issued | Description | Amount | Paid | Due | Status | Actions |
|-----------|-------------|-------------|--------|------|-----|--------|---------|
| INV-DKA-2025-00234 | 15 Jan 2025 | Onboarding Fee + Services | ৳ 1,50,000 | ৳ 50,000 | ৳ 1,00,000 | Partially Paid | [View] [Pay Now] |

**Click "View" on Invoice:**

**Invoice Detail Page (or Modal):**
- Full invoice rendered (same as staff sees, but read-only)
- Shows: Line items, taxes, totals
- Payment history on this invoice:
  - 19 Jan 2025: ৳ 50,000 paid via bKash (Receipt: RCP-00456)
- Outstanding: ৳ 1,00,000
- "Pay Now" button
- "Download Invoice PDF" button
- "Email Invoice to Me" button

---

**Section 2: Payment History**

**Payment List (Table):**

| Receipt # | Date | Amount | Method | Invoice | Actions |
|-----------|------|--------|--------|---------|---------|
| RCP-DKA-2025-00456 | 19 Jan 2025 | ৳ 50,000 | bKash | INV-DKA-2025-00234 | [View Receipt] [Download PDF] |

**Click "View Receipt":**

**Receipt Display:**
- Professional receipt format
- Shows: Payment date, amount, method, invoice reference
- Agency contact info, student info
- "Download PDF" and "Email to Me" options

---

**Section 3: Make a Payment**

**Click "Pay Now" on invoice or next payment card:**

**Payment Page:** `portal.agency.com/invoices/{id}/pay`

**Payment Summary:**
- Invoice: INV-DKA-2025-00234
- Total Amount Due: ৳ 1,00,000
- You're paying: ৳ 50,000 (editable, can pay partial or full)
  - Input field (allows student to pay any amount ≤ due amount)
  - Or: Quick buttons "Pay Full Amount" "Pay Half" "Pay Minimum (if applicable)"

**Select Payment Method (Radio Buttons with Icons):**

**Option 1: bKash**
- Icon: bKash logo
- "Pay with bKash" (most popular in Bangladesh)
- Fee: ৳ 20 (or "No fee" if agency absorbs)
- Total: ৳ 50,020

**Option 2: Credit/Debit Card**
- Icon: Visa, MasterCard logos
- "Pay with Card (via SSLCommerz)"
- Fee: 2% (৳ 1,000)
- Total: ৳ 51,000

**Option 3: Bank Transfer**
- Icon: Bank icon
- "Manual Bank Transfer"
- Instructions: "Transfer to our bank account and upload proof"
- No online fee
- Action: "View Bank Details" (shows account info) + "Upload Payment Proof"

**Option 4: Pay at Office**
- Icon: Office building
- "Pay in Person"
- "Visit our office to pay via cash or card"
- Office address and hours displayed

**Selected: bKash (Example Flow):**

**Proceed to Pay:**
- "Complete Payment" button

**On Click:**
1. System creates pending payment record
2. Initiates bKash Payment Gateway API call
3. Redirects to bKash checkout page (or embedded iframe)
4. Student enters bKash PIN, confirms
5. bKash processes payment
6. Redirects back to portal with payment status

**Success Page:**
- ✓ "Payment Successful! 🎉"
- Receipt Number: RCP-DKA-2025-00457
- Amount Paid: ৳ 50,000
- Payment Method: bKash
- Transaction ID: BKJ123XYZ789
- "Download Receipt" button
- "View Invoice" button
- "Back to Dashboard" button
- Auto-redirect to dashboard after 5 seconds

**Failure Page:**
- ✗ "Payment Failed"
- Reason: {Gateway error message or "Transaction declined"}
- "Try Again" button
- "Contact Support" button (email, phone displayed)

**Payment Confirmation Email:**
- Sent immediately after successful payment
- Subject: "Payment Received - Receipt RCP-DKA-2025-00457"
- Body: Thank you message, payment details, receipt PDF attached

---

### 2.6 Application Status (University Applications)

**URL:** `portal.agency.com/applications`

**Page Layout:**

**Header:**
- Page Title: "My University Applications"
- Subtext: "Track your applications and offers"

**Application Cards (One per University):**

**Application Card 1:**

```
┌─────────────────────────────────────────────────────┐
│ [University Logo]  University of Toronto           │
│ 🇨🇦 Toronto, Canada                                 │
│                                                     │
│ Course: Master of Computer Science                 │
│ Intake: Fall 2025                                  │
│ Application ID: APP-STD-DKA-2025-0089-01           │
│                                                     │
│ Status: 🟢 Offer Received (Conditional)            │
│                                                     │
│ Progress:                                           │
│ ✓ Application Submitted (20 Jan 2025)              │
│ ✓ Acknowledged by University (22 Jan 2025)         │
│ ✓ Under Review (25 Jan 2025)                       │
│ ✓ Offer Received (5 Feb 2025)                      │
│ 🔵 Conditions to Meet (Current)                    │
│                                                     │
│ Conditions:                                         │
│ 1. Submit final IELTS 6.5 overall by 1 Mar 2025   │
│ 2. Submit final transcripts by 15 Mar 2025        │
│                                                     │
│ Offer Expiry: 15 Mar 2025 (38 days remaining)     │
│                                                     │
│ [View Offer Letter] [Accept Offer] [Decline]      │
└─────────────────────────────────────────────────────┘
```

**Status Badges:**
- 🟡 Draft (not yet submitted)
- 🔵 Submitted (waiting for university)
- 🟠 Under Review (university reviewing)
- 🟢 Offer Received (success!)
- 🔴 Rejected (unsuccessful)
- ⚫ Withdrawn (student withdrew)

**Application Detail (Click card or "View Details"):**

**Application Detail Page:**

**University Information:**
- Logo, name, location
- Course details
- Tuition fee: CAD $45,000/year
- Scholarship: Merit Scholarship CAD $10,000 (if applicable)

**Application Timeline:**
- Visual timeline of application progress
- Each milestone with date and status

**Documents Submitted:**
- List of documents submitted for this application
- View/download each

**Communications:**
- Emails exchanged with university (logged by staff)
- Updates from application manager

**Offer Details (if offer received):**
- Offer Type: Conditional / Unconditional
- Conditions (if conditional)
- Acceptance deadline
- Next steps
- **Actions:**
  - Accept Offer (button) → Confirmation modal → Notifies staff
  - Decline Offer (button) → Reason modal → Notifies staff
  - Download Offer Letter (PDF)

**If Rejected:**
- Rejection reason (if known)
- "Don't worry, we're working on your other applications" (encouraging message)
- Link to counselor chat

---

### 2.7 Messages (Communication with Pod)

**URL:** `portal.agency.com/messages`

**Page Layout:**

**Layout:** Chat-style interface (similar to WhatsApp/Messenger)

**Left Sidebar (Conversations - Desktop) or Top (Mobile):**
- **Conversation 1:** "My Success Team" (group chat with entire pod)
  - Avatars of pod members (stacked)
  - Last message preview: "Sadia: Your SOP draft is ready..."
  - Timestamp: 2 hours ago
  - Unread badge: 1 (if unread messages)
- **Conversation 2:** "Sadia Islam" (1-on-1 with primary counselor)
  - Avatar
  - Last message: "Hi Rahim, how are you?"
  - Timestamp: Yesterday

**Main Chat Area (Right - Desktop, Full Screen - Mobile):**

**Active Conversation: "My Success Team"**

**Header:**
- Group name: "My Success Team"
- Members: Sadia Islam, Fahim Ahmed, Tasnia Sultana
- "View Members" link (shows full pod details)

**Chat Messages (Scrollable):**

```
[System Message - Gray, Centered]
20 Jan 2025
You joined this conversation

[Staff Message - Left-aligned, White bubble]
Sadia Islam                              10:30 AM
Hi Rahim! I've reviewed your documents. 
Everything looks good! 👍

[Student Message - Right-aligned, Blue bubble]
You                                      10:35 AM
Thank you! When will we submit the 
application?

[Staff Message]
Sadia Islam                              10:40 AM
We're finalizing your SOP. We'll submit 
by 25th Jan. We'll share the SOP draft 
with you today for your approval.

[File Attachment]
Sadia Islam                              3:45 PM
📄 SOP_Draft_Rahim_Ahmed.pdf (125 KB)
Please review and let me know if any 
changes needed.
[Download]

[Student Message]
You                                      4:15 PM
I've reviewed it. Looks perfect! 
No changes needed. 😊

[Staff Message]
Fahim Ahmed                              Next Day, 9:00 AM
Great! I'm proceeding with the application 
submission to University of Toronto.
```

**Message Input (Bottom):**
- Text area: "Type your message..."
- Emoji picker button
- Attach file button (paperclip icon)
- Send button (or Enter to send)

**Features:**
- Real-time (WebSocket or polling) - messages appear instantly
- Read receipts: "Seen by Sadia, Fahim" (subtle, below message)
- Typing indicator: "Sadia is typing..." (live)
- File sharing (documents, images up to 10 MB)
- Emoji support 😊🎉✈️

**Notifications:**
- New message: Browser notification (if enabled) + in-app badge
- Email notification (if student offline for >1 hour and has unread messages)

**Mobile Optimization:**
- Tapping conversation opens full-screen chat
- Back button returns to conversation list
- Optimized for one-thumb use

---

### 2.8 Resources & Help Center

**URL:** `portal.agency.com/resources`

**Page Layout:**

**Header:**
- Page Title: "Resources & Guides"
- Subtext: "Everything you need for a successful journey"

**Search Bar:**
- "Search for guides, FAQs, videos..."
- Auto-complete suggestions

**Resource Categories (Cards or Tabs):**

**Category 1: Country-Specific Guides**
- 🇺🇸 USA Study Guide (PDF, 25 pages)
  - Visa requirements, cost of living, popular universities, student life
- 🇬🇧 UK Study Guide
- 🇨🇦 Canada Study Guide
- 🇦🇺 Australia Study Guide

**Category 2: Document Templates**
- SOP Template (Word doc)
- Resume Template (Word doc)
- Sponsorship Letter Sample (PDF)
- LOR Request Email Template

**Category 3: Video Tutorials**
- "How to Fill Out DS-160 (USA Visa Application)" (YouTube embed or hosted video)
- "Preparing for Your Visa Interview - Tips & Tricks"
- "Packing Checklist for Study Abroad"
- "Student Testimonial: Rahim's Journey to Canada"

**Category 4: FAQs**
- Accordion-style expandable questions:
  - Q: How long does the visa process take?
    - A: Typically 4-8 weeks after application submission...
  - Q: Can I work while studying?
    - A: Yes, most countries allow 20 hours/week...
  - Q: What if my visa is rejected?
    - A: Don't worry! We'll analyze the rejection reason and reapply...

**Category 5: Important Links**
- University Portal Login (links to applied universities)
- Visa Application Status Tracker (government websites)
- Embassy Contact Information
- Scholarship Databases

**Category 6: Forms & Checklists**
- Pre-Departure Checklist (PDF, printable)
- Document Checklist (interactive, can tick off items)
- Post-Arrival Checklist

**Download All:**
- "Download Complete Resource Pack" (ZIP file with all PDFs, templates)

---

### 2.9 Profile & Settings

**URL:** `portal.agency.com/profile`

**Page Layout:**

**Tabs:**

**Tab 1: Personal Information**

**Profile Photo:**
- Large circular photo
- "Change Photo" button (upload new photo)

**Editable Fields:**
- First Name, Last Name (read-only - must contact agency to change)
- Email (editable, requires verification if changed)
- Phone, WhatsApp Number (editable)
- Current Address, Permanent Address
- Emergency Contact Name, Phone, Relationship

**"Save Changes" button**

**Tab 2: Academic Background**

**Read-Only (Display Only):**
- Highest Education: Bachelor's in Computer Science
- Institution: Dhaka University
- Graduation Year: 2023
- GPA: 3.5/4.0
- English Test: IELTS 7.0 (taken 15 Dec 2024)

**Note:** "To update academic information, please contact your counselor"

**Tab 3: Travel Information**

**Passport Details:**
- Passport Number: (editable)
- Issue Date, Expiry Date
- Issuing Country: Bangladesh

**Visa Information (Auto-populated from Application):**
- Destination Country: Canada
- Visa Type: Student Visa (Study Permit)
- Visa Status: In Progress
- Application Date, Expected Decision Date

**Tab 4: Account Settings**

**Security:**
- Change Password:
  - Current Password: Input
  - New Password: Input (strength meter)
  - Confirm Password: Input
  - "Update Password" button
- Email Notifications:
  - Checkboxes:
    - ✓ Document approval/rejection
    - ✓ Payment reminders
    - ✓ Application updates
    - ✓ New messages from team
    - ✓ General announcements
  - Email Frequency: Immediate / Daily Digest / Weekly Digest

**Preferences:**
- Language: Dropdown (English, বাংলা)
- Timezone: Asia/Dhaka (auto-detected)
- Date Format: DD/MM/YYYY

**Privacy:**
- "Download My Data" button (GDPR-style data export)
- "Delete My Account" link (opens confirmation, requires reason, notifies agency)

**Tab 5: Family/Sponsor Contacts**

**Listed Contacts:**
1. Father - Kamal Ahmed (Primary Contact)
   - Phone: +880 1712-345678
   - Email: kamal@email.com
2. Mother - Sultana Begum (Emergency Contact)
   - Phone: +880 1898-765432

**Note:** "To update family contact information, please contact your counselor"

---

### 2.10 Notifications Center

**URL:** `portal.agency.com/notifications`

**Page Layout:**

**Header:**
- Page Title: "Notifications"
- "Mark All as Read" button

**Notification List (Chronological):**

**Unread (Bold, Blue Background):**
```
🔔 Document Approved
Your Passport (Bio Page) has been approved by Sadia Islam
2 hours ago
[View Document]
```

**Read (Normal):**
```
💰 Payment Received
Your payment of ৳ 50,000 has been received. Thank you!
Yesterday, 3:45 PM
[View Receipt]
```

```
📄 Document Requested
Your team requested: Bank Statement (6 months)
2 days ago
[Upload Now]
```

```
💬 New Message
Sadia Islam sent you a message
3 days ago
[View Message]
```

**Load More** (pagination)

**Notification Settings:**
- Link: "Manage notification preferences" (goes to Profile → Account Settings → Notifications)

---

## 3. ALUMNI-SPECIFIC FEATURES

**When Student Status Changes to "Alumni":**

**Portal Changes:**
- Navigation adds: "Alumni Network" menu item
- Dashboard changes: Journey progress shows "✓ Completed"
- New widgets appear

### 3.1 Alumni Dashboard Additions

**New Card: Alumni Community**
- "Welcome to the Meridian Alumni Network! 🎓"
- "Connect with {X} alumni worldwide"
- "Join the conversation" button (links to Alumni Network)

**New Card: Refer & Earn**
- "Know someone who wants to study abroad?"
- "Your unique referral link: portal.agency.com/apply?ref=RAHIM2025"
- "Copy Link" button
- "Referrals Made: 2 | Conversions: 1 | Rewards Earned: ৳ 5,000"

**New Card: Share Your Story**
- "Help future students with your success story"
- "Submit Testimonial" button

### 3.2 Alumni Network (Community Forum)

**URL:** `portal.agency.com/alumni/network`

**Layout:** Forum-style

**Categories:**
- 🇺🇸 USA Alumni
- 🇬🇧 UK Alumni
- 🇨🇦 Canada Alumni
- 🇦🇺 Australia Alumni
- 💼 Career & Jobs
- 🏠 Accommodation Tips
- 🍔 Life & Culture

**Thread Example (USA Alumni):**
- Thread: "Best bank for students in New York?"
  - Posted by: Rahim Ahmed (Class of 2025)
  - Replies: 12
  - Last activity: 2 hours ago

**Click Thread:**
- First post + all replies (threaded discussion)
- "Reply" button (alumni can post)
- Moderated by agency staff (can delete inappropriate posts)

**Create New Thread:**
- "New Discussion" button
- Title, Category, Body (rich text)
- Post (requires approval if first post, then auto-approved)

### 3.3 Referral System (Alumni)

**URL:** `portal.agency.com/alumni/referrals`

**Referral Dashboard:**

**Your Referral Link:**
- Unique URL: `https://agency.com/apply?ref=RAHIM2025`
- QR Code (for sharing on social media)
- "Copy Link" button
- "Share on Facebook" button
- "Share on WhatsApp" button

**Referral Stats:**
- Total Referrals: 3 (people who clicked your link)
- Leads Created: 2 (people who submitted form)
- Students Enrolled: 1 (successful conversions)
- Rewards Earned: ৳ 5,000
- Pending Rewards: ৳ 5,000 (for leads in process)

**Referral List:**
| Name | Status | Referred On | Reward Status |
|------|--------|-------------|---------------|
| Karim Rahman | Enrolled (Student) | 10 Jan 2025 | ✓ Paid (৳ 5,000) |
| Sadia Khan | Lead (Qualified) | 15 Jan 2025 | Pending Enrollment |
| Fahim Ahmed | Lead (New) | 18 Jan 2025 | Pending Qualification |

**Reward Program Details:**
- "How It Works" section (explains reward structure)
- "Terms & Conditions" link

### 3.4 Testimonial Submission

**URL:** `portal.agency.com/alumni/submit-testimonial`

**Form:**
- Your Name: Pre-filled (Rahim Ahmed)
- University: Pre-filled (University of Toronto)
- Course: Pre-filled (Master of Computer Science)
- Graduation Year: Dropdown (2025, 2026, 2027...)
- Your Current Status: Dropdown (Studying, Graduated, Employed, Further Studies)
- Your Experience: Rich text editor (500-2000 characters)
  - Prompt: "Share your journey with Meridian. How did we help you achieve your dreams?"
- Rating: 5 stars (required)
- Upload Photo: (optional - recent photo for website)
- Consent: Checkbox "I authorize Meridian to use my testimonial and photo on their website and marketing materials"
- "Submit Testimonial" button

**On Submit:**
- "Thank you for sharing your story! 🎉"
- "Your testimonial is under review. We'll notify you once it's published."
- Email to marketing team for review

**My Testimonials:**
- Link to view submitted testimonials and their approval status

---

## 4. MOBILE RESPONSIVENESS STRATEGY

### 4.1 Mobile-First Design Principles

**Target Devices:**
- **Primary:** Smartphones (320px - 414px width)
  - Most Bangladeshi students use Android mid-range devices
- **Secondary:** Tablets (768px - 1024px)
- **Desktop:** 1280px and above

**Design Approach:**
- Design for mobile first, progressively enhance for larger screens
- Touch-friendly targets (min 44px × 44px for buttons)
- Readable text without zoom (min 16px font size)
- Minimal horizontal scrolling
- Fast load times (optimize images, lazy load)

### 4.2 Responsive Breakpoints (Tailwind CSS)

**Breakpoints:**
- `sm`: 640px (large phones, landscape)
- `md`: 768px (tablets, portrait)
- `lg`: 1024px (tablets landscape, small laptops)
- `xl`: 1280px (desktops)
- `2xl`: 1536px (large desktops)

**Layout Transformations:**

**Dashboard:**
- Mobile: Single column, stacked cards, full-width
- Tablet: 2-column grid for smaller cards
- Desktop: 3-column grid + sidebar

**Navigation:**
- Mobile: Hamburger menu (drawer/slide-out)
- Tablet: Horizontal tabs (collapsible)
- Desktop: Full horizontal navigation + persistent sidebar

**Tables:**
- Mobile: Convert to card-based view (each row becomes a card)
  - Example: Invoice table on mobile shows invoice cards with key info
- Tablet/Desktop: Traditional table

**Forms:**
- Mobile: Single column, full-width inputs
- Desktop: 2-column where appropriate (First Name | Last Name side-by-side)

### 4.3 Mobile-Specific Optimizations

**Performance:**
- Lazy load images (only load when scrolling into view)
- Compress images (WebP format, 80% quality)
- Minimize JavaScript (Livewire reduces JS payload)
- Service Worker for offline functionality (optional PWA features)
  - Cache static assets
  - Offline fallback page

**Touch Interactions:**
- Swipe gestures:
  - Swipe right on conversation in Messages → Delete
  - Swipe down on timeline → Refresh
- Pull-to-refresh on dashboard (native-like experience)
- Long-press on document → Context menu (Download, Share, Delete)

**Mobile-Specific UI:**
- Floating Action Button (FAB): On pages where primary action is common
  - Documents page: FAB with "+" icon → Upload Document
  - Messages: FAB → New Message
- Bottom navigation (alternative to hamburger):
  - Dashboard | Journey | Documents | Messages | More
  - Always visible, thumb-friendly
- Sticky headers: Page titles stick to top when scrolling

**Native Features:**
- `tel:` links for phone numbers (tap to call)
- `mailto:` links for emails
- `whatsapp:` links for WhatsApp
- Camera access for document upload (capture photo directly vs. file picker)

### 4.4 Progressive Web App (PWA) Features

**Optional Enhancement (Post-MVP):**

**Installability:**
- "Add to Home Screen" prompt (after 3+ visits)
- Standalone app experience (no browser chrome when launched from home screen)
- Custom splash screen (agency logo, brand colors)

**Offline Support:**
- Service worker caches key pages
- Offline dashboard shows: "You're offline. Some features unavailable."
- Queue uploads: Document uploads queue when offline, auto-sync when back online

**Push Notifications:**
- Browser push notifications (with permission)
- "New message from Sadia" notification even when app closed
- Requires HTTPS and user opt-in

**App-Like Gestures:**
- Smooth page transitions (CSS transforms)
- Haptic feedback on button clicks (mobile vibration API)

---

## 5. LOCALIZATION & BANGLA LANGUAGE SUPPORT

### 5.1 Internationalization Architecture

**Laravel Localization:**
- Language files: `resources/lang/en/` and `resources/lang/bn/`
- Each module has its own translation file:
  - `auth.php` (login, passwords)
  - `dashboard.php` (dashboard strings)
  - `students.php` (student module strings)
  - `validation.php` (form validation messages)
  - etc.

**Translation Function Usage:**
- In Blade: `{{ __('dashboard.welcome', ['name' => $user->first_name]) }}`
  - English: "Welcome back, Rahim!"
  - Bangla: "স্বাগতম, রহিম!"
- Pluralization support: `trans_choice('students.count', $count)`
  - English: "1 student" or "5 students"
  - Bangla: "১ জন শিক্ষার্থী" or "৫ জন শিক্ষার্থী"

**Locale Detection:**
- Default: English
- User preference: Stored in user profile or session
- Language switcher: Available on all pages (top-right)

### 5.2 Bangla Language Implementation

**Translation Coverage:**
- **100% Coverage for Student Portal:** All UI elements, buttons, labels, messages
- **100% Coverage for Staff Dashboard:** All modules, settings, reports
- **Partial for System Messages:** Error messages, validation messages fully translated

**Translation Files Structure:**

**Example: `resources/lang/bn/dashboard.php`**
```php
return [
    'welcome' => 'স্বাগতম, :name!',
    'your_journey' => 'আপনার যাত্রা',
    'action_required' => 'প্রয়োজনীয় পদক্ষেপ',
    'upload_document' => 'ডকুমেন্ট আপলোড করুন',
    'make_payment' => 'পেমেন্ট করুন',
    'view_timeline' => 'সম্পূর্ণ টাইমলাইন দেখুন',
    // ... hundreds more
];
```

**Professional Translation:**
- Not Google Translate - hire native Bengali translator
- Use formal/respectful language (আপনি not তুমি)
- Localize date formats: "২০ জানুয়ারি ২০২৫"
- Localize number formats: "৫০,০০০" (Bangla numerals optional, use English numerals for clarity)

### 5.3 Language Switcher UI

**Location:** Top-right corner (all pages)

**Design:**
- Flags: 🇬🇧 English | 🇧🇩 বাংলা
- Or: Dropdown: EN | বাং
- Click switches language immediately (page reloads with new locale)
- Preference saved in:
  - Logged-in users: Database (user preference)
  - Guests: Cookie/Session

**URL Strategy:**
- Option A: Query parameter: `?lang=bn`
- Option B: Subdomain: `en.agency.com`, `bn.agency.com`
- Option C: Path prefix: `agency.com/en/dashboard`, `agency.com/bn/dashboard`
- **Recommended:** Option C (SEO-friendly, clean)

### 5.4 Localization Challenges & Solutions

**Challenge 1: Mixed Content (English + Bangla)**
- Example: Student name "Rahim Ahmed" in Bangla interface
- Solution: Keep names, codes, numbers in original language/format
- Bangla UI: "শিক্ষার্থী: Rahim Ahmed (STD-DKA-2025-0089)"

**Challenge 2: Date & Time Formats**
- English: "20 January 2025, 10:30 AM"
- Bangla: "২০ জানুয়ারি ২০২৫, সকাল ১০:৩০"
- Use Carbon with locale: `Carbon::parse($date)->locale('bn')->translatedFormat('d F Y')`

**Challenge 3: Currency**
- Always show: "৳ 50,000" (symbol + English numerals for clarity)
- In Bangla context: "৳ ৫০,০০০" (Bangla numerals - optional, confusing for some users)
- **Decision:** Use English numerals universally for financial clarity

**Challenge 4: Document Names**
- Many documents have English-only names: "Passport", "SOP", "LOR"
- Solution: Translate common ones, keep acronyms
  - English: "Statement of Purpose (SOP)"
  - Bangla: "উদ্দেশ্য বিবৃতি (SOP)"

**Challenge 5: Right-to-Left (RTL)**
- Bangla is LTR (left-to-right), so no RTL complexity (unlike Arabic/Hebrew)

### 5.5 Content Localization Beyond UI

**Email Templates:**
- Separate templates for each language
- Subject lines translated
- Email body translated
- Signature includes language-appropriate contact info

**SMS Templates:**
- Bangla SMS (Unicode support)
- Example: "আপনার পেমেন্ট ৳ ৫০,০০০ গৃহীত হয়েছে। ধন্যবাদ! - Meridian"

**PDF Reports (Invoices, Receipts):**
- Dual-language invoices (English + Bangla side-by-side) - optional
- Or: Generate in user's preferred language

**Help Documentation:**
- FAQs fully translated
- Video tutorials with Bangla subtitles
- User guides in both languages

---

# MERIDIAN UNISON - COMPLETE PRODUCT SPECIFICATION
## Response 10-B of 10 (FINAL): Technology Stack, Implementation & Launch Strategy

---

## 6. TECHNOLOGY STACK SUMMARY & JUSTIFICATION

### 6.1 Complete Technology Stack

**Backend Framework:**
- **Laravel 11+**
  - **Why:** Mature, battle-tested PHP framework with exceptional ecosystem
  - **Benefits:** 
    - Built-in authentication, authorization, queue management
    - Eloquent ORM for elegant database interactions
    - Event-driven architecture support
    - Robust job queue system for background processing
    - Extensive package ecosystem (reduces custom development)
    - Active community (Bangladesh has strong Laravel developer pool)
  - **Version:** 11.x (LTS - Long Term Support for stability)

**Database:**
- **MySQL 8+**
  - **Why:** Industry standard, reliable, well-understood
  - **Benefits:**
    - ACID compliance (data integrity critical for financial records)
    - JSON column support (flexible for custom fields, configurations)
    - Full-text search capabilities
    - Excellent performance with proper indexing
    - Easy backup/restore procedures
    - Free and open-source
  - **Alternative Considered:** PostgreSQL (more features, but MySQL simpler for this use case)

**Frontend (Server-Side Rendered):**
- **Blade Templates (Laravel's templating engine)**
  - **Why:** Native to Laravel, simple, powerful
  - **Benefits:** Fast rendering, minimal learning curve, SEO-friendly

- **Laravel Livewire 3+**
  - **Why:** Build reactive, dynamic interfaces without writing JavaScript
  - **Benefits:**
    - Real-time updates (Kanban boards, live notifications)
    - Stateful components (complex forms with validation)
    - WebSocket support for real-time features
    - Dramatically reduces frontend complexity vs. React/Vue
    - Perfect for internal tools (staff dashboard)
  - **Use Cases:** Dashboard widgets, Kanban board, visitor check-in, real-time updates

- **Alpine.js 3+**
  - **Why:** Lightweight JavaScript for simple interactions
  - **Benefits:**
    - Only ~15KB (vs. React/Vue 100KB+)
    - Declarative syntax (easy to learn)
    - No build step required
    - Perfect complement to Livewire
  - **Use Cases:** Dropdowns, modals, tabs, accordions, tooltips

- **Tailwind CSS 3+**
  - **Why:** Utility-first CSS framework for rapid, consistent UI development
  - **Benefits:**
    - Highly customizable design system
    - Responsive design built-in
    - Smaller CSS bundle (PurgeCSS removes unused styles)
    - Faster development than writing custom CSS
    - Excellent documentation
  - **Customization:** Extended with custom agency brand colors, components

**UI Component Library:**
- **Tailwind UI (Heavily Customized)**
  - Pre-built, accessible components (forms, cards, modals, notifications)
  - Serves as foundation, fully customized for "Meridian Unison" brand
  - Saves months of UI development time

**Additional Key Technologies:**

**Email Handling:**
- **Laravel Mail** (native)
- **SMTP Drivers:** Supports any SMTP server (Gmail, SendGrid, Mailgun, custom)
- **Queue:** All emails sent via queue for performance

**File Storage:**
- **Laravel Filesystem** (native abstraction)
- **Local Driver:** Default for simplicity
- **Cloud Drivers:** S3, Google Cloud, DigitalOcean Spaces (configurable)

**Caching:**
- **File Cache (Default):** Simple, no extra setup
- **Redis (Recommended for Production):** 
  - In-memory cache for performance
  - Session storage
  - Queue driver for faster job processing

**Job Queue:**
- **Database Queue (Default):** Works out-of-box
- **Redis Queue (Production):** Faster, more reliable
- **Supervisor:** Process manager to keep queue workers running

**PDF Generation:**
- **DomPDF** or **Snappy (wkhtmltopdf wrapper)**
  - Generate invoices, receipts, reports, contracts
  - HTML to PDF conversion

**Excel Import/Export:**
- **Laravel Excel (PhpSpreadsheet wrapper)**
  - Import leads from CSV/Excel
  - Export reports to Excel

**Image Processing:**
- **Intervention Image**
  - Resize uploaded images
  - Generate thumbnails
  - Optimize file sizes

**Localization:**
- **Laravel Localization (native)**
- **Laravel Lang package:** Pre-translated validation messages in Bangla

**Development Tools:**
- **Laravel Telescope:** Debugging assistant (requests, queries, jobs, exceptions)
- **Laravel Debugbar:** Development toolbar (query count, execution time)
- **PHPUnit:** Automated testing framework
- **Laravel Pint:** Code formatting/linting (PSR-12 standard)

**Version Control:**
- **Git**
- **GitHub/GitLab/Bitbucket:** Repository hosting

---

### 6.2 Technology Stack Justification

**Why NOT a JavaScript SPA (React/Vue/Angular)?**

**Considered:** React + Laravel API
**Rejected Because:**
- ❌ Massive complexity overhead (API development + state management + frontend routing)
- ❌ SEO challenges (student portal needs to be indexable)
- ❌ Longer development time (2-3x slower)
- ❌ Harder to find developers in Bangladesh who excel at both backend + modern frontend
- ❌ Deployment complexity (separate frontend build/deploy)
- ❌ User experience not significantly better for internal tools

**Laravel Livewire Provides:**
- ✅ 90% of SPA benefits (reactivity, dynamic updates) with 10% of complexity
- ✅ SEO-friendly (server-rendered)
- ✅ Single codebase, single deployment
- ✅ Faster development
- ✅ Easier to maintain
- ✅ Laravel developers abundant in Bangladesh

**Why NOT Microservices?**

**Considered:** Separate services for CRM, Finance, HRM, etc.
**Rejected Because:**
- ❌ Extreme complexity for a single-agency system
- ❌ Operational overhead (managing 5+ services)
- ❌ Network latency between services
- ❌ Distributed transactions are nightmares
- ❌ No real benefit at this scale (<10,000 users)

**Monolithic Architecture Provides:**
- ✅ Simple deployment (one server, one app)
- ✅ ACID transactions across modules
- ✅ Faster performance (no network calls)
- ✅ Easier debugging
- ✅ Can always extract microservices later if needed (YAGNI principle)

**Why MySQL over PostgreSQL?**

**PostgreSQL Advantages:**
- More advanced features (full JSON querying, better indexing)
- Better for complex analytics

**MySQL Chosen Because:**
- ✅ Simpler administration
- ✅ More familiar to typical hosting providers
- ✅ Slightly faster for simple queries (this app's 90% use case)
- ✅ Excellent for 99% of this application's needs
- ✅ More Laravel developers in Bangladesh comfortable with MySQL

---

## 7. DEPLOYMENT ARCHITECTURE & INFRASTRUCTURE

### 7.1 Recommended Infrastructure (Production)

**Server Architecture: Single-Server Monolith (Initial), Scalable to Multi-Server**

**Phase 1: Single Server (Handles 1-3 branches, 50 employees, 5,000 students)**

**Server Specifications:**
- **VPS/Cloud Server:** DigitalOcean Droplet, AWS EC2, Linode, Vultr, or local Bangladeshi provider
- **CPU:** 4 vCPUs
- **RAM:** 8 GB
- **Storage:** 160 GB SSD
- **Bandwidth:** 4 TB/month
- **OS:** Ubuntu 22.04 LTS
- **Estimated Cost:** $40-60/month

**Server Stack:**
- **Web Server:** Nginx 1.24+
  - Reverse proxy, SSL termination
  - Serves static assets directly (bypasses PHP for images/CSS/JS)
  - Gzip compression enabled
- **Application Server:** PHP 8.2+ with PHP-FPM
  - OPcache enabled (compiles PHP once, serves from memory)
  - Process manager (PHP-FPM) with optimized pool settings
- **Database:** MySQL 8+ (same server initially)
  - Dedicated 2GB RAM allocation
  - Optimized my.cnf (InnoDB buffer pool, query cache)
- **Cache/Queue:** Redis 7+
  - 1GB RAM allocation
  - Handles sessions, cache, job queue
- **Process Manager:** Supervisor
  - Keeps Laravel queue workers running
  - Auto-restarts on failure
  - Manages 3-5 queue worker processes

**Storage Strategy:**
- **Application Code:** `/var/www/meridian-unison/`
- **Uploaded Files:** `/var/www/meridian-unison/storage/app/documents/`
  - Daily backup to cloud storage
- **Database:** `/var/lib/mysql/`
- **Logs:** `/var/www/meridian-unison/storage/logs/`
  - Rotated daily, compressed weekly

**Backup Storage:**
- **Cloud Storage:** AWS S3 or DigitalOcean Spaces
  - Daily database dumps (compressed, encrypted)
  - Weekly full file backups
  - Cost: ~$5-10/month for 50GB

**Domain & SSL:**
- **Domain:** `agency.meridian.com` (main app), `portal.agency.com` (student portal)
- **SSL Certificate:** Let's Encrypt (free, auto-renewed via Certbot)
- **DNS:** Cloudflare (free tier - CDN + DDoS protection + DNS management)

**Total Estimated Monthly Cost (Phase 1):**
- Server: $50
- Backup Storage: $10
- Domain: $12/year (~$1/month)
- **Total: ~$61/month**

---

**Phase 2: Scaled Architecture (10+ branches, 200+ employees, 20,000+ students)**

**Multi-Server Setup:**

**Server 1: Application Server (Web/App tier)**
- 8 vCPU, 16 GB RAM, 50 GB SSD
- Runs: Nginx + PHP-FPM + Laravel application
- Serves HTTP requests
- Cost: ~$90/month

**Server 2: Database Server**
- 4 vCPU, 16 GB RAM, 300 GB SSD
- Runs: MySQL 8+ (dedicated, optimized)
- Daily backups to S3
- Optional: Read replica for reporting queries
- Cost: ~$100/month

**Server 3: Cache/Queue Server**
- 2 vCPU, 4 GB RAM, 20 GB SSD
- Runs: Redis (cache + sessions + queue)
- Runs: Supervisor (queue workers)
- Cost: ~$25/month

**Server 4: File Storage (Optional, or use S3)**
- Object storage for documents (AWS S3, DigitalOcean Spaces)
- CDN integration (CloudFront, Cloudflare)
- Cost: ~$20/month for 200GB

**Load Balancer (If horizontal scaling needed):**
- DigitalOcean Load Balancer or AWS ALB
- Distributes traffic across multiple app servers
- Cost: ~$12/month

**Total Phase 2 Cost: ~$250-300/month**

---

### 7.2 Server Setup & Provisioning

**Automated Server Provisioning (Recommended):**

**Option 1: Laravel Forge (Easiest, Recommended for Non-DevOps Teams)**
- **What:** Server management SaaS by Laravel creators
- **Features:**
  - One-click server provisioning on any cloud provider
  - Automatic Nginx/PHP/MySQL setup
  - Zero-downtime deployments (Git integration)
  - SSL certificate management (auto-renew)
  - Scheduled tasks (Laravel cron) setup
  - Queue worker management
  - Database backups
  - Server monitoring
- **Cost:** $12/month (manages unlimited servers)
- **Perfect For:** Teams without dedicated DevOps engineer
- **Setup Time:** 10 minutes to fully deployed Laravel app

**Option 2: Manual Server Setup (Cost-Effective, More Control)**
- Use Laravel deployment scripts
- SSH into server, run provisioning script
- Install stack manually (Nginx, PHP, MySQL, Redis, Supervisor)
- Setup deployment via Git hooks or Deployer
- **Cost:** $0 (your time)
- **Setup Time:** 2-4 hours (first time), 30 min (subsequent)

**Option 3: Docker Containerization (Advanced)**
- Not recommended for initial deployment (unnecessary complexity)
- Consider if running multiple Laravel apps on same infrastructure

**Deployment Workflow (Using Laravel Forge):**
1. Push code to Git repository (GitHub)
2. Forge auto-detects push
3. Forge pulls latest code to server
4. Runs deployment script:
   - `git pull origin main`
   - `composer install --no-dev --optimize-autoloader`
   - `php artisan migrate --force`
   - `php artisan config:cache`
   - `php artisan route:cache`
   - `php artisan view:cache`
   - `php artisan queue:restart`
5. Zero-downtime deployment complete (~30 seconds)
6. Slack/email notification sent: "Deployment successful"

---

### 7.3 Database Architecture & Optimization

**Database Design Principles (Already Implemented in Schema):**
- Normalized to 3NF (third normal form) for data integrity
- Strategic denormalization for performance (e.g., student's primary_counselor_id cached)
- Polymorphic relationships for flexibility (stewardships, activities, documents)
- JSON columns only for truly dynamic data (settings, custom fields)
- Comprehensive indexing strategy

**Database Performance Optimization:**

**Indexing Strategy:**
- **Primary Keys:** Auto-indexed (InnoDB clustered index)
- **Foreign Keys:** Indexed automatically on migration
- **Composite Indexes:**
  - `stewardships`: (stewardable_type, stewardable_id, is_active)
  - `activities`: (subject_type, subject_id, created_at DESC)
  - `students`: (branch_id, student_status, enrollment_date)
- **Full-Text Indexes:**
  - `students`: (first_name, last_name, email, phone, student_code)
  - `leads`: (first_name, last_name, email, phone)
- **Avoid Over-Indexing:** Only index columns used in WHERE, JOIN, ORDER BY (indexes slow down writes)

**Query Optimization:**
- **Eager Loading:** Always load relationships in advance (prevents N+1 queries)
  ```
  // Bad: $students = Student::all(); (then $student->invoices in loop = N+1)
  // Good: $students = Student::with('invoices', 'stewardships.user')->get();
  ```
- **Select Only Needed Columns:** Don't use `SELECT *`, specify columns
- **Chunking Large Datasets:** Process 1,000 students in chunks of 100 (prevents memory exhaustion)
- **Database Query Monitoring:** Use Laravel Telescope to identify slow queries (>100ms)

**Database Maintenance:**
- **Daily:** Automated backups (mysqldump) uploaded to S3
- **Weekly:** ANALYZE TABLE (updates statistics for query optimizer)
- **Monthly:** OPTIMIZE TABLE (reclaims fragmentation, done during low-traffic hours)
- **Quarterly:** Review slow query log, add indexes as needed

**Connection Pooling:**
- MySQL `max_connections`: Set to 200 (default 151)
- Laravel database config: Connection pooling handled by PHP-FPM workers
- Each PHP-FPM worker maintains 1 persistent connection

**Backup Strategy:**
- **Frequency:** Daily at 2:00 AM (low traffic)
- **Method:** `mysqldump` with `--single-transaction` (consistent snapshot, no table locks)
- **Retention:** 7 daily, 4 weekly, 12 monthly backups
- **Storage:** Encrypted, compressed, uploaded to S3 (separate AWS account for security)
- **Restore Testing:** Monthly restore to staging server (verify backups work)

---

## 8. IMPLEMENTATION ROADMAP

### 8.1 Development Phases (Agile Sprints)

**Project Duration: 6-9 Months (Depends on team size)**

**Recommended Team:**
- 1 Product Owner (your role - requirements, acceptance)
- 2 Senior Laravel Developers (full-stack with Livewire experience)
- 1 UI/UX Designer (Tailwind CSS expertise)
- 1 QA Tester (manual testing, later automated)
- 1 DevOps/Server Admin (part-time, or use Laravel Forge)

**Sprint Structure:**
- Sprint Duration: 2 weeks
- Sprint Planning: Monday (plan sprint, estimate tasks)
- Daily Standups: 15 minutes (what done, what today, blockers)
- Sprint Review: Friday week 2 (demo to stakeholders)
- Sprint Retrospective: Friday week 2 (what went well, what to improve)

---

### 8.2 Detailed Implementation Phases

---

**PHASE 1: FOUNDATION (Sprints 1-3, Weeks 1-6)**

**Sprint 1: Core Infrastructure & Authentication**
- Server provisioning (Forge or manual)
- Laravel 11 installation, Git repository setup
- Database design finalized (all table migrations)
- Multi-tenancy architecture (Agency → Branch scoping)
- User authentication (staff + student separate guards)
- Role & permission system (seeders for default roles)
- Base UI design system (Tailwind config, color palette, typography, component library)
- **Deliverable:** Login works for staff and students, roles assigned, empty dashboard loads

**Sprint 2: User Management & Settings Core**
- Employee CRUD (create, read, update, deactivate)
- Branch management
- Agency settings (logo, contact, timezone, currency)
- Profile management (staff can edit own profile, change password)
- Password reset flow
- Email configuration (SMTP settings UI, test email feature)
- **Deliverable:** Agency owner can create branches, employees, configure settings

**Sprint 3: The Stewardship Engine & Activity Logging**
- Stewardships polymorphic table and relationships
- Stewardship pod UI component (reusable across all modules)
- Activity logging system (polymorphic activities table)
- Timeline component (reusable, displays activities + comments)
- Comment system (polymorphic comments with @mentions)
- Notification system foundation (database notifications)
- **Deliverable:** Can assign multi-person pods to a test entity, see activity timeline, post comments with @mentions

---

**PHASE 2: CLIENT LIFECYCLE CORE (Sprints 4-7, Weeks 7-14)**

**Sprint 4: Lead Management**
- Lead CRUD (all fields from spec)
- Lead list view (filters, search, sorting, pagination)
- Lead detail view (summary, tabs for details/timeline/tasks)
- Lead status workflow (New → Contacted → Qualified → Converted → Disqualified)
- Lead assignment (stewardship pod assembly)
- Lead import from CSV (basic version)
- **Deliverable:** Full lead management, can create/assign/track leads

**Sprint 5: Visitor & Appointment Management**
- Visitor entity and CRUD
- Calendar view (monthly, weekly, daily views)
- Appointment scheduling UI (from lead or direct)
- Visitor check-in interface (receptionist workflow)
- Antechamber widget (waiting visitors with live timer)
- Lead → Visitor conversion (appointment handoff)
- **Deliverable:** Can schedule appointments, check in visitors, track wait times

**Sprint 6: Student Management Core**
- Student entity (complete schema from spec)
- Student creation (from visitor or direct from lead)
- Student detail page (the "War Room" with pod header, summary cards)
- Student timeline (unified activity stream)
- Student list view (filters, search, export)
- Student stages (enrollment → document collection → application → visa → departure)
- Stage progression workflow
- **Deliverable:** Full student management, can convert visitors to students, track journey

**Sprint 7: Document Management**
- Document entity (polymorphic)
- Document types & categories
- Document upload interface (drag-drop, multiple files)
- Document approval workflow (pending → approved/rejected)
- Document version control (replace rejected documents)
- Document expiry tracking (passport expiry alerts)
- Document list views (by student, by type)
- **Deliverable:** Complete document system, students can upload, staff approve/reject

---

**PHASE 3: OPERATIONS (Sprints 8-11, Weeks 15-22)**

**Sprint 8: Application Orchestration**
- University and Course management (CRUD)
- Application entity (linked to student + university)
- Application Kanban board (Livewire component)
- Drag-drop stage progression
- Application detail view
- Application stewardship (Application Manager role)
- **Deliverable:** Can manage universities/courses, create applications, track via Kanban

**Sprint 9: Task & Project Management**
- Task entity (polymorphic - can link to student, lead, application, or standalone)
- Task CRUD, task assignment (via stewardships)
- Task list views (my tasks, team tasks, overdue)
- Project entity (groups tasks)
- Project detail page (task list, timeline, documents)
- Task templates (pre-defined checklists)
- **Deliverable:** Full task management, projects for onboarding/document checklists

**Sprint 10: Financial Core - Invoicing**
- Chart of accounts (seed default accounts)
- Invoice entity (all fields from spec)
- Invoice creation UI (line items, tax calculation)
- Invoice templates
- Invoice list view (filters, aging)
- Invoice detail view (render invoice, track payments)
- Invoice status workflow (draft → issued → sent → paid)
- **Deliverable:** Can create invoices, track payment status, view aging

**Sprint 11: Financial Core - Payments**
- Payment entity
- Payment recording UI (all payment methods: cash, bank, bKash, etc.)
- Payment allocation to invoices
- Receipt generation (PDF)
- Payment history
- Multi-currency support (exchange rates)
- **Deliverable:** Can record payments, generate receipts, track in multiple currencies

---

**PHASE 4: HUMAN RESOURCES (Sprints 12-15, Weeks 23-30)**

**Sprint 12: Attendance Management**
- Attendance entity
- Manual punch in/out (employee self-service)
- Admin manual attendance entry
- Attendance list views (daily, monthly calendar grid)
- Late arrival tracking
- Biometric import (CSV upload, field mapping)
- **Deliverable:** Full attendance tracking, import from biometric devices

**Sprint 13: Leave Management**
- Leave types configuration (all BD leave types from spec)
- Leave balance tracking (accrual calculation)
- Leave request submission (employee)
- Leave approval workflow (manager)
- Leave calendar (team availability view)
- Leave balance reports
- **Deliverable:** Complete leave system, employees can request, managers approve, balances auto-calculate

**Sprint 14: Payroll Foundation**
- Salary structure (basic, HRA, allowances, deductions)
- Salary structure assignment to employees
- Payroll run creation (monthly processing)
- Payslip generation (PDF)
- Commission integration (fetch from finance module)
- **Deliverable:** Can process monthly payroll, generate payslips

**Sprint 15: HRM Extensions**
- Recruitment module (job postings, applications, interviews)
- Onboarding/offboarding checklists
- Performance review cycles (basic goal tracking, review forms)
- Employee document vault
- Provident fund tracking
- **Deliverable:** End-to-end HRM, recruitment to exit

---

**PHASE 5: AUTOMATION & COMMUNICATION (Sprints 16-18, Weeks 31-36)**

**Sprint 16: Workflow Automation Engine**
- Workflow builder UI (drag-drop visual builder)
- Trigger system (event listeners for all defined triggers)
- Action system (send email, create task, change status, etc.)
- Workflow execution engine (queue-based)
- Workflow templates (pre-built common workflows)
- **Deliverable:** Can create "If-This-Then-That" workflows, auto-execute on triggers

**Sprint 17: Integration Hub**
- Inbound webhook receiver (unique URL generator)
- Visual field mapper (map external fields to Meridian fields)
- Facebook Lead Ads integration (OAuth, form selector, field mapper)
- Outbound webhook broadcaster (send data on events)
- Integration dashboard (monitor health, logs, errors)
- **Deliverable:** Can capture Facebook leads in real-time, send data to external systems

**Sprint 18: Broadcast & Communication Suite**
- Email campaign builder (drag-drop email designer)
- Segmentation engine (visual query builder)
- SMS campaign builder
- Campaign scheduling
- Campaign analytics (open rates, click rates)
- Email/SMS template library
- Internal channels (team chat)
- **Deliverable:** Can send email/SMS campaigns, track analytics, team chat works

---

**PHASE 6: STUDENT PORTAL (Sprints 19-21, Weeks 37-42)**

**Sprint 19: Student Portal - Core**
- Student portal authentication (separate guard)
- Student dashboard (journey progress, action items, team display)
- Student profile & settings
- Document upload (student side)
- Invoice viewing
- **Deliverable:** Students can login, see dashboard, upload documents, view invoices

**Sprint 20: Student Portal - Interaction**
- Payment processing (integrate payment gateways: bKash, SSLCommerz)
- Messaging system (chat with pod)
- Application status view (for students)
- Timeline view (student sees their journey)
- **Deliverable:** Students can pay online, message team, track applications

**Sprint 21: Alumni Features**
- Alumni network (community forum)
- Referral system (unique links, tracking)
- Testimonial submission
- Alumni-specific portal sections
- **Deliverable:** Full alumni engagement features

---

**PHASE 7: REPORTING, ADMIN & POLISH (Sprints 22-24, Weeks 43-48)**

**Sprint 22: Reporting & Analytics**
- Dashboard widgets (all dashboards: Executive, Branch, Personal)
- Pre-built reports (15+ reports from spec: P&L, Student reports, HR reports)
- Custom report builder (7-step wizard)
- Report export (Excel, PDF, CSV)
- Report scheduling (email delivery)
- **Deliverable:** All dashboards and reports functional

**Sprint 23: System Administration**
- Data import/export (bulk import for all entities)
- Backup & restore UI
- System health dashboard
- Error log viewer
- Performance monitoring
- Maintenance mode controls
- **Deliverable:** Full admin tools, can monitor system health, perform backups

**Sprint 24: Localization & Final Polish**
- Bangla translation (all UI strings, 100% coverage)
- Language switcher (all pages)
- Mobile responsive testing and fixes (all key pages)
- Performance optimization (query optimization, caching, image compression)
- Security hardening (penetration testing, input validation)
- **Deliverable:** Fully translated, mobile-optimized, production-ready system

---

**PHASE 8: TESTING & LAUNCH (Sprints 25-26, Weeks 49-52)**

**Sprint 25: User Acceptance Testing (UAT)**
- Deploy to staging server (exact replica of production)
- Real agency staff test with real-world scenarios
- Bug tracking and fixing (prioritized: critical, high, medium, low)
- Performance testing (load test with simulated 100 concurrent users)
- Data migration from existing systems (Excel, old CRM, etc.)
- User training sessions (workshops with each department)

**Sprint 26: Production Launch & Stabilization**
- Production deployment (final cutover weekend)
- Go-live announcement
- Hypercare period (2 weeks post-launch, dev team on standby for immediate fixes)
- Monitor error rates, performance metrics, user feedback
- Hot-fix rapid response (24-hour SLA for critical bugs)
- Post-launch retrospective

---

### 8.3 Parallel Workstreams (Throughout Project)

**Ongoing (Every Sprint):**
- **Documentation:** Technical docs, user manuals, help articles (1 writer, part-time)
- **Testing:** QA tester tests completed features from previous sprint
- **Design:** UI/UX designer stays 1 sprint ahead (designs screens for upcoming sprint)
- **Stakeholder Demos:** End of each sprint, demo to agency owner/key users
- **Backlog Refinement:** Mid-sprint, Product Owner refines upcoming sprint backlog

---

## 9. LAUNCH READINESS CHECKLIST

### 9.1 Pre-Launch Checklist (2 Weeks Before Go-Live)

**Technical Readiness:**

- [ ] **Production Server Provisioned**
  - [ ] Server meets specifications (8GB RAM, 4 vCPU, 160GB SSD minimum)
  - [ ] Domain configured (agency.meridian.com, portal.agency.com)
  - [ ] SSL certificates installed and auto-renewal configured
  - [ ] Firewall rules configured (only ports 22, 80, 443 open)
  - [ ] Server monitoring enabled (uptime monitor, disk space alerts)

- [ ] **Application Deployment**
  - [ ] Code deployed to production
  - [ ] Environment variables configured (.env file with production settings)
  - [ ] Database migrated (all tables created)
  - [ ] Seeders run (default roles, permissions, settings, sample data removed)
  - [ ] File storage configured (S3 or local with backup)
  - [ ] Cache cleared and optimized (`php artisan optimize`)
  - [ ] Queue workers running (Supervisor configured, 3+ workers)

- [ ] **Third-Party Integrations Configured**
  - [ ] SMTP server configured and tested (send test email successful)
  - [ ] SMS provider configured and tested (send test SMS successful)
  - [ ] Payment gateways configured in sandbox, tested, switched to live mode
  - [ ] Facebook integration tested (test lead captured successfully)
  - [ ] Backup storage (S3) configured and tested (manual backup successful)

- [ ] **Database & Performance**
  - [ ] Database indexes verified (all migrations have proper indexes)
  - [ ] Database backup scheduled (daily cron job configured)
  - [ ] Slow query logging enabled (threshold: 1 second)
  - [ ] Redis configured and connected
  - [ ] Application cache warmed (settings, routes, views cached)

- [ ] **Security Hardening**
  - [ ] Debug mode disabled (`APP_DEBUG=false`)
  - [ ] Error pages customized (friendly 404, 500 pages, no stack traces)
  - [ ] HTTPS enforced (HTTP redirects to HTTPS)
  - [ ] CSRF protection enabled (Laravel default)
  - [ ] SQL injection protection verified (use Eloquent/Query Builder, no raw queries with user input)
  - [ ] XSS protection verified (Blade auto-escapes, manual checks on rich text fields)
  - [ ] File upload validation (only allowed types, max size enforced)
  - [ ] Rate limiting configured (login: 5 attempts/15 min, API: 60 requests/min)
  - [ ] Security headers configured (X-Frame-Options, X-Content-Type-Options, etc.)

- [ ] **Testing Completed**
  - [ ] All critical user journeys tested (Lead → Student, Invoice → Payment, Leave Request → Approval)
  - [ ] Cross-browser testing (Chrome, Firefox, Safari, Edge)
  - [ ] Mobile responsive testing (iPhone, Samsung Galaxy, various screen sizes)
  - [ ] Load testing completed (100 concurrent users, acceptable response times <1s)
  - [ ] No critical or high-priority bugs remaining (medium/low bugs logged for post-launch)

**Data Readiness:**

- [ ] **Data Migration Completed**
  - [ ] Existing leads imported (CSV import, verified counts match)
  - [ ] Existing students imported (verified all critical fields populated)
  - [ ] Existing employees imported (login credentials sent)
  - [ ] Historical financial data imported (invoices, payments for current fiscal year)
  - [ ] University and course database populated (100+ universities, 500+ courses)

- [ ] **Master Data Configured**
  - [ ] Agency information (logo, contact, branding) configured
  - [ ] All branches created (address, manager, working hours)
  - [ ] All departments created
  - [ ] All roles and permissions configured and tested
  - [ ] Chart of accounts verified (all required accounts present)
  - [ ] Leave types configured (accrual rules, quotas verified)
  - [ ] Service catalog populated (all consultancy services with pricing)
  - [ ] Email templates reviewed and approved (no lorem ipsum, agency branding applied)
  - [ ] SMS templates reviewed and approved

- [ ] **User Accounts Created**
  - [ ] All employees have accounts (credentials sent via email)
  - [ ] All active students have portal accounts (activation emails sent)
  - [ ] Test accounts created for each role (for training and support)

**Operational Readiness:**

- [ ] **Training Completed**
  - [ ] Branch Managers trained (2-hour session, recorded)
  - [ ] Counselors trained (3-hour session, hands-on, recorded)
  - [ ] Tele-Counselors trained (1.5-hour session)
  - [ ] Finance team trained (2-hour session on invoicing, payments, reports)
  - [ ] HR team trained (3-hour session on attendance, leave, payroll)
  - [ ] Receptionists trained (1-hour session on visitor check-in)
  - [ ] Training materials distributed (video links, PDF quick-start guides)

- [ ] **Documentation Ready**
  - [ ] User manuals completed (one per role, PDF format)
  - [ ] Help center articles published (50+ articles covering common tasks)
  - [ ] Video tutorials recorded (15+ key workflows)
  - [ ] System administrator guide (for IT staff, backup/restore procedures)

- [ ] **Support Infrastructure**
  - [ ] Support email configured (support@agency.com, monitored)
  - [ ] Support ticket system ready (or use email + spreadsheet for MVP)
  - [ ] Support team identified (who answers questions? Business hours?)
  - [ ] Known issues list published (any non-critical bugs users should be aware of)
  - [ ] Escalation path defined (L1: Support, L2: Senior Dev, L3: Product Owner)

- [ ] **Communication Plan Executed**
  - [ ] Go-live announcement sent to all staff (1 week prior, with exact date/time)
  - [ ] Go-live announcement sent to students (explaining portal activation)
  - [ ] "What to Expect" email sent (what's changing, what stays the same)
  - [ ] Launch day schedule published (cutover plan, who does what when)

**Cutover Plan (Go-Live Weekend):**

- [ ] **Friday Evening:**
  - [ ] Final backup of old system (if replacing existing software)
  - [ ] Deploy final code version to production
  - [ ] Run final database migration
  - [ ] Smoke test (quick test of critical paths)

- [ ] **Saturday (Cutover Day):**
  - [ ] 9:00 AM: Enable maintenance mode on old system (if applicable)
  - [ ] 9:30 AM: Final data sync (export any data created Friday evening, import to Meridian)
  - [ ] 10:00 AM: Verification (spot-check 20 random students, 10 invoices, data integrity)
  - [ ] 11:00 AM: Meridian Unison goes LIVE (maintenance mode off)
  - [ ] 11:30 AM: Send "We're Live!" email to all users
  - [ ] 12:00 PM: Monitor for errors (dev team on standby)
  - [ ] Ongoing: Hot-fix any critical issues immediately

- [ ] **Sunday:**
  - [ ] Morning check: Review error logs, user feedback, performance metrics
  - [ ] Fix any issues discovered
  - [ ] Final checks before Monday business hours

- [ ] **Monday (First Business Day):**
  - [ ] Dev team on-site or on video call (hypercare mode)
  - [ ] Rapid response to any user questions or issues
  - [ ] Monitor system performance closely
  - [ ] Collect feedback

---

### 9.2 Post-Launch Monitoring (First 30 Days)

**Daily (First Week):**
- Check error logs (any 500 errors? Fix within 4 hours)
- Review user feedback (support tickets, emails, messages)
- Monitor performance (response times, slow queries)
- Check queue health (jobs processing? Any failures?)
- Verify backups ran successfully

**Weekly (First Month):**
- User satisfaction survey (1-10 rating, what's working, what's not)
- Bug triage meeting (prioritize fixes)
- Performance optimization (address slow pages)
- Training reinforcement (additional sessions for struggling users)

**30-Day Review:**
- Retrospective meeting (what went well, what didn't, lessons learned)
- Metrics review (adoption rate, feature usage, error rate)
- Roadmap refinement (prioritize Phase 2 features based on feedback)

---

## 10. POST-LAUNCH SUPPORT & MAINTENANCE PLAN

### 10.1 Support Tiers

**Tier 1: User Support (Business Hours: Sat-Thu, 9 AM - 6 PM)**
- **Who:** Dedicated support person (can be trained admin staff or junior dev)
- **Handles:**
  - "How do I...?" questions
  - Password resets
  - Basic troubleshooting (can't upload file, page not loading)
  - User training refreshers
- **Response SLA:** 2 hours for normal, 30 minutes for urgent
- **Channel:** Email (support@agency.com), in-app "Help" button

**Tier 2: Technical Support (Business Hours + On-Call)**
- **Who:** Senior developer
- **Handles:**
  - System errors (500 errors, bugs)
  - Integration issues (payment gateway failing, email not sending)
  - Data issues (report showing wrong data)
  - Performance problems (page loading slowly)
- **Response SLA:** 4 hours for high priority, 24 hours for medium
- **Escalation:** Tier 1 escalates via ticket system or Slack

**Tier 3: Critical Emergency (24/7)**
- **Who:** Lead developer or DevOps
- **Handles:**
  - System down (complete outage)
  - Data breach or security incident
  - Database corruption
  - Critical payment processing failure (students can't pay, revenue loss)
- **Response SLA:** 1 hour
- **Escalation:** Automatic alert (server monitoring triggers SMS/call to on-call dev)

### 10.2 Maintenance Windows

**Regular Maintenance:**
- **When:** Every Sunday, 2:00 AM - 4:00 AM (lowest traffic time)
- **What:**
  - Deploy minor updates and bug fixes
  - Database optimization (ANALYZE, OPTIMIZE tables)
  - Clear old logs
  - Security patches (OS, PHP, MySQL)
- **Notification:** In-app banner 48 hours prior: "Scheduled maintenance Sunday 2-4 AM. Brief downtime possible."

**Emergency Maintenance:**
- Critical security patch or data integrity issue
- Can be deployed anytime (but notify users 1 hour prior if possible)
- Post-maintenance report (what was done, why, impact)

### 10.3 Update & Enhancement Cycle

**Monthly Minor Updates (Version 1.1, 1.2, 1.3...):**
- Bug fixes from previous month
- Small UI improvements
- Performance optimizations
- New report types based on user requests
- Deployed during regular maintenance window

**Quarterly Major Updates (Version 1.5, 2.0, 2.5...):**
- New modules or major features
- Significant UI/UX improvements
- Database schema changes (migrations tested extensively)
- Require user training/documentation updates
- Deployed with extra caution (staged rollout: test on staging, then production)

**Annual Platform Updates:**
- Laravel framework upgrade (e.g., Laravel 11 → 12)
- Major architecture improvements
- Security audit and hardening
- Comprehensive regression testing

### 10.4 Continuous Improvement Process

**Feedback Collection:**
- In-app "Feedback" button (on all pages, one-click to send suggestion)
- Monthly user survey (NPS score + open feedback)
- Quarterly focus groups (30-min session with 5-6 users per role)
- Support ticket analysis (most common issues become product improvements)

**Feature Request Pipeline:**
1. **Collect:** User submits request via feedback button
2. **Log:** Request logged in product backlog (Trello/Notion board)
3. **Vote:** Other users can upvote requests (most voted = higher priority)
4. **Triage:** Product Owner reviews monthly, categorizes (quick win, major feature, not planned)
5. **Roadmap:** Top requests added to quarterly roadmap
6. **Communicate:** Requesters notified when feature shipped

**Bug Bounty (Optional, Post-Maturity):**
- After 6 months of stable operation, open limited bug bounty program
- Security researchers can report vulnerabilities
- Rewards: ৳5,000 for critical, ৳2,000 for high, ৳500 for medium severity

---

## 11. TRAINING & DOCUMENTATION STRATEGY (CONTINUED)

### 11.2 Documentation Library (Expanded)

You should maintain a structured documentation set, all versioned alongside the application (e.g., in a `/docs` repo folder and/or a knowledge base system).

**1. Meridian Unison User Manual – Counselor Edition (40–50 pages, PDF)**  
Covered previously (chapters 1–9). Key attributes:

- Role-focused: only what counselors need.
- Illustrated: screenshots of every major screen.
- Scenario-driven: “How do I handle a walk-in who wants UK but then changes to Canada?” etc.

**2. Finance Manager Manual (30–40 pages)**

Chapters:

1. Orientation to Financial Module
2. Services & Pricing Models
3. Invoice Creation & Templates
4. Recording Payments (Cash, bKash, Bank, Card)
5. Handling Refunds
6. Commission Engine (Staff commissions)
7. Partner Commissions & Payouts (Module 18)
8. Expense Management & Approvals
9. P&L, Cash Flow, and Tax/VAT Reports
10. Monthly/Yearly Closing Checklist

**3. HR Manager Manual (35–45 pages)**

Chapters:

1. Employee Lifecycle (Onboarding → Active → Exit)
2. Attendance Setups (Shifts, Biometric import)
3. Leave Policies Configuration (Bangladesh-specific)
4. Leave Request Approval & Escalation
5. Payroll Processing (Step-by-step)
6. Festival Bonus & Provident Fund
7. Performance Reviews & PIPs
8. Training Programs & Sessions
9. HR Reports & Analytics
10. Compliance Considerations (labor law basics, data retention)

**4. Branch Manager Manual (40+ pages)**

This is a “management cockpit” guide.

Chapters:

1. Using the Branch Dashboard
2. Monitoring Leads & Conversions
3. Monitoring Counselor Workloads
4. Financial Oversight (Branch P&L)
5. Approving Expenses & Discounts
6. Managing Branch HR (attendance, performance)
7. Quality Control (visa success, complaint monitoring)
8. Partner Management (if branch-specific partners)
9. Branch Reporting to HQ

**5. Student Portal User Guide (15–25 pages, bilingual EN/BN)**

Audience: Students & Parents.

Chapters:

1. Logging In & Activating Your Account
2. Dashboard Overview (Journey Progress, Actions)
3. Uploading Documents (what, how, formats)
4. Checking Application & Visa Status
5. Viewing Invoices & Making Payments (bKash, Card, Bank)
6. Messaging Your Counseling Team
7. Accessing Resources (guides, templates, videos)
8. Alumni Features (for graduates; referrals, testimonials)
9. Security & Privacy (password, suspicious activity)

Style: Extremely simple language, step-by-step with large screenshots and callouts.

**6. Partner Portal Guide (for Sub-Agents, 20–30 pages)**

Chapters:

1. Introduction to Your Role as Partner
2. Logging In to Partner Portal
3. Submitting New Referrals
4. Uploading Initial Documents
5. Tracking Referral & Student Status
6. Understanding Commission Rules
7. Viewing Wallet & Requesting Payouts
8. Avoiding Duplicate/Conflict Cases
9. Using Resources (marketing materials, training)
10. Getting Support

**7. System Administrator Handbook (Internal IT, 25–35 pages)**

Chapters:

1. Infrastructure Layout (servers, domains, SSL)
2. Deployments (CI/CD or manual)
3. Backup & Restore Procedures (Module 7.4/7.5)
4. Monitoring & Logs (system health, error logs)
5. Security Management (password policy, 2FA, IP whitelisting)
6. Upgrades (Laravel, PHP, DB migrations)
7. Performance Tuning & Caching
8. Handling Incidents (outage, data corruption, security breach)
9. User Provisioning & Role Management
10. Integration Keys (SMS, email, payment, WhatsApp)

**8. Developer Documentation (for future extension)**

Even if initially you don’t have an internal dev team, you should keep technical docs:

- ERD diagrams (entity-relationship).
- API endpoints (if any exposed).
- Coding standards (PSR-12, naming conventions).
- Module boundaries (which code belongs where).
- Event & Workflow catalog (what events exist, what they trigger).

---

### 11.3 Online Help Center & Contextual Help

Beyond static PDFs, you want an **online help hub** accessible from within Meridian Unison.

**Help Center Structure (e.g., `/help`):**

- Categories (match roles/modules):
  - Getting Started
  - Leads & Students
  - Finance
  - HR & Payroll
  - Reports
  - Student Portal
  - Partner Portal
- Each article:
  - Clear title, short paragraphs, bullet lists.
  - Screenshots, short screencast links.
  - “Related Articles” at bottom.

**Contextual Help:**

- On each major screen, include:
  - A “?” icon top-right that:
    - Opens relevant help article in a side panel (overlay).
    - Has “Show me around” quick tips (e.g., highlight buttons with short text).

**Search:**

- Keyword search bar in Help Center.
- Indexed by:
  - Article title, body, tags (e.g., “invoice”, “refund”, “VAT”).

---

### 11.4 Training & Adoption Campaign

To ensure actual adoption (and not shelfware):

- **Pilot Branch Approach:**
  - Roll out to one branch first (Dhaka HQ).
  - Collect feedback, tune flows, fix friction points.
- **Internal Champions:**
  - Assign 1–2 “Power Users” per role.
  - They get deeper training and act as first-line internal trainers.
- **Gamification:**
  - First month: scoreboard of “% of tasks done in Meridian vs WhatsApp/Excel.”
  - Recognize teams that hit high adoption (e.g., 90% of leads logged same-day).
- **Feedback Loop:**
  - Simple feedback button in UI: “Got feedback?” → send to product owner.

---

## 12. SUCCESS METRICS & KPIs

To judge if Meridian Unison is successful post-launch, define **measurable KPIs** across 4 dimensions:

1. **Adoption & Usage**
2. **Operational Efficiency**
3. **Financial Impact**
4. **Quality & Satisfaction**

### 12.1 Adoption & Usage KPIs

**Per Role:**

- **Daily Active Users (DAU) / Monthly Active Users (MAU)** by role:
  - Counselors
  - Tele-Counselors
  - Branch Managers
  - Finance
  - HR
- **% of Staff Logging In at Least 4 Days/Week:**
  - Target: > 80%.

**Usage Depth:**

- Leads:
  - % of new inquiries logged as Leads (vs. still on WhatsApp/spreadsheets).
  - Target: > 95%.
- Tasks:
  - Average tasks created per counselor per week.
  - Task completion rate > X%.

### 12.2 Operational Efficiency KPIs

**Lead Management:**

- Average Time to First Contact (from lead creation):
  - Before Unison vs. After.
  - Target: Reduce to < 2 hours for digital leads, < 24 hours for others.
- Lead to Student Conversion Rate:
  - Track by source, by counselor, by branch.
  - Target: Improve by 20–30% over 6–12 months.

**Student Journey:**

- Average days from enrollment to application submission.
- Average days from document collection start to completion.
- % of students hitting deadlines without manual chasing.

**Productivity:**

- Number of students per counselor (manageable capacity).
- Time spent on admin vs. core counseling (can be estimated by survey + task/time data).

### 12.3 Financial KPIs

- **Revenue Growth:**
  - Compare monthly and yearly revenue pre- and post-implementation.
- **AR (Accounts Receivable) Days:**
  - Average days until invoice fully paid.
  - Target: Decrease (faster collections).
- **Overdue Receivables:**
  - Total overdue amount.
  - Target: Decrease as auto-reminders + escalation kick in.

- **Commission Accuracy:**
  - Difference between calculated vs. manually audited commission totals.
  - Target: 0 discrepancies.

- **Partner Contribution (Module 18):**
  - % of enrollments coming from partners.
  - Revenue per partner.
  - Profit after partner commissions.

### 12.4 Quality & Satisfaction KPIs

**Visa Success Rate:**

- Overall and per-destination (USA, UK, Canada, Australia).
- Trend pre-/post-Unison (as processes become more consistent & error-free).

**Student Satisfaction (NPS):**

- NPS (Net Promoter Score) from student feedback:
  - “On a scale of 0–10, how likely are you to recommend us?”
  - Compute NPS = %Promoters – %Detractors.
  - Target: Maintain NPS > +50.

**Staff Satisfaction:**

- Internal survey:
  - “Does the system make your job easier?” (1–5 scale).
  - “Do you feel you have a clear view of your responsibilities?”

**Partner Happiness (if using Partner Portal):**

- Partner-retention rate.
- Time to resolve partner queries.
- Accuracy & timeliness of partner payouts.

### 12.5 System & Reliability KPIs

- Uptime:
  - Target: 99.5%+ (allowing for maintenance windows).
- Average Response Time:
  - < 500 ms for main pages under normal load.
- Error Rate:
  - < 0.5% of requests returning 5xx errors.
- Backup & Restore:
  - Ability to restore within 2–4 hours of a disaster.

All of the above should be backed by **monitoring dashboards** (e.g., system health dashboard, internal reporting module).

---

## The Public Facade: Integrated Agency CMS (Detailed Specification)

---

### 1. THE PHILOSOPHY: "THE LIVING WEBSITE"

Most agencies have a "Dead Website"—a brochure that is updated once a year and is completely disconnected from the actual business. When a student gets a visa, it takes weeks to update the "Success Stories" page. When a counselor quits, their photo remains on the "Our Team" page for months.

**The Unison CMS Vision:** We are building a **Living Website**.
Because the CMS is part of the Monolith, it breathes the same air as your Operations.
1.  **Instant Truth:** A visa approved in the Back Office is a Success Story on the Front Office in 5 minutes.
2.  **Zero Maintenance:** You don't "manage the website." You manage your business, and the website updates itself.
3.  **Conversion Intelligence:** The website doesn't just "take emails." It injects data-rich Leads directly into the correct Stewardship Pods based on what page the visitor was looking at.

---

### 2. TECHNICAL ARCHITECTURE (THE MONOLITH STRATEGY)

We do NOT build a separate WordPress site. We serve the public website from the **same Laravel 11 application**.

#### 2.1 Domain & Routing Strategy
*   **Route Grouping:**
    *   `routes/web.php`: Public-facing CMS routes (Home, About, Services, Blogs).
    *   `routes/app.php`: Authenticated CRM routes (Dashboard, Students, Finance).
*   **Domain Mapping:**
    *   `agency.com` -> Points to `PublicController`.
    *   `portal.agency.com` -> Points to `StudentPortalController`.
    *   `app.agency.com` -> Points to `StaffController`.

#### 2.2 Performance & Caching (Critical)
Since the public traffic shares the database with the CRM, we must protect the database from load.
*   **Full Page Caching:** Implementation of `spatie/laravel-responsecache`.
    *   Public pages are generated ONCE and stored as static HTML in Redis.
    *   **Cache Busting:** When an Admin updates a "Service" in the backend, the system creates an Event (`ServiceUpdated`) which automatically clears the cache for the "Services" page.
*   **Asset Optimization:** All images uploaded to the CMS are auto-converted to WebP and resized into multiple breakpoints (mobile, tablet, desktop) using `spatie/laravel-medialibrary`.

---

### 3. DATABASE SCHEMA: THE CONTENT ENGINE

#### 3.1 Core CMS Tables
**cms_pages**
*   `id`, `title`, `slug` (e.g., `study-in-canada`), `layout_template` (e.g., `landing_page`, `standard`, `full_width`)
*   `meta_title`, `meta_description`, `og_image_path` (Social Share Image)
*   `is_published`, `published_at`
*   `content_schema` (JSON: Stores the order and configuration of blocks. E.g., `[{"type": "hero", "data": {...}}, {"type": "testimonials", "data": {...}}]`)

**cms_menus**
*   `id`, `name` (e.g., "Main Header", "Footer Links")
*   `items` (JSON: Recursive structure for dropdowns)

**cms_settings** (Global design)
*   `logo_path`, `favicon_path`
*   `brand_colors` (JSON: `primary`, `secondary`, `accent`)
*   `social_links` (JSON: Facebook, YouTube, Instagram URLs)
*   `contact_info` (JSON: Phone, Map Lat/Long, Address)

#### 3.2 The "Bridge" Tables (Connecting Ops to Web)
**success_stories** (The Proof)
*   `id`, `student_id` (FK to Students Table - The Source of Truth)
*   `public_title` (e.g., "How Rahim got into Oxford with a 6.0 IELTS")
*   `visa_scan_path` (Watermarked image)
*   `university_id` (FK), `country_id` (FK)
*   `counselor_id` (FK - "Mentored by...")
*   `is_featured_on_home` (Boolean)

**public_counselor_profiles** (The Team)
*   `user_id` (FK to Users Table)
*   `public_display_name`, `public_bio` (Rich Text)
*   `specializations` (JSON: ["UK Tier 4", "USA F1"])
*   `calendly_link` (or internal appointment link)
*   `is_visible`

**events** (Seminars/Webinars)
*   `id`, `title`, `slug`, `event_date`, `location_type` (Physical/Online)
*   `venue_address`, `webinar_link`
*   `capacity`, `registered_count`
*   `banner_image_path`

---

### 4. THE "LEGO" PAGE BUILDER (ADMIN UI)

We avoid the complexity of a "drag and drop" canvas. We use a **Stackable Block System**. The Admin selects a block type, fills in the fields, and stacks them.

**The Admin Workflow:**
1.  Go to CMS > Pages > Create New.
2.  Click **"Add Content Block"**.
3.  Choose from the library of 12 Pre-Built Components:

#### The Component Library (Blade Components)
1.  **The Hero (Impact Header):**
    *   Fields: Headline, Sub-headline, Background Image, Primary CTA Button (Link + Text), Secondary CTA.
2.  **The Stats Counter:**
    *   Fields: Dynamic Logic. (e.g., "Pull Total Visa Count from DB" + "Add Manual Buffer"). Displays "1,240+ Visas Granted" with counting animation.
3.  **The Success Carousel:**
    *   Fields: Filter by Country (e.g., "Show only UK stories"), Count (e.g., "Show last 5").
    *   *Logic:* Automatically pulls data from `success_stories`.
4.  **The Service Grid:**
    *   Fields: Select Services to display from Module 3.
    *   *Logic:* Renders cards with Icon, Title, and "Learn More" link.
5.  **The Team Spotlight:**
    *   Fields: Filter by Branch or Specialization.
    *   *Logic:* Renders counselor cards with "Book Appointment" buttons.
6.  **The University Finder:**
    *   Fields: Country Filter.
    *   *Logic:* Renders a searchable table of partner universities.
7.  **The Lead Capture Form:**
    *   Fields: Form Title, Hidden "Interest" Tag.
    *   *Logic:* Renders the Module 2 Lead Form.
8.  **The Testimonial Wall:**
    *   *Logic:* Masonry layout of alumni feedback.
9.  **The Video Embed:**
    *   Fields: YouTube/Vimeo ID.
    *   *Logic:* Lazy-loaded video player (doesn't slow down page load).
10. **The FAQ Accordion:**
    *   Fields: Repeater list of Questions & Answers.
11. **The Rich Text Block:**
    *   Fields: Full HTML editor for custom privacy policies, blog posts, etc.
12. **The Map Block:**
    *   Fields: Branch Selection.
    *   *Logic:* Renders Google Map pins for selected branches.

---

### 5. DYNAMIC CONTENT ENGINES (THE KILLER FEATURES)

#### 5.1 The Success Story Factory
*   **Trigger:** In the "Student War Room" (Module 5), the Application Stage moves to "Visa Approved."
*   **Prompt:** The Counselor sees a button: **"Publish Success Story"**.
*   **The Modal:**
    1.  **Photo:** Counselor uploads the student's photo or visa scan.
    2.  **Watermark:** System *automatically* overlays the agency logo on the image.
    3.  **Data:** System pre-fills University, Course, and Country from the application data.
    4.  **Quote:** Counselor types a quick quote from the student.
    5.  **Approval:** Clicks "Submit." The Marketing Manager gets a notification to "Approve & Publish."
*   **Result:** The website homepage is updated instantly with a new, verifiable success story.

#### 5.2 The "Smart" Counselor Routing
*   **Scenario:** A visitor is reading the "Study in Canada" page.
*   **The Sidebar:** The sidebar doesn't just show random contact info. It queries the `public_counselor_profiles` table for active staff with the tag "Canada Expert."
*   **The CTA:** "Talk to a Canada Specialist Now."
*   **The Action:** Clicking the button opens a WhatsApp chat directly with *that specific counselor* or books a slot on *their* Module 4 calendar.

#### 5.3 Event & Seminar Management
*   **Creation:** Admin creates "UK Spot Assessment Day" event.
*   **The Ticket:** When a student registers on the website:
    1.  They are created as a **Lead** in CRM (Source: "Event").
    2.  System generates a **PDF Ticket** with a QR Code.
    3.  Ticket is emailed/SMS'd to the student.
*   **The Event Day:**
    *   Receptionist uses the **Meridian Mobile App** to scan QR codes at the door.
    *   **Instant Update:** Lead status changes from "Registered" to "Attended" (Visitor).
    *   **Analytics:** Dashboard shows "Registrations vs. Actual Turnout %".

---

### 6. SEO & ANALYTICS SUITE

#### 6.1 Built-in SEO Intelligence
*   **Auto-Schema:** The system automatically injects JSON-LD Schema Markup.
    *   `Organization` schema on Home.
    *   `LocalBusiness` schema on Contact.
    *   `Event` schema on Seminar pages (makes events appear in Google "Events" tab).
    *   `Product` schema on University pages (displays star ratings in search results).
*   **Sitemap Automation:** `sitemap.xml` is regenerated nightly, including all active Services, Blogs, and University pages.

#### 6.2 UTM & Source Tracking
*   **The "Sticky" Cookie:** When a user lands on the site via a Facebook Ad (`?utm_source=facebook&utm_campaign=summer_promo`), the CMS stores these variables in a cookie.
*   **The Injection:** When they finally submit a Lead Form (even 3 pages later), these UTM parameters are injected hiddenly into the `leads` table.
*   **The ROI Report:** In Module 7 (Finance), you can run a report: "Revenue generated by Facebook Summer Promo Campaign."

---

### 7. THE FRONTEND UI/UX (VISITOR EXPERIENCE)

#### 7.1 Mobile-First "Thumb Design"
*   **Sticky Bottom Bar (Mobile):** On mobile screens, a permanent bar sits at the bottom:
    *   [📞 Call Now] | [💬 WhatsApp] | [Apply Online]
*   **Speed:** We aim for a Google PageSpeed score of 95+. We use "Lazy Loading" for images and defer all non-essential JavaScript.

#### 7.2 The "Am I Eligible?" Widget
Instead of a boring "Contact Us" form, we place an interactive widget on the Hero section.
*   **Input:** "I want to study [Masters] in [Canada] with a GPA of [3.5]".
*   **Logic:**
    *   If GPA < 2.0: "It might be difficult, but let's talk."
    *   If GPA > 3.0: "You are eligible! Book a priority consultation."
*   **Psychology:** This increases conversion rates by gamifying the lead capture.

#### 7.3 Localization
*   **English/Bangla Toggle:** Top right corner.
*   **Implementation:** Uses Laravel Localization. All static text is translatable. Dynamic content (Blogs) allows for dual-language entry in the Admin panel.

---

### 8. IMPLEMENTATION ROADMAP (CMS SPECIFIC)

**Sprint 1: The Foundation**
*   Setup Public Controller and View Layouts.
*   Implement `spatie/laravel-responsecache`.
*   Build the "Block System" database structure.

**Sprint 2: The Admin Editor**
*   Build the "Page Manager" in the Admin Dashboard.
*   Create the 12 Core Blade Components (Hero, Stats, Forms, etc.).

**Sprint 3: The Data Bridges**
*   Connect `Success Stories` to the frontend.
*   Connect `Counselor Profiles` to the frontend.
*   Connect `University Data` to the frontend.

**Sprint 4: Lead Capture & Events**
*   Build the "Smart Form" logic (UTM tracking, auto-assignment).
*   Build the Event Registration and QR Code generation system.

**Sprint 5: Polish & SEO**
*   Implement Schema Markup.
*   Mobile optimization (Sticky bars).
*   Performance audit (Image optimization).

---

You’re right to keep pushing on the “missing pieces” – these are the bits that make the system truly production‑grade in Bangladesh.

Because of the size, I’ll start by fully specifying **Module 17: WhatsApp Business Engine** at the same depth as your core modules. If this matches what you want, I can then do **Module 18 (Partner Portal)** and **Module 19 (Offline/PWA)** in separate replies, equally detailed.

---

# THE ULTIMATE EXPANSION

## WHATSAPP BUSINESS ENGINE  
**The Real-Time Conversation Layer for Bangladesh**

---

## Purpose & Position in the System

In the Bangladeshi context:

- Students respond faster on WhatsApp than email/SMS.
- Counselors already use personal WhatsApp numbers, creating data leaks, compliance issues, and zero auditability.
- Critical exchanges (documents, confirmations, reminders) happen *outside* the CRM.

**WHATSAPP BUSINESS ENGINE** brings WhatsApp into Meridian Unison as a **first-class communication channel**:

- All WhatsApp conversations are attached to Leads/Students.
- Counselors reply from within Unison; messages go out via WhatsApp Cloud API.
- The Workflow Engine (Module 13) can send WhatsApp templates automatically.

This module is not a “WhatsApp clone.” It is a **CRM-integrated communication layer**.

---

## Business Requirements

1. **Agency-Level WhatsApp Accounts**
   - Support **one or more** WhatsApp Business numbers per agency.
   - Map each number to a branch or function (e.g., “Dhaka Main,” “Chittagong Support”).

2. **Automatic Mapping to Leads/Students**
   - When a new WhatsApp message arrives:
     - If `phone` matches a Student/Lead → link conversation.
     - If not → create “WhatsApp Lead” and route to intake pod.

3. **24-Hour Session Compliance (Meta Rule)**
   - Free-form messages allowed only within 24 hours of user’s last message.
   - After 24 hours, only **approved WhatsApp templates** can be used to re-open the conversation.

4. **Central Shared Inbox**
   - Staff see **all conversations they are allowed to see**, with filters.
   - Individual counselors can focus on “My Conversations.”

5. **Workflow Integration**
   - Any event (Visa Approved, Payment Due, Appointment Reminder) can trigger a WhatsApp template send.

6. **Media & Documents Integration**
   - Images/pages received via WhatsApp can be stored directly as **Student Documents** (without manual download/upload).

7. **Audit & Reporting**
   - Every WhatsApp exchange is logged as a communication event on the student/lead timeline.
   - Reports on volume, response times, and outcomes.

---

## WhatsApp API Model & Configuration

### WhatsApp Cloud API Basics (Meta)

- WhatsApp Cloud API is hosted by Meta (no local hosting).
- Components:
  - `WABA` – WhatsApp Business Account (one per agency).
  - `Phone Number ID` – unique identifier for each WhatsApp number.
  - Access Token – used for authenticated API calls.
  - Webhooks – Unison will expose an endpoint to receive inbound messages and delivery receipts.

### WhatsApp Configuration in Unison

**whatsapp_channels** (one row per WhatsApp number)

- `id`
- `agency_id`
- `branch_id` (nullable; if null, it’s agency-wide)
- `channel_name` – “Dhaka Main WhatsApp”
- `phone_number` – e.g., “+8801712345678”
- `phone_number_id` – WhatsApp Cloud API ID (string)
- `waba_id` – WhatsApp Business Account ID
- `access_token` – encrypted string in DB (rotated manually when needed)
- `webhook_verify_token` – shared secret with Meta (to validate webhook)
- `default_assignment_pod_id` – optional FK to a stewardship pod (e.g., “WhatsApp Intake Pod”)
- `is_active` – bool
- `created_at`, `updated_at`

**Admin UI (Settings → Integrations → WhatsApp)**

- “Add WhatsApp Channel” form:
  - Phone Number, Phone Number ID, WABA ID, Access Token, Verify Token.
  - Assign to Branch, Optional Default Pod.
- “Test Connection” button:
  - Sends a test message to a configured test number; reports success/failure.

---

## Data Model for Conversations & Messages

### Conversation Abstraction

**whatsapp_conversations**

- `id`
- `agency_id`, `branch_id`
- `whatsapp_channel_id` – which number handled this conversation
- `customer_phone` – standardized full phone (E.164, e.g., +8801712345678)
- `student_id` (nullable) – linked if recognized as student
- `lead_id` (nullable) – linked if recognized as lead
- `session_start_at` – timestamp of latest user-initiated message
- `session_expires_at` – `session_start_at + 24 hours`
- `unread_count` – number of inbound messages not yet read by staff
- `assigned_to_user_id` (nullable) – which counselor/staff is “owner” of handling this chat
- `last_message_at` – latest message timestamp (any direction)
- `last_direction` – inbound/outbound
- `status` – Active, Dormant, Blocked
- `created_at`, `updated_at`

**Business Rules:**

- Only one **active conversation** per `customer_phone` per `whatsapp_channel`.
- If a second conversation exists, mark old as Dormant.

### Message Storage

**whatsapp_messages**

- `id`
- `whatsapp_conversation_id`
- `wamid` – Meta’s WhatsApp Message ID (for tracking status)
- `direction` – Inbound / Outbound
- `message_type` – text, image, document, audio, template, interactive
- `body` – text body (for text messages, template body after variable substitution)
- `media_url` – URL to stored media (in Unison, **not** Meta’s URL after download)
- `media_mime_type`
- `caption` – if media message has caption
- `template_name` – if outbound and type = template
- `status` – pending, sent, delivered, read, failed
- `sent_at`, `delivered_at`, `read_at`, `failed_at`
- `error_reason` – if failed
- `created_by_user_id` (nullable – for outbound from staff; null if system/workflow)
- `created_at`, `updated_at`

**Linking to CRM Activities**

Whenever a WhatsApp message is stored:

- A corresponding record in `communications` table (already in your spec) is created:
  - `communicable_type`: Lead/Student
  - `communicable_id`: student_id or lead_id
  - `communication_type`: WhatsApp
  - `direction`, `message_body`, timestamps

---

## Inbound Webhook Handling

### Webhook Endpoint

**URL Pattern:**

`POST /webhooks/whatsapp/{channel_token}`

- {channel_token} maps to `whatsapp_channels` row.

**Security:**

- Verify `X-Hub-Signature-256` using app secret.
- Check `webhook_verify_token` during initial verification.

### Inbound Flow

**Example Payload (simplified):**

```json
{
  "object": "whatsapp_business_account",
  "entry": [{
    "changes": [{
      "value": {
        "messages": [{
          "from": "8801712345678",
          "id": "wamid.HBgM...",
          "timestamp": "1716559700",
          "type": "text",
          "text": { "body": "Hi, I want to study in Canada" }
        }],
        "metadata": {
          "phone_number_id": "1234567890",
          "display_phone_number": "+8801711223344"
        }
      }
    }]
  }]
}
```

**Processing Steps:**

1. **Identify Channel:**
   - Use `phone_number_id` → find `whatsapp_channels` record.

2. **Normalize Customer Phone:**
   - From `from = "8801712345678"` → `+8801712345678`.

3. **Find or Create Conversation:**
   - Query `whatsapp_conversations` where:
     - `whatsapp_channel_id = this`
     - `customer_phone = this`
     - `status = Active`
   - If none → create new conversation.

4. **Link to Lead/Student:**
   - Check `students` table where phone/whatsapp_number = this number.
   - If not found, check `leads`.
   - If found, set `student_id` or `lead_id` on conversation.
   - If none found:
     - Create new `lead`:
       - `lead_source = "WhatsApp"`
       - `phone = normalized_number`
     - Assign default steward pod (Lead Intake).
     - Attach lead_id to conversation.

5. **Create whatsapp_messages Row:**
   - `direction = Inbound`
   - `type = text` (or image/document as per payload)
   - `body = "Hi, I want to study in Canada"`
   - `wamid` set, `status = delivered` (since inbound)

6. **Update Conversation Metadata:**
   - `session_start_at = now`
   - `session_expires_at = now + 24h`
   - `last_message_at = now`
   - `unread_count += 1`

7. **Create Communication Log:**
   - `type = WhatsApp`, `direction = Inbound`, link to Lead/Student.

8. **Notify Staff:**
   - If `assigned_to_user_id` is set:
     - Send notification to that user.
   - Else:
     - Notify default pod responsible (e.g., WhatsApp Intake).

---

## Outbound Message Sending (Manual)

### From Student/Lead Detail Page

In the Student War Room:

- Add “Send WhatsApp” button next to “Send Email”/“Send SMS.”

**Send WhatsApp Modal:**

1. **Mode Selection:**
   - “Free Form Message” (if session window OPEN).
   - “Template Message” (always available, but required if window CLOSED).

2. **Free Form Content:**
   - Textarea (max 1000 chars).
   - Emoji support.
   - Attachment option (image/document) – triggers media upload and sending.

3. **Template Content:**
   - Dropdown: Approved templates list (fetched from `whatsapp_templates`).
   - For selected template:
     - Show preview with variables placeholders.
     - Inputs for variables (e.g., {{1}} = student.first_name, {{2}} = visa_type).
     - Pre-fill from student data where possible.

4. **Channel Selection:**
   - If multiple WhatsApp numbers configured:
     - Dropdown: “Send from Dhaka Main,” “Send from Sylhet Branch.”

5. **Send Button:**
   - On click:
     - Creates `whatsapp_messages` row with `status = pending`.
     - Queues job that:
       - Calls WhatsApp Cloud API `/messages`.
       - On success: updates `status = sent`, `sent_at`.
       - On delivery/read: webhook will update.

---

## Session Window & Template Enforcement

### Determining Window State

For each conversation:

- `now <= session_expires_at` → **Open Window**.
- `now > session_expires_at` → **Closed Window**.

**UI Behaviour:**

- **Open:**
  - Text input enabled.
  - Hint: “You can send free-form messages for the next X hours.”

- **Closed:**
  - Text input disabled (gray, with tooltip).
  - Button: “Send Template to Reopen Conversation.”

### Template Management

**whatsapp_templates Table:**

- Synced manually from Meta or via an "Import Templates" feature.
- Fields:
  - `meta_template_id`, `name`, `language`, `status`, `category`, `components`.

**Admin UI (Settings → WhatsApp → Templates):**

- List of templates (name, language, status).
- Each template:
  - Preview of header/body/footer.
  - Example: 
    - Body: "Hi {{1}}, your payment of {{2}} BDT is due on {{3}}."

**Workflow Integration:**

- In Workflow Builder (Module 13), “Send WhatsApp Template” is an Action:
  - Select Channel
  - Select Template
  - Map variables from entity:
    - {{1}} = student.first_name
    - {{2}} = invoice.total_amount
    - {{3}} = invoice.due_date

---

## Shared Inbox UI (Team Management)

**Page:** `/communications/whatsapp`

**Filters at Top:**

- Channel: All / Dhaka / Chittagong
- Assigned To: Me / Unassigned / Specific user
- Has Unread: Yes/No
- Status: Active / Dormant

**Left Pane: Conversation List Items:**

Each item shows:

- Name: If student linked → Student Name. If lead → Lead Name or “+88017…”
- Chip for entity type: Student / Lead / New
- Last message: truncated
- Badge: “2 unread”
- Timer: “3h left” (until session closes)

**Assign/Reassign Buttons:**

- From list item dropdown:
  - “Assign to Me”
  - “Assign to [User…]”
- Stewardship concept:
  - For conversation tasks, we also use stewardships (optional).

---

## Media & Document Integration

### Inbound Media Storage

When WhatsApp sends an image/document:

1. Meta sends a media `id` in the message payload.
2. Unison makes an authenticated HTTP GET to fetch the media file.
3. File saved under `/storage/whatsapp/{channel_id}/{conversation_id}/{wamid}.{ext}`.
4. `whatsapp_messages.media_url` points to local storage path.

### “Save to Student Documents” Workflow

In the chat UI, on image/document:

- Right-click (desktop) or long-press (mobile) → context menu:
  - “Save as Student Document”
- Modal:
  - If conversation has `student_id`:
    - Show dropdown: Document Type (Passport, Transcript, Bank Statement, etc.)
    - Optional note: “Uploaded via WhatsApp on 20 Jan”
  - On Save:
    - Create `documents` record:
      - `documentable_type = 'App\Models\Student'`
      - `documentable_id = student_id`
      - `file_path = media_url`
      - `document_category` as selected
      - `uploaded_by_student_id` = student_id (source)
    - Update timeline: “Document from WhatsApp saved as Bank Statement.”

---

## Reporting & Analytics

### Conversation Metrics

**Report:** Communications → WhatsApp Report

- Filters:
  - Date range
  - Branch
  - Channel
  - Counselor / Staff
- Metrics:
  - Total conversations started.
  - Avg. response time (time between inbound and first outbound reply).
  - Conversations per counselor.
  - Leads created from WhatsApp.
  - Conversion rate: WhatsApp leads → Students.

### Template Performance

- For each template:
  - How many times sent.
  - Bounce/failure rate.
  - Subsequent actions (e.g., payment made within 48h after reminder template).

---

## 17.10 Permissions & Security

**Permissions:**

- `view_whatsapp_inbox` – can view all conversations.
- `reply_whatsapp_messages` – can send replies.
- `send_whatsapp_templates` – can send template messages (higher permission).
- `configure_whatsapp_channels` – admin-only.

**Data Privacy:**

- WhatsApp messages included in communication logs (auditable).
- Deletion rules:
  - Messages cannot be edited after sent.
  - Deletion is soft-delete (retain for audit, hide in UI).

---

## PARTNER / SUB-AGENT PORTAL  
**A Complete Spec for B2B Referral Management**

---

## Purpose & Role in Meridian Unison

Large Bangladeshi consultancies rarely grow only via direct walk-ins. They rely heavily on:

- Local teachers/tuition centers in cities like Rajshahi, Khulna, Barishal.
- Smaller one-room consultancies that don’t have direct university relationships.
- Overseas alumni or “uncles” referring cousins.

These **sub-agents / partners** need:

- A simple, secure way to submit leads.
- Transparent visibility into “what happened to my student?”
- Reliable, auditable commission tracking and payouts.

Module 18 delivers a **dedicated Partner Portal** that plugs into the core Unison engine:

- Creates a B2B acquisition channel.
- Reduces manual WhatsApp/phone status updates to partners.
- Brings the partner commission layer into the same commission engine used for staff.

---

## Personas & Core Use Cases

### Personas

1. **Partner Principal (Agency Owner/Referrer)**
   - Owns a local counseling shop or coaching center.
   - Refers students to your agency.
   - Wants: visibility+trust, clear commissions.

2. **Partner Staff (Counselors working under principal)**
   - Enters leads, uploads documents on behalf of students.

3. **Internal Partner Manager (Your staff)**
   - On your side: monitors partner performance.
   - Handles disputes, approves payouts, manages commission rates.

4. **Finance Manager (Internal)**
   - Processes partner payouts (bank transfer, bKash).
   - Needs accurate, auditable commission statements.

---

## Authentication & Architecture

### Separate Guard & Entry Point

- Partner Portal is a separate front door:
  - Example: `partners.agency.com` or `agency.com/partners/login`
- Uses its own guard (e.g., `partner_web` in Laravel terms).
- UI is simpler than staff portal, tuned for semi-technical users.

### Partner Identity Model

We distinguish:

- **Partner Organization** – the business entity that gets paid.
- **Partner User** – individual staff belonging to that partner.

This allows:

- One school/agency to have multiple staff logins.
- Commission aggregated per organization.

---

## Data Model

### Partner Organizations

**partners** table

- `id`
- `agency_id` – your agency (important for multi-tenant future)
- `partner_code` – auto-generated, e.g. `PRT-DKA-001`
- `name` – “Rajshahi Student Center”
- `type` – Tuition Center, Sub-Agency, Alumni, Individual Referrer
- `trade_license_no` (optional)
- `tax_id` / TIN (if registered)
- `contact_person_name`
- `contact_email`
- `contact_phone`
- `address`
- `city`, `district`, `country` (defaults Bangladesh)
- `status` – Active, Suspended, Inactive
- `logo_path` (optional)
- `joined_date`
- `remarks` (internal notes by your Partner Manager)
- `created_at`, `updated_at`

### Partner Users

**partner_users** table

- `id`
- `partner_id` (FK to partners)
- `name`
- `email` (login ID; unique per partner, not global)
- `phone`
- `role` – Owner, Staff (for partner portal RBAC)
- `password` (hashed)
- `last_login_at`
- `is_active`
- `created_at`, `updated_at`

Portal permissions are simple:

- Partner Owner:
  - Full access to all portal sections.
- Partner Staff:
  - Limited: can add leads, upload docs, view only those they created (or all of partner’s – configurable).

### Partner Agreement & Commission Terms

**partner_agreements** table

- `id`
- `partner_id`
- `agreement_title` – e.g. “Standard UG Referral Agreement – 2025”
- `effective_from`, `effective_to` (nullable for open-ended)
- `commission_model` – Flat, Percentage, Tiered, Per Country
- `commission_currency` – BDT (primarily)
- **For Flat Model:**
  - `flat_amount_per_student`
- **For Percentage Model:**
  - `percentage_of_service_fee` – e.g., 20 (%)
- **Optional Conditions JSON (for more complex rules)**:
  - Example structure:
    ```json
    {
      "by_country": {
        "UK": {"type": "percentage", "value": 15},
        "Canada": {"type": "flat", "value": 10000}
      },
      "min_service_fee": 50000
    }
    ```
- `payout_terms` – text: “Payable after student visa approved and 50% of fee received”
- `notes` – internal (e.g., negotiated exceptions)
- `is_active`
- `created_at`, `updated_at`

### Partner-Linked Leads & Students

We must link partners to leads/students at the DB level.

Add to **leads** table:

- `partner_id` (nullable)
- `partner_user_id` (nullable)
- `partner_reference_code` – if partner has an internal ref code

Add to **students** table:

- `partner_id` (nullable)
- `partner_user_id` (nullable)
- `partner_conversion_source` – e.g., "Direct Partner Referral", "Partner Upgraded Lead"

Rules:

- If a Lead has `partner_id`, and that Lead converts to Student, the Student inherits `partner_id` and `partner_user_id`.

### Partner Commission Tracking

We leverage the existing commission engine (Module 8), but add partner-specific records.

**partner_commissions** table

- `id`
- `partner_id`
- `student_id`
- `agreement_id` (FK to partner_agreements)
- `base_amount` – underlying reference amount (e.g., service fee used for calculation)
- `calculation_model_snapshot` (JSON) – store how this commission was calculated at the moment (for audit)
- `commission_amount` – amount due to partner
- `currency`
- `status` – Pending, Approved, Locked, Paid, Cancelled, Clawed Back
- `eligible_at` – date when commission became eligible (e.g., visa approved date)
- `approved_at`
- `paid_at`
- `notes` – internal notes (e.g., partial clawback reason)
- `created_at`, `updated_at`

**partner_payouts** table

- `id`
- `partner_id`
- `payout_code` (e.g., `PO-PRT-2025-001`)
- `amount`
- `currency`
- `method` – Bank Transfer, bKash, Cash
- `destination_details` (JSON) – bank account, bKash number, etc.
- `status` – Requested, Under Review, Paid, Rejected
- `request_date`
- `processed_by_user_id`
- `processed_at`
- `notes`
- `created_at`, `updated_at`

**partner_commission_payout_items** table

- `id`
- `payout_id`
- `commission_id` (FK to partner_commissions)
- `amount_applied` – typically equals commission_amount, but supports partial

---

## Partner Onboarding & Approval

### Registration Workflow

**Public Registration Page:**

- URL: `agency.com/partners/apply`
- Fields:
  - Business Name, Type, Contact Person
  - Email, Phone, Address, City/District
  - Description (who they are, how many students they refer yearly)
  - Attachments: trade license (optional at MVP)

**Flow:**

1. Partner submits form.
2. Creates:

   - Pending `partners` record (status = Pending Review).
   - Notification to internal Partner Manager.

3. Partner Manager reviews:
   - Calls/verifies.
   - Sets commission terms (`partner_agreements` record).
4. On approval:
   - Partner status → Active.
   - Create initial `partner_user` as Owner.
   - Send “Welcome Email” with portal credentials.

**Alternative:** Internal-only creation, no public registration.

---

## Partner Portal – UX & Features

### Login & Security

- URL: `partners.agency.com/login`
- Fields: Email, Password
- Forgot Password: Sends email reset link.
- 2FA: Optional for partner owners.

Separate guard – no access to main CRM via these credentials.

### 18.5.2 Navigation Structure

Top nav or sidebar (mobile-friendly):

1. **Dashboard**
2. **My Leads**
3. **My Students**
4. **Earnings & Payouts**
5. **Resources**
6. **Profile & Settings**
7. **Support / Contact Us**

---

### Partner Dashboard

**Key Cards:**

1. **Referrals Summary (This Year)**
   - Leads Submitted: 35
   - Students Enrolled: 8
   - Visa Approved: 5
   - Conversion Rate: 22.8%

2. **Earnings Overview**
   - Total Commission Earned: ৳ 95,000
   - Paid to Date: ৳ 60,000
   - Pending Commission: ৳ 35,000
   - “Request Payout” button

3. **Recent Activity**
   - “Rahim Ahmed – Visa Approved – Commission ৳ 10,000 added (Pending)”
   - “Sadia Khan – Enrolled – Commission estimate ৳ 7,500 created”

4. **Status Summary**
   - Leads by Stage: New, Contacted, Converted, Rejected
   - Students by Stage: Application, Visa, Traveled

---

### Lead Creation (Partner Side)

**Page:** My Leads → “Add New Lead”

Form is simplified vs internal staff:

- Basic Info:
  - Name
  - Email
  - Phone (required)
  - City/District
- Academic:
  - Highest qualification
  - Approx GPA
- Interest:
  - Destination country (select)
  - Intended Intake
- Documents (optional but encouraged):
  - Passport scan
  - Transcripts
- Notes:
  - “Any special conditions / background?”

**Duplicate Check:**

Upon submit:

- System checks if any lead/student exists with same phone/email (fuzzy match).
- If match found:
  - Show message: “A record with this phone/email already exists. This lead cannot be claimed.”
  - Optionally: “Submit as potential claim” → triggers an internal review (advanced).

If no match:

- Create Lead:
  - `lead_source = "Partner"`
  - `partner_id`, `partner_user_id` set.
- Assign to internal Lead Intake Pod.
- Partner sees this lead in “My Leads” with status “Submitted”.

**Note:** Partner cannot choose internal counselor; routing handled by your internal logic.

---

### My Leads (Partner View)

**Columns:**

- Lead ID (delta-coded or masked, e.g., L-023 not full CRM ID)
- Student Name
- Email
- Phone
- Destination
- Status:
  - New, Under Review, Rejected, Converted to Student
- Last Updated
- Actions:
  - View
  - Upload/Add Document
  - Add Note (public, partner-side only)

**Lead Detail (Partner):**

- Read-only view of basic lead fields.
- Internal notes not shown.
- Partner notes section (private to partner + internal staff; not student).

Status transitions visible to partner:

- “Under Review”
- “Qualified – Will be processed”
- “Rejected – Not eligible / Duplicate / Already working with us (reason visible at high level)”
- “Converted to Student – Now in My Students”

---

### My Students (Partner View)

Once a referred lead becomes a student:

- Appears in “My Students” list.

**Columns:**

- Student Name
- Destination Country
- Intake
- Overall Status:
  - Application in Progress
  - Visa Lodged
  - Visa Approved
  - Visa Rejected
  - Completed (Traveled / Alumni)
- Commission Status:
  - Not Eligible Yet
  - Eligible (Pending Approval)
  - Approved
  - Paid
- Last Activity (relative date)

**Student Detail (Partner):**

Privacy is crucial: partner sees **only what they need**, not internal business secrets.

**Sections:**

1. **Basic Profile:**
   - Name, City, Destination, Intake.
   - Internal student code (if you want to show).

2. **Status Timeline (Sanitized):**
   - Events such as:
     - “Documents Verified”
     - “Application Submitted to Univ of Toronto”
     - “Offer Received”
     - “Visa Lodged”
     - “Visa Approved”
   - Each with date.
   - Internal notes hidden.

3. **Commission Block:**
   - Commission Model: “Flat ৳ 10,000 per enrolled student” (or calculated %)
   - Base Amount (if allowed): e.g., Service Fee = ৳ 1,50,000 (optional – you decide if partner sees this)
   - Commission Amount: ৳ 10,000
   - Current Status:
     - Not Eligible Yet
     - Eligible from 10 Mar 2025 (Visa Approved)
     - Approved by Finance on 15 Mar 2025
     - Paid in Payout #PO-PRT-2025-002 on 20 Mar 2025

4. **Communication:**
   - Optionally: “Send Message to Agency” (for questions about student).
   - This creates a ticket or sends an internal note.

---

## Commission Logic & Lifecycle

### When Commission Becomes Eligible

Configurable in Settings → Partners → Commission Rules:

Examples:

- **Model A:** Eligible when:
  - Student status = “Visa Approved”
  - AND total student payments received ≥ X% of service fee.

- **Model B:** Eligible when:
  - Student status = “Enrolled” (post 1st installment)
  - No further condition.

**Implementation:**

- On relevant events (status/financial conditions), system checks:

  - Is this student linked to a `partner_id`?
  - Is there an active `partner_agreements` record?

- If yes:

  - Compute `base_amount` (service fee or custom logic)
  - Apply commission model (flat/percentage/by country)
  - Create `partner_commissions` record with:
    - `status = Pending`
    - `eligible_at = now`
    - `commission_amount` calculated

- Finance/Partner Manager can then review and set to `Approved`.

### Integration with Main Commission Engine

You already have commission splits for staff (counselor, tele-counselor, branch manager).

Two design options:

1. **Option 1 (Simpler):** Partner Commission is a separate track.
   - Staff commissions & partner commissions are independent.
   - Partner commission is “cost” booked in finance, not part of internal revenue split.

2. **Option 2 (Integrated):** Treat partner as a special “steward.”
   - Add a role: “Partner Steward” in stewardship engine.
   - Commission splits include partner as a participant (e.g. 20% to partner).
   - More complex but unifies logic.

**Recommendation:** Start with **Option 1**. Keep partner commissions separate from staff splits for clarity.

---

## Payout Request & Processing

### Partner Wallet

In Portal: Earnings & Payouts → “Wallet”

- Shows:
  - Total Earned (Lifetime)
  - Total Paid
  - Current Available Balance (sum of all `partner_commissions` with status Approved & not yet in a Paid payout)

List of all commissions:

- Student Name, Visa Approved Date, Commission Amount, Status, Linked Payout (if any).

### Payout Request Flow

1. Partner clicks “Request Payout.”
2. Modal:
   - Amount to withdraw: default = Full available balance (or allow partial).
   - Select Payout Method: Bank / bKash.
   - Fill Bank A/C or bKash Number (if not already stored).
3. On Submit:
   - Create `partner_payouts` record with status = Requested.
   - Associate relevant `partner_commissions` via `partner_commission_payout_items`.
   - Notify Finance Manager internally.

**Finance Processing (Internal):**

- Finance → Partner Payouts List:
  - See all requests, with details.
- Click payout:
  - Verify bank/bKash details.
  - Make external payment (via bank app/bKash merchant app).
  - In Unison: Mark as `Paid`.
  - Enter transaction reference (e.g., Bank Tnx ID, bKash TrxID).
- System:
  - Updates `partner_commissions` status = Paid.
  - Sends email/SMS + portal notification to partner.

---

## Duplicate Lead & Dispute Handling

### Duplicate Prevention

When partner tries to submit lead:

- Based on phone/email, system checks:
  - Existing Lead with `lead_source` ≠ "Partner" OR existing Student.

**If match:**

- Show:

  > “We’re already working with this student directly or via another partner, so this lead cannot be registered under your account.”

- Option (advanced): “Submit Claim”:
  - Partner may claim with evidence that they referred this student first.
  - Creates a `partner_lead_disputes` record for internal resolution.

**partner_lead_disputes** table

- `id`, `partner_id`, `student_id` or `lead_id`, `dispute_reason`, `evidence_documents`, `status` (Open, Resolved – Approved/Rejected), `resolution_notes`

Partner manager reviews and either:

- Approves: Link partner → Student, generate commission.
- Rejects: Maintain current link.

### Manual Linking (Internal)

Internal staff can:

- Link an existing student/lead to a partner (if partner brought them originally but data came from another channel).
- Add reason (for audit).

---

## Permissions & Security Boundaries

**Partner User (Portal):**

Can:

- View & create leads linked to their partner.
- View referred students & high-level statuses.
- View only their own commissions & payouts.
- Upload documents for their leads/students.
- View partner-wide stats (if Owner).

Cannot:

- See other partners’ data.
- Access internal CRM, finance, or HR data.
- See internal notes, staff commissions, or exact profit margins.

**Internal Users:**

Existing role/permission system controls:

- Who can view/manage partners.
- Who can approve commissions.
- Who can trigger payouts.

---

## Reporting & Analytics (Internal View)

**Reports:**

1. **Partner Performance Report**
   - By Partner:
     - Leads Submitted
     - Students Enrolled
     - Visa Success Rate
     - Revenue Attributed
     - Commission Paid
   - Useful to see which partners are valuable vs. high-effort/low-return.

2. **Partner Commission Liability Report**
   - Total commissions accrued (by partner, by period).
   - Paid vs. Pending.
   - Helps cash flow planning.

3. **Partner Conversion Funnel**
   - For each partner:
     - Leads → Qualified → Enrolled → Visa Approved.

4. **Top Partners Leaderboard**
   - Highest revenue partners.
   - Most consistent.

---

## Resources Section (Optional but Valuable)

In Partner Portal: “Resources” tab:

- Downloadable marketing materials:
  - PDFs about countries, services.
  - Approved banners & logos (to use in their local marketing).
- Training videos:
  - “How to qualify a lead”
  - “What documents to collect”
- News updates:
  - Commission changes.
  - New university partnerships.

---

## Integration with Automation Engine (Module 13)

Examples:

1. **When Partner Submits Lead:**
   - Trigger: Partner Lead Created.
   - Actions:
     - Send partner confirmation email.
     - Notify internal intake pod.
     - If no action in 24h → notify Partner Manager.

2. **When Student Visa Approved (Partner Student):**
   - Trigger: Student Status = Visa Approved AND student.partner_id IS NOT NULL.
   - Actions:
     - Create partner_commission entry.
     - Send partner “Congratulations, commission eligible” message.
     - Add to partner “Success Stories” count.

3. **When Partner Commission Paid:**
   - Trigger: partner_payout status = Paid.
   - Actions:
     - Send confirmation email to partner with statement PDF.
     - Update internal financial records.

---

## OFFLINE & PWA RESILIENCE  
**Keeping Meridian Unison Working in Bangladeshi Conditions**

---

## Purpose & Context

In Bangladesh, operations are frequently affected by:

- Power cuts and generator switchovers.
- Fluctuating mobile data or weak Wi-Fi (especially at education fairs, hotel venues, small town branches).
- ISP glitches (packet loss, DNS failures).

Without offline resilience:

- Leads collected at fairs are lost if connectivity drops mid-form.
- Visitor check-in halts when the receptionist’s internet hiccups.
- Counselors cannot access student info during key meetings if net drops.

**Module 19** ensures Meridian Unison remains usable and safe under low or no connectivity, especially for:

- Education fairs (high lead volume, poor internet).
- Branch front desks (visitor check-in, attendance).
- Counselors on laptops in client locations or coaching centers.

This is accomplished by:

- Turning Unison into a **Progressive Web App (PWA)**.
- Implementing **offline queues** for critical information capture.
- Providing a clear UX to staff and students about offline/online status.

---

## Scope of Offline Support

We do not make the entire system fully offline. Instead, we identify **critical journeys** that must never fail:

1. Fair & Marketing:
   - Capture new Leads (including minimal details).
2. Front Desk:
   - Visitor Check-in (existing Visitors and Students).
3. Counselor:
   - Access to basic student profiles already loaded during this session.
   - Saving consultation notes offline if needed.
4. Internal:
   - Simple task creation (linked to students) while offline.

Non-critical modules (reports, heavy analytics, CMS editing, etc.) can remain online-only.

---

## Offline UX Model

### Connection State Indicators

Across all web UIs (staff app, partner portal, student portal):

- A **global connection banner** is shown at the top of the viewport.

States:

1. Online (Green):
   - Banner hidden most of the time.
   - Optional small green dot in header.

2. Offline (Red):
   - Red banner fixed at top:
     - Text: “You are offline. Changes will be saved locally and synced when connection returns.”
   - Some controls disabled (e.g., live search), but critical forms enabled with offline queue.

3. Syncing (Amber/Yellow):
   - When device comes back online and sync begins:
     - Amber banner: “Reconnecting… Syncing X pending changes…”
   - Progress indicator shows items syncing.

4. Sync Complete (Green brief flash):
   - Brief message: “All offline changes synced successfully.”
   - Then returns to normal state.

Visual priority: This banner is always visible when offline or syncing.

### Offline-Safe Components

We explicitly mark some interfaces as “Offline-Safe” in design:

1. **Quick Lead Form:**
   - Minimal fields: Name, Phone, Interested Country, Notes.
   - Designed to be used at education fairs.

2. **Visitor Check-in Form:**
   - Search by phone or partial name.
   - If student already seen in current session, can be checked in offline.
   - If new visitor: simple Visitor record queued.

3. **Basic Student Snapshot Cache:**
   - When counselor opens a student profile online, a slim summary is cached locally for offline viewing:
     - Name, phone, email, destination, current stage, next appointment date, key notes (trimmed).

4. **Consultation Notes Draft:**
   - Counselor can type notes on student’s page even if offline.
   - Notes are stored in offline queue and later posted to timeline.

---

## PWA Architecture & Components

### Web App Manifest

A **manifest file** defines:

- App Name: “Meridian Unison”
- Short Name: “Unison”
- Icons: Multiple sizes (192x192, 512x512) PNG or WebP.
- Theme Color: Primary brand color.
- Background Color: White.
- Start URL:
  - For staff: `/app/dashboard`
  - For student portal: `/portal/dashboard`
- Display Mode: `standalone` (looks like a native app when “installed” on Android/iOS home screen).

Users can:

- “Add to Home Screen” to have Unison behave like an installed app.

### Service Worker Responsibilities

A service worker is a background script (registered by the browser) that:

- Intercepts network requests.
- Decides whether to:
  - Serve from cache.
  - Go to network.
  - Store requests for later (offline queue).

Core strategies:

1. **App Shell Caching:**
   - HTML shell, CSS, JS bundles cached during first install.
   - On subsequent visits, the shell loads from cache instantly, even offline.

2. **Static Asset Caching:**
   - Logos, icons, fonts, and static images are cached with long lifetimes.
   - Cache versioning used to invalidate old assets on deploy.

3. **API Call Interception:**
   - For certain API endpoints (e.g., posting leads, visitors), service worker stores the request in a local “Outbox” when offline instead of failing.

4. **Background Sync:**
   - When connectivity returns, service worker replays queued requests in order.

### Local Storage Technology Choice

We need:

- Reliable storage larger than localStorage (5MB limit).
- Structured query-like capabilities.

Use **IndexedDB** under the hood, wrapped by a small abstraction layer. The implementation details can be done with a wrapper library, but in spec:

Local structures:

- `offline_outbox` – queue of operations to sync.
- `cached_students` – recently viewed student snapshots.
- `cached_leads` – optionally, recent lead list for fair mode.

---

## Offline Data Structures (Client-Side)

We define logical “records” stored in IndexedDB. Not code, but conceptual.

### Offline Outbox Record

Fields:

- Unique client-side ID (local operation ID).
- Entity type: `lead`, `visitor`, `consultation_note`, `task`.
- HTTP method: `POST`, `PUT`, `PATCH`.
- API endpoint path: for example: `/api/leads`, `/api/visitors/checkin`.
- Payload: JSON representing the body (fields/values).
- Created at: local timestamp.
- Last attempted at: optional.
- Attempt count: integer to avoid infinite retries.
- Status: `pending`, `in_progress`, `synced`, `failed`.

Constraints:

- Only store minimal necessary PII.
- Protect with simple obfuscation/encryption if required by policy.

### Cached Student Snapshot

Fields:

- Student ID.
- Name.
- Phone.
- Email.
- Destination country.
- Intake.
- Current stage.
- Last updated on server.
- Last synced at (local).
- Key fields only; no sensitive documents.

Stored in `cached_students` store keyed by `student_id`.

For fairness; we do not store full documents or large notes offline by default to limit exposure.

---

## Critical Offline Use Cases (Flows & UX)

### Education Fair – Lead Capture Offline

**Scenario:**

- Counselors at a fair in a hotel hall.
- Mobile hotspot shared; connection unstable.

**Workflow:**

1. Counselors open “Fair Mode” in app:
   - `/fairs/quick-leads` (internal page).
   - Shows simplified, high-contrast lead capture form optimized for tablets/phones.

2. They enter minimal data:
   - Name, phone, interested country, intake, quick note.

3. Network Event:

   - If online:
     - Form submits normally via API.
     - Lead created on server.
     - Local “lite” copy stored for quick viewing if needed.

   - If offline:
     - Service worker intercepts the POST.
     - Does not try to send over network.
     - Instead, adds an entry to `offline_outbox`:
       - type: lead
       - endpoint: `/api/leads`
       - payload: form data.
     - UI shows:
       - “Saved offline. Will sync automatically when back online.”
     - The form resets for the next visitor.

4. Back Online:

   - When connectivity returns, service worker:
     - Iterates over `offline_outbox` items with type lead and status pending.
     - Posts them to `/api/leads`.
     - On success:
       - Marks `offline_outbox` entry as `synced`.
       - Receives lead ID from server.
       - Optionally, stores mapping `local_operation_id → lead_id`.
   - Dashboard for intake team:
     - “X offline leads synced from Fair Mode.”

**Staff Feedback:**

- At the end of the fair, manager can see “Total leads captured: 180 (150 live + 30 offline synced)”.

### Reception – Visitor Check-In Offline

**Scenario:**

- Branch receptionist is checking in visitors.
- ISP goes down for 10 minutes.

**Workflow:**

1. Reception screen: “Visitor Check-in” page already open.
2. They enter visitor’s phone or name:
   - If student profile was recently viewed on this device:
     - Their snapshot is in `cached_students`.
     - Reception can see mini profile offline (last synced data).
   - For new walk-ins:
     - Minimal fields: Name, phone, purpose (e.g., “USA consultation”).

3. Submit:

   - If online:
     - Standard flow: `/api/visitors/checkin`.
     - Notifications triggered to Success Pod.

   - If offline:
     - Service worker queues a record:
       - entity type: visitor
       - endpoint: `/api/visitors/offline-checkin` (or same as normal).
     - UI:
       - Shows local check-in confirmation:
         - “Checked in (Pending Sync). Please inform counselor manually if urgent.”
       - Displays a list of “Pending Check-Ins (Offline)” on screen.

4. Once online:

   - System syncs check-ins in order.
   - For each:
     - Creates Visitor in DB.
     - Backfills waiting time if necessary based on local timestamp.
     - Sends delayed arrival notifications to pods (if still relevant).

### Counselor – Student Profile & Notes Offline

**Scenario:**

- Counselor visits a coaching center or meets student in a cafe.
- Network drops temporarily.

**Workflow:**

1. Before going offline:
   - Counselor opens student profiles while online.
   - Each profile loads details and is cached in `cached_students`.

2. When offline:
   - Counselor revisits student list:
     - Student avatars, names, and status available for cached students.
     - Clicking a cached student opens an **Offline Profile View**:
       - Label: “Offline snapshot – last updated on {date/time}”
       - Shows basic details and last known stage.

3. Consultation Notes:

   - Counselor enters text note in “Add Note” area.
   - If offline:
     - Local entry created in `offline_outbox` with type `consultation_note`, endpoint `/api/students/{id}/notes`.
   - Notes appear immediately in UI as “Pending Sync” (grayed, with icon).
   - When online:
     - Notes are synced and become normal timeline entries.

---

## Conflict Resolution Strategy

### Types of Conflicts

1. **Same Record Updated Both Locally and on Server:**
   - Example: Counselor edits a student’s phone offline, but phone changed by another staff member online.

2. **Out-of-Order Operations:**
   - Example: Offline check-in attempts to create visitor for a lead that was converted to student while offline.

### Simplified Strategy (Recommended)

For this system, to avoid complexity:

- Prefer **append-only actions** offline:
  - Create new leads.
  - Create visitors.
  - Add new notes.
  - Not editing/deleting existing critical records offline.

Where edits are unavoidable, apply:

- **Last Write Wins**:
  - Server accepts the last received update as source of truth.
  - But logs conflict in an **Audit Log** for review.

**AuditLog Example Fields:**

- Entity type, entity id.
- Local timestamp vs server timestamp.
- Original server values vs offline-updated values.
- User who performed offline action.

Partner or Manager can review these and manually correct important mismatches.

---

## Security & Privacy for Offline Data

Offline storage is on the client device, which might be:

- Shared office PC at reception.
- Counselor’s personal laptop or tablet.
- Tablet used at fairs.

To mitigate risk:

1. **Minimal Data Storage:**
   - Only store what is needed for offline operation.
   - No long-term caches for full student records or financials.
   - No storing of sensitive docs like bank statements offline.

2. **Auto-Expiration:**
   - Cached offline data has a TTL:
     - Example: `cached_students` entries older than 3 days are purged.
     - `offline_outbox` entries synced or older than 7 days are purged.

3. **Local Encryption (Optional, Advanced):**
   - For very sensitive setups, payloads in the outbox and cached data can be encrypted with a symmetric key derived from user credentials.
   - Tradeoff: Adds complexity; may be optional in first version.

4. **User Logout Behavior:**
   - On explicit logout:
     - Optionally clear all offline cache (for shared devices).
     - Or keep fair mode leads if device is dedicated.

5. **Device Trust Policy:**
   - Admin can flag which devices are “Trusted” vs “Shared”:
     - Staff marking device as “Shared Office Device”:
       - Forces offline data purge on each logout or after 2 hours idle.
     - Personal devices may retain some cache for better UX.

---

## PWA & Offline: Implementation Phases

### Phase 1 – PWA Shell & Basic Caching

- Add Web App Manifest.
- Implement Service Worker to cache:
  - CSS, JS, fonts, logos.
  - Key route templates (dashboard, lead form, visitor check-in page).
- Support “Add to Home Screen” for staff and student portal.

### Phase 2 – Offline Queue for Critical Forms

- Identify 2-3 forms:
  - Quick Lead Form (Fair Mode).
  - Visitor Check-in Form.
  - Consultation Note Form (student page).
- Implement client-side Outbox logic:
  - Intercept POSTs when offline.
  - Save payload + endpoint locally.
  - Sync on reconnect.
- Add clear UI warnings/badges for “Pending Sync” items.

### Phase 3 – Read-Only Caching for Profiles

- Implement `cached_students`:
  - Save basic snapshot when student detail is viewed.
  - Show offline snapshot when offline.
- Add “last updated” timestamp to offline views.

### Phase 4 – Optimization & Hardening

- Cover edge cases:
  - Partial uploads.
  - Large offline queue (cap size, warn if > N items).
- Performance:
  - Ensure Service Worker does not slow down normal online usage.
- Security:
  - Validate that offline queue only queues allowed endpoints.
  - Prevent abuse by limiting queued request size and count.

---

## Integration with Existing Modules

- **(Lead Management):**
  - Offline quick lead capture flows feed directly into leads table upon sync.
  - Workflow Engine can treat offline-created leads as normal once synced.

- **(Visitor & Appointment):**
  - Offline check-ins become actual visitors on sync, maintaining time consistency.

- **(Student War Room):**
  - Notes added offline appear as regular timeline comments after sync.

- **(Workflow Engine):**
  - Triggers fire only when records actually get created/updated on the server.
  - Offline actions do not “fire” workflows until they are synced (prevents duplicates).

---

## 19.10 UX Corner Cases & Failsafes

1. **User stays offline for days:**
   - Outbox grows large.
   - On reconnect, show:
     - “You have 45 unsynced actions from 3 days ago. Sync now?”
   - Allow user to:
     - Proceed with full sync.
     - Or discard older entries if deemed stale.

2. **Sync Fails for Some Items:**
   - Example: Attempt to create visitor for lead that no longer exists.
   - Mark item as failed, show in “Sync Errors” list with reason.
   - User or admin can decide whether to retry, discard, or handle manually.

3. **User thinks data was saved but device killed (browser tab closed, phone restart):**
   - Ensure outbox and draft forms are written to IndexedDB on each field blur or at fixed intervals (e.g., every 5 seconds of typing).

---

Here’s a focused refinement of how **Offline & PWA Resilience** integrates specifically with **The Public Facade (Integrated CMS)** so that:

- The public website remains fast and reliable.
- No leads are ever lost, even on bad connections.
- The same offline engine is reused intelligently across public site, student portal, and internal app.

We’ll structure this by concerns:

1. Shared PWA / Service Worker Strategy  
2. Offline-Capable Lead Capture on CMS  
3. Offline Event Registration (Seminars/Webinars)  
4. Offline UX on Public Pages (Content Consumption)  
5. UTM / Source Tracking in Offline Mode  
6. Integration with Internal Offline Engine (Shared Outbox)  
7. Security & Privacy for Public-Side Offline Data  

---

## 1. SHARED PWA / SERVICE WORKER STRATEGY

### 1.1 Domain Layout & Service Worker Scope

You have:
- `agency.com` → Public CMS (Module 16)
- `portal.agency.com` → Student Portal
- `app.agency.com` → Staff App

**Option A (Recommended):**  
- Run a **separate service worker** per subdomain:
  - `agency.com/sw.js` handles CMS pages and public forms.
  - `portal.agency.com/sw.js` handles student portal offline features.
  - `app.agency.com/sw.js` handles staff app offline features.

Rationale:
- Keeps offline caches and queues **isolated by user type**.
- Reduces cross-contamination of offline data between public and internal sides.
- Simpler security boundaries.

### 1.2 CMS Service Worker Responsibilities

For `agency.com/sw.js`:

- Cache:
  - CSS/JS bundles for CMS theme (from Tailwind, etc.).
  - Static images (logos, hero banners).
  - HTML of critical landing pages (home, top “Study in X” pages, `/apply`, `/events`).
- Manage:
  - Offline queue for **lead capture forms**.
  - Offline queue for **event registrations**.
- Provide:
  - Offline fallback page (simple message + cached content).
  - Visual state information (e.g., banner “You are offline, form will submit when online”).

No access to:
- Staff app APIs.
- Student portal data.

---

## 2. OFFLINE-CAPABLE LEAD CAPTURE ON CMS

This is the most important integration: **never lose a lead**, even if the visitor’s or agency’s internet drops mid-form.

### 2.1 Types of Public Lead Forms (CMS Blocks)

From Module 16, you have:

1. **Hero “Apply Now” Form Block**
   - Very prominent; appears on home and country pages.
   - Fields: Name, Email, Phone, Interested Country, Intake.

2. **Inline “Am I Eligible?” Widget**
   - Simple: Name, Phone, Country, GPA.
   - Used for higher conversion with fewer fields.

3. **Long Application Form (“Full Apply” Page)**
   - Multiple sections (Personal, Academic, Test Scores, etc.).
   - Often used when someone is more committed.

All of these are rendered as CMS blocks but ultimately submit to your **Core Lead Creation Endpoint** (e.g., `/public/leads`).

### 2.2 Online Submit Flow (Baseline)

When online, the CMS form:

1. Validates fields client-side (basic).
2. Submits via standard POST or AJAX to `/public/leads`.
3. Backend creates a `Lead`:
   - Sets `lead_source = "Website (CMS)"`
   - Captures `landing_page_url`, `referrer_url`, UTM params, etc.
4. Lead assignment workflows run (Curation Pod, notifications, auto-reply email/SMS).

### 2.3 Offline Submit Flow (Enhanced by Module 19)

When **offline**, we cannot POST to backend, but **we still accept the form**:

**Mechanism:**

1. **Service worker intercepts** the form submission event (or fetch/XHR).
2. Detects `navigator.onLine == false` or a network error.
3. Instead of failing and losing data:
   - Serializes the form fields and context into an **Offline Lead Record** stored in IndexedDB (`cms_offline_leads` store).
   - Shows user-friendly message:
     - “Your request has been saved. We will submit it once connection is restored. You don’t need to fill the form again.”
4. Optionally, offers:
   - “Download a copy of your submission as PDF” (for user’s peace of mind).
   - Or “Take a screenshot of this confirmation ID: L-OFF-2025-0003”.

**Offline Lead Record (Client-Side) fields:**

- Form fields: name, email, phone, interested_country, intake, etc.
- Context:
  - `landing_page_url`
  - `referrer_url` (if available)
  - `utm_source`, `utm_medium`, `utm_campaign` (from cookies/localStorage)
- Timestamp: local submit time.

### 2.4 Syncing Offline CMS Leads

When the browser regains connectivity:

1. Service worker’s **sync event** fires (Background Sync API) or `online` event is detected.
2. It looks into `cms_offline_leads` store for records with status `pending`.
3. For each record:
   - Sends POST to `/public/leads/offline-intake` (or same as normal endpoint).
   - Includes all form fields plus a `client_offline_id` (for dedupe).
4. Backend treats them as normal leads:
   - But tags them with `lead_source = "Website (Offline Sync)"`.
   - Records `submitted_at` (server time) and `client_submitted_at` (user’s local time).

After success:

- Service worker sets record to `synced`.
- Optionally removes it after some days (e.g., 7 days).

**Result:** User sees form submitted even if they were offline, and lead enters CRM as soon as connection is back.

---

## 3. OFFLINE EVENT REGISTRATION (CMS + Module 16 Events)

Your CMS has event pages for seminars/webinars (e.g., “UK Spot Assessment Day”).

### 3.1 Event Registration Form Block (CMS)

Block fields (from Module 16):

- Name, Email, Phone.
- City/District.
- Event-specific questions (e.g., “Preferred Destination”).
- Hidden:
  - `event_id`
  - `source = "Website Event"`

Backend:
- Writes to:
  - `event_registrations` table (public-side record)
  - Creates/links to `Lead` in main CRM, marking source.

### 3.2 Offline Handling

Exactly like the lead form:

- If offline:
  - Service worker stores an offline record in `cms_offline_event_registrations`.
  - Shows “Registration saved; will be completed when online.”

Upon reconnection:

- Service worker POSTs each offline registration to `/public/events/{id}/register-offline`.
- Backend:
  - Creates registration record.
  - Creates/links CRM Lead.
  - Triggers auto-response (email/SMS/WhatsApp) if configured.

**Additional Benefit:** At fairs where participants open event pages via QR code but Wi-Fi is bad, they can still “register,” and all their information syncs when their device sees internet again (e.g., later that day when on mobile data).

---

## 4. OFFLINE UX ON PUBLIC PAGES (CONTENT CONSUMPTION)

We want the CMS site to stay usable even on spotty connections, especially for:

- Students reading Study Abroad guides.
- Visitors browsing Success Stories.

### 4.1 Cached Content Strategy

Service worker for CMS:

- Pre-cache:
  - Homepage.
  - Top-level country pages:
    - `/study-in-uk`
    - `/study-in-usa`
    - `/study-in-canada`
    - `/study-in-australia`
  - Apply page: `/apply`
  - Upcoming events page: `/events`
- Dynamically cache:
  - When a user visits any detail page (e.g., `/success-stories/rahim-uk-visa`), that HTML is cached so they can re-open without network.

### 4.2 Offline Fallback Pages

If a user is offline and visits:

- A cached page:
  - Serve cached version seamlessly.

- A non-cached page:
  - Serve a custom Offline page:
    - Agency logo.
    - Text:
      - “You are currently offline. Some content may not be available.”
      - Buttons:
        - “Retry”
        - “Go to Home (Offline)” – loads cached homepage.
        - “Fill Quick Contact Form” – an offline-safe mini lead form stored for later sync.

This ensures the user always has something meaningful to do, even offline.

---

## 5. UTM / SOURCE TRACKING IN OFFLINE MODE

Marketing success depends on knowing **where the lead came from** (Facebook Ad, Google Ad, TikTok, etc.).

### 5.1 UTM Capture (Online & Offline)

On first page visit:

- JavaScript captures:
  - `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content` from URL params.
- Stores them in:
  - Cookie or `localStorage` as `utm_meta`.
- For subsequent pages/forms:
  - If URL has no UTM, but `utm_meta` exists, use that to fill hidden fields on forms.

### 5.2 Preserving UTMs in Offline Forms

When a user fills lead or event forms offline:

- Offline record in IndexedDB includes the `utm_meta` values at time of submission.
- Upon sync:
  - POST includes:
    - `utm_*` + `landing_page_url` + `referrer_url`.
- Backend:
  - Saves them in `leads.source_details` JSON.
- Reports:
  - You can run “Revenue by UTM Campaign” reports including offline-submitted leads.

**Key:** Offline does not break attribution; it preserves it.

---

## 6. INTEGRATION WITH INTERNAL OFFLINE ENGINE (SHARED LOGIC)

While CMS and internal app use separate service workers, they should **share key concepts and some code/approach**:

- Both use an **Outbox** concept:
  - CMS: `cms_offline_leads`, `cms_offline_event_registrations`.
  - Internal: `offline_outbox` for leads, visitors, notes.
- Both rely on:
  - Identifying offline operations by type, endpoint, and payload.
  - A sync orchestrator that replays them when online.

This allows:

- Reuse of core logic for:
  - IndexedDB schema design.
  - Handling sync statuses: `pending`, `synced`, `failed`.
- Central documentation for “How Offline Works,” applicable to both staff and public sides.

---

## 7. SECURITY & PRIVACY FOR PUBLIC-SIDE OFFLINE DATA

Because CMS offline data lives on the visitor’s device:

- It’s their data; less liability than storing staff-side offline data.
- But still need to be careful with volume & sensitivity.

### 7.1 Data Minimization

CMS offline records should:

- Store only the fields user typed (which they already know).
- Not store any confidential internal information.

No internal secrets or tokens are cached in these records.

### 7.2 Auto-Expiration (Public Device)

Visitors may never return or may use shared devices (cyber cafes, coaching center labs).

Implement:

- Time-to-live (TTL) for offline CMS forms:
  - After X days (e.g., 3 days):
    - Service worker auto-deletes stale `cms_offline_leads` not yet synced.
- Upfront sync attempts:
  - On next visit to site while online, attempt to sync any pending offline leads silently, then clear.

### 7.3 Cross-Origin Protection

Ensure:

- CMS service worker only controls `agency.com` scope.
- `portal.agency.com` and `app.agency.com` have their own SWs and offline data stores.
- No cross-access between:

  - Public offline data (anonymous).
  - Staff offline data (internal, potentially sensitive).

---

## 8. HOW MODULE 16 & 19 WORK TOGETHER IN PRACTICE

Concrete example:

**User Journey:**

1. Student sees a Facebook ad → clicks to `agency.com/study-in-canada?utm_source=fb&utm_campaign=summer25`.
2. Network is slow; script captures UTMs and sets cookie.
3. They read the page (cached after first load), then hit “Check Eligibility” widget.
4. While filling form, connection drops.
5. They submit anyway → form is stored offline with:
   - All fields.
   - UTM campaign.
   - Landing page URL.
6. Student closes browser.
7. Later (same day), they open `agency.com` again on 4G:
   - Service worker syncs offline forms to backend.
8. Lead appears in Unison as:
   - Source: “Website (Offline Sync)”
   - UTM_source: `fb`, utm_campaign = `summer25`.
   - Interest: Canada, Summer 2025.
9. Lead assignment logic triggers:
   - Goes to “Canada Curation Pod.”
   - Counselor gets notification, calls student that day.

**Result:**  
Network flakiness did not cause this lead to be lost. CMS and Offline-PWA layer worked together to guarantee capture and correct attribution.

---

## FINAL CONCLUSION & STRATEGIC POSITION

From the full spec, Meridian Unison is:

- Not a “CRM + some HR + some Finance.”
- It is a **Vision-Driven Business Operating System** for multi-branch student visa consultancies in Bangladesh and similar markets.

### What Makes This System Unique

1. **Stewardship Pod Model:**
   - Replaces “one owner” for a record with a flexible team of stewards.
   - More aligned with real visa workflows (counselor + application + finance + branch manager).

2. **Single Monolith, No Frankenstack:**
   - CRM, Finance, HR, CMS, Communication, Partner Management, and Operational Automation in one coherent system.
   - Removes integration pain & data silo problems.

3. **Bangladesh-Specific Grounding:**
   - bKash/Nagad integration.
   - Local leave & labor rules.
   - PWA & offline resilience.
   - Awareness of student-family finance dynamics.

4. **Operational → Marketing Loop:**
   - Visa Approval → Success Story → Public CMS → More Leads.
   - Partner Referrals → Portal View → Trust → More Referrals.

### What we Should Do Next

- **Freeze This Spec as v1.0:**
  - Treat this as the authoritative reference.
  - Changes must go through deliberate decision (no random “oh and add this”).

- **Choose a Build Strategy:**
  - Internal dev team + AI assistant.
  - Or a trusted Laravel agency, guided by this spec.

- **Keep a Change Log:**
  - Any change to spec: note date, reason, and impact.
  - This preserves architectural integrity over time.

