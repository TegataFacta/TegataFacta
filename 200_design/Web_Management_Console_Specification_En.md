# Web Management Console Specification
# TegataFacta Token-Gated Authentication System

**Document Version:** 1.0
**Date:** 2025-09-16
**Status:** Draft

## Overview

This document defines the functional requirements for the administrator-facing Web console of the TegataFacta system. This document is positioned as a supplementary specification for the IEEE 830 compliant SRS (SRS_draft_En.md).

## 1. System Overview

### 1.1 Purpose
- Centralized management of Token2022-based authentication system
- Enable efficient operation and monitoring by administrators
- Security event visualization and response support

### 1.2 Architecture Position
```
┌─────────────────────────────────────┐
│        Web Management Console       │
│                                     │
│  ┌─────────────┐ ┌─────────────────┐ │
│  │  Frontend   │ │    Backend      │ │
│  │   (React)   │ │  (Node.js/Go)   │ │
│  │             │ │                 │ │
│  └─────────────┘ └─────────────────┘ │
└─────────────────────────────────────┘
                 │
                 ▼ (API/gRPC)
┌─────────────────────────────────────┐
│           Auth RPC Node             │
│      (Solana Blockchain Layer)      │
└─────────────────────────────────────┘
```

## 2. Functional Requirements

### 2.1 Token Management Functions

#### 2.1.1 Active Token List Display
**Function ID:** WEB-TOKEN-001

| Item | Requirements |
|------|------|
| **Display Items** | Token ID, Issue Date, Expiration, Owner, Token Type, Status, Chain Confirmation Status |
| **Sort Functions** | Issue Date, Expiration, Owner, Token Type, Status (Ascending/Descending) |
| **Filtering** | Token Type, Status (Active/Frozen/Expired), Issue Date Range, Owner Search |
| **Pagination** | 50/100/200 items display, Total count display |
| **Real-time Updates** | Auto-refresh every 30 seconds, Manual refresh button |
| **Export** | CSV/JSON format data download |

#### 2.1.2 Token Management Operations
**Function ID:** WEB-TOKEN-002

| Operation | Requirements | Required Admin Privileges | Confirmation Process |
|------|------|-------------|-------------|
| **Token Creation** | Metadata input form, Copy from existing settings, Preview functionality | System Administrator | Double confirmation dialog |
| **Token Distribution** | Owner specification, Distribution history recording, Distribution notification | Operation Administrator | Distribution destination confirmation |
| **Token Suspension** | Individual suspension, Batch suspension, Suspension reason recording | Operation Administrator | Impact scope confirmation |
| **Token Deletion** | Logical deletion, Physical deletion, Deletion history retention | System Administrator | Irreversible warning |
| **Distributed Token Revocation** | Revocation of distributed tokens, Recipient notification | Operation Administrator | Impact on recipients confirmation |
| **Token Expiration Extension** | Expiration extension, Extension reason recording, Automatic notification | Operation Administrator | Extension period confirmation |

#### 2.1.3 Token Creation from Existing Settings
**Function ID:** WEB-TOKEN-003

```typescript
interface CopyFromExistingToken {
  // Source selection
  source_selection: {
    search_existing_tokens: (filters: TokenSearchCriteria) => TokenListResponse;
    select_template_token: (tokenId: string) => TokenTemplate;
    preview_copied_settings: (template: TokenTemplate) => PreviewData;
  };

  // Copyable settings
  copyable_settings: {
    metadata: {
      token_type: boolean;
      organization: boolean;
      department: boolean;
      session_duration: boolean;
    };
    security_settings: {
      mfa_required: boolean;
      ip_restrictions: boolean;
      device_binding: boolean;
      compliance_flags: boolean;
    };
    // Items not automatically copied
    excluded_settings: {
      subject: "Always new user information";
      issued_at: "Always current time";
      expires_at: "Newly calculated";
      revocation_id: "Newly generated";
      mint_id: "Newly generated";
    };
  };

  // User interface
  ui_workflow: {
    step1: "Search and select existing token as template";
    step2: "Preview copyable settings and customize";
    step3: "Set new user information and expiration";
    step4: "Confirm creation and generate token";
  };
}
```

#### 2.1.4 Group Token Management
**Function ID:** WEB-TOKEN-004

