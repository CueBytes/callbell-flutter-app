# Figma Design Flow & UI/UX Specifications

## 📐 Design System Overview

This document provides a comprehensive design flow for creating the multi-channel social media management platform in Figma. It includes screen flows, component specifications, user journeys, and design patterns based on Callbell and Go High Level platforms.

---

## 🎨 Design Principles

### Core Design Philosophy
1. **Simplicity**: Clean, uncluttered interfaces that prioritize user tasks
2. **Consistency**: Unified design language across web and mobile
3. **Efficiency**: Minimize clicks and cognitive load
4. **Accessibility**: WCAG 2.1 AA compliance
5. **Responsiveness**: Seamless experience across devices

### Color Palette

#### Primary Colors (Exact from Your Design)
- **Primary Dark Navy**: `#222831` - Main background, headers, dark surfaces
- **Secondary Dark Gray**: `#393E46` - Secondary backgrounds, cards, elevated elements
- **Primary Cyan/Teal**: `#00ADB5` - Actions, CTAs, primary buttons, links, highlights
- **Light Gray**: `#EEEEEE` - Light backgrounds, subtle surfaces

#### Neutral Colors
- **Dark Background**: `#222831` - Main app background (dark mode)
- **Card Background**: `#393E46` - Card surfaces, elevated elements
- **Light Background**: `#FFFFFF` - Light mode background
- **Light Gray Surface**: `#EEEEEE` - Subtle backgrounds, disabled states
- **Border Dark**: `#393E46` - Dividers, borders (dark theme)
- **Border Light**: `#E0E0E0` - Dividers, borders (light theme)
- **Text Primary (Dark)**: `#FFFFFF` - Main text on dark backgrounds
- **Text Primary (Light)**: `#222831` - Main text on light backgrounds
- **Text Secondary**: `#B0B3B8` - Secondary text, muted content
- **Text Disabled**: `#6C757D` - Disabled states

#### Semantic Colors
- **Success**: `#00C9A7` - Success messages, confirmations (complementary to cyan)
- **Warning**: `#FFB800` - Warnings, caution
- **Error**: `#FF5252` - Errors, destructive actions
- **Info**: `#00ADB5` - Information, tips (using primary cyan)

#### Channel-Specific Colors
- **WhatsApp**: `#25D366` - WhatsApp branding
- **Instagram**: Linear gradient `#f09433 → #bc1888` - Instagram branding
- **Facebook**: `#1877F2` - Facebook branding
- **Telegram**: `#0088cc` - Telegram branding

#### Usage Guidelines
- **Primary Cyan (`#00ADB5`)**: Use for all primary actions, CTAs, active states, links, and focus indicators
- **Dark Navy (`#222831`)**: Use for main backgrounds, sidebars, navigation bars (dark theme)
- **Dark Gray (`#393E46`)**: Use for cards, modals, elevated surfaces on dark backgrounds
- **Light Gray (`#EEEEEE`)**: Use for subtle backgrounds, input fields, disabled states on light backgrounds

### Typography

#### Font Families
- **Primary**: Inter (modern, clean, excellent readability)
- **Monospace**: Fira Code (for code snippets, API keys)
- **Alternative**: SF Pro (iOS), Roboto (Android)

#### Type Scale
```
h1: 32px / 40px line height / 700 weight
h2: 28px / 36px line height / 700 weight
h3: 24px / 32px line height / 600 weight
h4: 20px / 28px line height / 600 weight
h5: 18px / 24px line height / 600 weight
body-large: 16px / 24px line height / 400 weight
body: 14px / 20px line height / 400 weight
body-small: 12px / 18px line height / 400 weight
caption: 11px / 16px line height / 400 weight
```

### Spacing System
Based on 8px grid:
- `xs`: 4px
- `sm`: 8px
- `md`: 16px
- `lg`: 24px
- `xl`: 32px
- `2xl`: 48px
- `3xl`: 64px

### Elevation (Shadows)
```css
elevation-1: 0 1px 3px rgba(0,0,0,0.12)
elevation-2: 0 2px 6px rgba(0,0,0,0.16)
elevation-3: 0 4px 12px rgba(0,0,0,0.15)
elevation-4: 0 8px 24px rgba(0,0,0,0.15)
```

### Border Radius
- `small`: 4px (inputs, small buttons)
- `medium`: 8px (cards, modals)
- `large`: 12px (prominent cards)
- `xl`: 16px (special elements)
- `pill`: 999px (badges, pills)

---

## 🗺️ User Flow Diagrams

### 1. Onboarding Flow

```
Landing Page
    ↓
Sign Up (Email/Google/Facebook)
    ↓
Email Verification
    ↓
Welcome Screen (Name, Company)
    ↓
Choose Plan (Free Trial / Paid)
    ↓
Connect First Channel
    ├→ WhatsApp Setup Wizard
    ├→ Instagram Connection
    ├→ Facebook Connection
    └→ Telegram Bot Setup
    ↓
Invite Team Members (Optional)
    ↓
Quick Tutorial (Interactive Guide)
    ↓
Main Dashboard
```

### 2. Main Navigation Flow

```
Dashboard (Home)
    ├→ Inbox
    │   ├→ All Conversations
    │   ├→ Unassigned
    │   ├→ My Conversations
    │   └→ Channels Filter (WhatsApp/Instagram/Facebook/Telegram)
    │
    ├→ Contacts
    │   ├→ All Contacts
    │   ├→ Tags Management
    │   ├→ Import Contacts
    │   └→ Contact Details
    │
    ├→ Automation
    │   ├→ Workflows
    │   ├→ Chatbots
    │   ├→ Quick Replies
    │   └→ Templates
    │
    ├→ Broadcasting
    │   ├→ Campaigns
    │   ├→ Create Campaign
    │   └→ Campaign Analytics
    │
    ├→ Content Publishing
    │   ├→ Create Post
    │   ├→ Schedule Post
    │   ├→ Content Calendar
    │   └→ Published Posts
    │
    ├→ Analytics
    │   ├→ Overview
    │   ├→ Team Performance
    │   ├→ Channel Stats
    │   └→ Custom Reports
    │
    ├→ CRM & Pipeline
    │   ├→ Deals
    │   ├→ Pipeline View
    │   └→ Lead Scoring
    │
    └→ Settings
        ├→ Channels
        ├→ Team & Roles
        ├→ Integrations
        ├→ Billing
        └→ Profile
```

### 3. Conversation Flow

