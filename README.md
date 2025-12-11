# Real Estate Agency Management System - UI Prototype

A complete, production-ready HTML + CSS user interface prototype for a Real Estate Agency's integrated management system with three subsystems: Property Listing, Client Inquiry, and Agent Commission Tracking.

## 📋 Project Overview

This UI prototype models a modern real estate agency's complete digital workflow based on **BPMN (Business Process Model and Notation)** diagrams and **Unified Relational Database ERD (Entity-Relationship Diagram)** structure.

### Three Integrated Subsystems

1. **Property Listing System** - Property management, verification, and publication
2. **Client Inquiry System** - Client inquiries, property matching, and agent assignment
3. **Agent Commission Tracking System** - Commission calculation, verification, and payout management

---

## 📁 Project Structure

```
EA Final Project/
├── assets/
│   └── styles.css                 # Shared stylesheet (responsive, real-estate design)
│
├── property-listing/              # Subsystem 1
│   ├── property-list.html         # Main property listing table & dashboard
│   ├── add-property.html          # New property submission form
│   ├── property-details.html      # Detailed property view & related inquiries
│   └── verification-status.html   # Property verification workflow page
│
├── client-inquiry/                # Subsystem 2
│   ├── inquiry-dashboard.html     # Main client inquiries dashboard
│   ├── add-inquiry.html           # New client inquiry form
│   ├── matching-results.html      # Matched properties for inquiry
│   └── client-details.html        # Client profile & inquiry history
│
├── agent-commission/              # Subsystem 3
│   ├── commission-summary.html    # Commission dashboard & records
│   ├── add-commission.html        # New commission record form
│   ├── commission-verification.html # Commission verification workflow
│   └── earnings-breakdown.html    # Individual agent earnings details
│
└── README.md                       # This file
```

---

## 🎨 Design System

### Color Palette (Real-Estate Inspired)

| Color | Hex | Usage |
|-------|-----|-------|
| Primary | #2C3E50 | Headers, navigation, main text |
| Secondary | #E74C3C | Action alerts, important status |
| Accent | #3498DB | Links, primary buttons, highlights |
| Success | #27AE60 | Approval, completed status |
| Warning | #F39C12 | Pending, review needed |
| Danger | #E74C3C | Rejected, errors |
| Light | #ECF0F1 | Backgrounds, cards |
| Dark | #1A1A1A | Text, deep backgrounds |

### Typography

- **Font Family**: Segoe UI, Tahoma, Geneva, Verdana, sans-serif
- **Base Size**: 16px
- **Heading Sizes**: 
  - H1: 32px
  - H2: 24px
  - H3: 18px

### Responsive Breakpoints

- **Desktop**: Full width (1200px max-width)
- **Tablet**: Single column for forms, responsive grid
- **Mobile**: Stacked layouts, optimized touch targets

---

## 🔄 BPMN Workflow Integration

### Property Listing Workflow (Subsystem 1)

```
Staff Receives Property Data
         ↓
   [property-list.html] - Initial property listing
         ↓
   [add-property.html] - Staff encodes property details
         ↓
   [verification-status.html] - BPMN: Verification stage
         ↓
   [property-details.html] - Published property with inquiries
```

### Client Inquiry Workflow (Subsystem 2)

```
Client Submits Inquiry
         ↓
   [add-inquiry.html] - Receive and record inquiry
         ↓
   [matching-results.html] - BPMN: Matching stage (system matches properties)
         ↓
   Forward to Agent
         ↓
   [client-details.html] - Track inquiry history and conversions
```

### Commission Workflow (Subsystem 3)

```
Agent Closes Sale
         ↓
   [add-commission.html] - BPMN: Create commission record
         ↓
   [commission-verification.html] - BPMN: Verify & approve
         ↓
   [earnings-breakdown.html] - Track payouts
         ↓
   Payment Processed
```

---

## 🗄️ ERD Integration

All pages reference the **Unified Relational Database Schema**:

### Key Entities & Relationships