| Feature | Requirements | Implementation Details |
|---------|--------------|----------------------|
| **Group Creation** | Create token groups by department/project/role | Group metadata management, hierarchical structure support |
| **Batch Token Issuance** | Issue multiple tokens with same configuration | CSV upload support, progress tracking, error handling |
| **Group Expiration Management** | Extend expiration for entire groups | Group-wide operations, individual exception handling |
| **Group Analytics** | Usage statistics, expiration summaries | Dashboard views, export capabilities |

#### 2.1.5 Bulk Operations
**Function ID:** WEB-TOKEN-005

```typescript
interface BulkOperations {
  // Selection mechanisms
  selection: {
    select_all: () => void;
    select_by_filter: (criteria: FilterCriteria) => void;
    select_by_csv_upload: (file: File) => void;
    select_individual: (tokenIds: string[]) => void;
  };

  // Available bulk operations
  operations: {
    bulk_extend_expiration: {
      extension_period: DurationOptions;
      reason: string;
      notify_users: boolean;
      preview_changes: () => BulkPreview;
    };

    bulk_suspend: {
      reason: string;
      effective_immediately: boolean;
      notify_users: boolean;
      schedule_reactivation?: DateTime;
    };

    bulk_transfer: {
      new_owners: UserMapping[];
      transfer_reason: string;
      notify_old_owners: boolean;
      notify_new_owners: boolean;
    };

    bulk_revoke: {
      revocation_reason: string;
      effective_immediately: boolean;
      cleanup_user_accounts: boolean;
    };
  };

  // Progress tracking
  progress_tracking: {
    show_progress_bar: boolean;
    log_individual_results: boolean;
    handle_partial_failures: boolean;
    generate_completion_report: boolean;
  };
}
```

### 2.2 User Management Functions

#### 2.2.1 User List and Management
**Function ID:** WEB-USER-001

| Feature | Requirements |
|---------|--------------|
| **User List Display** | User ID, Name, Email, Registration Date, Last Login, Token Count, Status |
| **User Search** | Name/Email/ID search, Advanced filtering by registration date, status, token count |
| **User Profile Management** | View/Edit user details, Contact information, Authentication preferences |
| **User Token History** | Complete token issuance/revocation history, Usage statistics |

#### 2.2.2 Authentication Scope Management
**Function ID:** WEB-USER-002

```typescript
interface AuthScopeManagement {
  // Available authentication scopes
  scopes: {
    system_admin: {
      description: "Full system access and configuration";
      typical_duration: "30 days";
      requires_approval: true;
    };
    operation_admin: {
      description: "Daily operations and token management";
      typical_duration: "90 days";
      requires_approval: false;
    };
    security_admin: {
      description: "Security settings and policy management";
      typical_duration: "60 days";
      requires_approval: true;
    };
    audit_admin: {
      description: "Audit logs and compliance reporting";
      typical_duration: "180 days";
      requires_approval: false;
    };
    readonly_admin: {
      description: "Read-only access to system information";
      typical_duration: "180 days";
      requires_approval: false;
    };
  };

  // Scope assignment interface
  assignment_interface: {
    user_selection: MultiUserSelector;
    scope_selection: ScopeSelector;
    duration_settings: DurationConfiguration;
    approval_workflow: ApprovalProcess;
    bulk_assignment: BulkScopeAssignment;
  };
}
```

### 2.3 System Monitoring and Analytics

#### 2.3.1 Dashboard Overview
**Function ID:** WEB-DASH-001

| Widget | Data Source | Update Frequency |
|--------|-------------|------------------|
| **Active Tokens** | Real-time token count | Every 30 seconds |
| **Authentication Events** | Last 24 hours authentication attempts | Every 5 minutes |
| **System Health** | Node status, blockchain sync status | Every 60 seconds |
| **Expiration Alerts** | Tokens expiring in next 7 days | Every hour |
| **Security Alerts** | Failed authentications, suspicious activity | Real-time |

#### 2.3.2 Analytics and Reporting
**Function ID:** WEB-ANALYTICS-001

