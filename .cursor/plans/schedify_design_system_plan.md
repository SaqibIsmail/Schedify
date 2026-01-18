# Schedify - 3D Design System & Animation Plan

## Design Philosophy

**Theme**: Time, Scheduling, and Modern Workplace Efficiency

**Inspiration**: Apple website's clean, minimal aesthetic with subtle 3D depth and smooth animations

**Visual Style**: 
- Clean, spacious layouts with generous whitespace
- Subtle 3D transforms and depth perception
- Smooth, purposeful animations
- Interactive backgrounds that respond to user actions
- Color palette: Modern blues, purples, and gradients with time-themed accents

---

## Global Design Elements

### Color Palette
- **Primary**: Deep Blue (`#0A1628`) to Purple (`#6B46C1`)
- **Accent**: Time-themed gradients (blue-purple, purple-pink)
- **Background**: Dark themes with depth (`#0F172A` base, layered gradients)
- **Text**: High contrast whites and light grays
- **Cards/Components**: Glassmorphism with subtle backdrop blur

### Typography
- **Headings**: Modern sans-serif (SF Pro, Inter, or system font)
- **Body**: Clean, readable sans-serif
- **Logo**: Bold, geometric with subtle 3D shadow

### Shared Components

#### 1. **Interactive 3D Clock Background**
- Floating 3D clock elements in background
- Clock hands rotate smoothly
- Multiple clocks at different depths (parallax effect)
- Responds to cursor movement (subtle tilt/rotation)
- Libraries: `three.js` or `react-three-fiber`