```
Inbox View
    ↓
Select Conversation
    ↓
Chat Window Opens
    ├→ View Contact Profile (Right Sidebar)
    ├→ Send Message
    │   ├→ Text
    │   ├→ Media (Image/Video/Document)
    │   ├→ Template Message
    │   ├→ Quick Reply
    │   └→ Emoji/Sticker
    ├→ Assign to Team Member
    ├→ Add Tags
    ├→ Add Internal Note
    ├→ Create Deal/Lead
    └→ Actions
        ├→ Mark as Resolved
        ├→ Archive
        ├→ Block Contact
        └→ Transfer to Another Channel
```

### 4. Workflow Creation Flow

```
Automation → Workflows
    ↓
Click "Create Workflow"
    ↓
Choose Template or Start from Scratch
    ↓
Name Workflow
    ↓
Visual Workflow Builder
    ├→ Add Trigger
    │   ├→ Message Received
    │   ├→ Keyword Detected
    │   ├→ Contact Created
    │   └→ Time-Based
    │
    ├→ Add Conditions
    │   ├→ If/Then/Else
    │   ├→ Contact Field Match
    │   └→ Tag Check
    │
    └→ Add Actions
        ├→ Send Message
        ├→ Assign to Agent
        ├→ Add Tag
        ├→ Create Deal
        ├→ HTTP Request
        └→ Wait/Delay
    ↓
Test Workflow
    ↓
Activate Workflow
```

### 5. Content Publishing Flow

```
Content Publishing → Create Post
    ↓
Select Platforms (Multi-select)
    ├→ Instagram
    ├→ Facebook Page
    └→ (Future: Twitter, LinkedIn)
    ↓
Create Content
    ├→ Upload Media (Image/Video/Carousel)
    ├→ Write Caption
    ├→ Add Hashtags (AI Suggestions)
    └→ Tag Location (Instagram)
    ↓
Choose Publishing Option
    ├→ Publish Now
    └→ Schedule for Later
        ↓
        Select Date & Time
        ↓
        Preview by Platform
    ↓
Publish/Schedule
    ↓
Track Performance (Analytics)
```

---

## 📱 Screen-by-Screen Design Specifications

### 🔐 Authentication Screens

#### 1.1 Landing Page
**Purpose**: First impression, value proposition

**Layout**:
- **Header**: Logo (left) | Navigation (right): Features, Pricing, Login, Sign Up (CTA)
- **Hero Section**:
  - Headline: "Manage All Your Customer Conversations in One Place"
  - Subheadline: "Connect WhatsApp, Instagram, Facebook & Telegram. Automate. Collaborate. Grow."
  - CTA Button: "Start Free Trial" (Primary, large)
  - Secondary CTA: "Watch Demo" (Video icon)
  - Hero Image: Dashboard preview with chat interface
- **Channel Logos**: WhatsApp, Instagram, Facebook, Telegram (centered, grayscale, hover: color)
- **Features Section**: 3-column grid
  - Unified Inbox (icon + title + description)
  - Team Collaboration (icon + title + description)
  - AI Automation (icon + title + description)
- **Social Proof**: "75,000+ businesses trust us" + customer logos
- **Pricing Teaser**: 3 pricing cards (hover: scale 1.03)
- **Footer**: Links, contact, social media

**Interactions**:
- Smooth scroll on anchor links
- Video modal on "Watch Demo"
- Hover animations on cards (scale, shadow)

---

#### 1.2 Sign Up Screen
**Purpose**: User registration

**Layout**:
- **Left Panel** (60% width): Form
  - Logo at top
  - Heading: "Create your account"
  - Email input (with validation icon)
  - Password input (show/hide toggle)
  - Confirm password
  - Checkbox: "I agree to Terms & Privacy Policy"
  - CTA: "Create Account" (full width, primary)
  - Divider: "or sign up with"
  - Social login buttons: Google, Facebook, Apple (icon + text)
  - Link: "Already have an account? Sign in"
- **Right Panel** (40% width): Visual
  - Gradient background
  - Illustration: Team collaboration
  - Testimonial card (floating)

**Validation**:
- Real-time email format check
- Password strength indicator
- Error messages below fields (red text + icon)

**Mobile**: Single column, visual panel removed

---

#### 1.3 Login Screen
**Purpose**: Existing user authentication

**Layout**: Similar to Sign Up
- Email + Password fields
- "Remember me" checkbox
- "Forgot password?" link (right-aligned)
- CTA: "Sign In"
- Social login options
- Link: "Don't have an account? Sign up"

---

### 🏠 Dashboard (Home)

#### 2.1 Dashboard Overview
**Purpose**: High-level metrics and quick actions

**Layout**:
- **Top Bar**:
  - Company logo/name (left)
  - Search bar (center, global search)
  - Notifications bell (icon badge)
  - User avatar + dropdown (right)

- **Sidebar** (240px fixed):
  - Navigation menu items (icon + label)
  - Active state: Primary color background
  - Collapsed mode available

- **Main Content Area**:
  - **Welcome Header**: "Good morning, [Name]"
  - **Quick Stats Cards** (4 columns, equal width):
    1. Active Conversations (number + % change)
    2. Response Time (avg + % change)
    3. Unread Messages (number + % change)
    4. Team Availability (online count / total)

  - **Activity Chart** (full width):
    - Line chart: Conversations over time (7/30/90 days toggle)
    - Multi-line: Incoming vs Outgoing

  - **Recent Conversations** (2/3 width):
    - List: Avatar | Name | Last message preview | Channel icon | Time
    - Click to open in Inbox

  - **Quick Actions** (1/3 width, sidebar):
    - "Start Conversation" button
    - "Create Workflow" button
    - "Schedule Post" button
    - "View Analytics" button

  - **Team Activity Feed**:
    - Timeline: "John resolved 5 conversations"
    - "Sarah created new workflow"
    - Real-time updates

**Responsive**:
- Tablet: Stats 2x2 grid
- Mobile: Stack all elements, sidebar becomes hamburger menu

---

### 💬 Inbox Module

#### 3.1 Inbox Layout (Multi-Panel)
**Purpose**: Manage all conversations in one view

**Layout** (3-panel):

**Left Panel - Conversation List** (320px):
- **Header**:
  - Title: "Inbox"
  - Filter dropdown: All | Unassigned | Mine | Resolved
  - Channel filter pills: All | WhatsApp | Instagram | Facebook | Telegram
  - Search bar