```typescript
interface AnalyticsReporting {
  // Token usage analytics
  token_analytics: {
    issuance_trends: {
      daily_issuance: TimeSeries;
      scope_distribution: PieChart;
      expiration_patterns: Histogram;
    };

    authentication_patterns: {
      success_rate: PercentageMetric;
      peak_usage_hours: HeatMap;
      geographic_distribution: WorldMap;
    };

    user_behavior: {
      active_users: Counter;
      token_utilization_rate: Percentage;
      average_session_duration: Duration;
    };
  };

  // System performance metrics
  system_metrics: {
    response_times: {
      authentication_latency: TimeSeries;
      token_validation_time: Histogram;
      blockchain_confirmation_time: TimeSeries;
    };

    resource_utilization: {
      cpu_usage: Gauge;
      memory_consumption: Gauge;
      network_throughput: TimeSeries;
    };
  };

  // Report generation
  report_generation: {
    scheduled_reports: {
      daily_summary: boolean;
      weekly_analytics: boolean;
      monthly_compliance: boolean;
      quarterly_review: boolean;
    };

    custom_reports: {
      date_range_selection: DateRangeSelector;
      metric_selection: MultiMetricSelector;
      format_options: ["PDF", "CSV", "JSON", "Excel"];
      delivery_options: ["Download", "Email", "API"];
    };
  };
}
```

### 2.4 Security and Audit Functions

#### 2.4.1 Audit Log Viewer
**Function ID:** WEB-AUDIT-001

| Feature | Implementation |
|---------|----------------|
| **Log Categories** | Authentication events, Token operations, Admin actions, System events, Security alerts |
| **Search and Filter** | Date range, Event type, User ID, IP address, Outcome (Success/Failure) |
| **Real-time Monitoring** | Live log stream, Alert notifications, Automated threat detection |
| **Export Capabilities** | Filtered log export, Compliance report generation, Chain of custody documentation |

#### 2.4.2 Security Monitoring
**Function ID:** WEB-SECURITY-001

```typescript
interface SecurityMonitoring {
  // Threat detection
  threat_detection: {
    brute_force_detection: {
      failed_attempts_threshold: number;
      time_window: Duration;
      lockout_duration: Duration;
      alert_administrators: boolean;
    };

    suspicious_patterns: {
      unusual_access_times: boolean;
      geographic_anomalies: boolean;
      rapid_token_usage: boolean;
      privilege_escalation_attempts: boolean;
    };

    compromised_token_detection: {
      multiple_location_access: boolean;
      unusual_usage_patterns: boolean;
      expired_token_attempts: boolean;
    };
  };

  // Incident response
  incident_response: {
    alert_levels: {
      low: "Log only";
      medium: "Email notification";
      high: "SMS + Email + Dashboard alert";
      critical: "Immediate lockdown + Emergency contacts";
    };

    automated_responses: {
      token_suspension: boolean;
      user_account_lock: boolean;
      ip_address_blocking: boolean;
      emergency_admin_notification: boolean;
    };

    manual_actions: {
      investigate_incident: () => IncidentReport;
      escalate_to_security_team: () => EscalationTicket;
      initiate_recovery_procedures: () => RecoveryPlan;
    };
  };
}
```

### 2.5 System Administration Functions

#### 2.5.1 Configuration Management
**Function ID:** WEB-CONFIG-001

| Configuration Category | Editable Parameters | Access Level |
|----------------------|--------------------|----|
| **Authentication Settings** | Session timeout, MFA requirements, Password policies | System Admin |
| **Token Policies** | Default expiration periods, Maximum token count per user | System Admin |
| **Security Policies** | IP/Network access control, Geographic restrictions, Device binding | Security Admin |
| **Network Access Control** | API Proxy and Management Interface IP restrictions | Security Admin |
| **Integration Settings** | Plugin configurations, External system connections | System Admin |
| **Notification Settings** | Email templates, Alert thresholds, Escalation rules | Operation Admin |

#### 2.5.2 System Health Management
**Function ID:** WEB-HEALTH-001

```typescript
interface SystemHealthManagement {
  // Health monitoring
  health_checks: {
    blockchain_connectivity: {
      rpc_node_status: NodeStatus;
      validator_node_sync: SyncStatus;
      consensus_participation: Percentage;
    };

    service_availability: {
      auth_rpc_service: ServiceStatus;
      management_api: ServiceStatus;
      plugin_services: PluginStatusMap;
    };

    resource_monitoring: {
      system_resources: ResourceMetrics;
      database_health: DatabaseMetrics;
      network_connectivity: NetworkStatus;
    };
  };

  // Maintenance operations
  maintenance_operations: {
    scheduled_maintenance: {
      plan_maintenance_window: () => MaintenanceSchedule;
      notify_users: (schedule: MaintenanceSchedule) => void;
      execute_maintenance: () => MaintenanceReport;
    };

    emergency_operations: {
      system_shutdown: () => ShutdownProcedure;
      service_restart: (service: ServiceId) => RestartResult;
      rollback_deployment: () => RollbackProcedure;
    };

    backup_operations: {
      manual_backup: () => BackupResult;
      restore_from_backup: (backupId: string) => RestoreResult;
      backup_verification: () => VerificationReport;
    };
  };
}
```