#### 2. **Gradient Mesh Background**
- Animated gradient mesh (like Apple's design language)
- Slow morphing colors
- Time-based color transitions (morning → afternoon → evening tones)
- Library: `react-three/drei` or custom shader

#### 3. **Glowing Calendar Grid**
- Subtle grid pattern with calendar-style nodes
- Nodes pulse gently with time-based rhythm
- 3D depth using shadows and highlights
- CSS transforms or Canvas API

#### 4. **Particle System**
- Floating time/schedule-themed particles
- Clock icons, calendar pages, hourglass particles
- Smooth physics-based movement
- Library: `particles.js` or `react-particles`

---

## Page-by-Page Design Specifications

### 1. **Landing Page** (`/`)

**Theme**: Welcome & Introduction - "Time Flows, Schedules Form"

**3D Background**:
- Large central 3D clock sculpture floating in space
- Clock hands rotate in real-time
- Multiple smaller clocks orbiting around (subtle parallax)
- Gradient mesh background with slow color transitions
- Floating calendar particles in background

**Animations**:
- Hero text appears with 3D slide-in animation (from depth)
- CTA buttons have 3D hover effect (lift and glow)
- Features section cards tilt on hover with 3D perspective
- Smooth scroll-triggered animations for sections

**Interactive Elements**:
- Cursor movement slightly tilts 3D clock
- Scroll triggers parallax movement of background elements
- Hover on features → Cards rotate slightly in 3D space

**Libraries/Tools**:
- `three.js` / `react-three-fiber` for 3D clock
- `framer-motion` for page animations
- `react-spring` for smooth transitions

---

### 2. **Manager Signup Page** (`/manager/signup`)

**Theme**: Building Foundations - "Time Begins"

**3D Background**:
- Multiple 3D calendar pages flipping open/closed
- Hourglass animation in background (sand flowing)
- Timeline visualization with nodes expanding
- Subtle clock gears rotating in background

**Animations**:
- Form fields appear with 3D flip animation
- Success state: Calendar icon assembles in 3D space
- Input focus: Subtle 3D depth increase
- Button hover: 3D lift with shadow

**Interactive Elements**:
- Form validation triggers animated calendar nodes
- Progress indicator shows time progression

**Libraries/Tools**:
- `framer-motion` for form animations
- `react-three-fiber` for calendar 3D elements
- Custom CSS 3D transforms for inputs

---

### 3. **Employee Signup Page** (`/employee/signup`)

**Theme**: Joining the Flow - "Sync Your Time"

**3D Background**:
- Multiple employee avatars orbiting central workplace hub
- 3D scheduling timeline connecting elements
- Rotating time slots visualization
- Light rays connecting elements

**Animations**:
- Workplace dropdown reveals with 3D popup
- Form submission: Elements sync/connect in 3D space
- Smooth transitions between form steps

**Interactive Elements**:
- Workplace selection: 3D preview of workplace structure
- Form focus: Elements glow with time-themed colors

---

### 4. **Login Page** (`/login`)

**Theme**: Time Access - "Enter Your Time"

**3D Background**:
- Large 3D clock face with animated hands
- Password field: Hourglass particles
- Login button: Clock gear mechanism
- Rotating schedule rings in background

**Animations**:
- Form appears with 3D rotation
- Role selector: Tabs slide with 3D depth
- Error states: Shake animation with 3D rotation
- Success: Clock hands complete full rotation

**Interactive Elements**:
- Real-time clock in background
- Password visibility toggle: Eye icon with 3D flip

---

### 5. **Manager Dashboard** (`/manager/dashboard`)

**Theme**: Command Center - "Time Mastery"

**3D Background**:
- Central 3D scheduling wheel/hub
- Floating schedule cards in 3D space
- Time progression visualization (animated timeline)
- Multiple workplace elements orbiting center

**Animations**:
- Stats cards: 3D card flip on hover
- Quick actions: Buttons with 3D depth and hover lift
- Activity feed: Items slide in with 3D perspective
- Real-time updates: Subtle 3D pulse animation

**Interactive Elements**:
- Dashboard widgets: Tilt on hover (3D perspective)
- Navigation: Smooth 3D transitions between pages
- Notifications: 3D notification cards pop up

**Specific Widgets**:
- **Stats Cards**: Glassmorphism with 3D hover effect
- **Workplace Info**: 3D workplace icon with rotating details
- **Activity Feed**: Timeline with 3D nodes

---

### 6. **Workplace Setup Page** (`/manager/workplace-setup`)

**Theme**: Time Architecture - "Build Your Time Structure"

**3D Background**:
- 3D workplace structure assembling in real-time
- Schedule type blocks stacking and arranging
- Interactive timeline builder
- Calendar grid expanding in 3D space

**Animations**:
- Form sections: Sequential 3D slide-in
- Schedule type addition: Block appears with 3D rotation
- Time pickers: 3D clock interface
- Save button: Workplace structure finalizes in 3D animation

**Interactive Elements**:
- Schedule type cards: 3D drag-to-reorder
- Time range selection: Visual 3D timeline manipulation
- Preview: 3D schedule visualization updates in real-time

---

### 7. **Workplace Settings Page** (`/manager/workplace-settings`)

**Theme**: Time Refinement - "Shape Your Time"

**3D Background**:
- Similar to Setup page but with existing structure visible
- Settings panels with 3D depth
- Modified elements highlight with 3D glow

**Animations**:
- Settings sections: Accordion with 3D expansion
- Save changes: Visual feedback with 3D confirmation
- Reset: 3D reversion animation

---

### 8. **Employees List Page** (`/manager/employees`)

**Theme**: Time Team - "Your Time Keepers"

**3D Background**:
- 3D employee cards floating in grid/space
- Connection lines showing relationships
- Time availability indicators (3D status lights)
- Subtle clock rotation for active employees

**Animations**:
- Employee cards: 3D hover with rotation and shadow
- Add employee button: Calendar icon expands into form (3D)
- Delete action: Card shrinks and fades in 3D space
- Search filter: Cards reorganize with 3D transitions
- Row actions: Dropdown with 3D popup animation

**Interactive Elements**:
- Employee cards: Click to view details with 3D flip
- Batch actions: Multiple cards selected with 3D highlight
- Add employee modal: 3D form slides in from side

---

### 8a. **Add Employee Page/Modal** (`/manager/add-employee`)

**Theme**: Time Addition - "Expand Your Team"

**3D Background**:
- New employee avatar forming in center
- Connection lines reaching to team
- Password strength: 3D strength meter (hourglass filling)
- Workplace integration preview

**Animations**:
- Modal opens: 3D slide from side with rotation
- Form fields: Sequential 3D appearance
- Password generation: Visual 3D password creation
- Success: Employee joins team in 3D animation

**Interactive Elements**:
- Form validation: Real-time 3D feedback
- Password preview: Eye icon with 3D toggle

---

### 9. **Employee Availability View Page** (`/manager/availability`)

**Theme**: Time Availability - "See Available Time"

**3D Background**:
- Large 3D calendar with depth
- Employee availability blocks stacking in 3D layers
- Time slots as 3D blocks with varying heights (availability intensity)
- Color-coded employee streams flowing through timeline

**Animations**:
- Calendar view: Days flip with 3D page-turn animation
- Employee filter: Availability blocks reorganize in 3D space
- Availability blocks: Hover reveals details with 3D popup
- Export button: Data flows into file icon (3D animation)

**Interactive Elements**:
- Calendar navigation: Months slide with 3D perspective
- Employee selection: Availability highlights with 3D glow
- Timeline scrubbing: 3D preview of time progression

**Specific Features**:
- **Calendar View**: 3D depth for overlapping schedules
- **List View**: 3D card stack with parallax scroll

---

### 10. **Generate Schedule Page** (`/manager/generate-schedule`)

**Theme**: Time Creation - "Generate Time Flow"

**3D Background**:
- Algorithm visualization in 3D space
- Employees and time slots connecting
- Schedule blocks assembling in real-time preview
- Processing visualization (gears, connections)

**Animations**:
- Form inputs: 3D depth on focus
- Employee selection: Checkboxes with 3D toggle
- Generate button: 3D loading state (gears rotating)
- Progress indicator: 3D timeline filling
- Algorithm running: Visual 3D algorithm execution

**Interactive Elements**:
- Date range picker: 3D calendar popup
- Employee selection: Cards flip to selected state
- Preview section: Live 3D schedule preview
- Generate process: Animated 3D schedule assembly

**Specific Features**:
- **Progress Animation**: 3D schedule building in real-time
- **Algorithm Visualization**: Nodes connecting in 3D space

---

### 11. **Schedules List Page** (`/manager/schedules`)

**Theme**: Time Archive - "Your Time Collections"

**3D Background**:
- Schedule cards arranged in 3D grid/bookshelf
- Timeline ruler in 3D space
- Status indicators as 3D lights/beacons
- Publication flow visualization

**Animations**:
- Schedule cards: 3D hover with shadow and lift
- Filter application: Cards reorganize with 3D transition
- Publish action: Schedule expands in 3D space
- Delete: Card collapses and fades in 3D
- Navigation: Smooth 3D page transitions

**Interactive Elements**:
- Schedule cards: 3D preview on hover
- Status badges: 3D glow effect
- Bulk actions: Multiple cards selected with 3D effect

---

### 12. **Schedule View/Edit Page** (`/manager/schedules/:scheduleId`)

**Theme**: Time Masterpiece - "Your Schedule Canvas"

**3D Background**:
- Large 3D schedule grid with depth
- Employees as rows with 3D depth
- Shifts as 3D blocks placed on timeline
- Color-coded schedule types with 3D layers

**Animations**:
- Grid appearance: Schedule builds with 3D animation
- Edit mode toggle: Grid transforms to editable 3D space
- Shift editing: Blocks can be dragged in 3D space
- Save: Changes propagate with 3D ripple effect
- Publish: Schedule expands and distributes (3D animation)

**Interactive Elements**:
- Schedule grid: 3D scrollable timeline
- Shift blocks: 3D drag-and-drop
- Employee rows: Expandable with 3D accordion
- Time navigation: Timeline scrubbing with 3D preview

**Specific Features**:
- **Edit Mode**: 3D shift blocks with grab handles
- **Visualization**: Depth indicates schedule overlap
- **Export**: Schedule morphs into file format (3D animation)

---

### 13. **Notifications Page** (`/manager/notifications`)

**Theme**: Time Communication - "Send Time Messages"

**3D Background**:
- Message bubbles floating in 3D space
- Delivery paths visualized as 3D connections
- Notification history timeline
- Sent messages as 3D cards

**Animations**:
- Composer form: 3D slide-in panel
- Recipient selection: Employee avatars connect with 3D lines
- Send button: Message travels through 3D space
- History: Messages appear with 3D card flip
- Delivery status: 3D status indicators

**Interactive Elements**:
- Recipient picker: 3D multi-select interface
- Message composer: Text area with 3D depth
- History: Messages stack with 3D parallax

---

### 14. **Employee Dashboard** (`/employee/dashboard`)

**Theme**: Time Personal - "Your Time Hub"

**3D Background**:
- Personal 3D clock/timeline
- Upcoming shifts as 3D blocks floating
- Availability status as 3D indicator
- Personal schedule wheel

**Animations**:
- Dashboard cards: 3D hover effects
- Next shift: 3D countdown or highlight
- Availability status: 3D status light
- Quick actions: Buttons with 3D lift on hover

**Interactive Elements**:
- Schedule preview: 3D card with hover details
- Availability indicator: Interactive 3D status display

---

### 15. **Availability Submission Page** (`/employee/availability`)

**Theme**: Time Declaration - "Set Your Time"

**3D Background**:
- Large 3D interactive calendar
- Available days as 3D elevated blocks
- Unavailable days recessed in 3D space
- Days off highlighted with 3D glow
- Time selection as 3D sliders/ranges

**Animations**:
- Calendar days: 3D flip/toggle on click
- Time pickers: 3D clock interface
- Save: Selected availability highlights in 3D
- Days off: 3D calendar days marked with animation

**Interactive Elements**:
- Calendar: Days clickable with 3D feedback
- Time range selection: 3D visual time blocks
- Bulk selection: 3D highlight for multiple days
- Summary: Selected days shown in 3D list

**Specific Features**:
- **Calendar**: 3D month view with depth
- **Time Picker**: 3D clock face interface
- **Visual Feedback**: Real-time 3D preview of selections

---

### 16. **Days Off Submission Page** (`/employee/days-off`)

**Theme**: Time Rest - "Request Time Away"

**3D Background**:
- Calendar with days off marked in 3D
- Request timeline visualization
- Pending requests as 3D pending cards
- Approval flow in 3D space

**Animations**:
- Date selection: Days highlight in 3D
- Request submission: Card appears in 3D space
- Status updates: Cards flip to show new status
- Approval animation: 3D checkmark or rejection

---

### 17. **Employee Schedule View Page** (`/employee/schedule`)

**Theme**: Time Assignment - "Your Scheduled Time"

**3D Background**:
- Personal 3D schedule calendar
- Assigned shifts as 3D elevated blocks
- Schedule type color-coding with 3D depth
- Timeline with 3D depth perception

**Animations**:
- Schedule load: Shifts appear with 3D animation
- Period navigation: Calendar transitions with 3D slide
- Shift details: 3D popup on hover/click
- Export: Schedule morphs into file (3D animation)

**Interactive Elements**:
- Calendar navigation: 3D month transitions
- Shift blocks: Hover for 3D details popup
- Export options: 3D file format selection

---

## Animation Principles

### Timing & Easing
- **Fast actions**: 200-300ms (hover, click feedback)
- **Medium transitions**: 400-600ms (page transitions, card flips)
- **Slow ambient**: Continuous (background animations, particle systems)
- **Easing**: Smooth, natural curves (ease-in-out, cubic-bezier)

### 3D Depth Guidelines
- **Subtle depth**: 2-5px transform
- **Medium depth**: 10-20px for cards/hovers
- **Large depth**: 30-50px for modals/major transitions
- **Perspective**: Consistent across app (perspective: 1000px)

### Performance Considerations
- Use `transform` and `opacity` for animations (GPU-accelerated)
- Lazy load 3D backgrounds on scroll
- Reduce particle count on lower-end devices
- CSS 3D transforms preferred over heavy 3D libraries where possible

---

## Technology Stack Recommendations

### 3D & Animation Libraries
- **`three.js`** / **`react-three-fiber`**: Main 3D graphics
- **`@react-three/drei`**: Helpers for react-three-fiber
- **`framer-motion`**: Page animations, interactions
- **`react-spring`**: Physics-based animations
- **`lottie-react`**: Complex animations (optional)
- **`particles.js`** / **`react-particles`**: Particle effects

### Styling & Effects
- **`tailwindcss`**: Utility-first CSS (with 3D utilities)
- **`css-in-js`** (styled-components/emotion): Dynamic styles
- **CSS 3D Transforms**: Native browser 3D
- **`gsap`** (optional): Advanced timeline animations

### UI Components
- **`react-calendar`**: Enhanced with 3D transforms
- **`react-select`**: Enhanced with 3D dropdowns
- Custom 3D-enhanced components

---

## Implementation Phases

### Phase 1: Foundation
- Set up 3D library infrastructure
- Create global 3D background components
- Implement base color palette and typography
- Build reusable 3D card components

### Phase 2: Core Pages
- Landing page with 3D clock
- Authentication pages (signup/login)
- Manager dashboard
- Employee dashboard

### Phase 3: Feature Pages
- Workplace setup/settings
- Employee management
- Availability pages
- Schedule generation/view

### Phase 4: Polish & Optimization
- Fine-tune animations
- Performance optimization
- Responsive 3D adaptations
- Accessibility considerations

---

## Accessibility Considerations

- Maintain 3D effects while ensuring content remains readable
- Provide reduced-motion alternatives (respect `prefers-reduced-motion`)
- Ensure keyboard navigation works with 3D interactive elements
- Screen reader compatibility for dynamic content
- Color contrast maintained in all states

---

## Notes

- All 3D effects should enhance, not distract from functionality
- Animations should feel purposeful and connected to user actions
- Maintain consistency in timing and depth across all pages
- Test performance on various devices and browsers
- Keep time/scheduling theme consistent in all visual metaphors

---

This design system provides a comprehensive blueprint for implementing modern, 3D-enhanced pages with time-themed animations throughout the Schedify application.
