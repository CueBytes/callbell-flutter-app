# Social Media Management Platform - Technical Specification Document

**Version:** 1.0
**Date:** 2025-11-05
**Status:** Draft

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Platform Overview](#platform-overview)
3. [Core Features & Modules](#core-features--modules)
4. [Technical Architecture](#technical-architecture)
5. [Database Schema](#database-schema)
6. [API Integrations](#api-integrations)
7. [Technology Stack](#technology-stack)
8. [Security Architecture](#security-architecture)
9. [Scalability & Performance](#scalability--performance)
10. [Development Phases](#development-phases)
11. [MVP vs Full Platform](#mvp-vs-full-platform)
12. [Deployment Architecture](#deployment-architecture)

---

## 1. Executive Summary

### Project Vision
Build a comprehensive social media management platform combining Callbell's unified messaging capabilities with Go High Level's automation, CRM, and workflow features. The platform will enable businesses to manage customer conversations, automate engagement, and drive sales across multiple social media channels.

### Target Market
- Small to medium businesses (SMBs)
- Digital marketing agencies
- E-commerce businesses
- Customer support teams
- Sales teams using social media channels

### Key Differentiators
1. **Unified Inbox**: Centralized messaging across WhatsApp, Instagram, Facebook Messenger, and Telegram
2. **Advanced Automation**: AI-powered chatbots and workflow automation
3. **Integrated CRM**: Full customer lifecycle management with sales pipeline
4. **Mobile-First**: Native Flutter apps for iOS and Android
5. **White-Label Ready**: Agency-friendly with multi-tenant architecture

---

## 2. Platform Overview

### 2.1 Core Objectives

1. **Consolidate Communications**: Unified inbox for all social media conversations
2. **Automate Workflows**: Reduce manual tasks through intelligent automation
3. **Enhance Customer Experience**: Fast response times and personalized interactions
4. **Drive Revenue**: Convert conversations into sales with built-in CRM
5. **Scale Efficiently**: Multi-agent support with team collaboration tools

### 2.2 User Personas

**1. Business Owner/Manager**
- Dashboard overview of all conversations and metrics
- Campaign management and broadcast messaging
- Team performance monitoring
- Revenue and conversion tracking

**2. Sales Agent**
- Unified inbox for customer conversations
- Contact management and history
- Pipeline management
- Quick responses and templates

**3. Support Agent**
- Ticket management and assignment
- Knowledge base access
- Chatbot handoff management
- SLA tracking

**4. Marketing Manager**
- Campaign creation and scheduling
- Audience segmentation
- Analytics and reporting
- A/B testing capabilities

---

## 3. Core Features & Modules

### 3.1 Unified Messaging Module

#### Features from Callbell
- **Multi-Channel Inbox**
  - WhatsApp Business API integration
  - Instagram Direct Messages
  - Facebook Messenger
  - Telegram
  - Unified conversation view with channel indicators
  - Message threading and conversation history

- **Real-Time Communication**
  - WebSocket-based real-time message delivery
  - Typing indicators
  - Read receipts and delivery status
  - Message synchronization across devices
  - Push notifications

- **Team Collaboration**
  - Internal notes on conversations (not visible to customers)
  - @mentions for team members
  - Conversation assignment and routing
  - Department-based distribution
  - Agent availability status
  - Collision detection (multiple agents viewing same chat)

- **Message Management**
  - Rich media support (images, videos, documents, audio)
  - Voice messages
  - Quick replies and saved templates
  - Message scheduling
  - Bulk actions (archive, delete, mark as read)
  - Search and filters

#### Technical Requirements
- Maximum message load time: < 500ms
- Real-time message delivery: < 100ms
- Support for 10,000+ concurrent conversations
- Message retention: configurable (default 2 years)

### 3.2 Contact & Customer Management (CRM)

#### Features from Go High Level
- **Contact Database**
  - Unified customer profiles
  - Custom fields and tags
  - Contact segmentation
  - Import/export (CSV, Excel)
  - Duplicate detection and merging
  - Contact enrichment from conversations

- **Customer 360 View**
  - Conversation history across all channels
  - Purchase history and order tracking
  - Interaction timeline
  - Custom notes and activities
  - Assigned agent/team
  - Customer lifecycle stage

- **Sales Pipeline Management**
  - Customizable pipeline stages
  - Drag-and-drop deal management
  - Deal value tracking
  - Probability and forecast
  - Pipeline analytics
  - Automated stage transitions

- **Lead Scoring**
  - Behavior-based scoring
  - Engagement metrics
  - Custom scoring rules
  - Hot lead identification
  - Lead assignment automation

#### Technical Requirements
- Contact search: < 200ms response time
- Support for 1M+ contacts per organization
- Real-time profile updates
- Data consistency across all modules

### 3.3 Automation & Chatbot Module

#### Features (Callbell + Go High Level Inspired)
- **Visual Flow Builder**
  - Drag-and-drop workflow designer
  - No-code/low-code interface
  - Pre-built templates
  - Conditional logic and branching
  - Variable management
  - Testing and debugging tools

- **Chatbot Capabilities**
  - Welcome messages and auto-replies
  - Keyword-based triggers
  - Intent recognition (AI/ML)
  - Multi-language support
  - Fallback to human agent
  - Business hours configuration
  - Context retention

- **Workflow Automation**
  - Trigger-based actions (new message, keyword, time)
  - Multi-step sequences
  - Conditional branching
  - External API calls (webhooks)
  - Data transformation
  - Loop and delay actions
  - A/B testing support

- **AI Integration**
  - ChatGPT/GPT-4 integration for intelligent responses
  - Sentiment analysis
  - Language detection and translation
  - Smart suggestions for agents
  - Automated summarization
  - Intent extraction

#### Automation Examples
1. Lead qualification flow
2. Appointment booking
3. Order status updates
4. FAQ handling
5. Feedback collection
6. Cart abandonment recovery
7. Onboarding sequences

#### Technical Requirements
- Workflow execution: < 1s per action
- Concurrent workflow support: 10,000+
- Webhook reliability: 99.9%
- AI response time: < 3s

### 3.4 Campaign & Broadcast Module

#### Features from Callbell
- **Mass Messaging**
  - WhatsApp Business API compliant broadcasts
  - Instagram and Facebook bulk messaging
  - Audience segmentation
  - Message templates (pre-approved)
  - Personalization variables
  - Schedule sending

- **Campaign Management**
  - Campaign creation wizard
  - Template library
  - A/B testing
  - Send time optimization
  - Recipient import (CSV)
  - Exclude lists

- **Compliance & Limits**
  - Opt-in/opt-out management
  - Platform rate limit handling
  - Message approval workflow
  - Delivery window configuration
  - Cost estimation

- **Campaign Analytics**
  - Delivery rates
  - Read rates
  - Reply rates
  - Conversion tracking
  - ROI calculation
  - Export reports

#### Technical Requirements
- Message throughput: 10,000 messages/hour
- Retry mechanism for failed deliveries
- Queue management system
- Rate limiting per platform

### 3.5 Team Management Module

#### Features from Callbell
- **User Management**
  - Role-based access control (RBAC)
  - Custom roles and permissions
  - User invitation system
  - SSO/SAML integration (Enterprise)
  - Multi-factor authentication
  - Session management

- **Team Organization**
  - Department/team creation
  - Agent grouping
  - Skill-based routing
  - Workload balancing
  - Availability calendars
  - Shift management

- **Performance Tracking**
  - Agent dashboards
  - Response time metrics
  - Resolution time tracking
  - Conversation volume
  - CSAT scores per agent
  - Leaderboards

- **Collaboration Tools**
  - Internal chat/messaging
  - Team announcements
  - Shared notes
  - Knowledge base access
  - Screen sharing (future)

#### Technical Requirements
- Support for 1000+ agents per organization
- Real-time availability updates
- Audit logging for all actions
- Fine-grained permission system

### 3.6 Analytics & Reporting Module

#### Features from Go High Level
- **Dashboard Analytics**
  - Real-time metrics
  - Customizable widgets
  - Date range filtering
  - Comparison views
  - Export capabilities
  - Scheduled reports

- **Key Metrics**
  - **Conversation Metrics**
    - Total conversations
    - New vs returning customers
    - Channel distribution
    - Peak hours analysis
    - Response time (first, average)
    - Resolution time

  - **Team Metrics**
    - Agent performance
    - Workload distribution
    - Availability tracking
    - SLA compliance
    - Customer satisfaction

  - **Business Metrics**
    - Lead generation
    - Conversion rates
    - Revenue attribution
    - Pipeline velocity
    - Campaign ROI
    - Customer lifetime value

- **Custom Reports**
  - Report builder
  - SQL query support (advanced)
  - Scheduled delivery (email, webhook)
  - White-label reports
  - Export formats (PDF, CSV, Excel)

- **AI-Powered Insights**
  - Trend detection
  - Anomaly alerts
  - Predictive analytics
  - Churn risk identification
  - Upsell opportunities

#### Technical Requirements
- Dashboard load time: < 2s
- Real-time metric updates: < 5s delay
- Historical data: 3+ years retention
- Report generation: < 30s

### 3.7 Integration & API Module

#### Features from Go High Level
- **Built-in Integrations**
  - Zapier integration
  - Webhooks (incoming/outgoing)
  - REST API
  - GraphQL API (future)
  - OAuth 2.0 support

- **E-commerce Integrations**
  - Shopify
  - WooCommerce
  - Magento
  - Custom cart systems

- **CRM Integrations**
  - Salesforce
  - HubSpot
  - Pipedrive
  - Custom CRM systems

- **Payment Gateways**
  - Stripe
  - PayPal
  - Razorpay
  - Regional payment providers

- **Developer Tools**
  - API documentation (Swagger/OpenAPI)
  - Webhook logs
  - API playground
  - SDKs (JavaScript, Python, PHP)
  - Rate limiting and quotas

#### Technical Requirements
- API uptime: 99.95%
- Rate limit: 1000 requests/minute (adjustable)
- Webhook retry: 3 attempts with exponential backoff
- API versioning support

### 3.8 Additional Features

#### Website Widget
- Embeddable chat widget
- Customizable appearance
- Multi-language support
- Pre-chat forms
- File upload support
- Mobile responsive

#### Mobile Apps (Flutter)
- Native iOS and Android apps
- Full feature parity with web
- Offline support
- Push notifications
- Biometric authentication
- Dark mode

#### Compliance & Security
- GDPR compliance tools
- Data export/deletion
- Consent management
- End-to-end encryption (where supported)
- IP whitelisting
- Audit logs

---

## 4. Technical Architecture

### 4.1 Architecture Pattern

**Clean Architecture with Domain-Driven Design (DDD)**

#### Layer Structure

```
┌─────────────────────────────────────────────────────────┐
│                    Presentation Layer                    │
│  (Flutter Mobile + Web, API Controllers, WebSockets)    │
└─────────────────────────────────────────────────────────┘
                           ↓↑
┌─────────────────────────────────────────────────────────┐
│                   Application Layer                      │
│     (Use Cases, Commands, Queries, DTOs, Services)      │
└─────────────────────────────────────────────────────────┘
                           ↓↑
┌─────────────────────────────────────────────────────────┐
│                     Domain Layer                         │
│  (Entities, Value Objects, Domain Events, Aggregates)   │
└─────────────────────────────────────────────────────────┘
                           ↓↑
┌─────────────────────────────────────────────────────────┐
│                  Infrastructure Layer                    │
│  (Database, External APIs, Queue, Cache, File Storage)  │
└─────────────────────────────────────────────────────────┘
```

### 4.2 Microservices Architecture (Future Phase)

**For MVP: Modular Monolith**
**For Scale: Microservices**

#### Core Services

1. **API Gateway Service**
   - Request routing
   - Authentication/authorization
   - Rate limiting
   - API versioning
   - Load balancing

2. **Messaging Service**
   - Message handling and routing
   - Real-time delivery (WebSocket)
   - Message persistence
   - Media handling
   - Channel abstraction

3. **Channel Integration Service**
   - WhatsApp Business API
   - Instagram API
   - Facebook Messenger API
   - Telegram Bot API
   - Webhook management

4. **CRM Service**
   - Contact management
   - Pipeline management
   - Activity tracking
   - Lead scoring
   - Data enrichment

5. **Automation Service**
   - Workflow execution engine
   - Chatbot processing
   - Event triggers
   - Scheduled tasks
   - AI/ML integration

6. **Campaign Service**
   - Broadcast management
   - Template management
   - Queue processing
   - Delivery tracking
   - Analytics collection

7. **Analytics Service**
   - Metrics aggregation
   - Report generation
   - Data warehouse integration
   - Real-time dashboards
   - Export functionality

8. **Notification Service**
   - Push notifications
   - Email notifications
   - SMS notifications
   - Webhook delivery
   - Retry logic

9. **Authentication Service**
   - User authentication
   - Token management
   - SSO integration
   - MFA support
   - Session management

10. **File Storage Service**
    - Media upload/download
    - Image optimization
    - CDN integration
    - Virus scanning
    - Backup management

### 4.3 Communication Patterns

#### Synchronous Communication
- **REST APIs**: External client communication
- **gRPC**: Internal service communication (future)

#### Asynchronous Communication
- **Message Queues**: Task processing (Redis Queue, RabbitMQ)
- **Event Bus**: Domain events and pub/sub (Redis Pub/Sub)
- **WebSockets**: Real-time client updates

### 4.4 Data Flow Architecture

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│   WhatsApp   │────────▶│   Webhook    │────────▶│   Message    │
│   Business   │         │   Receiver   │         │    Queue     │
└──────────────┘         └──────────────┘         └──────────────┘
                                                           │
┌──────────────┐         ┌──────────────┐                │
│  Instagram   │────────▶│   Channel    │────────────────┘
│     API      │         │  Integration │                 │
└──────────────┘         └──────────────┘                 │
                                                           ↓
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│  Facebook    │────────▶│   Message    │────────▶│   Unified    │
│  Messenger   │         │  Processor   │         │   Database   │
└──────────────┘         └──────────────┘         └──────────────┘
                                                           │
                         ┌──────────────┐                 │
                         │  WebSocket   │◀────────────────┘
                         │   Server     │
                         └──────────────┘
                                 │
                                 ↓
                         ┌──────────────┐
                         │   Flutter    │
                         │     App      │
                         └──────────────┘
```

### 4.5 Caching Strategy

**Multi-Layer Caching**

1. **Application Cache (Redis)**
   - User sessions
   - Contact data
   - Conversation metadata
   - API responses
   - Rate limit counters

2. **Database Query Cache**
   - Frequently accessed queries
   - Aggregated statistics
   - Configuration data

3. **CDN Cache**
   - Static assets
   - Media files
   - Profile images
   - Templates

4. **Client-Side Cache**
   - Conversation history
   - Contact list
   - User preferences
   - Offline support

**Cache Invalidation Strategy**
- Time-based expiration (TTL)
- Event-driven invalidation
- LRU eviction policy
- Cache warming for critical data

### 4.6 Real-Time Architecture

**WebSocket Implementation**

```php
// Laravel WebSocket Server (laravel-websockets or Soketi)
- Broadcasting events via Laravel Echo
- Channel authorization
- Presence channels for online users
- Private channels for conversations
- Redis-backed queue for scalability
```

**Event Broadcasting**
- New message received
- Message status update (sent, delivered, read)
- Typing indicators
- Agent availability changes
- Conversation assignments
- System notifications

### 4.7 Queue Architecture

**Queue Types**

1. **High Priority Queue**
   - Real-time message delivery
   - Webhook processing
   - Critical notifications

2. **Normal Priority Queue**
   - Contact updates
   - Analytics processing
   - File processing

3. **Low Priority Queue**
   - Bulk operations
   - Report generation
   - Data exports
   - Cleanup tasks

**Queue Technology**
- **MVP**: Redis Queue (Laravel Queue)
- **Scale**: RabbitMQ or AWS SQS

### 4.8 File Storage Architecture

**Storage Strategy**

1. **Local Storage** (Development)
   - Laravel filesystem abstraction

2. **Cloud Storage** (Production)
   - AWS S3 or DigitalOcean Spaces
   - CDN integration (CloudFlare, AWS CloudFront)
   - Automatic image optimization
   - Lazy loading

**File Categories**
- User uploads (images, videos, documents)
- Profile pictures
- Campaign media
- Export files
- Backup files

---

## 5. Database Schema

### 5.1 Database Technology

**Primary Database**: PostgreSQL 15+
- JSONB support for flexible schemas
- Full-text search capabilities
- Advanced indexing
- Partitioning support for large tables
- Replication and high availability

**Cache/Session Store**: Redis 7+
- In-memory data store
- Pub/Sub for real-time events
- Session management
- Rate limiting
- Queue backend

### 5.2 Core Database Schema

#### Organizations & Multi-Tenancy

```sql
-- Organizations (Tenants)
CREATE TABLE organizations (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    logo_url VARCHAR(500),
    timezone VARCHAR(50) DEFAULT 'UTC',
    locale VARCHAR(10) DEFAULT 'en',
    plan_type VARCHAR(50) NOT NULL, -- starter, pro, enterprise
    subscription_status VARCHAR(20) DEFAULT 'trial', -- trial, active, suspended, cancelled
    subscription_ends_at TIMESTAMP,
    settings JSONB DEFAULT '{}',
    limits JSONB DEFAULT '{}', -- rate limits, user limits, etc.
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_organizations_slug ON organizations(slug);
CREATE INDEX idx_organizations_subscription ON organizations(subscription_status, subscription_ends_at);
```

#### Users & Authentication

```sql
-- Users
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255),
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    avatar_url VARCHAR(500),
    phone VARCHAR(20),
    role VARCHAR(50) NOT NULL, -- owner, admin, manager, agent, viewer
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, suspended
    email_verified_at TIMESTAMP,
    last_login_at TIMESTAMP,
    last_active_at TIMESTAMP,
    preferences JSONB DEFAULT '{}',
    permissions JSONB DEFAULT '[]',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,
    UNIQUE(organization_id, email)
);

CREATE INDEX idx_users_organization ON users(organization_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status);

-- Teams/Departments
CREATE TABLE teams (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Team Members
CREATE TABLE team_members (
    id BIGSERIAL PRIMARY KEY,
    team_id BIGINT NOT NULL REFERENCES teams(id) ON DELETE CASCADE,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role VARCHAR(50) DEFAULT 'member', -- leader, member
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(team_id, user_id)
);
```

#### Messaging Channels

```sql
-- Connected Channels (WhatsApp, Instagram, Facebook, Telegram)
CREATE TABLE channels (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    type VARCHAR(50) NOT NULL, -- whatsapp, instagram, facebook, telegram
    name VARCHAR(100) NOT NULL,
    channel_identifier VARCHAR(255) NOT NULL, -- phone number, page id, bot token
    status VARCHAR(20) DEFAULT 'pending', -- pending, active, error, disconnected
    credentials JSONB NOT NULL, -- encrypted API keys, tokens
    webhook_verify_token VARCHAR(255),
    settings JSONB DEFAULT '{}',
    last_sync_at TIMESTAMP,
    error_message TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,
    UNIQUE(organization_id, type, channel_identifier)
);

CREATE INDEX idx_channels_organization ON channels(organization_id);
CREATE INDEX idx_channels_type ON channels(type);
CREATE INDEX idx_channels_status ON channels(status);
```

#### Contacts & CRM

```sql
-- Contacts
CREATE TABLE contacts (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    email VARCHAR(255),
    phone VARCHAR(20),
    avatar_url VARCHAR(500),
    company VARCHAR(255),
    position VARCHAR(100),
    source VARCHAR(50), -- whatsapp, instagram, facebook, telegram, manual, import
    lead_score INTEGER DEFAULT 0,
    lifecycle_stage VARCHAR(50) DEFAULT 'lead', -- lead, prospect, customer, churned
    assigned_to BIGINT REFERENCES users(id) ON DELETE SET NULL,
    tags JSONB DEFAULT '[]',
    custom_fields JSONB DEFAULT '{}',
    metadata JSONB DEFAULT '{}',
    last_contacted_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_contacts_organization ON contacts(organization_id);
CREATE INDEX idx_contacts_email ON contacts(email);
CREATE INDEX idx_contacts_phone ON contacts(phone);
CREATE INDEX idx_contacts_assigned ON contacts(assigned_to);
CREATE INDEX idx_contacts_stage ON contacts(lifecycle_stage);
CREATE INDEX idx_contacts_tags ON contacts USING GIN(tags);

-- Contact Channel Identifiers (for multi-channel communication)
CREATE TABLE contact_channels (
    id BIGSERIAL PRIMARY KEY,
    contact_id BIGINT NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    channel_id BIGINT NOT NULL REFERENCES channels(id) ON DELETE CASCADE,
    channel_user_id VARCHAR(255) NOT NULL, -- WhatsApp number, Instagram username, etc.
    channel_username VARCHAR(255),
    is_primary BOOLEAN DEFAULT false,
    verified_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(channel_id, channel_user_id)
);

CREATE INDEX idx_contact_channels_contact ON contact_channels(contact_id);
CREATE INDEX idx_contact_channels_channel ON contact_channels(channel_id);

-- Sales Pipeline
CREATE TABLE pipelines (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    is_default BOOLEAN DEFAULT false,
    position INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Pipeline Stages
CREATE TABLE pipeline_stages (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    pipeline_id BIGINT NOT NULL REFERENCES pipelines(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    probability INTEGER DEFAULT 0, -- 0-100
    position INTEGER DEFAULT 0,
    color VARCHAR(7) DEFAULT '#3b82f6',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Deals/Opportunities
CREATE TABLE deals (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    pipeline_id BIGINT NOT NULL REFERENCES pipelines(id) ON DELETE CASCADE,
    stage_id BIGINT NOT NULL REFERENCES pipeline_stages(id) ON DELETE RESTRICT,
    contact_id BIGINT REFERENCES contacts(id) ON DELETE SET NULL,
    assigned_to BIGINT REFERENCES users(id) ON DELETE SET NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    value DECIMAL(15,2) DEFAULT 0,
    currency VARCHAR(3) DEFAULT 'USD',
    probability INTEGER DEFAULT 0,
    expected_close_date DATE,
    closed_at TIMESTAMP,
    status VARCHAR(20) DEFAULT 'open', -- open, won, lost
    lost_reason TEXT,
    custom_fields JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_deals_organization ON deals(organization_id);
CREATE INDEX idx_deals_pipeline ON deals(pipeline_id);
CREATE INDEX idx_deals_stage ON deals(stage_id);
CREATE INDEX idx_deals_contact ON deals(contact_id);
CREATE INDEX idx_deals_assigned ON deals(assigned_to);
CREATE INDEX idx_deals_status ON deals(status);
```

#### Conversations & Messages

```sql
-- Conversations
CREATE TABLE conversations (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    channel_id BIGINT NOT NULL REFERENCES channels(id) ON DELETE CASCADE,
    contact_id BIGINT REFERENCES contacts(id) ON DELETE SET NULL,
    assigned_to BIGINT REFERENCES users(id) ON DELETE SET NULL,
    team_id BIGINT REFERENCES teams(id) ON DELETE SET NULL,
    status VARCHAR(20) DEFAULT 'open', -- open, pending, resolved, closed
    priority VARCHAR(20) DEFAULT 'normal', -- low, normal, high, urgent
    subject VARCHAR(500),
    last_message_at TIMESTAMP,
    last_user_message_at TIMESTAMP,
    last_agent_message_at TIMESTAMP,
    first_response_at TIMESTAMP,
    resolved_at TIMESTAMP,
    closed_at TIMESTAMP,
    message_count INTEGER DEFAULT 0,
    unread_count INTEGER DEFAULT 0,
    tags JSONB DEFAULT '[]',
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_conversations_organization ON conversations(organization_id);
CREATE INDEX idx_conversations_channel ON conversations(channel_id);
CREATE INDEX idx_conversations_contact ON conversations(contact_id);
CREATE INDEX idx_conversations_assigned ON conversations(assigned_to);
CREATE INDEX idx_conversations_status ON conversations(status);
CREATE INDEX idx_conversations_last_message ON conversations(last_message_at DESC);

-- Messages
CREATE TABLE messages (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    conversation_id BIGINT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    channel_id BIGINT NOT NULL REFERENCES channels(id) ON DELETE CASCADE,
    channel_message_id VARCHAR(255), -- External message ID from platform
    sender_type VARCHAR(20) NOT NULL, -- contact, user, bot, system
    sender_id BIGINT, -- user_id or contact_id
    content TEXT,
    content_type VARCHAR(50) DEFAULT 'text', -- text, image, video, audio, file, location, contact
    media_url VARCHAR(1000),
    media_type VARCHAR(50),
    media_size INTEGER,
    metadata JSONB DEFAULT '{}',
    direction VARCHAR(10) NOT NULL, -- inbound, outbound
    status VARCHAR(20) DEFAULT 'sent', -- sent, delivered, read, failed
    delivered_at TIMESTAMP,
    read_at TIMESTAMP,
    failed_reason TEXT,
    is_deleted BOOLEAN DEFAULT false,
    replied_to_id BIGINT REFERENCES messages(id) ON DELETE SET NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_messages_conversation ON messages(conversation_id, created_at DESC);
CREATE INDEX idx_messages_channel ON messages(channel_id);
CREATE INDEX idx_messages_channel_message_id ON messages(channel_message_id);
CREATE INDEX idx_messages_sender ON messages(sender_type, sender_id);
CREATE INDEX idx_messages_status ON messages(status);

-- For full-text search
CREATE INDEX idx_messages_content_search ON messages USING GIN(to_tsvector('english', content));

-- Internal Notes (Team collaboration)
CREATE TABLE conversation_notes (
    id BIGSERIAL PRIMARY KEY,
    conversation_id BIGINT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    mentions JSONB DEFAULT '[]', -- mentioned user_ids
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_conversation_notes_conversation ON conversation_notes(conversation_id);
```

#### Chatbots & Automation

```sql
-- Chatbots
CREATE TABLE chatbots (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    status VARCHAR(20) DEFAULT 'draft', -- draft, active, inactive
    trigger_type VARCHAR(50) NOT NULL, -- always, keyword, business_hours, no_agent
    trigger_config JSONB DEFAULT '{}',
    flow_data JSONB NOT NULL, -- Visual flow builder data
    settings JSONB DEFAULT '{}',
    created_by BIGINT REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_chatbots_organization ON chatbots(organization_id);
CREATE INDEX idx_chatbots_status ON chatbots(status);

-- Chatbot Channel Assignments
CREATE TABLE chatbot_channels (
    id BIGSERIAL PRIMARY KEY,
    chatbot_id BIGINT NOT NULL REFERENCES chatbots(id) ON DELETE CASCADE,
    channel_id BIGINT NOT NULL REFERENCES channels(id) ON DELETE CASCADE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(chatbot_id, channel_id)
);

-- Workflow Automations
CREATE TABLE workflows (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    trigger_type VARCHAR(50) NOT NULL, -- new_conversation, keyword, contact_created, deal_stage_change, time_based
    trigger_config JSONB DEFAULT '{}',
    conditions JSONB DEFAULT '[]',
    actions JSONB NOT NULL, -- Array of action steps
    status VARCHAR(20) DEFAULT 'draft', -- draft, active, inactive
    execution_count INTEGER DEFAULT 0,
    last_executed_at TIMESTAMP,
    created_by BIGINT REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_workflows_organization ON workflows(organization_id);
CREATE INDEX idx_workflows_status ON workflows(status);
CREATE INDEX idx_workflows_trigger ON workflows(trigger_type);

-- Workflow Executions (for logging and debugging)
CREATE TABLE workflow_executions (
    id BIGSERIAL PRIMARY KEY,
    workflow_id BIGINT NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    trigger_data JSONB,
    status VARCHAR(20) NOT NULL, -- running, completed, failed
    error_message TEXT,
    execution_log JSONB DEFAULT '[]',
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP
);

CREATE INDEX idx_workflow_executions_workflow ON workflow_executions(workflow_id);
CREATE INDEX idx_workflow_executions_status ON workflow_executions(status);
```

#### Campaigns & Broadcasting

```sql
-- Message Templates (Pre-approved for WhatsApp)
CREATE TABLE message_templates (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    channel_id BIGINT REFERENCES channels(id) ON DELETE SET NULL,
    name VARCHAR(100) NOT NULL,
    language VARCHAR(10) DEFAULT 'en',
    category VARCHAR(50) NOT NULL, -- marketing, utility, authentication
    template_id VARCHAR(255), -- Platform template ID (WhatsApp)
    content TEXT NOT NULL,
    variables JSONB DEFAULT '[]', -- {{1}}, {{2}}, etc.
    media_type VARCHAR(50), -- image, video, document
    media_url VARCHAR(1000),
    buttons JSONB DEFAULT '[]',
    status VARCHAR(20) DEFAULT 'pending', -- pending, approved, rejected
    approval_status_details TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_message_templates_organization ON message_templates(organization_id);
CREATE INDEX idx_message_templates_status ON message_templates(status);

-- Broadcast Campaigns
CREATE TABLE campaigns (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    channel_id BIGINT NOT NULL REFERENCES channels(id) ON DELETE RESTRICT,
    template_id BIGINT REFERENCES message_templates(id) ON DELETE SET NULL,
    message_content TEXT NOT NULL,
    media_url VARCHAR(1000),
    media_type VARCHAR(50),
    target_type VARCHAR(50) NOT NULL, -- all_contacts, segment, custom_list
    target_config JSONB DEFAULT '{}',
    schedule_type VARCHAR(20) DEFAULT 'immediate', -- immediate, scheduled
    scheduled_at TIMESTAMP,
    status VARCHAR(20) DEFAULT 'draft', -- draft, scheduled, sending, sent, failed
    total_recipients INTEGER DEFAULT 0,
    sent_count INTEGER DEFAULT 0,
    delivered_count INTEGER DEFAULT 0,
    read_count INTEGER DEFAULT 0,
    replied_count INTEGER DEFAULT 0,
    failed_count INTEGER DEFAULT 0,
    cost_estimate DECIMAL(10,2),
    actual_cost DECIMAL(10,2),
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    created_by BIGINT REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_campaigns_organization ON campaigns(organization_id);
CREATE INDEX idx_campaigns_status ON campaigns(status);
CREATE INDEX idx_campaigns_scheduled ON campaigns(scheduled_at);

-- Campaign Recipients
CREATE TABLE campaign_recipients (
    id BIGSERIAL PRIMARY KEY,
    campaign_id BIGINT NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
    contact_id BIGINT NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    personalized_content TEXT,
    status VARCHAR(20) DEFAULT 'pending', -- pending, sent, delivered, read, replied, failed
    channel_message_id VARCHAR(255),
    sent_at TIMESTAMP,
    delivered_at TIMESTAMP,
    read_at TIMESTAMP,
    failed_reason TEXT,
    UNIQUE(campaign_id, contact_id)
);

CREATE INDEX idx_campaign_recipients_campaign ON campaign_recipients(campaign_id);
CREATE INDEX idx_campaign_recipients_status ON campaign_recipients(status);
```

#### Analytics & Metrics

```sql
-- Daily Aggregated Metrics
CREATE TABLE daily_metrics (
    id BIGSERIAL PRIMARY KEY,
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    metric_date DATE NOT NULL,
    metric_type VARCHAR(50) NOT NULL, -- conversations, messages, response_time, etc.
    channel_id BIGINT REFERENCES channels(id) ON DELETE CASCADE,
    user_id BIGINT REFERENCES users(id) ON DELETE CASCADE,
    team_id BIGINT REFERENCES teams(id) ON DELETE CASCADE,
    metric_value DECIMAL(15,2) NOT NULL,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(organization_id, metric_date, metric_type, channel_id, user_id, team_id)
);

CREATE INDEX idx_daily_metrics_organization ON daily_metrics(organization_id, metric_date DESC);
CREATE INDEX idx_daily_metrics_type ON daily_metrics(metric_type);

-- Event Tracking (for detailed analytics)
CREATE TABLE events (
    id BIGSERIAL PRIMARY KEY,
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    event_type VARCHAR(100) NOT NULL, -- message_sent, conversation_resolved, deal_created, etc.
    entity_type VARCHAR(50), -- conversation, message, deal, campaign
    entity_id BIGINT,
    user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    properties JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_events_organization ON events(organization_id, created_at DESC);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_entity ON events(entity_type, entity_id);

-- Table partitioning for events table (monthly partitions)
-- Implement partitioning strategy for large-scale data
```

#### Webhooks & Integrations

```sql
-- Webhook Endpoints
CREATE TABLE webhooks (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    url VARCHAR(1000) NOT NULL,
    secret VARCHAR(255), -- For signature verification
    events JSONB NOT NULL DEFAULT '[]', -- Array of subscribed event types
    status VARCHAR(20) DEFAULT 'active', -- active, inactive, failed
    retry_config JSONB DEFAULT '{}',
    last_triggered_at TIMESTAMP,
    failure_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_webhooks_organization ON webhooks(organization_id);
CREATE INDEX idx_webhooks_status ON webhooks(status);

-- Webhook Logs
CREATE TABLE webhook_logs (
    id BIGSERIAL PRIMARY KEY,
    webhook_id BIGINT NOT NULL REFERENCES webhooks(id) ON DELETE CASCADE,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB,
    response_status INTEGER,
    response_body TEXT,
    error_message TEXT,
    retry_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_webhook_logs_webhook ON webhook_logs(webhook_id, created_at DESC);

-- API Keys
CREATE TABLE api_keys (
    id BIGSERIAL PRIMARY KEY,
    uuid UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    key_hash VARCHAR(255) NOT NULL UNIQUE,
    key_prefix VARCHAR(20) NOT NULL,
    scopes JSONB DEFAULT '[]', -- Array of allowed permissions
    rate_limit INTEGER DEFAULT 1000, -- Requests per minute
    last_used_at TIMESTAMP,
    expires_at TIMESTAMP,
    created_by BIGINT REFERENCES users(id) ON DELETE SET NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    revoked_at TIMESTAMP
);

CREATE INDEX idx_api_keys_organization ON api_keys(organization_id);
CREATE INDEX idx_api_keys_hash ON api_keys(key_hash);
```

#### Tags & Labels

```sql
-- Tags (reusable across contacts, conversations, deals)
CREATE TABLE tags (
    id BIGSERIAL PRIMARY KEY,
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name VARCHAR(50) NOT NULL,
    color VARCHAR(7) DEFAULT '#3b82f6',
    usage_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(organization_id, name)
);

CREATE INDEX idx_tags_organization ON tags(organization_id);
```

#### Audit Logs

```sql
-- Audit Trail
CREATE TABLE audit_logs (
    id BIGSERIAL PRIMARY KEY,
    organization_id BIGINT NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id BIGINT REFERENCES users(id) ON DELETE SET NULL,
    action VARCHAR(100) NOT NULL, -- created, updated, deleted, exported, etc.
    entity_type VARCHAR(50) NOT NULL,
    entity_id BIGINT,
    changes JSONB, -- Before/after values
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_audit_logs_organization ON audit_logs(organization_id, created_at DESC);
CREATE INDEX idx_audit_logs_user ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id);
```

### 5.3 Database Optimization Strategies

#### Indexing Strategy
- B-tree indexes for equality and range queries
- GIN indexes for JSONB and full-text search
- Partial indexes for frequently filtered queries
- Covering indexes for commonly queried columns

#### Partitioning
- Table partitioning for large tables (messages, events, audit_logs)
- Monthly partitions for time-series data
- Automatic partition creation and cleanup

#### Query Optimization
- Prepared statements for repeated queries
- Query result caching
- Eager loading to avoid N+1 queries
- Database view for complex aggregations

#### Backup Strategy
- Daily automated backups
- Point-in-time recovery (PITR)
- Cross-region backup replication
- Regular backup restoration testing

---

## 6. API Integrations

### 6.1 WhatsApp Business Cloud API

#### Overview
Official API by Meta for integrating WhatsApp Business messaging.

#### Integration Requirements

**1. Prerequisites**
- Meta Business Account
- Meta Developer Account
- WhatsApp Business Account (WABA)
- Phone number verification
- Business verification (for higher limits)

**2. Authentication**
- System User Access Token (long-lived)
- Token refresh mechanism
- Webhook verification token

**3. API Endpoints Used**
```
POST /{phone-number-id}/messages - Send messages
GET /{phone-number-id}/media/{media-id} - Download media
POST /{phone-number-id}/media - Upload media
GET /{business-account-id}/message_templates - List templates
POST /{business-account-id}/message_templates - Create templates
```

**4. Webhook Events**
- `messages` - Incoming messages
- `message_status` - Delivery, read receipts
- `contacts` - Contact information updates

**5. Message Types Supported**
- Text messages
- Media (images, videos, documents, audio)
- Location
- Contacts
- Template messages (for broadcasts)
- Interactive buttons and lists
- Reactions (emoji reactions to messages)

**6. Rate Limits & Costs**
- Free tier: 1,000 conversations/month
- Tiered pricing based on conversation volume
- Rate limits based on business verification status
- Quality rating affects limits (High, Medium, Low)

**7. Implementation Notes**
```php
// Laravel Package: missael-anda/laravel-whatsapp
composer require missael-anda/laravel-whatsapp

// Configuration
// Store credentials in channels table (encrypted)
// Use webhook URL: https://your-domain.com/api/webhooks/whatsapp/{channel_uuid}

// Webhook verification
// Verify token on GET request
// Process events on POST request

// Message sending
// Queue-based processing
// Retry logic for failures
// Status tracking via webhooks
```

**8. Compliance Requirements**
- Opt-in required from users
- 24-hour customer service window
- Template approval for marketing messages
- Message template categories (Marketing, Utility, Authentication)

### 6.2 Instagram Messaging API

#### Overview
Part of Facebook Graph API for Instagram Direct Messages.

#### Integration Requirements

**1. Prerequisites**
- Facebook Business Page
- Instagram Business/Creator Account
- Page connected to Instagram account
- Facebook App with Instagram permissions

**2. Authentication**
- Page Access Token (long-lived)
- Required permissions:
  - `instagram_basic`
  - `instagram_manage_messages`
  - `pages_manage_metadata`
  - `pages_messaging`

**3. API Endpoints Used**
```
GET /{ig-user-id}/conversations - List conversations
GET /{conversation-id} - Get conversation details
GET /{conversation-id}/messages - Get messages
POST /{ig-user-id}/messages - Send message
POST /{message-id}/replies - Reply to story
```

**4. Webhook Events**
- `messages` - New messages
- `messaging_postbacks` - Button clicks
- `message_reactions` - Story reactions
- `messaging_seen` - Read receipts

**5. Message Types Supported**
- Text messages
- Media (images, videos, GIFs)
- Story mentions
- Story replies
- Ice breakers (automated welcome)
- Quick replies (button responses)

**6. Limitations**
- Only businesses with Instagram Business/Creator accounts
- Cannot initiate conversations (must respond to user)
- 7-day response window
- Limited to 1,000 requests/hour per app

**7. Implementation Notes**
```php
// Use Facebook SDK or HTTP client
composer require facebook/graph-sdk

// Webhook URL: https://your-domain.com/api/webhooks/instagram/{channel_uuid}

// Handle webhook verification
// Process incoming messages
// Send responses via API

// Store Instagram User ID (IGSID)
// Map to contact records
```

**8. Best Practices**
- Respond within 24 hours for best engagement
- Use quick replies for common questions
- Handle story mentions and replies
- Monitor message tags for context

### 6.3 Facebook Messenger API

#### Overview
Part of Facebook Graph API for Messenger messaging.

#### Integration Requirements

**1. Prerequisites**
- Facebook Business Page
- Facebook App with Messenger product
- Page admin access

**2. Authentication**
- Page Access Token (long-lived)
- Required permissions:
  - `pages_messaging`
  - `pages_manage_metadata`
  - `pages_read_engagement`

**3. API Endpoints Used**
```
POST /{page-id}/messages - Send messages
GET /{page-id}/conversations - List conversations
GET /{conversation-id}/messages - Get messages
POST /{page-id}/message_attachments - Upload attachments
POST /{page-id}/messenger_profile - Set bot profile
```

**4. Webhook Events**
- `messages` - Incoming messages
- `messaging_postbacks` - Button clicks
- `messaging_optins` - Opt-in events
- `message_reads` - Read receipts
- `messaging_referrals` - Referral tracking

**5. Message Types Supported**
- Text messages
- Media attachments (images, videos, audio, files)
- Templates (generic, button, receipt, media)
- Quick replies
- Persistent menu
- Webview extensions

**6. Features**
- Messenger Codes (QR codes)
- Customer Chat Plugin (website widget)
- Send-to-Messenger plugin
- Sponsored messages
- Message tags for specific use cases

**7. Implementation Notes**
```php
// Similar to Instagram API
// Use Facebook SDK
// Webhook URL: https://your-domain.com/api/webhooks/facebook/{channel_uuid}

// Handle multiple webhook events
// Support rich message templates
// Implement persistent menu
```

**8. Message Tags**
- `CONFIRMED_EVENT_UPDATE`
- `POST_PURCHASE_UPDATE`
- `ACCOUNT_UPDATE`
- Limited to 24-hour+1 window with tags

### 6.4 Telegram Bot API

#### Overview
Telegram's Bot API for automated messaging.

#### Integration Requirements

**1. Prerequisites**
- Telegram account
- Bot created via @BotFather
- Bot token

**2. Authentication**
- Bot Token (provided by BotFather)
- No OAuth required

**3. API Methods Used**
```
getUpdates - Get new messages (polling)
setWebhook - Set webhook URL
sendMessage - Send text message
sendPhoto/Video/Document - Send media
sendLocation - Send location
getFile - Download files
```

**4. Webhook Setup**
- Webhook URL must be HTTPS
- SSL certificate required
- Self-signed certificates supported
- Port restrictions: 443, 80, 88, 8443

**5. Message Types Supported**
- Text messages
- Media (photos, videos, documents, audio, voice)
- Stickers and GIFs
- Location and contact
- Polls
- Inline keyboards
- Custom keyboards

**6. Features**
- Inline bots
- Payment integration
- Telegram Passport
- Bot commands
- Group chat support
- Channel management

**7. Implementation Notes**
```php
// Use Telegram Bot SDK
composer require irazasyed/telegram-bot-sdk

// Webhook URL: https://your-domain.com/api/webhooks/telegram/{channel_uuid}

// Set webhook via API call
// Process updates
// Handle commands
```

**8. Rate Limits**
- 30 messages per second to all chats
- 1 message per second per chat
- 20 messages per minute to same group

### 6.5 Integration Architecture

#### Unified Channel Abstraction

```php
// Channel Interface
interface ChannelInterface {
    public function sendMessage(string $recipient, string $message, array $options = []): MessageResult;
    public function sendMedia(string $recipient, string $mediaUrl, string $type, array $options = []): MessageResult;
    public function getProfile(string $userId): ProfileData;
    public function markAsRead(string $messageId): bool;
    public function handleWebhook(Request $request): WebhookResult;
}

// Implementations
- WhatsAppChannel
- InstagramChannel
- FacebookChannel
- TelegramChannel

// Channel Factory
$channel = ChannelFactory::make($channelType, $credentials);
$channel->sendMessage($recipient, $message);
```

#### Webhook Processing Pipeline

```
Incoming Webhook
       ↓
Webhook Validator (verify signature/token)
       ↓
Event Parser (normalize across channels)
       ↓
Queue Job (async processing)
       ↓
Event Handler
       ↓
- Create/Update Conversation
- Store Message
- Trigger Automations
- Send Notifications
- Update Analytics
```

#### Message Queue Architecture

```
High Priority Queue (Real-time messages)
├── Incoming message processing
├── Chatbot responses
└── System notifications

Normal Priority Queue (Regular operations)
├── Contact updates
├── Conversation assignments
└── Analytics updates

Low Priority Queue (Batch operations)
├── Campaign sending
├── Report generation
└── Data exports
```

---

## 7. Technology Stack

### 7.1 Backend Stack (Laravel)

#### Core Framework
```json
{
  "laravel/framework": "^11.0",
  "php": "^8.3"
}
```

#### Essential Packages

**Authentication & Authorization**
```json
{
  "laravel/sanctum": "^4.0",
  "spatie/laravel-permission": "^6.0",
  "laravel/socialite": "^5.0"
}
```

**API & Communication**
```json
{
  "missael-anda/laravel-whatsapp": "^1.0",
  "facebook/graph-sdk": "^6.0",
  "irazasyed/telegram-bot-sdk": "^3.0",
  "guzzlehttp/guzzle": "^7.8"
}
```

**Real-Time & Queue**
```json
{
  "beyondcode/laravel-websockets": "^1.14",
  "laravel/horizon": "^5.0",
  "predis/predis": "^2.2"
}
```
*Alternative: Soketi (open-source Pusher alternative)*

**Database & Caching**
```json
{
  "doctrine/dbal": "^4.0",
  "spatie/laravel-query-builder": "^6.0",
  "spatie/laravel-searchable": "^1.0"
}
```

**File Storage & Media**
```json
{
  "spatie/laravel-medialibrary": "^11.0",
  "intervention/image": "^3.0",
  "league/flysystem-aws-s3-v3": "^3.0"
}
```

**Workflow & Automation**
```json
{
  "spatie/laravel-webhook-server": "^3.0",
  "spatie/laravel-webhook-client": "^3.0",
  "workflow/workflow": "^1.0"
}
```

**Analytics & Monitoring**
```json
{
  "spatie/laravel-analytics": "^5.0",
  "spatie/laravel-activitylog": "^4.0",
  "sentry/sentry-laravel": "^4.0"
}
```

**Utilities**
```json
{
  "spatie/laravel-data": "^4.0",
  "spatie/laravel-sluggable": "^3.0",
  "spatie/laravel-backup": "^9.0",
  "barryvdh/laravel-cors": "^2.0"
}
```

**Testing**
```json
{
  "pestphp/pest": "^3.0",
  "pestphp/pest-plugin-laravel": "^3.0",
  "mockery/mockery": "^1.6"
}
```

### 7.2 Frontend Stack (Flutter)

#### Core Framework
```yaml
flutter: ">=3.16.0"
dart: ">=3.2.0"
```

#### State Management
```yaml
dependencies:
  # Recommended: Riverpod
  flutter_riverpod: ^2.5.0
  riverpod_annotation: ^2.3.0

  # Alternative: Bloc
  flutter_bloc: ^8.1.0
  bloc: ^8.1.0
```

#### Networking & API
```yaml
dependencies:
  dio: ^5.4.0              # HTTP client
  retrofit: ^4.0.0          # Type-safe REST client
  json_annotation: ^4.8.0   # JSON serialization
  freezed_annotation: ^2.4.0 # Immutable models
```

#### Real-Time Communication
```yaml
dependencies:
  socket_io_client: ^2.0.3  # WebSocket
  laravel_echo: ^2.0.0      # Laravel Echo client
  web_socket_channel: ^2.4.0
```

#### Local Storage & Cache
```yaml
dependencies:
  hive: ^2.2.3              # NoSQL database
  hive_flutter: ^1.1.0
  shared_preferences: ^2.2.0
  flutter_secure_storage: ^9.0.0
```

#### UI Components
```yaml
dependencies:
  flutter_chat_ui: ^1.6.0   # Chat UI components
  cached_network_image: ^3.3.0
  image_picker: ^1.0.0
  file_picker: ^6.1.0
  photo_view: ^0.14.0       # Image viewer
  video_player: ^2.8.0
  flutter_slidable: ^3.0.0  # Swipe actions
  pull_to_refresh: ^2.0.0
```

#### Notifications
```yaml
dependencies:
  firebase_messaging: ^14.7.0
  flutter_local_notifications: ^16.3.0
  awesome_notifications: ^0.9.0
```

#### Authentication & Security
```yaml
dependencies:
  local_auth: ^2.2.0        # Biometric auth
  flutter_secure_storage: ^9.0.0
  crypto: ^3.0.3
```

#### Media Handling
```yaml
dependencies:
  image_cropper: ^5.0.0
  video_compress: ^3.1.0
  flutter_sound: ^9.4.0     # Audio recording
  camera: ^0.10.5
```

#### Utilities
```yaml
dependencies:
  intl: ^0.19.0             # Internationalization
  timeago: ^3.6.0           # Relative time
  url_launcher: ^6.2.0
  share_plus: ^7.2.0
  permission_handler: ^11.1.0
  connectivity_plus: ^5.0.0
  package_info_plus: ^5.0.0
```

#### Development Tools
```yaml
dev_dependencies:
  build_runner: ^2.4.0
  freezed: ^2.4.0
  json_serializable: ^6.7.0
  retrofit_generator: ^8.0.0
  riverpod_generator: ^2.3.0
  flutter_launcher_icons: ^0.13.0
  flutter_native_splash: ^2.3.0
```

### 7.3 Infrastructure Stack

#### Application Server
- **Web Server**: Nginx or Caddy
- **PHP-FPM**: PHP 8.3+ with OPcache
- **Process Manager**: Supervisor (for queue workers)

#### Database
- **Primary**: PostgreSQL 15+ (with pgBouncer for connection pooling)
- **Cache/Queue**: Redis 7+ (with Redis Sentinel for HA)

#### Message Queue
- **MVP**: Redis Queue (Laravel Queue)
- **Scale**: RabbitMQ 3.12+ or AWS SQS

#### File Storage
- **Development**: Local filesystem
- **Production**: AWS S3, DigitalOcean Spaces, or MinIO (self-hosted)
- **CDN**: CloudFlare or AWS CloudFront

#### Real-Time
- **WebSocket Server**: Laravel WebSockets or Soketi
- **Broadcasting**: Redis-backed Laravel Echo

#### Monitoring & Logging
- **Application Monitoring**: Sentry
- **Server Monitoring**: New Relic, DataDog, or Prometheus
- **Logging**: Laravel Log (files) or ELK Stack (Elasticsearch, Logstash, Kibana)

#### Search (Optional for Scale)
- **Full-Text Search**: PostgreSQL built-in or Elasticsearch 8+

#### Email Service
- **Transactional Emails**: SendGrid, Mailgun, or AWS SES
- **Email Queue**: Laravel Queue

### 7.4 DevOps & Deployment

#### Containerization
```yaml
# Docker Stack
- PHP 8.3-FPM Alpine
- Nginx Alpine
- PostgreSQL 15
- Redis 7
- Node.js (for asset compilation)
```

#### CI/CD
- **Version Control**: Git (GitHub, GitLab, Bitbucket)
- **CI/CD Pipeline**: GitHub Actions, GitLab CI, or Jenkins
- **Container Registry**: Docker Hub, AWS ECR, or GitLab Registry

#### Orchestration
- **Development**: Docker Compose
- **Production**: Kubernetes (K8s) or Docker Swarm
- **Serverless**: AWS Lambda for specific functions (optional)

#### Hosting Options

**1. Traditional VPS**
- DigitalOcean Droplets
- AWS EC2
- Linode
- Vultr

**2. Platform-as-a-Service (PaaS)**
- Laravel Forge + DigitalOcean/AWS/Linode
- Laravel Vapor (serverless on AWS)
- Heroku
- Platform.sh

**3. Managed Kubernetes**
- AWS EKS
- Google GKE
- DigitalOcean Kubernetes
- Azure AKS

#### Recommended Production Setup (Mid-Scale)

```
Load Balancer (Nginx/HAProxy)
    ↓
Application Servers (3+ instances)
    ├── Laravel App
    ├── PHP-FPM
    └── Queue Workers
    ↓
Cache Layer (Redis Cluster)
    ├── Application cache
    ├── Session storage
    └── Queue backend
    ↓
Database Cluster (PostgreSQL)
    ├── Primary (write)
    └── Replicas (read) - 2+
    ↓
Object Storage (S3-compatible)
    └── Media files, backups
```

### 7.5 Third-Party Services

#### Communication
- **SMS**: Twilio, Vonage (Nexmo), or AWS SNS
- **Email**: SendGrid, Mailgun, or Postmark
- **Push Notifications**: Firebase Cloud Messaging (FCM)

#### Payments
- **Payment Gateway**: Stripe, PayPal, Razorpay
- **Subscription Management**: Stripe Billing or Cashier

#### AI/ML Services
- **Chatbot AI**: OpenAI GPT-4, Anthropic Claude, or Google Gemini
- **Translation**: Google Translate API or DeepL
- **Sentiment Analysis**: AWS Comprehend or Google Natural Language

#### Analytics
- **Product Analytics**: Mixpanel, Amplitude, or PostHog (self-hosted)
- **Error Tracking**: Sentry
- **APM**: New Relic or DataDog

---

## 8. Security Architecture

### 8.1 Authentication & Authorization

#### Multi-Factor Authentication (MFA)
- Time-based OTP (TOTP)
- SMS verification
- Email verification
- Backup codes

#### Single Sign-On (SSO)
- SAML 2.0 support (Enterprise)
- OAuth 2.0 providers (Google, Microsoft)
- Custom OIDC integration

#### API Security
- Laravel Sanctum token-based auth
- Rate limiting per user/IP
- API key management
- Scope-based permissions

#### Role-Based Access Control (RBAC)
```
Roles:
- Owner (full access)
- Admin (all features, no billing)
- Manager (team management, reports)
- Agent (conversations, contacts)
- Viewer (read-only access)

Permissions:
- conversations.view, conversations.create, conversations.assign
- contacts.view, contacts.create, contacts.edit, contacts.delete
- campaigns.create, campaigns.send
- settings.manage
- billing.manage
- etc.
```

### 8.2 Data Security

#### Encryption
- **At Rest**: Database encryption (PostgreSQL encryption)
- **In Transit**: TLS 1.3 for all connections
- **Application Level**: Laravel encryption for sensitive fields
- **Credentials**: Encrypted storage for API keys and tokens

#### Data Privacy
- GDPR compliance tools
- Data retention policies
- Right to be forgotten (data deletion)
- Data export functionality
- Consent management

#### PII Protection
- Minimal data collection
- Anonymization for analytics
- Secure deletion processes
- Access logging

### 8.3 Infrastructure Security

#### Network Security
- Firewall rules (whitelist approach)
- DDoS protection (CloudFlare)
- VPC/Private networking
- IP whitelisting for API access

#### Server Security
- Automated security updates
- SSH key-only access
- Fail2ban for intrusion prevention
- Regular security audits

#### Application Security
- Input validation and sanitization
- SQL injection prevention (prepared statements)
- XSS protection
- CSRF protection (Laravel built-in)
- Secure headers (HSTS, CSP, X-Frame-Options)

#### Secrets Management
- Environment variables (.env)
- AWS Secrets Manager or HashiCorp Vault (production)
- Encrypted credential storage
- Regular secret rotation

### 8.4 Compliance

#### GDPR Requirements
- Data processing agreements
- Privacy policy
- Cookie consent
- Data portability
- Right to erasure

#### Platform Compliance
- WhatsApp Business Policy compliance
- Facebook Platform Policy
- Instagram API Terms
- Telegram Bot API Terms

#### Security Certifications (Future)
- SOC 2 Type II
- ISO 27001
- HIPAA (if healthcare)

---

## 9. Scalability & Performance

### 9.1 Horizontal Scaling

#### Application Scaling
- Stateless application design
- Load balancer distribution
- Auto-scaling based on metrics
- Container orchestration (K8s)

#### Database Scaling
- Read replicas for queries
- Connection pooling (pgBouncer)
- Query optimization
- Caching layer (Redis)

#### Queue Scaling
- Multiple queue workers
- Priority-based queues
- Dedicated job servers
- Queue monitoring (Horizon)

### 9.2 Performance Optimization

#### Backend Performance
- **Response Time Targets**:
  - API endpoints: < 200ms
  - Dashboard load: < 1s
  - Real-time messages: < 100ms

- **Optimization Techniques**:
  - Database query optimization
  - Eager loading (avoid N+1)
  - Response caching
  - Asset minification
  - CDN for static assets
  - OPcache for PHP
  - Redis caching

#### Frontend Performance (Flutter)
- **App Launch Time**: < 2s
- **Screen Transitions**: 60 FPS
- **Image Loading**: Progressive loading with placeholders
- **Offline Support**: Local caching with Hive
- **Lazy Loading**: Paginated lists
- **Code Splitting**: Deferred loading

### 9.3 Capacity Planning

#### Initial Capacity (MVP)
- **Users**: 100 organizations, 500 agents
- **Conversations**: 10,000 active conversations
- **Messages**: 100,000 messages/day
- **Contacts**: 100,000 contacts

#### Scale Targets (Year 1)
- **Users**: 1,000 organizations, 5,000 agents
- **Conversations**: 100,000 active conversations
- **Messages**: 1M messages/day
- **Contacts**: 1M contacts

#### Infrastructure Scaling Path
```
MVP (Month 1-3):
- 1 Application server (4 CPU, 8GB RAM)
- 1 Database server (2 CPU, 4GB RAM)
- 1 Redis server (2 CPU, 2GB RAM)

Growth (Month 4-12):
- 3 Application servers (4 CPU, 8GB RAM each)
- 1 Database primary + 2 replicas (4 CPU, 8GB RAM each)
- 2 Redis servers (cluster mode)
- Load balancer

Scale (Year 2+):
- Auto-scaling application servers (10+ instances)
- Database sharding or managed service (AWS RDS, Google Cloud SQL)
- Redis cluster (6+ nodes)
- CDN integration
- Message queue cluster (RabbitMQ or AWS SQS)
```

### 9.4 Monitoring & Alerting

#### Key Metrics to Monitor
- **Application Metrics**:
  - Response times (p50, p95, p99)
  - Error rates
  - Request throughput
  - Queue length and processing time

- **Infrastructure Metrics**:
  - CPU usage
  - Memory usage
  - Disk I/O
  - Network traffic

- **Business Metrics**:
  - Active users
  - Messages processed
  - Webhook success rate
  - API rate limit hits

#### Alerting Thresholds
- Response time > 1s (P95)
- Error rate > 1%
- Queue length > 10,000 jobs
- Database CPU > 80%
- Disk usage > 85%

#### Tools
- **APM**: New Relic, DataDog, or Sentry Performance
- **Logs**: ELK Stack or managed solutions
- **Uptime**: Pingdom, UptimeRobot
- **Custom Dashboards**: Grafana + Prometheus

---

## 10. Development Phases

### Phase 1: MVP Development (Months 1-3)

#### Milestone 1.1: Foundation (Weeks 1-2)
**Backend**
- [ ] Laravel project setup with architecture
- [ ] Database schema implementation
- [ ] Authentication system (email/password)
- [ ] Multi-tenant setup (organizations)
- [ ] API structure and routing
- [ ] Basic RBAC implementation

**Frontend**
- [ ] Flutter project setup
- [ ] State management setup (Riverpod)
- [ ] Authentication screens
- [ ] Navigation structure
- [ ] API service layer
- [ ] Local storage setup

**DevOps**
- [ ] Docker development environment
- [ ] Git repository and branching strategy
- [ ] CI/CD pipeline setup

**Deliverables**: Development environment, authentication working

---

#### Milestone 1.2: Messaging Core (Weeks 3-5)
**Backend**
- [ ] WhatsApp Business API integration
- [ ] Webhook receiver and validation
- [ ] Message storage and retrieval
- [ ] Conversation management
- [ ] Contact creation from messages
- [ ] Real-time broadcasting (WebSockets)

**Frontend**
- [ ] Conversation list screen
- [ ] Chat interface
- [ ] Message types (text, images)
- [ ] Real-time message updates
- [ ] Push notifications setup

**Testing**
- [ ] Unit tests for message handling
- [ ] Integration tests for WhatsApp API

**Deliverables**: WhatsApp messaging working end-to-end

---

#### Milestone 1.3: Contact Management (Weeks 6-7)
**Backend**
- [ ] Contact CRUD operations
- [ ] Contact profile enrichment
- [ ] Contact search and filtering
- [ ] Contact assignment to agents
- [ ] Activity timeline

**Frontend**
- [ ] Contact list screen
- [ ] Contact detail view
- [ ] Contact creation/editing
- [ ] Contact search
- [ ] Contact profile in chat

**Deliverables**: Complete contact management

---

#### Milestone 1.4: Team Collaboration (Weeks 8-9)
**Backend**
- [ ] User management (invite, roles)
- [ ] Team/department creation
- [ ] Conversation assignment
- [ ] Internal notes
- [ ] @mentions and notifications

**Frontend**
- [ ] Team management screens
- [ ] Conversation assignment UI
- [ ] Internal notes interface
- [ ] Notification system

**Deliverables**: Multi-agent collaboration

---

#### Milestone 1.5: Basic Analytics (Weeks 10-11)
**Backend**
- [ ] Metrics collection
- [ ] Dashboard data aggregation
- [ ] Response time calculations
- [ ] Agent performance metrics

**Frontend**
- [ ] Dashboard overview
- [ ] Basic analytics charts
- [ ] Agent performance view

**Deliverables**: Analytics dashboard

---

#### Milestone 1.6: MVP Polish & Testing (Week 12)
- [ ] Bug fixes and refinements
- [ ] Performance optimization
- [ ] Security audit
- [ ] Documentation
- [ ] Beta testing with pilot users
- [ ] Deployment to production

**MVP Feature Checklist:**
✅ WhatsApp integration
✅ Unified inbox
✅ Contact management
✅ Multi-agent support
✅ Basic analytics
✅ Mobile app (iOS + Android)

---

### Phase 2: Feature Expansion (Months 4-6)

#### Milestone 2.1: Additional Channels (Weeks 13-15)
- [ ] Instagram Direct integration
- [ ] Facebook Messenger integration
- [ ] Telegram Bot integration
- [ ] Multi-channel unified view
- [ ] Channel-specific features

**Deliverables**: 4 messaging channels integrated

---

#### Milestone 2.2: Automation & Chatbots (Weeks 16-19)
- [ ] Visual flow builder (frontend)
- [ ] Workflow engine (backend)
- [ ] Chatbot trigger system
- [ ] Keyword-based responses
- [ ] Business hours configuration
- [ ] Fallback to human agent
- [ ] Pre-built templates

**Deliverables**: Chatbot and automation system

---

#### Milestone 2.3: CRM Enhancement (Weeks 20-22)
- [ ] Sales pipeline management
- [ ] Deal tracking
- [ ] Custom fields for contacts
- [ ] Tags and segmentation
- [ ] Lead scoring
- [ ] Activity logging
- [ ] Notes and tasks

**Deliverables**: Full CRM functionality

---

#### Milestone 2.4: Campaign Module (Weeks 23-24)
- [ ] Broadcast campaign creation
- [ ] Template management
- [ ] Audience segmentation
- [ ] Campaign scheduling
- [ ] Delivery tracking
- [ ] Campaign analytics

**Deliverables**: Broadcast campaigns

---

### Phase 3: Advanced Features (Months 7-9)

#### Milestone 3.1: AI Integration (Weeks 25-27)
- [ ] GPT-4 integration
- [ ] AI-powered responses
- [ ] Sentiment analysis
- [ ] Language detection
- [ ] Smart reply suggestions
- [ ] Conversation summarization

**Deliverables**: AI-enhanced features

---

#### Milestone 3.2: Advanced Analytics (Weeks 28-30)
- [ ] Custom report builder
- [ ] Advanced metrics
- [ ] Forecasting and trends
- [ ] Export functionality
- [ ] Scheduled reports
- [ ] White-label reports

**Deliverables**: Enterprise analytics

---

#### Milestone 3.3: Integrations & API (Weeks 31-33)
- [ ] Public REST API
- [ ] API documentation (Swagger)
- [ ] Webhook management
- [ ] Zapier integration
- [ ] E-commerce integrations (Shopify, WooCommerce)
- [ ] CRM integrations (Salesforce, HubSpot)
- [ ] Payment gateway integration

**Deliverables**: Integration ecosystem

---

#### Milestone 3.4: Enterprise Features (Weeks 34-36)
- [ ] SSO/SAML integration
- [ ] Advanced permissions
- [ ] Audit logs
- [ ] Compliance tools (GDPR)
- [ ] Data export/import
- [ ] White-labeling
- [ ] Custom branding

**Deliverables**: Enterprise-ready platform

---

### Phase 4: Optimization & Scale (Months 10-12)

#### Milestone 4.1: Performance Optimization
- [ ] Database query optimization
- [ ] Caching improvements
- [ ] CDN integration
- [ ] Code refactoring
- [ ] Load testing
- [ ] Performance monitoring

---

#### Milestone 4.2: Infrastructure Scaling
- [ ] Kubernetes deployment
- [ ] Database replication
- [ ] Auto-scaling setup
- [ ] Global CDN
- [ ] Regional deployments
- [ ] Disaster recovery

---

#### Milestone 4.3: Mobile App Enhancement
- [ ] Offline mode
- [ ] Background sync
- [ ] App optimization
- [ ] Push notification improvements
- [ ] Dark mode
- [ ] Accessibility features

---

#### Milestone 4.4: Platform Maturity
- [ ] Security audit and penetration testing
- [ ] Compliance certifications
- [ ] Documentation completion
- [ ] Training materials
- [ ] Help center
- [ ] Community building

---

## 11. MVP vs Full Platform

### 11.1 MVP Features (Months 1-3)

**Core Functionality - MUST HAVE**

✅ **Messaging**
- WhatsApp Business API integration only
- Unified inbox for conversations
- Text and media messages (images, documents)
- Real-time message delivery
- Message history

✅ **Contacts**
- Basic contact management
- Contact profiles with history
- Search and filtering
- Auto-creation from conversations

✅ **Team Collaboration**
- User management (5 roles: Owner, Admin, Manager, Agent, Viewer)
- Conversation assignment
- Internal notes
- Basic notifications

✅ **Mobile App**
- Flutter app (iOS + Android)
- Core messaging features
- Push notifications
- Basic contact management

✅ **Analytics**
- Dashboard with key metrics
- Response time tracking
- Agent performance
- Conversation volume

✅ **Authentication**
- Email/password login
- Role-based access control
- Basic security features

**MVP Limitations:**
- Single channel (WhatsApp only)
- No automation or chatbots
- No campaigns/broadcasts
- No CRM pipeline
- No integrations
- Basic analytics only
- No AI features

**Target Users:**
- Small businesses (1-10 agents)
- Testing and validation
- Beta users

**Development Time:** 3 months
**Team Size:** 3-4 developers (2 backend, 1 mobile, 1 designer)

---

### 11.2 Full Platform Features (Months 4-12)

**Extended Functionality - SHOULD HAVE**

✅ **Multi-Channel Support**
- WhatsApp Business
- Instagram Direct
- Facebook Messenger
- Telegram
- Unified view across all channels

✅ **Automation & Chatbots**
- Visual flow builder
- Keyword triggers
- Business hours configuration
- Chatbot templates
- Human handoff

✅ **CRM Features**
- Sales pipeline management
- Deal tracking
- Custom fields
- Lead scoring
- Tags and segmentation

✅ **Campaign Management**
- Broadcast campaigns
- Template management
- Audience segmentation
- Scheduling
- Campaign analytics

✅ **Advanced Analytics**
- Custom reports
- Data export
- Scheduled reports
- Forecasting
- ROI tracking

✅ **Integrations**
- REST API
- Webhooks
- Zapier
- E-commerce (Shopify, WooCommerce)
- Payment gateways (Stripe)

✅ **AI Features**
- GPT-4 integration
- Smart replies
- Sentiment analysis
- Conversation summarization

✅ **Enterprise Features**
- SSO/SAML
- Advanced permissions
- Audit logs
- GDPR tools
- White-labeling

**Target Users:**
- Medium to large businesses (10-100+ agents)
- Digital agencies
- E-commerce companies

**Development Time:** 9 additional months (12 months total)
**Team Size:** 6-8 developers (3 backend, 2 mobile, 2 frontend/web, 1 QA)

---

### 11.3 Feature Comparison Matrix

| Feature | MVP | Phase 2 | Phase 3 | Phase 4 |
|---------|-----|---------|---------|---------|
| **Messaging** |
| WhatsApp | ✅ | ✅ | ✅ | ✅ |
| Instagram | ❌ | ✅ | ✅ | ✅ |
| Facebook | ❌ | ✅ | ✅ | ✅ |
| Telegram | ❌ | ✅ | ✅ | ✅ |
| **Contacts** |
| Basic CRM | ✅ | ✅ | ✅ | ✅ |
| Custom Fields | ❌ | ❌ | ✅ | ✅ |
| Sales Pipeline | ❌ | ❌ | ✅ | ✅ |
| Lead Scoring | ❌ | ❌ | ✅ | ✅ |
| **Automation** |
| Chatbots | ❌ | ✅ | ✅ | ✅ |
| Workflows | ❌ | ✅ | ✅ | ✅ |
| AI Responses | ❌ | ❌ | ✅ | ✅ |
| **Campaigns** |
| Broadcasts | ❌ | ❌ | ✅ | ✅ |
| Segmentation | ❌ | ❌ | ✅ | ✅ |
| **Analytics** |
| Basic Dashboard | ✅ | ✅ | ✅ | ✅ |
| Custom Reports | ❌ | ❌ | ✅ | ✅ |
| AI Insights | ❌ | ❌ | ✅ | ✅ |
| **Integrations** |
| Public API | ❌ | ❌ | ✅ | ✅ |
| Webhooks | ❌ | ❌ | ✅ | ✅ |
| Zapier | ❌ | ❌ | ✅ | ✅ |
| E-commerce | ❌ | ❌ | ✅ | ✅ |
| **Enterprise** |
| SSO/SAML | ❌ | ❌ | ❌ | ✅ |
| White-label | ❌ | ❌ | ❌ | ✅ |
| Audit Logs | ❌ | ❌ | ✅ | ✅ |

---

## 12. Deployment Architecture

### 12.1 Development Environment

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: ./docker/php
    volumes:
      - ./:/var/www/html
    environment:
      - APP_ENV=local
      - DB_HOST=postgres
      - REDIS_HOST=redis

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./:/var/www/html
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=socialcrm
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=secret
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  soketi:
    image: 'quay.io/soketi/soketi:latest-16-alpine'
    ports:
      - '6001:6001'
    environment:
      - SOKETI_DEFAULT_APP_ID=app-id
      - SOKETI_DEFAULT_APP_KEY=app-key
      - SOKETI_DEFAULT_APP_SECRET=app-secret

volumes:
  postgres_data:
```

### 12.2 Staging Environment

**Infrastructure:**
- Single VPS (DigitalOcean Droplet or AWS EC2)
- 4 CPU cores, 8GB RAM
- PostgreSQL on same server
- Redis on same server
- Nginx as web server

**Configuration:**
- SSL/TLS certificate (Let's Encrypt)
- Automated deployments via Git webhook
- Database backups (daily)
- Limited to team testing

### 12.3 Production Environment (Initial)

**Architecture:**
```
                    [CloudFlare CDN]
                           ↓
              [Load Balancer (Nginx/HAProxy)]
                           ↓
        ┌──────────────────┼──────────────────┐
        ↓                  ↓                   ↓
  [App Server 1]    [App Server 2]      [App Server 3]
  (Laravel App)     (Laravel App)       (Laravel App)
  (Queue Workers)   (Queue Workers)     (Queue Workers)
        └──────────────────┼──────────────────┘
                           ↓
                    [Redis Cluster]
                    (Cache + Queue)
                           ↓
              [PostgreSQL Primary + Replicas]
              (Primary: Write, Replicas: Read)
                           ↓
                   [S3-Compatible Storage]
                   (Media files, backups)
```

**Server Specifications:**

1. **Application Servers (3x)**
   - 4 CPU cores, 8GB RAM
   - Laravel app + Queue workers
   - Auto-scaling enabled

2. **Database Server (Primary)**
   - 4 CPU cores, 8GB RAM
   - PostgreSQL 15
   - Daily backups to S3

3. **Database Replicas (2x)**
   - 2 CPU cores, 4GB RAM
   - Read-only queries

4. **Redis Cluster (2x)**
   - 2 CPU cores, 4GB RAM
   - Master-replica configuration

5. **Load Balancer**
   - 2 CPU cores, 2GB RAM
   - SSL termination
   - Health checks

**Total Initial Cost Estimate:**
- VPS Hosting: $200-300/month
- Object Storage: $20/month
- CDN: $20/month
- Backups: $30/month
- **Total: ~$300/month**

### 12.4 Production Environment (Scaled)

**For 10,000+ users:**

- Kubernetes cluster (AWS EKS, Google GKE, or DigitalOcean)
- Managed database (AWS RDS or Google Cloud SQL)
- Managed Redis (AWS ElastiCache)
- CDN (CloudFlare Enterprise)
- Object storage (AWS S3 with CloudFront)
- Message queue (AWS SQS or RabbitMQ cluster)
- Auto-scaling: 10-50 application pods

**Estimated Cost:** $1,500-3,000/month

### 12.5 Deployment Strategy

**Git Workflow:**
```
main (production) ← merge from staging
  ↑
staging ← merge from develop
  ↑
develop ← feature branches
```

**CI/CD Pipeline (GitHub Actions):**
```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main, staging]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: |
          composer install
          php artisan test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to server
        run: |
          ssh user@server 'cd /var/www && git pull && composer install --no-dev && php artisan migrate --force && php artisan config:cache'
```

**Zero-Downtime Deployment:**
- Use Laravel Envoy or Deployer
- Blue-green deployment strategy
- Health checks before traffic routing
- Automatic rollback on failure

### 12.6 Backup Strategy

**Database Backups:**
- Automated daily backups
- Point-in-time recovery (PITR)
- Retention: 30 days
- Cross-region replication
- Monthly backup testing

**File Backups:**
- S3 versioning enabled
- Lifecycle policies for old files
- Disaster recovery plan

**Application Backups:**
- Git version control
- Docker images tagged and stored
- Configuration backups

---

## 13. Cost Estimation

### 13.1 Development Costs

**Team Composition (12 months):**
- 2 Senior Backend Developers (Laravel): $120k/year × 2 = $240k
- 1 Senior Mobile Developer (Flutter): $110k/year = $110k
- 1 Frontend Developer (for web dashboard): $100k/year = $100k
- 1 UI/UX Designer: $90k/year = $90k
- 1 QA Engineer (from Month 4): $80k/year × 0.75 = $60k
- 1 DevOps Engineer (part-time): $50k/year = $50k
- 1 Project Manager: $100k/year = $100k

**Total Development Cost: ~$750k/year**

**Offshore Alternative (50% cost reduction):**
- Total: ~$375k/year

### 13.2 Infrastructure Costs (Annual)

**MVP Phase (Months 1-3):**
- Development servers: $100/month × 3 = $300
- Staging environment: $50/month × 3 = $150
- **Total: ~$450**

**Production Phase (Months 4-12):**
- Hosting (scaled): $500/month × 9 = $4,500
- CDN & Storage: $100/month × 9 = $900
- Third-party services: $200/month × 9 = $1,800
- **Total: ~$7,200**

**Year 1 Infrastructure: ~$7,650**

### 13.3 Third-Party Services (Annual)

- SendGrid (emails): $500/year
- Firebase (notifications): $300/year
- Sentry (monitoring): $300/year
- OpenAI API (Phase 3): $1,000/year
- SSL certificates: $100/year
- Domain & misc: $200/year

**Total: ~$2,400/year**

### 13.4 WhatsApp Business API Costs

**Conversation-Based Pricing:**
- Free tier: 1,000 conversations/month
- User-initiated: $0.005-0.05 per conversation (region-dependent)
- Business-initiated: $0.01-0.10 per conversation

**Estimated for 10,000 conversations/month:**
- ~$300-500/month
- **Annual: ~$4,000-6,000**

### 13.5 Total Year 1 Investment

**Full-Time Team:**
- Development: $750,000
- Infrastructure: $7,650
- Services: $2,400
- WhatsApp API: $5,000
- **Total: ~$765,050**

**Offshore Team:**
- Development: $375,000
- Infrastructure: $7,650
- Services: $2,400
- WhatsApp API: $5,000
- **Total: ~$390,050**

---

## 14. Risk Assessment & Mitigation

### 14.1 Technical Risks

**Risk 1: API Rate Limiting**
- **Impact**: Service disruption
- **Mitigation**: Implement queue management, rate limit monitoring, graceful degradation

**Risk 2: WhatsApp Business Policy Changes**
- **Impact**: Feature limitations or increased costs
- **Mitigation**: Multi-channel strategy, diversification, compliance monitoring

**Risk 3: Data Loss**
- **Impact**: Customer trust, legal issues
- **Mitigation**: Automated backups, PITR, disaster recovery plan

**Risk 4: Security Breach**
- **Impact**: Data compromise, reputation damage
- **Mitigation**: Security audits, encryption, regular updates, penetration testing

**Risk 5: Scalability Issues**
- **Impact**: Poor user experience, downtime
- **Mitigation**: Load testing, performance monitoring, horizontal scaling architecture

### 14.2 Business Risks

**Risk 1: Market Competition**
- **Impact**: Slower growth
- **Mitigation**: Unique features (AI, automation), excellent UX, competitive pricing

**Risk 2: Platform Dependencies**
- **Impact**: Service interruptions
- **Mitigation**: Abstract platform APIs, fallback mechanisms, terms compliance

**Risk 3: Regulatory Changes (GDPR, etc.)**
- **Impact**: Compliance costs, feature changes
- **Mitigation**: Built-in compliance tools, legal consultation, data protection by design

---

## 15. Success Metrics & KPIs

### 15.1 Product Metrics

**User Adoption:**
- Active organizations
- Daily active users (DAU)
- Weekly active users (WAU)
- User retention rate (Week 1, Month 1, Month 3)

**Engagement:**
- Messages sent per day
- Conversations handled per agent
- Average session duration
- Feature adoption rate

**Performance:**
- Average response time (API, dashboard)
- Message delivery success rate
- Uptime percentage (target: 99.9%)
- Error rate (target: <1%)

### 15.2 Business Metrics

**Revenue (if applicable):**
- Monthly Recurring Revenue (MRR)
- Customer Acquisition Cost (CAC)
- Customer Lifetime Value (LTV)
- Churn rate

**Customer Satisfaction:**
- Net Promoter Score (NPS)
- Customer Satisfaction Score (CSAT)
- Support ticket volume
- Feature requests

---

## 16. Conclusion

This technical specification provides a comprehensive roadmap for building a robust social media management platform combining Callbell's messaging capabilities with Go High Level's automation and CRM features.

### Key Takeaways:

1. **Architecture**: Clean architecture with Laravel backend and Flutter mobile, designed for scalability
2. **Features**: Phased approach from MVP (WhatsApp messaging) to full platform (multi-channel, AI, CRM)
3. **Timeline**: 12 months to full platform, 3 months to MVP
4. **Technology**: Modern, proven tech stack with Laravel, Flutter, PostgreSQL, Redis
5. **Scalability**: Designed to handle from 100 to 10,000+ organizations
6. **Security**: Enterprise-grade security with encryption, RBAC, compliance tools

### Next Steps:

1. **Validate MVP scope** with stakeholders
2. **Set up development environment**
3. **Create detailed user stories** for Sprint 1
4. **Design database schema** in detail
5. **Create UI/UX mockups** for core screens
6. **Set up CI/CD pipeline**
7. **Begin Sprint 1 development**

### Critical Success Factors:

- Strong focus on user experience
- Reliable real-time messaging
- Scalable architecture from day one
- Compliance with platform policies (WhatsApp, Instagram, Facebook)
- Regular security audits
- Performance monitoring and optimization
- Customer feedback integration

---

**Document Version:** 1.0
**Last Updated:** 2025-11-05
**Status:** Ready for Review

---

## Appendix A: Glossary

- **WABA**: WhatsApp Business Account
- **CRM**: Customer Relationship Management
- **CQRS**: Command Query Responsibility Segregation
- **DDD**: Domain-Driven Design
- **RBAC**: Role-Based Access Control
- **SSO**: Single Sign-On
- **SAML**: Security Assertion Markup Language
- **JWT**: JSON Web Token
- **API**: Application Programming Interface
- **SDK**: Software Development Kit
- **CDN**: Content Delivery Network
- **VPC**: Virtual Private Cloud
- **HA**: High Availability
- **PITR**: Point-In-Time Recovery
- **APM**: Application Performance Monitoring

## Appendix B: References

- [WhatsApp Business Cloud API Documentation](https://developers.facebook.com/docs/whatsapp/cloud-api)
- [Instagram Messaging API](https://developers.facebook.com/docs/messenger-platform/instagram)
- [Facebook Messenger Platform](https://developers.facebook.com/docs/messenger-platform)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Laravel Documentation](https://laravel.com/docs)
- [Flutter Documentation](https://flutter.dev/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

---

**END OF DOCUMENT**