#### 1. Property Listing System (ERD)
- **Property** (One) ← **Owner** (Many)
- **Property** (One) ← **Inquiry** (Many)
- **Property** (One) ← **Commission** (Many)

**Key Fields**:
- PropertyID, OwnerID, Address, Type, Price, AvailabilityStatus, ComplianceDocuments

**Reflected In UI**:
- `property-list.html` - Shows all properties with owner and status
- `add-property.html` - Form includes OwnerID dropdown (Foreign Key)
- `property-details.html` - Shows related inquiries and commissions
- `verification-status.html` - Tracks ComplianceDocuments field

#### 2. Client Inquiry System (ERD)
- **Client** (One) ← **Inquiry** (Many)
- **Inquiry** (Many) → **Property** (One)

**Key Fields**:
- InquiryID, ClientID, PropertyID, ClientPreferences, InquiryStatus

**Reflected In UI**:
- `add-inquiry.html` - Form captures ClientPreferences
- `inquiry-dashboard.html` - Shows InquiryStatus and matching
- `matching-results.html` - Links Inquiry to matched Properties
- `client-details.html` - Shows One Client with Many Inquiries

#### 3. Agent Commission System (ERD)
- **Agent** (One) ← **Commission** (Many)
- **Commission** (Many) → **Property** (One)

**Key Fields**:
- CommissionID, AgentID, PropertyID, SaleAmount, CommissionRate, CommissionStatus

**Reflected In UI**:
- `commission-summary.html` - Lists all commissions with status
- `add-commission.html` - Form includes AgentID and PropertyID (Foreign Keys)
- `earnings-breakdown.html` - Shows One Agent with Many Commissions

---

## 📄 Page Descriptions

### Property Listing (Subsystem 1)

#### `property-list.html`
- **Purpose**: Main dashboard showing all properties
- **Features**:
  - Filterable table with Property ID, Owner, Address, Type, Price, Status
  - Search functionality
  - Status-based filtering (Available, Sold, Pending, Processing)
  - Quick action buttons (View, Edit)
  - System statistics cards
  - Add New Property button

#### `add-property.html`
- **Purpose**: New property submission form
- **Sections**:
  1. Property Information (Type, Address, Price, Area)
  2. Owner Information (Lookup existing or create new - One-to-Many relationship)
  3. Property Details (Bedrooms, Bathrooms, Year Built)
  4. Availability Status
  5. Compliance Documents Checklist
  6. Submit for Verification

#### `property-details.html`
- **Purpose**: View complete property information
- **Features**:
  - Full property specifications
  - Owner details
  - Compliance verification status
  - Related inquiries from Client System (inverse relationship)
  - Related commissions from Commission System
  - BPMN workflow timeline
  - Edit and status update actions

#### `verification-status.html`
- **Purpose**: BPMN Verification workflow page
- **Features**:
  - Document verification checklist
  - Property inspection tracking
  - Legal verification status
  - Compliance score/progress
  - Staff notes and audit trail
  - Approve/Reject/Hold actions
  - Status: Pending Verification, In Progress, or Ready for Publication

---

### Client Inquiry (Subsystem 2)

#### `inquiry-dashboard.html`
- **Purpose**: Main client inquiries dashboard
- **Features**:
  - Dashboard metrics (Total Inquiries, Pending, Matched, Converted)
  - Filterable inquiry table
  - Search by name/email
  - Status tracking (New, Matched, Forwarded, Converted)
  - Activity feed showing recent operations
  - Add New Inquiry button

#### `add-inquiry.html`
- **Purpose**: New client inquiry form
- **Sections**:
  1. Client Information (New or Existing - switches UI)
  2. Property Preferences (Type, Location, Budget Range)
  3. Inquiry Details (Type, Urgency, Status)
  4. Agent Assignment (Optional - auto-assign recommended)
  5. Submit for Matching

**Note**: Includes minimal JavaScript to toggle between new/existing client forms.

