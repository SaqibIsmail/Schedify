---
name: Schedify Feature Plan
overview: Comprehensive feature, page, button, and user flow plan for the Schedify scheduling application covering manager and employee workflows, all pages, navigation, and data flow.
todos: []
---

# Schedify - Complete Feature, Page, and User Flow Plan

## Application Overview

Schedify is a workplace scheduling system where managers create workplace profiles, configure custom schedules, and generate schedules using a custom algorithm. Employees submit availability via calendar interface and view their assigned schedules.

## Core Features

### 1. Authentication & User Management

- Manager signup and login
- Employee signup and login
- Role-based access (Manager vs Employee)
- Session management
- Password reset (optional)

### 2. Manager Features

- Workplace profile creation and management
- Custom schedule type configuration
- Schedule duration settings (time period + advance days)
- Add employees manually (with username and password assignment)
- Delete employees from workplace
- View all employees in workplace
- View employee availability submissions
- Generate schedules using custom algorithm
- Edit generated schedules manually
- Send notifications to employees
- View schedule history

### 3. Employee Features

- Workplace selection during signup
- Calendar-based availability submission
- Days off requests
- View assigned schedules
- View schedule history

### 4. Schedule Algorithm

- Custom algorithm that considers:
  - Employee availability
  - Days off requests
  - Workplace schedule configuration
  - Duration settings
  - Fair shift distribution

## All Pages and Components

### Public Pages (No Authentication Required)

#### 1. **Landing Page** (`/`)

**Purpose**: Marketing/entry point to application

**Elements**:

- Header with navigation:
  - Logo/Brand: "SCHEDIFY"
  - Navigation links: Features, About (optional)
  - Buttons: "Sign Up" (Manager), "Sign Up" (Employee), "Login"
- Hero section:
  - Main heading and tagline
  - CTA buttons: "Get Started as Manager", "Get Started as Employee"
- Features section (already exists)
- Footer (optional)

**Buttons**:

- "Sign Up as Manager" → `/manager/signup`
- "Sign Up as Employee" → `/employee/signup`
- "Login" → `/login`
- "Get Started as Manager" → `/manager/signup`
- "Get Started as Employee" → `/employee/signup`

**Flow**: Entry point → Choose user type → Sign up or Login

---

### Authentication Pages

#### 2. **Manager Signup Page** (`/manager/signup`)

**Purpose**: Manager registration

**Form Fields**:

- Full Name (required)
- Email (required, unique)
- Password (required, min length)
- Confirm Password (required, must match)
- Phone Number (optional)

**Buttons**:

- "Create Account" → Validates → Creates manager account → `/manager/workplace-setup`
- "Already have an account? Login" → `/login`
- "Back to Home" → `/`

**Flow**: Manager enters details → Account created → Redirected to workplace setup

---

#### 3. **Employee Signup Page** (`/employee/signup`)

**Purpose**: Employee registration

**Form Fields**:

- Full Name (required)
- Email (required, unique)
- Password (required, min length)
- Confirm Password (required, must match)
- Select Workplace (dropdown/autocomplete, required)
- Employee ID/Badge Number (optional)

**Buttons**:

- "Create Account" → Validates → Creates employee account → `/employee/dashboard`
- "Already have an account? Login" → `/login`
- "Back to Home" → `/`

**Flow**: Employee enters details + selects workplace → Account created → Redirected to employee dashboard

---

#### 4. **Login Page** (`/login`)

**Purpose**: Authentication for both managers and employees

**Form Fields**:

- Email (required)
- Password (required)
- Role selector: Radio buttons or dropdown ("Manager" / "Employee")

**Buttons**:

- "Login" → Validates → Based on role:
  - Manager → `/manager/dashboard`
  - Employee → `/employee/dashboard`
- "Forgot Password?" → `/forgot-password` (optional)
- "Don't have an account? Sign Up" → Shows options for manager/employee signup
- "Back to Home" → `/`

**Flow**: User enters credentials → Authenticated → Redirected to appropriate dashboard

---

### Manager Pages (Protected - Manager Role Required)

#### 5. **Manager Dashboard** (`/manager/dashboard`)

**Purpose**: Manager's main control center

**Sections**:

- Header:
  - Logo/Brand
  - Navigation: Dashboard, Employees, Schedules, Settings
  - User profile dropdown (Name, "Logout")
- Workplace info card:
  - Workplace name
  - Schedule configuration summary
  - "Edit Workplace Settings" button
- Quick stats:
  - Total employees
  - Pending availability submissions
  - Upcoming schedules
- Recent activity/notifications

**Buttons**:

- "View All Employees" → `/manager/employees`
- "View Employee Availability" → `/manager/availability`
- "Generate Schedule" → `/manager/generate-schedule`
- "View Schedules" → `/manager/schedules`
- "Edit Workplace Settings" → `/manager/workplace-settings`
- "Logout" → `/login`