#### 2.5.3 IP and Network Access Control Configuration
**Function ID:** WEB-CONFIG-002

**Control Targets:**
- API Proxy access control
- Management Interface access control
- Internal gRPC service communication control

```typescript
interface IPAccessControl {
  // Access control settings
  access_rules: {
    api_proxy: {
      allowed_ips: string[];          // Allowed IPs (CIDR notation supported)
      blocked_ips: string[];          // Blocked IPs (CIDR notation supported)
      default_action: 'allow' | 'deny'; // Default action
      whitelist_mode: boolean;        // Whitelist mode
    };

    management_interface: {
      allowed_networks: string[];     // Management interface access allowed networks
      admin_ip_ranges: string[];      // Administrator-only IP ranges
      emergency_access_ips: string[]; // Emergency access allowed IPs
      geo_restrictions: {
        enabled: boolean;
        allowed_countries: string[];  // ISO 3166-1 alpha-2 codes
        blocked_countries: string[];
      };
    };
  };

  // Dynamic control features
  dynamic_controls: {
    auto_block_suspicious: boolean;   // Automatic blocking of suspicious access
    rate_limit_enforcement: boolean;  // Rate limiting enforcement
    temporary_allow_list: {           // Temporary allow list
      ip: string;
      expires_at: DateTime;
      reason: string;
      approved_by: string;
    }[];
  };

  // Monitoring and logging features
  monitoring: {
    log_all_attempts: boolean;        // Log all connection attempts
    alert_on_blocked: boolean;        // Alert on blocked access
    failed_attempt_threshold: number; // Failed attempt alert threshold
    notification_channels: string[];  // Notification channels
  };
}
```

**Management Operations:**
| Operation | Function | Required Privileges |
|------|------|----------|
| **IP Range Configuration** | IP/network range setting with CIDR notation | System Admin, Security Admin |
| **Dynamic IP Addition** | Runtime IP allow/block addition | Operation Admin or higher |
| **Emergency Access Configuration** | Temporary emergency access permission | System Admin only |
| **Connection Log Review** | Access attempt history review and analysis | Audit Admin or higher |
| **Geographic Restriction Configuration** | Country/region-based access control | Security Admin |
| **Auto-Block Configuration** | Automatic blocking based on anomaly detection | Security Admin |

**Configuration Examples:**
```yaml
# API Proxy Access Control Configuration Example
api_proxy_access:
  allowed_networks:
    - "10.0.0.0/8"          # Internal network
    - "192.168.1.0/24"      # Office network
    - "203.0.113.0/24"      # Partner company

  blocked_ips:
    - "198.51.100.0/24"     # Known attack sources
    - "203.0.113.100"       # Specific malicious IP

  rate_limiting:
    per_ip_limit: "100/minute"
    burst_limit: "200/minute"

# Management Interface Access Control Configuration Example
management_interface_access:
  admin_networks:
    - "10.0.1.0/24"         # Administrator-only network
    - "192.168.10.0/24"     # Secure office

  geo_restrictions:
    allowed_countries: ["JP", "US", "DE"]  # Japan, USA, Germany only

  emergency_access:
    - ip: "203.0.113.50"
      expires_at: "2025-09-17T12:00:00Z"
      reason: "System maintenance"
      approved_by: "admin@company.com"
```

**User Interface Components:**
- **IP Range Manager:** Visual IP/CIDR range configuration interface
- **Real-time Connection Monitor:** Live view of connection attempts and blocks
- **Geographic Map View:** Visual representation of access attempts by location
- **Emergency Access Panel:** Quick emergency access configuration tools
- **Access Log Analyzer:** Advanced filtering and analysis tools for access logs
- **Alert Configuration Dashboard:** Customizable alerting rules and thresholds

## 3. User Interface Design Requirements

### 3.1 Responsive Design
- **Desktop First:** Optimized for 1920x1080 and higher resolutions
- **Mobile Support:** Responsive design for tablets (768px+)
- **Browser Compatibility:** Chrome 90+, Firefox 90+, Safari 14+, Edge 90+

### 3.2 Accessibility
- **WCAG 2.1 AA Compliance:** Full accessibility standard compliance
- **Keyboard Navigation:** Complete keyboard-only navigation support
- **Screen Reader Support:** ARIA labels and semantic HTML structure
- **Color Contrast:** Minimum 4.5:1 contrast ratio for all text