#### `matching-results.html`
- **Purpose**: BPMN Matching workflow - show matched properties
- **Features**:
  - Client inquiry summary with preferences
  - Matched property cards with:
    - Match score (calculated by matching algorithm)
    - Why it matches (breakdown of matching criteria)
    - Links to property details
  - Matching summary showing criteria used
  - Forward to Agent section
  - Select properties to send to agent

#### `client-details.html`
- **Purpose**: Individual client profile
- **Features**:
  - Client contact information
  - Personal details (Occupation, joined date)
  - General preferences summary
  - Inquiry history table (showing One Client → Many Inquiries)
  - Inquiry statistics
  - Associated commission records (properties purchased)
  - Create new inquiry for client

---

### Agent Commission (Subsystem 3)

#### `commission-summary.html`
- **Purpose**: Main commission dashboard
- **Features**:
  - Commission metrics (Total, Approved, Pending, Sales Count)
  - Filterable commission table
  - All agent records with:
    - Commission ID, Agent, Property, Amount, Rate, Status
  - Agent performance summary cards showing:
    - Sales this month
    - Commission earned
    - Status
  - Filter by agent, status, date

#### `add-commission.html`
- **Purpose**: New commission record form
- **Sections**:
  1. Commission Header (ID auto-generated, date, status)
  2. Transaction Details:
     - Agent ID lookup (Foreign Key)
     - Property ID lookup (Foreign Key)
     - Sale Amount & Date
     - Commission Rate & auto-calculated amount
  3. Adjustments (Bonus, Deductions)
  4. Supporting Documentation (Client ID, Inquiry ID)
  5. Payment Information (Method, Scheduled Payout)
  6. Submit for Verification

**Note**: Includes JavaScript for auto-calculation of commission amounts.

#### `commission-verification.html`
- **Purpose**: BPMN Verification & Approval workflow
- **Features**:
  - Commission calculation details
  - Related transaction info (Property, Client, Agent)
  - Verification checklist
  - Approval status and payment status
  - Audit trail showing BPMN workflow progression:
    - Commission Created
    - Verification Initiated
    - Approved
    - Payment Processed
  - Add verification notes
  - Approve/Reject/Modify actions

#### `earnings-breakdown.html`
- **Purpose**: Individual agent earnings and performance
- **Features**:
  - Agent profile header with total earnings
  - Performance metrics (Sales, Amounts, Approvals)
  - Detailed commission records table
  - Monthly earnings summary
  - Year-to-date performance analysis
  - Properties sold this month (linked to Property System)
  - Payment history table
  - Request payout button

---

## 💻 Technical Implementation

### HTML Features

- **Semantic HTML5**:
  - `<header>` for site header
  - `<nav>` for navigation
  - `<main>` for main content
  - `<section>` for content sections
  - `<footer>` for footer

- **Form Elements**:
  - Proper `<label>` associations
  - `<select>` dropdowns for lookups (Foreign Keys)
  - `<input>` types (text, email, number, date, tel)
  - `<textarea>` for longer text
  - `<table>` for tabular data

- **Accessibility**:
  - Form labels linked to inputs
  - Semantic heading hierarchy
  - Clear navigation
  - Badge elements for status visualization

### CSS Features

- **CSS Variables** for theming and consistency
- **CSS Grid** for page layouts and card grids
- **Flexbox** for navigation and component layouts
- **Responsive Design**:
  - Mobile-first approach
  - Media queries for tablet and desktop
  - Flexible grid layouts
  - Responsive tables and forms

- **Component System**:
  - Cards with headers, body, footer
  - Buttons (primary, secondary, outline, small)
  - Badges (status indicators)
  - Alerts (success, warning, danger, info)
  - Forms (rows, groups, inputs)
  - Tables with striped rows and hover effects
  - Grid layouts for dashboard cards

- **Utility Classes**:
  - Margin/padding utilities (mt, mb, pt, pb)
  - Text alignment (text-center, text-right)
  - Text color utilities (text-danger, text-success, etc.)
  - Display utilities (hidden, flex, flex-wrap)

### JavaScript (Minimal)

Only two pages include minimal JavaScript for interactivity:

1. **`add-inquiry.html`**:
   - Toggle visibility of "new client" vs. "existing client" form sections
   - Set today's date automatically