- **Conversation Cards** (scrollable):
  - Avatar (left, with channel badge overlay)
  - Name (bold)
  - Last message preview (truncated, 2 lines)
  - Time/date (right, gray)
  - Unread badge (count, primary color)
  - Assigned agent avatar (bottom right, small)
  - Tags (colored pills below name)
  - Hover: Background color change, show quick actions (pin, archive)

**Center Panel - Chat Window** (fluid, min 480px):
- **Header**:
  - Contact avatar + name + channel icon
  - Status: "Active now" (green dot) or "Last seen 2h ago"
  - Actions (right):
    - Assign to (user icon)
    - Add tags (tag icon)
    - More actions (3-dot menu)
      - Mark as resolved
      - Archive
      - Block
      - Transfer channel

- **Message Thread** (scrollable, reverse chronological):
  - Incoming messages (left-aligned, white background)
  - Outgoing messages (right-aligned, primary color background, white text)
  - System messages (center-aligned, gray background)
  - Media messages (image/video/document preview)
  - Timestamp (small, gray, below each message)
  - Read receipts (double checkmark)
  - Date separators ("Today", "Yesterday", "Mar 15")

- **Message Input Area** (bottom, fixed):
  - Emoji picker (icon button)
  - Text input (multi-line, auto-expand)
  - Attachment button (paperclip icon)
  - Quick reply button (lightning icon)
  - Template button (grid icon)
  - Send button (primary color, arrow icon)
  - Character count (for WhatsApp, 1024 limit)

**Right Panel - Contact Info** (280px, collapsible):
- **Contact Profile**:
  - Avatar (large, center)
  - Name (editable inline)
  - Phone number
  - Email
  - Channel icons (connected platforms)

- **Quick Info**:
  - Tags (colored pills, add/remove)
  - First contacted: Date
  - Last message: Date
  - Total messages: Count
  - Assigned to: Agent name + avatar

- **Custom Fields** (accordion):
  - Add custom fields (e.g., Order ID, Lead Source)

- **Conversation History** (accordion):
  - Timeline of past conversations
  - Filtered by channel

- **Internal Notes** (accordion):
  - Team-only notes
  - Add note (textarea + save button)
  - Note history (timestamp + author)

- **Related Deals** (accordion):
  - Linked CRM deals
  - "Create Deal" button

**Interactions**:
- Click conversation card → Load in center panel
- Real-time message updates (WebSocket)
- Typing indicators ("John is typing...")
- Drag & drop files to send
- Shift+Enter to send (Enter for new line)
- Mark as unread/read on right-click
- Keyboard shortcuts (J/K to navigate conversations)

**Empty States**:
- No conversations: "All caught up! No new messages."
- No unassigned: "Great work! No unassigned conversations."

---

#### 3.2 Message Templates
**Purpose**: Quick responses with pre-defined messages

**Layout** (Modal/Drawer):
- **Header**: "Select Template"
- **Search bar**: Filter templates
- **Category tabs**: Greeting | FAQ | Support | Sales
- **Template Cards**:
  - Template name (bold)
  - Preview text (truncated)
  - Variables highlighted: {{name}}, {{order_id}}
  - Click to insert
  - Edit icon (hover)

**Creating Template**:
- Template name input
- Category dropdown
- Message textarea (with variable insertion)
- Variable picker: Contact fields, custom fields
- Preview pane
- Save button

---

#### 3.3 Quick Replies
**Purpose**: One-click responses

**Layout** (Bottom toolbar in chat):
- Quick reply chips (horizontal scroll)
- Custom quick replies per agent
- Hover to see full message
- Click to send instantly

---

### 👥 Contacts Module

#### 4.1 Contacts List View
**Purpose**: Manage customer database

**Layout**:
- **Header**:
  - Title: "Contacts"
  - Search bar (name, phone, email)
  - Filters: Tags, Channel, Date added
  - Actions: Import CSV, Export CSV, Create Contact

- **Contacts Table** (sortable columns):
  | Avatar | Name | Phone | Email | Tags | Channels | Last Contact | Actions |
  - Pagination (50 per page)
  - Bulk select (checkboxes)
  - Bulk actions: Add tags, Assign to, Export

- **Contact Card** (click to open):
  - Full profile view
  - Edit mode
  - Conversation history
  - Deal history
  - Activity timeline

**Filters Panel** (left sidebar, collapsible):
- Tags (multi-select with color indicators)
- Channels (multi-select)
- Date range picker
- Custom field filters
- Saved filters (create & save filter combinations)

---

#### 4.2 Contact Detail View
**Purpose**: Comprehensive contact profile

**Layout** (Modal or full screen):
- **Header**: Name | Edit button | Delete button
- **Profile Section**:
  - Avatar upload
  - Name, phone, email (inline edit)
  - Custom fields (dynamic, add new)
- **Tabs**:
  - **Overview**: Key info, recent activity
  - **Conversations**: All chats across channels
  - **Deals**: Linked CRM deals
  - **Notes**: Internal team notes
  - **Activity**: Full timeline
- **Actions Sidebar**:
  - Send message (opens inbox)
  - Create deal
  - Add tag
  - Assign to agent

---

#### 4.3 Import Contacts
**Purpose**: Bulk contact upload

**Layout** (Wizard):
- **Step 1**: Upload CSV
  - Drag & drop area
  - Sample CSV download link
- **Step 2**: Map Fields
  - CSV column → System field mapping
  - Auto-detect common fields
- **Step 3**: Review & Import
  - Preview first 10 rows
  - Import button
- **Step 4**: Confirmation
  - Success message + count
  - View imported contacts

---

### 🤖 Automation Module

#### 5.1 Workflows List
**Purpose**: Manage automation workflows

**Layout**:
- **Header**:
  - Title: "Workflows"
  - Create Workflow button (primary CTA)
  - Filter: Active | Draft | Inactive

- **Workflow Cards** (grid, 3 columns):
  - Workflow name
  - Description (truncated)
  - Status badge (Active: green, Draft: yellow)
  - Trigger info: "When message received"
  - Metrics: Triggered X times, Success rate Y%
  - Actions (hover): Edit, Duplicate, Delete, View analytics
  - Toggle switch: Activate/deactivate

**Empty State**: "Create your first workflow to automate tasks"

---

#### 5.2 Workflow Builder (Visual Canvas)
**Purpose**: Create/edit automation workflows

**Layout**:
- **Top Toolbar**:
  - Workflow name (inline edit)
  - Status badge
  - Actions: Save, Test, Activate
  - Zoom controls
  - Minimap (bottom right)