### 3.3 User Experience Patterns
```typescript
interface UXPatterns {
  navigation: {
    primary_navigation: "Left sidebar with collapsible sections";
    breadcrumbs: "Show current location in deep navigation";
    quick_actions: "Context-sensitive action buttons";
    global_search: "Universal search across all entities";
  };

  data_presentation: {
    tables: "Sortable columns, filterable headers, row selection";
    forms: "Progressive disclosure, validation feedback, auto-save";
    charts: "Interactive tooltips, zoom capabilities, export options";
    modals: "Confirmation dialogs, multi-step wizards, help overlays";
  };

  feedback_mechanisms: {
    loading_states: "Skeleton screens, progress indicators";
    success_feedback: "Toast notifications, inline confirmations";
    error_handling: "Contextual error messages, recovery suggestions";
    help_system: "Contextual help, documentation links, tooltips";
  };
}
```

## 4. API Integration Specifications

### 4.1 Backend API Integration
**Endpoint Base:** `/api/v1/management`

#### 4.1.1 Token Management APIs
```typescript
// Token CRUD operations
POST   /tokens                    // Create new token
GET    /tokens                    // List tokens with filtering
GET    /tokens/{id}              // Get token details
PUT    /tokens/{id}              // Update token metadata
DELETE /tokens/{id}              // Revoke token
POST   /tokens/bulk-operations   // Bulk token operations

// Token distribution
POST   /tokens/{id}/distribute   // Distribute token to user
POST   /tokens/bulk-distribute   // Bulk token distribution
GET    /tokens/{id}/distribution-history // Distribution history

// Token lifecycle management
POST   /tokens/{id}/suspend      // Suspend token
POST   /tokens/{id}/reactivate   // Reactivate token
POST   /tokens/{id}/extend       // Extend expiration
POST   /tokens/cleanup-expired   // Clean up expired tokens
```

#### 4.1.2 User Management APIs
```typescript
// User management
GET    /users                    // List users
POST   /users                    // Create user
GET    /users/{id}              // Get user details
PUT    /users/{id}              // Update user
DELETE /users/{id}              // Delete user

// User token relationships
GET    /users/{id}/tokens       // Get user's tokens
POST   /users/{id}/assign-scope // Assign authentication scope
GET    /users/{id}/audit-log    // User audit history
```

#### 4.1.3 Analytics and Monitoring APIs
```typescript
// Analytics endpoints
GET    /analytics/tokens        // Token usage analytics
GET    /analytics/authentication // Authentication statistics
GET    /analytics/users         // User behavior analytics
GET    /analytics/system        // System performance metrics

// Monitoring endpoints
GET    /health                  // System health status
GET    /metrics                 // Prometheus metrics
GET    /logs                    // Structured log access
GET    /alerts                  // Current system alerts
```

### 4.2 Real-time Updates
```typescript
interface RealTimeUpdates {
  websocket_connections: {
    endpoint: "wss://management-console/ws";
    authentication: "JWT token in connection header";
    heartbeat_interval: "30 seconds";
  };

  event_types: {
    token_created: TokenCreatedEvent;
    token_distributed: TokenDistributedEvent;
    token_revoked: TokenRevokedEvent;
    authentication_event: AuthenticationEvent;
    system_alert: SystemAlertEvent;
    user_action: UserActionEvent;
  };

  subscription_management: {
    subscribe_to_events: (eventTypes: string[]) => void;
    unsubscribe_from_events: (eventTypes: string[]) => void;
    filter_events: (criteria: EventFilter) => void;
  };
}
```

## 5. Security Considerations

### 5.1 Authentication and Authorization
- **Multi-Factor Authentication:** Required for all administrator accounts
- **Token-Based Access:** Support for both traditional login and token-gated authentication
- **Session Management:** Secure session handling with automatic timeout
- **Role-Based Access Control:** Five-tier permission system implementation

### 5.2 Data Protection
- **Encryption in Transit:** TLS 1.3 for all communications
- **Encryption at Rest:** AES-256 for sensitive configuration data
- **Audit Trail:** Complete action logging with tamper-proof storage
- **Data Anonymization:** Personal data protection in logs and analytics