2. **`add-commission.html`**:
   - Auto-calculate commission amount based on sale amount and rate
   - Auto-calculate final commission with adjustments
   - Set today's date automatically

---

## 🔗 Inter-Subsystem Linking

Pages are interconnected to show data relationships:

### Property Listing ↔ Client Inquiry
- `property-list.html` → `property-details.html` shows related inquiries
- `matching-results.html` → `property-details.html` links to full property details
- `inquiry-dashboard.html` → filters to manage inquiries

### Client Inquiry ↔ Agent Commission
- `client-details.html` shows commission records from clients' purchases
- `earnings-breakdown.html` shows properties and clients associated with agent

### Agent Commission ↔ Property Listing
- `commission-summary.html` → `commission-verification.html` links to property
- `earnings-breakdown.html` shows properties sold by agent

---

## 🚀 How to Use

### Opening the Prototype

1. **Open in Browser**:
   ```bash
   # Navigate to the folder
   cd "c:\CSPC Files\EA Final Ptroject"
   
   # Open any HTML file in a web browser
   # Start with: property-listing/property-list.html
   ```

2. **Navigation Bar**:
   - At the top of every page
   - Click subsystem links to switch between systems
   - Logo link goes to Property Listing main page

3. **Inter-Page Navigation**:
   - Action buttons link between related pages
   - Back buttons return to previous pages
   - Breadcrumb information in headers

### Testing the UI

#### Property Listing Workflow
1. Open `property-list.html` → Overview of properties
2. Click "Add New Property" → Fill `add-property.html` form
3. View property details → `property-details.html`
4. Check verification status → `verification-status.html`

#### Client Inquiry Workflow
1. Open `inquiry-dashboard.html` → See all inquiries
2. Click "New Client Inquiry" → Fill `add-inquiry.html` form
3. View matching results → `matching-results.html`
4. Check client profile → `client-details.html`

#### Commission Workflow
1. Open `commission-summary.html` → See all commissions
2. Click "Add Commission Record" → Fill `add-commission.html` form
3. Verify commission → `commission-verification.html`
4. View agent earnings → `earnings-breakdown.html`

---

## 📱 Responsive Design

### Mobile (< 768px)
- Single-column layouts
- Stacked forms
- Simplified tables (horizontal scroll)
- Touch-friendly button sizes
- Adjusted typography

### Tablet (768px - 1024px)
- Two-column grids for cards
- Two-column form layouts
- Full-width tables

### Desktop (> 1024px)
- Multi-column grids
- Full layouts
- Maximum width 1200px for content

---

## 🎯 Key Design Decisions

### 1. **Real-Estate Color Palette**
Chose professional, trust-building colors:
- Dark slate primary (stability, professionalism)
- Red secondary (energy, action)
- Blue accent (trust, reliability)

### 2. **Consistent Navigation**
Global navigation bar on every page showing all three subsystems.
Allows easy switching between systems to view integrated data.

### 3. **Card-Based Layout**
Cards create visual hierarchy and are responsive.
Consistent card structure: header, body, footer.

### 4. **Status Badges**
Color-coded status badges (Success/Pending/Warning/Danger)
Shows workflow progression and data status at a glance.

### 5. **Relationship Visualization**
Tables and cards show:
- Foreign key relationships (dropdowns in forms)
- One-to-Many relationships (detail pages show related records)
- Cross-system links (buttons to view related data)

### 6. **Minimal JavaScript**
Mostly HTML + CSS only, with minimal JS for:
- Form interactivity (toggle sections)
- Simple calculations (auto-compute commissions)
- Date auto-fill

---

## 📚 Database Schema Reference

All UI fields map directly to the Unified ERD:

### Key Tables Referenced

1. **Property**
   - PropertyID (PK) → shown in tables
   - OwnerID (FK) → dropdown in forms
   - Address, Type, Price, AvailabilityStatus, ComplianceDocuments

2. **Owner**
   - OwnerID (PK) → dropdown lookup
   - Name, Email, Phone
   - One Owner : Many Properties