- **Left Sidebar - Element Library**:
  - **Triggers** (drag to canvas):
    - Message Received
    - Keyword Detected
    - Contact Created
    - Tag Added
    - Time-Based (scheduler)
    - Webhook Received
  - **Conditions** (drag to canvas):
    - If/Then/Else
    - Field Comparison
    - Tag Check
    - Time Check
  - **Actions** (drag to canvas):
    - Send Message
    - Assign to Agent
    - Add/Remove Tag
    - Create Deal
    - HTTP Request
    - Wait/Delay
    - Send Email
    - Update Contact Field

- **Canvas** (infinite, grid background):
  - **Nodes**:
    - Trigger (green, circle)
    - Condition (yellow, diamond)
    - Action (blue, rectangle)
  - **Connectors**: Lines with arrows
  - Drag to connect nodes
  - Click node to configure
  - Delete node (hover, X icon)

- **Right Sidebar - Node Configuration**:
  - Node type icon + title
  - Configuration form (dynamic based on node type)
  - Test button (for actions)
  - Save button

**Interactions**:
- Drag & drop nodes from library to canvas
- Connect nodes by dragging from output port to input port
- Click node to open config sidebar
- Pan canvas (drag background)
- Zoom (scroll or toolbar buttons)
- Keyboard shortcuts: Delete (remove node), Cmd+Z (undo)

**Workflow Templates**:
- Pre-built workflows (e.g., "Welcome new customers", "Lead qualification")
- Click to clone & customize

---

#### 5.3 Chatbot Builder
**Purpose**: Create conversational AI bots

**Layout**: Similar to Workflow Builder, but focused on conversation flow
- **Nodes**:
  - User Message (trigger)
  - Bot Response (action)
  - Button Options (action)
  - Quick Reply (action)
  - Collect Input (action)
  - API Call (action)
- **AI Integration**:
  - Toggle: "Enable AI responses (GPT-4)"
  - AI context configuration (system prompt)
  - Fallback messages

---

#### 5.4 Quick Replies Library
**Purpose**: Manage quick response templates

**Layout**:
- **Header**: Title + Create Quick Reply button
- **Category Tabs**: General | Sales | Support | Custom
- **Quick Reply Cards**:
  - Shortcut code (e.g., `/welcome`)
  - Message preview
  - Edit/Delete actions
- **Create/Edit Form** (modal):
  - Shortcut code input
  - Category dropdown
  - Message textarea (with variable support)
  - Save button

---

#### 5.5 Message Templates (WhatsApp)
**Purpose**: Manage WhatsApp approved templates

**Layout**:
- **Header**: Title + Create Template button
- **Status Filter**: Approved | Pending | Rejected
- **Template Cards**:
  - Template name
  - Category: Marketing | Utility | Authentication
  - Status badge
  - Preview text
  - Language
  - Actions: View, Edit, Delete
- **Create Template** (multi-step):
  - Category selection
  - Template name & language
  - Message content (with variable placeholders)
  - Preview pane
  - Submit for approval (WhatsApp)

---

### 📢 Broadcasting Module

#### 6.1 Campaigns List
**Purpose**: View all broadcast campaigns

**Layout**:
- **Header**:
  - Title: "Campaigns"
  - Create Campaign button
  - Filter: All | Scheduled | Sent | Draft

- **Campaign Cards**:
  - Campaign name
  - Channel icons (which platforms)
  - Status: Draft | Scheduled | Sending | Sent
  - Stats: Recipients, Delivered, Read, Replied
  - Date/time
  - Actions: Edit, Duplicate, Delete, View report

**Stats Overview** (top):
- Total campaigns sent
- Total messages delivered
- Average open rate
- Average reply rate

---

#### 6.2 Create Campaign (Multi-Step)
**Purpose**: Broadcast messages to contacts

**Layout** (Wizard):

**Step 1: Campaign Details**
- Campaign name
- Description
- Channel selection: WhatsApp | Instagram | Facebook

**Step 2: Recipients**
- **Option A**: Select from contacts
  - Search/filter contacts
  - Tag-based selection
  - Manual selection (checkboxes)
  - CSV upload
- **Option B**: Upload new contacts
  - CSV upload
- **Preview**: X contacts selected

**Step 3: Message Content**
- **For WhatsApp**: Select approved template
  - Customize variables (name, order ID, etc.)
- **For Instagram/Facebook**: Free text + media
  - Text input (with variable insertion)
  - Upload media (image/video/document)
  - Preview pane (shows how message appears)

**Step 4: Schedule**
- Send now (radio)
- Schedule for later (radio)
  - Date picker
  - Time picker
  - Timezone display
- **Advanced Options**:
  - Rate limiting (messages per minute)
  - Randomize send times (±5 min)

**Step 5: Review & Send**
- Summary of all settings
- Preview first 3 messages
- Estimated cost (if applicable)
- Send/Schedule button

---

#### 6.3 Campaign Report
**Purpose**: Analyze campaign performance

**Layout**:
- **Header**: Campaign name | Date sent
- **Key Metrics Cards**:
  - Total sent
  - Delivered (% + count)
  - Read (% + count)
  - Replied (% + count)
  - Failed (% + count)
- **Delivery Timeline**: Chart showing delivery over time
- **Recipient List** (table):
  | Contact | Status | Delivered Time | Read Time | Replied |
- **Export Options**: PDF, CSV

---

### 📝 Content Publishing Module

#### 7.1 Content Calendar View
**Purpose**: Visual schedule of upcoming posts

**Layout**:
- **Header**:
  - Title: "Content Calendar"
  - Create Post button
  - View toggle: Month | Week | Day

- **Calendar Grid**:
  - Month view: Days in grid, posts as colored dots
  - Week view: Days as columns, posts as cards
  - Day view: Timeline with post cards
  - Post card includes:
    - Thumbnail (if media)
    - Caption preview
    - Platform icons
    - Status: Draft | Scheduled | Published
    - Time

**Drag & Drop**: Reschedule posts by dragging to different date/time

---

#### 7.2 Create Post (Multi-Platform)
**Purpose**: Publish content to social media

**Layout** (Split Screen):

**Left Panel - Content Creation**:
- **Platform Selection** (multi-select):
  - Instagram checkbox
  - Facebook Page checkbox
  - (Future: Twitter, LinkedIn, TikTok)
  - Each platform shows specific requirements

- **Media Upload**:
  - Drag & drop area
  - Support: Image, Video, Carousel
  - Image editor (crop, filter, adjust)
  - Video trimmer