**Flow**: Main hub for all manager actions

---

#### 6. **Workplace Setup Page** (`/manager/workplace-setup`) [First-time setup]

**Purpose**: Initial workplace profile creation after manager signup

**Form Sections**:

- Workplace Information:
  - Workplace Name (required)
  - Workplace Address (optional)
  - Industry/Type (optional dropdown)
- Schedule Configuration:
  - Schedule Type (custom definition):
    - Schedule Name (e.g., "Weekend Shifts", "Night Shift")
    - Days of week (checkboxes: Mon-Sun)
    - Time ranges (start time, end time)
    - Add multiple schedule types
  - Schedule Duration Settings:
    - Time Period: Generate for [X] weeks/months (dropdown + number input)
    - Advance Days: Generate schedule [X] days in advance (number input)
- Employee Requirements:
  - Minimum employees per shift (optional)
  - Maximum employees per shift (optional)

**Buttons**:

- "Save Workplace Profile" → Saves → `/manager/dashboard`
- "Skip for Now" → `/manager/dashboard` (workplace profile incomplete)

**Flow**: First-time setup → Workplace profile created → Dashboard

---

#### 7. **Workplace Settings Page** (`/manager/workplace-settings`)

**Purpose**: Edit workplace profile and schedule configuration

**Content**: Same form as Workplace Setup, but pre-filled with existing data

**Buttons**:

- "Save Changes" → Updates workplace → `/manager/dashboard`
- "Cancel" → `/manager/dashboard`

**Flow**: Edit settings → Save → Dashboard

---

#### 8. **Employees List Page** (`/manager/employees`)

**Purpose**: View all employees in the workplace

**Content**:

- Search/Filter bar (by name, email, employee ID)
- Employees table/list:
  - Name
  - Email/Username
  - Employee ID (if provided)
  - Status (Active/Inactive)
  - Last availability submission date
  - Actions dropdown

**Buttons**:

- "Add Employee" → Modal or `/manager/add-employee`
- "View Availability" → `/manager/availability`
- "Generate Schedule" → `/manager/generate-schedule`
- "Back to Dashboard" → `/manager/dashboard`
- Row action buttons:
  - "View Details" → Modal or `/manager/employees/:id`
  - "Send Notification" → Notification modal
  - "Delete Employee" → Confirmation modal → Deletes employee

**Flow**: View employees → Add/Select employee → View details/availability → Generate schedule

---

#### 8a. **Add Employee Page/Modal** (`/manager/add-employee` or Modal)

**Purpose**: Manually add an employee to the workplace

**Form Fields**:

- Full Name (required)
- Email/Username (required, unique)
- Password (required, min length)
- Confirm Password (required, must match)
- Employee ID/Badge Number (optional)

**Buttons**:

- "Create Employee Account" → Validates → Creates employee account with credentials → Employee added to workplace → `/manager/employees`
- "Cancel" → `/manager/employees` or closes modal

**Flow**: Manager enters employee details → Account created with credentials → Employee added to workplace

---

#### 9. **Employee Availability View Page** (`/manager/availability`)

**Purpose**: View all employee availability submissions

**Content**:

- Filter by employee (dropdown)
- Calendar view showing all employee availability:
  - Color-coded by employee
  - Legend showing employee names/colors
  - Days off highlighted differently
- List view option:
  - Employee name
  - Available dates/times
  - Days off
  - Last updated date

**Buttons**:

- "Generate Schedule" → `/manager/generate-schedule` (with selected employees/date range)
- "Refresh Availability" → Reloads data
- "Back to Dashboard" → `/manager/dashboard`
- "Export Availability" (optional) → Downloads CSV/PDF

**Flow**: View availability → Select date range → Generate schedule

---

#### 10. **Generate Schedule Page** (`/manager/generate-schedule`)

**Purpose**: Configure and trigger schedule generation

**Form Sections**:

- Schedule Period:
  - Start Date (date picker)
  - End Date (date picker)
  - Or select: "Next 2 weeks", "Next month" (quick options)
- Employees to Include:
  - Select All checkbox
  - Individual employee checkboxes
- Schedule Options:
  - Algorithm settings (if configurable)
  - Priority: "Fair distribution" / "Coverage priority" / etc.
- Preview (shows current availability summary)

**Buttons**:

- "Generate Schedule" → Runs algorithm → Shows progress → `/manager/schedules/:scheduleId` (newly generated)
- "Cancel" → `/manager/dashboard`

**Flow**: Configure generation → Algorithm runs → View generated schedule

---

#### 11. **Schedules List Page** (`/manager/schedules`)