### 5.3 Input Validation and Sanitization
```typescript
interface SecurityValidation {
  input_validation: {
    user_inputs: "Comprehensive validation for all form inputs";
    file_uploads: "Virus scanning and format validation";
    api_requests: "Request size limits and rate limiting";
    sql_injection_prevention: "Parameterized queries only";
  };

  output_encoding: {
    html_output: "XSS prevention through proper encoding";
    json_responses: "Structured output validation";
    file_downloads: "Safe file serving practices";
  };

  security_headers: {
    csp: "Content-Security-Policy implementation";
    hsts: "HTTP Strict Transport Security";
    csrf_protection: "Cross-Site Request Forgery tokens";
    clickjacking_protection: "X-Frame-Options headers";
  };
}
```

## 6. Performance Requirements

### 6.1 Response Time Targets
- **Page Load Time:** < 2 seconds for initial load
- **API Response Time:** < 200ms for simple queries, < 1 second for complex analytics
- **Real-time Updates:** < 100ms latency for WebSocket events
- **Search Operations:** < 500ms for filtered searches across large datasets

### 6.2 Scalability Requirements
- **Concurrent Users:** Support for 100+ concurrent administrator sessions
- **Data Volume:** Handle systems with 10,000+ active tokens
- **Historical Data:** Maintain 2+ years of audit history with acceptable performance
- **Export Operations:** Support bulk exports of 50,000+ records

## 7. Deployment and Operations

### 7.1 Container Deployment
```dockerfile
# Example deployment configuration
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000 3001
CMD ["npm", "run", "start:prod"]
```

### 7.2 Environment Configuration
```yaml
# docker-compose.yml example
services:
  web-console:
    image: tegatafacta/management-console:latest
    ports:
      - "443:3000"      # HTTPS interface
      - "8080:3001"     # Management API
    environment:
      - NODE_ENV=production
      - AUTH_RPC_ENDPOINT=https://auth-rpc:8899
      - DATABASE_URL=postgresql://user:pass@db:5432/tegatafacta
      - JWT_SECRET_KEY=${JWT_SECRET}
      - SESSION_TIMEOUT=3600
    volumes:
      - ./config:/app/config
      - ./logs:/app/logs
    depends_on:
      - auth-rpc-node
      - database
```

### 7.3 Monitoring and Alerting
```typescript
interface MonitoringConfig {
  health_checks: {
    endpoint: "/health";
    interval: "30s";
    timeout: "10s";
    healthy_threshold: 3;
    unhealthy_threshold: 3;
  };

  metrics_collection: {
    prometheus_endpoint: "/metrics";
    custom_metrics: [
      "active_admin_sessions",
      "token_operations_per_minute",
      "api_request_duration",
      "websocket_connections"
    ];
  };

  log_aggregation: {
    format: "structured_json";
    level: "info";
    destinations: ["stdout", "file", "syslog"];
    retention: "90_days";
  };
}
```

## Appendix A: Data Models

### A.1 Token Data Model
```typescript
interface TokenModel {
  id: string;
  mint_address: string;
  owner_wallet: string;
  metadata: {
    name: string;
    symbol: string;
    user_id: string;
    authentication_scope: string;
    token_type: string;
    issued_at: DateTime;
    expires_at: DateTime;
    version: string;
    issuer: string;
  };
  status: "active" | "suspended" | "expired" | "revoked";
  distribution_history: DistributionEvent[];
  audit_trail: AuditEvent[];
}
```

### A.2 User Data Model
```typescript
interface UserModel {
  id: string;
  username: string;
  email: string;
  full_name: string;
  registration_date: DateTime;
  last_login: DateTime;
  mfa_enabled: boolean;
  authentication_scopes: string[];
  tokens: TokenReference[];
  preferences: UserPreferences;
  audit_trail: UserAuditEvent[];
}
```

## Appendix B: Localization Support

### B.1 Supported Languages
- **English:** Primary language, complete coverage
- **Japanese:** Secondary language, administrative interface only

### B.2 Localization Keys Structure
```json
{
  "nav": {
    "dashboard": "Dashboard",
    "tokens": "Token Management",
    "users": "User Management",
    "analytics": "Analytics",
    "security": "Security",
    "settings": "Settings"
  },
  "tokens": {
    "create": "Create Token",
    "distribute": "Distribute",
    "revoke": "Revoke",
    "extend": "Extend Expiration",
    "status": {
      "active": "Active",
      "suspended": "Suspended",
      "expired": "Expired",
      "revoked": "Revoked"
    }
  }
}
```

---

**Document Version:** 1.0
**Last Updated:** 2025-09-16
**Document Status:** Draft
**License:** MIT License