- **Caption**:
  - Textarea (auto-expand)
  - Character counter (per platform)
  - Emoji picker
  - Hashtag suggestions (AI-powered)
  - @ mention autocomplete
  - First comment option (Instagram)

- **Location Tagging** (Instagram):
  - Search location
  - Autocomplete dropdown

- **Product Tagging** (Instagram Shopping):
  - Tag products from catalog

**Right Panel - Preview & Schedule**:
- **Multi-Platform Preview**:
  - Tabs: Instagram | Facebook
  - Mobile phone mockup showing how post appears
  - Carousel preview (swipe)

- **Publishing Options**:
  - Publish Now (button)
  - Schedule (date + time picker)
  - Add to Queue (if queue enabled)

- **Advanced Settings** (accordion):
  - Turn off commenting (Instagram)
  - Hide like count (Instagram)
  - Boost post (Facebook)

**Validation**:
- Min/max character limits per platform
- Required fields (media for Instagram)
- Optimal posting times suggestion

---

#### 7.3 Published Posts List
**Purpose**: View performance of published content

**Layout**:
- **Filter Bar**:
  - Platform filter
  - Date range
  - Status: Published | Failed

- **Post Cards** (grid, 3 columns):
  - Thumbnail
  - Caption (truncated)
  - Platform icon
  - Published date/time
  - Metrics:
    - Likes
    - Comments
    - Shares
    - Reach
  - Click to view detailed analytics

---

### 📊 Analytics Module

#### 8.1 Analytics Dashboard
**Purpose**: Comprehensive performance insights

**Layout**:
- **Header**:
  - Title: "Analytics"
  - Date range picker (Last 7 days, 30 days, Custom)
  - Export button (PDF/CSV)

- **Overview Cards** (4 columns):
  - Total Conversations
  - Avg Response Time
  - Customer Satisfaction (CSAT score)
  - Messages Sent/Received

- **Charts Section**:
  - **Conversations Over Time** (line chart):
    - Multi-line: WhatsApp, Instagram, Facebook, Telegram
    - Toggle channel visibility

  - **Response Time Distribution** (bar chart):
    - < 1 min, 1-5 min, 5-30 min, > 30 min

  - **Busiest Hours** (heatmap):
    - Days of week × Hours of day
    - Color intensity = message volume

  - **Top Performing Agents** (leaderboard):
    - Agent name, Avatar, Conversations resolved, Avg response time, CSAT

- **Channel Breakdown** (tabs):
  - Tab per channel (WhatsApp, Instagram, Facebook, Telegram)
  - Channel-specific metrics

---

#### 8.2 Team Performance
**Purpose**: Agent productivity insights

**Layout**:
- **Team Overview Cards**:
  - Total agents
  - Online now
  - Avg conversations per agent
  - Avg resolution time

- **Agent Performance Table**:
  | Agent | Conversations | Avg Response Time | CSAT | Status |
  - Sortable columns
  - Click agent for detailed view

- **Agent Detail View** (modal):
  - Profile info
  - Performance over time (chart)
  - Recent conversations
  - Feedback from customers

---

#### 8.3 Custom Reports
**Purpose**: Build custom analytics reports

**Layout**:
- **Report Builder**:
  - Metrics selector (multi-select)
  - Dimensions selector (e.g., by channel, by agent, by tag)
  - Filters (date range, channel, tag)
  - Chart type (line, bar, pie)
  - Preview
- **Saved Reports**: List of custom reports
- **Schedule Email**: Auto-send reports to team

---

### 💼 CRM & Pipeline Module

#### 9.1 Pipeline View (Kanban)
**Purpose**: Manage sales pipeline

**Layout**:
- **Header**:
  - Title: "Pipeline"
  - Create Deal button
  - Filter: All | My Deals | Team Deals

- **Pipeline Stages** (horizontal columns):
  - **Stage 1**: Lead (new inquiries)
  - **Stage 2**: Qualified (vetted leads)
  - **Stage 3**: Proposal (sent quote/proposal)
  - **Stage 4**: Negotiation (in discussion)
  - **Stage 5**: Won (closed deal)
  - **Stage 6**: Lost (dead deal)

- **Deal Cards** (in each column):
  - Company/Contact name
  - Deal value ($X,XXX)
  - Contact avatar
  - Assigned agent avatar
  - Tags
  - Last activity (e.g., "Called 2h ago")
  - Drag to move between stages

- **Stage Metrics** (top of each column):
  - Count of deals
  - Total value ($XXX,XXX)
  - Win rate % (for Won/Lost)

**Interactions**:
- Drag & drop cards between stages
- Click card to open deal detail
- Quick actions on hover (call, email, note)

---

#### 9.2 Deal Detail View
**Purpose**: Comprehensive deal information

**Layout** (Modal or full page):
- **Header**:
  - Deal name (inline edit)
  - Stage dropdown (change stage)
  - Actions: Edit, Delete, Duplicate

- **Info Sections**:
  - **Overview**:
    - Contact (linked)
    - Company
    - Deal value
    - Expected close date
    - Assigned agent
    - Tags

  - **Activity Timeline**:
    - All interactions (calls, emails, messages, notes)
    - Add activity button (call, email, note, task)

  - **Products/Services** (if applicable):
    - Line items (product, quantity, price)
    - Total value calculation

  - **Files & Documents**:
    - Proposals, contracts, invoices
    - Upload button

  - **Related Conversations**:
    - Linked chats from Inbox
    - Click to open in Inbox

---

#### 9.3 Deals List View (Alternative)
**Purpose**: Tabular view of all deals

**Layout**:
- **Filter Bar**: Stage, Agent, Date range, Value range
- **Deals Table**:
  | Deal Name | Contact | Stage | Value | Close Date | Agent | Actions |
- **Bulk Actions**: Export, Assign, Delete

---

### ⚙️ Settings Module

#### 10.1 Channels Settings
**Purpose**: Connect and manage messaging channels

**Layout**:
- **Connected Channels** (cards):
  - WhatsApp Business
    - Phone number
    - Status: Connected (green) | Disconnected (red)
    - Actions: Configure, Disconnect
  - Instagram
    - Username
    - Status
    - Actions: Reconnect, Configure
  - Facebook Messenger
    - Page name
    - Status
    - Actions: Reconnect, Configure
  - Telegram
    - Bot name
    - Status
    - Actions: Configure, Regenerate token

- **Add New Channel** (button):
  - Opens wizard for channel connection
  - Step-by-step instructions

---

#### 10.2 Team & Roles
**Purpose**: Manage team members and permissions