**Purpose**: View all generated schedules

**Content**:

- Filter by date range
- Schedules table/list:
  - Schedule Period (start date - end date)
  - Generated Date
  - Status (Draft/Published)
  - Employee count
  - Actions

**Buttons**:

- "Generate New Schedule" → `/manager/generate-schedule`
- "View Schedule" (per row) → `/manager/schedules/:scheduleId`
- "Edit Schedule" → `/manager/schedules/:scheduleId/edit`
- "Publish Schedule" → Sends notifications to employees
- "Delete Schedule" → Confirmation modal → Deletes
- "Back to Dashboard" → `/manager/dashboard`

**Flow**: View schedules → Select schedule → Edit/View/Publish

---

#### 12. **Schedule View/Edit Page** (`/manager/schedules/:scheduleId`)

**Purpose**: View and edit a specific schedule

**Content**:

- Schedule header:
  - Period dates
  - Generated date
  - Status badge
- Calendar/Grid view:
  - Days as columns
  - Employees as rows
  - Shift assignments in cells
  - Color-coded by schedule type
- Edit mode toggle

**Buttons**:

- "Edit Schedule" → Enters edit mode
- "Save Changes" → Saves edits → Remains on page (editing mode off)
- "Cancel Edit" → Discards changes → View mode
- "Publish Schedule" → Confirmation modal → Publishes → Sends notifications → Updates status
- "Duplicate Schedule" → Creates copy → `/manager/schedules/:newScheduleId`
- "Delete Schedule" → Confirmation modal → Deletes → `/manager/schedules`
- "Send Notifications" → Notification modal
- "Export Schedule" (optional) → Downloads PDF/Excel
- "Back to Schedules" → `/manager/schedules`

**Flow**: View schedule → Edit if needed → Save → Publish → Notifications sent

---

#### 13. **Notifications Page** (`/manager/notifications`)

**Purpose**: Send notifications to employees

**Content**:

- Notification composer:
  - Recipients: Select employees (checkboxes)
  - Subject
  - Message body
  - Attach schedule (optional checkbox)
- Notification history:
  - Sent notifications list
  - Date sent
  - Recipients
  - Status

**Buttons**:

- "Send Notification" → Validates → Sends → Shows success → Adds to history
- "Clear Form" → Resets composer
- "Back to Dashboard" → `/manager/dashboard`

**Flow**: Compose notification → Select recipients → Send → History updated

---

### Employee Pages (Protected - Employee Role Required)

#### 14. **Employee Dashboard** (`/employee/dashboard`)

**Purpose**: Employee's main hub

**Sections**:

- Header:
  - Logo/Brand
  - Navigation: Dashboard, Availability, Schedule
  - User profile dropdown (Name, "Logout")
- Current schedule card:
  - Next shift
  - Today's schedule (if any)
  - "View Full Schedule" button
- Availability status:
  - Last submitted date
  - "Update Availability" button
- Pending requests:
  - Days off pending approval (if implemented)

**Buttons**:

- "View Full Schedule" → `/employee/schedule`
- "Update Availability" → `/employee/availability`
- "Submit Days Off" → `/employee/days-off` or availability page
- "Logout" → `/login`

**Flow**: Main hub → Navigate to availability or schedule

---

#### 15. **Availability Submission Page** (`/employee/availability`)

**Purpose**: Submit availability using calendar interface

**Content**:

- Calendar view (month view):
  - Click days to select/deselect
  - Available days highlighted (one color)
  - Unavailable days (another color)
  - Days off marked (different color)
- Time selection (for selected days):
  - Time range pickers (start time, end time)
  - "Apply to all selected days" checkbox
- Days off section:
  - Calendar for days off selection
  - Or date range picker for consecutive days
  - Reason field (optional)
- Current availability summary:
  - List of available dates/times
  - Days off list
  - "Clear all" button

**Buttons**:

- "Save Availability" → Validates → Saves → Success message → Updates dashboard
- "Clear All" → Clears selections
- "Submit Days Off" → Opens days off modal or section
- "View Current Schedule" → `/employee/schedule`
- "Back to Dashboard" → `/employee/dashboard`

**Flow**: Select availability on calendar → Set time ranges → Save → Availability updated

---

#### 16. **Days Off Submission Page** (`/employee/days-off`) [Optional - can be combined with availability]

**Purpose**: Submit days off requests

**Content**:

- Calendar picker for days off
- Date range picker (for consecutive days)
- Reason field (required)
- Pending days off list:
  - Submitted dates
  - Status (Pending/Approved/Denied)
  - Reason

**Buttons**:

- "Submit Days Off Request" → Validates → Submits → Shows pending status
- "Cancel Request" (for pending) → Confirmation → Cancels
- "Back to Dashboard" → `/employee/dashboard`