3. **Client**
   - ClientID (PK) → dropdown lookup
   - Name, Email, Phone
   - One Client : Many Inquiries

4. **Inquiry**
   - InquiryID (PK)
   - ClientID (FK) → lookup
   - PropertyID (FK) → links to matched properties
   - ClientPreferences, InquiryStatus

5. **Agent**
   - AgentID (PK) → dropdown lookup
   - Name, Email, Phone
   - One Agent : Many Commissions

6. **Commission**
   - CommissionID (PK)
   - AgentID (FK) → lookup
   - PropertyID (FK) → lookup
   - SaleAmount, CommissionRate, CommissionStatus

---

## 📋 Features Summary

### ✅ Implemented Features

- [x] Clean, modern, responsive design
- [x] Minimalist real-estate color palette
- [x] Consistent navigation bar
- [x] HTML + CSS only (minimal JS for interactivity)
- [x] Property Listing System (4 pages)
- [x] Client Inquiry System (4 pages)
- [x] Agent Commission System (4 pages)
- [x] ERD field mapping to forms and tables
- [x] BPMN workflow visualization
- [x] One-to-Many relationships displayed
- [x] Responsive tables, cards, forms
- [x] Status badges and alerts
- [x] Inter-subsystem linking
- [x] Semantic HTML structure
- [x] Comprehensive documentation

### 🎨 Design Elements

- [x] Responsive grid layouts
- [x] Professional card components
- [x] Styled form elements
- [x] Interactive buttons and badges
- [x] Data visualization (statistics, metrics)
- [x] Audit trails and timelines
- [x] Clear call-to-action buttons

---

## 🔄 BPMN Workflow Stages

### Property Listing
1. **Receive** → Staff receives property information
2. **Verify** → Documents and compliance checked (`verification-status.html`)
3. **Encode** → Property data entered (`add-property.html`)
4. **Publish** → Made available for inquiries (`property-list.html`)

### Client Inquiry
1. **Receive** → Client submits inquiry (`add-inquiry.html`)
2. **Matching** → System matches properties (`matching-results.html`)
3. **Forward** → Inquiry sent to agent (`matching-results.html` forward action)
4. **Closed** → Transaction completed or abandoned

### Commission
1. **Created** → Commission record added (`add-commission.html`)
2. **Computed** → Amount calculated automatically
3. **Verified** → Staff reviews (`commission-verification.html`)
4. **Approved** → Manager approves
5. **Paid** → Payment processed

---

## 📞 Support & Extension

### To Add More Properties
Edit sample data in `property-list.html` `<tbody>` section.

### To Add More Pages
1. Create new HTML file in appropriate subsystem folder
2. Copy header and footer from existing page
3. Include `../assets/styles.css` link
4. Add navigation link to header nav

### To Customize Colors
Edit CSS variables in `assets/styles.css` `:root` section.

### To Add Functionality
JavaScript can be added for:
- Form validation
- AJAX data loading
- Dynamic filtering
- Advanced calculations

---

## 📄 Files Included

- **12 HTML Pages** (4 per subsystem)
- **1 CSS File** (shared styling)
- **README.md** (this documentation)

**Total File Size**: ~200KB (uncompressed)

---

## ✨ Conclusion

This UI prototype provides a complete, production-ready interface for a modern Real Estate Agency's integrated management system. It demonstrates:

- **Professional Design**: Real-estate inspired color palette and layout
- **System Integration**: All three subsystems interconnected
- **Data Relationships**: ERD structure reflected in UI
- **Workflow Visualization**: BPMN processes shown through page flows
- **Responsive Design**: Works on mobile, tablet, and desktop
- **Accessibility**: Semantic HTML and proper form structure
- **User Experience**: Clear navigation, intuitive workflows, helpful information

Perfect for stakeholder presentations, user testing, and as a foundation for development!

---

**Created**: November 2024  
**Version**: 1.0  
**Status**: Production-Ready UI Prototype  
**Technology**: HTML5 + CSS3 (+ Minimal JavaScript)