**Layout**:
- **Invite Team Member** (form at top):
  - Email input
  - Role dropdown (Admin, Agent, Viewer)
  - Invite button

- **Team Members Table**:
  | Avatar | Name | Email | Role | Status | Actions |
  - Status: Active | Pending invite
  - Actions: Edit role, Remove

- **Roles & Permissions** (accordion):
  - Role list with permissions matrix
  - Custom role creation

---

#### 10.3 Integrations
**Purpose**: Connect third-party apps

**Layout**:
- **Integration Categories** (tabs):
  - CRM (HubSpot, Salesforce)
  - E-commerce (Shopify, WooCommerce)
  - Automation (Zapier, Make)
  - AI (OpenAI)

- **Integration Cards**:
  - App logo
  - App name
  - Description
  - Status: Not connected | Connected
  - Connect/Configure button

- **Webhooks Section**:
  - Webhook URL input
  - Events to subscribe (checkboxes)
  - Test webhook button
  - Webhook logs

---

#### 10.4 Billing & Subscription
**Purpose**: Manage subscription and payments

**Layout**:
- **Current Plan Card**:
  - Plan name (e.g., "Pro Plan")
  - Price per month
  - Features included (checkmarks)
  - Usage: X / Y users, X / Y messages
  - Upgrade/Downgrade buttons

- **Payment Method**:
  - Credit card (last 4 digits)
  - Update card button

- **Billing History** (table):
  | Date | Description | Amount | Status | Invoice |
  - Download invoice (PDF)

- **Usage Statistics**:
  - Current billing period
  - Messages sent (by channel)
  - Storage used
  - API calls

---

#### 10.5 Profile Settings
**Purpose**: User account settings

**Layout**:
- **Profile Information**:
  - Avatar upload
  - Name, Email (inline edit)
  - Phone number
  - Timezone

- **Preferences**:
  - Language
  - Date format
  - Time format
  - Notifications (toggles):
    - Email notifications
    - Desktop notifications
    - Mobile push notifications

- **Security**:
  - Change password
  - Two-factor authentication (toggle + setup)
  - Active sessions (list + revoke)

---

## 📱 Mobile App (Flutter) Design

### Mobile Navigation
- **Bottom Navigation Bar** (5 tabs):
  1. Home (Dashboard)
  2. Inbox (Chat)
  3. Contacts
  4. Notifications
  5. More (Settings)

### Mobile-Specific Patterns

#### Inbox (Mobile)
- **List View**: Simplified conversation cards
- **Swipe Actions**:
  - Swipe right: Mark as read/unread
  - Swipe left: Archive, Delete
- **Chat View**: Full screen
  - Top bar: Back button, Contact name, Actions (3-dot menu)
  - Message thread (scrollable)
  - Input bar (bottom, fixed)

#### Quick Reply (Mobile)
- Floating action button (FAB) in Inbox
- Opens bottom sheet with quick reply templates

#### Notifications (Mobile)
- Pull to refresh
- Notification cards (grouped by type)
- Tap to navigate to relevant screen

---

## 🎨 Component Library

### Buttons

#### Primary Button
- Background: Primary Cyan (`#00ADB5`)
- Text: White, 14px, 600 weight
- Padding: 12px 24px
- Border radius: 8px
- Hover: Darken to `#009BA3`
- Active: Scale 0.98, background `#008A92`
- Disabled: Opacity 0.5, cursor not-allowed

#### Secondary Button
- Background: Transparent
- Border: 1px solid `#00ADB5` (or `#E0E0E0` on light backgrounds)
- Text: Primary Cyan (`#00ADB5`)
- Padding: 12px 24px
- Border radius: 8px
- Hover: Border color to `#009BA3`, background `rgba(0, 173, 181, 0.1)`
- Active: Background `rgba(0, 173, 181, 0.2)`

#### Tertiary Button (Text Only)
- Background: Transparent
- Text: Primary Cyan (`#00ADB5`), 14px, 600 weight
- Padding: 8px 16px
- Hover: Background `rgba(0, 173, 181, 0.1)`
- Active: Background `rgba(0, 173, 181, 0.15)`

#### Icon Button
- Size: 40x40px
- Icon: 20x20px, color `#B0B3B8`
- Border radius: 8px
- Hover: Background `rgba(0, 173, 181, 0.1)`, icon color `#00ADB5`
- Active: Background `rgba(0, 173, 181, 0.2)`

#### Destructive Button
- Background: `#FF5252` (Error red)
- Text: White, 14px, 600 weight
- Padding: 12px 24px
- Border radius: 8px
- Hover: Darken to `#E04848`
- Active: Scale 0.98

### Inputs

#### Text Input
- **Dark Theme**:
  - Background: `#393E46`
  - Border: 1px solid `#4A5059`
  - Text: `#FFFFFF`, 14px
  - Placeholder: `#B0B3B8`, 14px
  - Border radius: 8px
  - Padding: 12px 16px
  - Focus: Border color to `#00ADB5`, shadow `0 0 0 3px rgba(0, 173, 181, 0.1)`
  - Error: Border color to `#FF5252`, error icon (right)

- **Light Theme**:
  - Background: `#FFFFFF`
  - Border: 1px solid `#E0E0E0`
  - Text: `#222831`, 14px
  - Placeholder: `#6C757D`, 14px
  - Focus: Border color to `#00ADB5`, shadow `0 0 0 3px rgba(0, 173, 181, 0.1)`

#### Dropdown
- Trigger: Text input style
- Dropdown icon (right): `#B0B3B8`
- Menu:
  - Background: `#393E46` (dark) or `#FFFFFF` (light)
  - Border: 1px solid `#4A5059` (dark) or `#E0E0E0` (light)
  - Shadow: elevation-3
  - Max-height: 300px, scrollable
  - Item hover: Background `rgba(0, 173, 181, 0.1)`
  - Item selected: Background `rgba(0, 173, 181, 0.15)`, left border 2px `#00ADB5`

#### Checkbox
- Size: 20x20px
- Border: 2px solid `#4A5059` (dark) or `#E0E0E0` (light)
- Border radius: 4px
- Checked:
  - Background: `#00ADB5`
  - Border: `#00ADB5`
  - White checkmark (✓)
- Hover (unchecked): Border color `#00ADB5`
- Label: 14px, left margin 8px, color `#FFFFFF` (dark) or `#222831` (light)