**Flow**: Select dates → Enter reason → Submit → Pending status

---

#### 17. **Employee Schedule View Page** (`/employee/schedule`)

**Purpose**: View assigned schedules

**Content**:

- Schedule period selector (if multiple schedules exist)
- Calendar view:
  - Personal schedule highlighted
  - Shift times displayed
  - Schedule type labels
  - Days off marked
- List view option:
  - Date
  - Shift time
  - Schedule type
  - Status

**Buttons**:

- "Previous Period" → Loads previous schedule
- "Next Period" → Loads next schedule
- "Update Availability" → `/employee/availability`
- "Back to Dashboard" → `/employee/dashboard`
- "Export Schedule" (optional) → Downloads PDF/Calendar file

**Flow**: View schedule → Navigate periods → Update availability if needed

---

## User Flows

### Manager Flow

```
1. Landing Page (/)
   ↓
2. Sign Up as Manager (/manager/signup)
   ↓
3. Workplace Setup (/manager/workplace-setup) [First time only]
   ↓
4. Manager Dashboard (/manager/dashboard)
   ├─→ Employees List (/manager/employees)
   │   └─→ Employee Availability (/manager/availability)
   ├─→ Employee Availability (/manager/availability)
   ├─→ Generate Schedule (/manager/generate-schedule)
   │   └─→ Schedule View/Edit (/manager/schedules/:scheduleId)
   ├─→ Schedules List (/manager/schedules)
   │   └─→ Schedule View/Edit (/manager/schedules/:scheduleId)
   │       └─→ Notifications (/manager/notifications) [after publish]
   └─→ Workplace Settings (/manager/workplace-settings)
```

### Employee Flow

```
1. Landing Page (/)
   ↓
2. Sign Up as Employee (/employee/signup)
   ↓ [Select workplace during signup]
3. Employee Dashboard (/employee/dashboard)
   ├─→ Availability Submission (/employee/availability)
   │   └─→ Days Off Submission (modal or /employee/days-off)
   └─→ Schedule View (/employee/schedule)
```

### Authentication Flow

```
Landing Page (/)
   ├─→ Manager Signup (/manager/signup)
   └─→ Employee Signup (/employee/signup)
   └─→ Login (/login)
       ├─→ Manager Dashboard (/manager/dashboard) [if manager]
       └─→ Employee Dashboard (/employee/dashboard) [if employee]
```

## Data Flow

### Manager Workflow

1. **Manager Creates Account** → Manager record created
2. **Manager Sets Up Workplace** → Workplace profile created with schedule configuration
3. **Employees Join** → Employee records linked to workplace
4. **Employees Submit Availability** → Availability data stored per employee
5. **Manager Views Availability** → System aggregates availability data
6. **Manager Generates Schedule** → Algorithm processes:

   - Employee availability
   - Days off requests
   - Schedule configuration
   - Duration settings

→ Schedule generated and stored

7. **Manager Edits Schedule** → Manual adjustments saved
8. **Manager Publishes Schedule** → Status updated, notifications sent to employees
9. **Employees View Schedule** → Access published schedule data

### Employee Workflow

1. **Employee Creates Account** → Employee record created, workplace linked
2. **Employee Submits Availability** → Calendar selections stored as availability data
3. **Employee Submits Days Off** → Days off requests stored (linked to availability)
4. **Schedule Generated** → Algorithm considers employee's availability
5. **Schedule Published** → Employee receives notification
6. **Employee Views Schedule** → Displays assigned shifts from published schedule

## Navigation Structure

### Manager Navigation (Header)

- Dashboard
- Employees
- Schedules
- Settings (workplace settings)
- Profile Dropdown: Notifications, Logout

### Employee Navigation (Header)

- Dashboard
- Availability
- Schedule
- Profile Dropdown: Logout

## Additional Considerations

### Shared Components Needed

- Header/Navigation component
- Calendar component (reusable for availability and schedule views)
- Date picker component
- Time picker component
- Modal/Dialog component
- Notification toast component
- Loading spinner component
- Table/List component

### State Management

- Authentication state (logged-in user, role)
- Workplace context (current workplace for managers)
- Schedule data cache
- Availability data cache

### API Endpoints (Conceptual)

- `/api/auth/*` - Authentication endpoints
- `/api/workplaces/*` - Workplace management
- `/api/employees/*` - Employee management (create, read, update, delete)
  - `POST /api/employees` - Add employee with credentials
  - `DELETE /api/employees/:id` - Delete employee
- `/api/availability/*` - Availability submission/retrieval
- `/api/schedules/*` - Schedule generation/management
- `/api/notifications/*` - Notification sending

This plan provides a complete blueprint for all features, pages, buttons, and user flows needed for the Schedify application.