#### Radio Button
- Size: 20x20px (outer circle)
- Border: 2px solid `#4A5059` (dark) or `#E0E0E0` (light)
- Selected:
  - Border color: `#00ADB5`
  - Inner circle: 10x10px, background `#00ADB5`
- Hover (unselected): Border color `#00ADB5`
- Label: 14px, left margin 8px

#### Toggle Switch
- Width: 44px, Height: 24px
- Track (off): Background `#4A5059` (dark) or `#E0E0E0` (light)
- Track (on): Background `#00ADB5`
- Thumb: 20x20px circle, white, shadow
- Transition: 200ms ease

### Cards

#### Basic Card
- **Dark Theme**:
  - Background: `#393E46`
  - Border: 1px solid `#4A5059`
  - Border radius: 12px
  - Padding: 20px
  - Shadow: `0 2px 8px rgba(0, 0, 0, 0.2)`
  - Hover: Shadow `0 4px 16px rgba(0, 0, 0, 0.3)`, slight lift (transform: translateY(-2px))

- **Light Theme**:
  - Background: `#FFFFFF`
  - Border: 1px solid `#E0E0E0`
  - Border radius: 12px
  - Padding: 20px
  - Shadow: `0 2px 8px rgba(0, 0, 0, 0.08)`
  - Hover: Shadow `0 4px 16px rgba(0, 0, 0, 0.12)`, slight lift (transform: translateY(-2px))

#### Stat Card (Dashboard)
- Basic card style
- Icon (top left, 40x40px, background `rgba(0, 173, 181, 0.15)`, icon color `#00ADB5`)
- Value (large, 32px, 700 weight, color `#FFFFFF` dark / `#222831` light)
- Label (14px, color `#B0B3B8`)
- Change indicator:
  - Positive: `#00C9A7` (green) + up arrow ↑
  - Negative: `#FF5252` (red) + down arrow ↓
  - Format: "+12.5%" or "-3.2%", 12px, 600 weight

### Badges

#### Status Badge
- Padding: 4px 12px
- Border radius: pill (999px)
- Font: 12px, 600 weight
- **Colors**:
  - **Success**:
    - Background: `rgba(0, 201, 167, 0.15)`
    - Text: `#00C9A7`
    - Border: 1px solid `rgba(0, 201, 167, 0.3)`
  - **Warning**:
    - Background: `rgba(255, 184, 0, 0.15)`
    - Text: `#FFB800`
    - Border: 1px solid `rgba(255, 184, 0, 0.3)`
  - **Error**:
    - Background: `rgba(255, 82, 82, 0.15)`
    - Text: `#FF5252`
    - Border: 1px solid `rgba(255, 82, 82, 0.3)`
  - **Info**:
    - Background: `rgba(0, 173, 181, 0.15)`
    - Text: `#00ADB5`
    - Border: 1px solid `rgba(0, 173, 181, 0.3)`
  - **Neutral**:
    - Background: `rgba(176, 179, 184, 0.15)`
    - Text: `#B0B3B8`
    - Border: 1px solid `rgba(176, 179, 184, 0.3)`

#### Count Badge (Notification)
- Circle, 20x20px (or 18x18px for small variant)
- Background: `#FF5252` (error red)
- Text: White, 11px, 700 weight
- Position: Absolute, top-right of parent (-4px, -4px)
- Border: 2px solid `#222831` (to create separation from parent)

### Modal

#### Structure
- **Overlay**: `rgba(34, 40, 49, 0.75)`, click to close, backdrop blur 4px (optional)
- **Modal Container**:
  - Center of screen, max-width 600px (small), 800px (medium), 1000px (large)
  - Background: `#393E46` (dark) or `#FFFFFF` (light)
  - Border: 1px solid `#4A5059` (dark) or `#E0E0E0` (light)
  - Border radius: 16px
  - Shadow: `0 20px 60px rgba(0, 0, 0, 0.4)`
- **Header**:
  - Padding: 24px 24px 16px 24px
  - Title: 20px, 700 weight, color `#FFFFFF` (dark) or `#222831` (light)
  - Close button: X icon (20x20px), top-right, color `#B0B3B8`, hover `#00ADB5`
  - Border-bottom: 1px solid `#4A5059` (dark) or `#E0E0E0` (light)
- **Body**:
  - Padding: 24px
  - Max-height: calc(100vh - 200px), scrollable if content exceeds
  - Text color: `#FFFFFF` (dark) or `#222831` (light)
- **Footer**:
  - Padding: 16px 24px 24px 24px
  - Actions (buttons): Right-aligned, gap 12px
  - Border-top: 1px solid `#4A5059` (dark) or `#E0E0E0` (light)

### Toast Notification

#### Structure
- **Position**: Top-right, fixed, 24px from top and right
- **Width**: 360px
- **Background**: `#393E46` (dark) or `#FFFFFF` (light)
- **Border**: 1px solid `#4A5059` (dark) or `#E0E0E0` (light)
- **Border-left**: 4px solid (color by type)
  - Success: `#00C9A7`
  - Error: `#FF5252`
  - Warning: `#FFB800`
  - Info: `#00ADB5`
- **Shadow**: `0 4px 16px rgba(0, 0, 0, 0.3)`
- **Border radius**: 8px
- **Padding**: 16px
- **Content**:
  - Icon (left, 24x24px, colored by type)
  - Message (14px, `#FFFFFF` dark / `#222831` light)
  - Close button (right, X icon, `#B0B3B8`)
- **Auto-dismiss**: 4 seconds (can be disabled for errors)
- **Stack**: Multiple toasts stack vertically with 12px gap
- **Animation**: Slide in from right, fade out

### Tooltip

#### Structure
- Background: `#222831` (dark solid)
- Text: White, 12px, 400 weight
- Padding: 8px 12px
- Border radius: 6px
- Max-width: 200px
- Shadow: `0 2px 8px rgba(0, 0, 0, 0.3)`
- Arrow: 6x6px, pointing to trigger element, same background color
- Trigger: Hover (desktop, 300ms delay) or tap (mobile)
- Z-index: 9999
- Animation: Fade in 150ms

---

## 🔄 Interaction Patterns

### Loading States
- **Page Load**: Full-page spinner (center)
- **Component Load**: Skeleton screens (shimmer effect)
- **Button Action**: Button text replaced with spinner, disabled

### Empty States
- Illustration (large, centered)
- Heading (e.g., "No conversations yet")
- Subtext (helpful tip or action)
- CTA button (if applicable)

### Error States
- Error icon (red, large)
- Error message (clear, actionable)
- Retry button or support link

### Success States
- Checkmark icon (green, animated)
- Success message
- Auto-dismiss or manual close

### Inline Validation
- Real-time validation as user types
- Success icon (green checkmark) on valid input
- Error icon (red X) + error message on invalid input

### Drag & Drop
- Draggable items: Cursor changes to grab hand
- Drop zones: Highlight on drag over (dashed border, colored background)
- Visual feedback during drag (item opacity, ghost element)

### Infinite Scroll
- Auto-load more items as user scrolls near bottom
- Loading spinner at bottom
- "No more items" message when end reached

---

## 🎭 Responsive Breakpoints

### Desktop
- Large: `1440px+` (standard desktop)
- Medium: `1024px - 1439px` (small desktop/tablet landscape)

### Tablet
- `768px - 1023px` (tablet portrait)

### Mobile
- Large: `425px - 767px` (large phone)
- Medium: `375px - 424px` (standard phone)
- Small: `320px - 374px` (small phone)

### Responsive Strategies
- **Desktop**: 3-panel layout (sidebar + main + detail)
- **Tablet**: 2-panel layout (hide detail, show on selection)
- **Mobile**: Single panel (stack, full-screen modals)

---

## ♿ Accessibility Guidelines

### Keyboard Navigation
- All interactive elements accessible via Tab
- Visual focus indicators (outline or border)
- Escape key closes modals/menus
- Enter/Space activates buttons
- Arrow keys navigate lists/menus

### Screen Reader Support
- Semantic HTML (nav, main, article, aside)
- ARIA labels for icon-only buttons
- ARIA live regions for dynamic content (toasts, notifications)
- Alt text for images

### Color Contrast
- WCAG AA standard: 4.5:1 for normal text, 3:1 for large text
- Test all color combinations (text on background)

### Focus Indicators
- Visible outline on focused elements
- Minimum 2px outline, contrasting color

### Touch Targets (Mobile)
- Minimum 44x44px for all interactive elements
- Adequate spacing between touch targets (8px min)

---

## 🎬 Animations & Transitions

### Micro-interactions
- Button hover: Scale 1.02, transition 150ms
- Card hover: Lift (translateY -4px), shadow increase, transition 200ms
- Dropdown open: Fade in + scale from top, 200ms ease-out
- Modal open: Fade in overlay 200ms, scale modal from 0.95 to 1, 250ms ease-out

### Loading Animations
- Spinner: Rotate 360deg, 1s linear infinite
- Skeleton shimmer: Linear gradient slide, 1.5s ease-in-out infinite
- Progress bar: Width animate, transition 300ms

### Page Transitions (Mobile)
- Screen push: Slide left on forward nav, slide right on back
- Modal: Slide up from bottom
- Drawer: Slide in from left/right

### Success/Error Animations
- Success checkmark: Draw stroke animation (SVG), 500ms
- Error shake: Horizontal shake (keyframes), 400ms

---

## 📐 Grid System

### Desktop Grid
- 12-column grid
- Gutter: 24px
- Max-width: 1280px (centered)

### Mobile Grid
- 4-column grid
- Gutter: 16px
- Full width with padding

---

## 🖼️ Iconography

### Icon Library
- Use a consistent icon library: **Lucide Icons** or **Feather Icons**
- Icon sizes: 16px, 20px, 24px, 32px (based on context)
- Stroke width: 2px (consistent across all icons)

### Custom Icons
- For channel logos: Use official brand icons (WhatsApp, Instagram, Facebook, Telegram)
- Ensure SVG format for scalability

---

## 🎨 Design Handoff Checklist

### Figma File Organization
- **Cover Page**: Project overview, design system preview
- **Design System Page**: Colors, typography, components, spacing
- **Flows Page**: User flow diagrams
- **Web Screens**: All desktop views (grouped by module)
- **Mobile Screens**: All mobile views (grouped by module)
- **Prototypes**: Interactive prototypes for key flows

### Developer Handoff
- Export all assets (icons, images) in @1x, @2x, @3x
- Provide design tokens (JSON or CSS variables)
- Document interaction states (hover, active, focus, disabled)
- Include accessibility notes
- Provide Figma dev mode access for specs

---

## 🔗 Key User Journeys to Prototype

### 1. Onboarding Journey
Sign Up → Email Verification → Channel Connection → First Conversation

### 2. Conversation Handling Journey
Inbox → Select Conversation → View Contact Info → Send Message → Resolve

### 3. Workflow Creation Journey
Automation → Create Workflow → Add Trigger → Add Actions → Test → Activate

### 4. Campaign Creation Journey
Broadcasting → Create Campaign → Select Recipients → Compose Message → Schedule → Send

### 5. Post Publishing Journey
Content Publishing → Create Post → Select Platforms → Add Media → Schedule → Publish

---

## 📚 Additional Resources

### Inspiration & References
- **Callbell**: https://www.callbell.eu/en/
- **Go High Level**: https://www.gohighlevel.com/
- **Intercom**: Modern messaging UI patterns
- **Slack**: Team collaboration patterns
- **HubSpot**: CRM and pipeline UI
- **Buffer**: Social media publishing UI

### Design Tools
- **Figma**: Primary design tool
- **FigJam**: User flows, wireframes
- **Lottie**: For animations (if needed)
- **Unsplash/Pexels**: Stock images

### Design Systems to Reference
- **Material Design 3**: https://m3.material.io/
- **Ant Design**: https://ant.design/
- **Chakra UI**: https://chakra-ui.com/
- **Tailwind UI**: https://tailwindui.com/

---

## 📝 Notes for Figma Designer

### Getting Started
1. **Create Design System First**: Establish colors, typography, components before screens
2. **Use Auto Layout**: For responsive components
3. **Create Component Variants**: For different states (hover, active, disabled)
4. **Use Constraints**: For responsive behavior
5. **Organize with Frames**: Group related screens
6. **Name Layers Clearly**: For easy developer handoff

### Best Practices
- **Consistency**: Reuse components, maintain spacing system
- **Reusability**: Create master components for repeated elements
- **Documentation**: Add notes/descriptions to complex interactions
- **Versioning**: Use Figma's version history for major changes
- **Feedback**: Share early, iterate based on feedback

### Mobile-Specific Considerations
- Design for smallest screen first (375px width)
- Use iOS and Android guidelines for platform-specific elements
- Consider safe areas (notches, home indicator)
- Design for one-hand usage (important controls within thumb reach)

---

**Last Updated**: 2025-01-05
**Document Version**: 1.0
**For Questions**: Contact development team or product owner
