# Management Interface Permission Table
# TegataFacta Token-Gated Authentication System

**Document Version:** 1.0
**Date:** 2025-09-16
**Status:** Draft

## Overview

This document defines the permission table for the TegataFacta Web management interface. This document defines appropriate administrator privileges as an authentication infrastructure and supports both user authentication and token-gated authentication methods.

## 1. Permission Design Philosophy

### 1.1 Permission Scope as Authentication Infrastructure
As TegataFacta is an authentication infrastructure, management interface permissions are limited to:

- **System Operation Permissions**: Operation and maintenance of the authentication infrastructure itself
- **Token Management Permissions**: Issuance, management, and revocation of authentication tokens
- **Audit and Log Permissions**: Monitoring and analysis of authentication events
- **Configuration Management Permissions**: Configuration and setup management of the authentication system

### 1.2 Permission Hierarchy
```
System Administrator
├─ Operation Administrator
├─ Security Administrator
├─ Audit Administrator
└─ Read-Only Administrator
```

## 2. Administrator Permission Level Definitions

### 2.1 System Administrator
**Permission Code:** `system_admin`
**Description:** Has complete administrative privileges for the TegataFacta authentication infrastructure

| Permission Category | Permission Content | Notes |
|-------------|----------|------|
| **System Control** | Complete access to all system functions | System restart, shutdown, configuration changes |
| **Token Management** | All token operations (create, delete, revoke, extend) | No restrictions |
| **User Management** | Administrator account creation, deletion, permission changes | Can grant other administrator privileges |
| **Configuration Management** | All system configuration changes | HSM, network, security configurations |
| **Plugin Management** | Plugin addition, removal, configuration changes | IAM integration settings |
| **Audit & Logging** | All log access and configuration changes | Log deletion and archive permissions |
| **Backup & Recovery** | System backup and recovery execution | Disaster recovery privileges |

### 2.2 Operation Administrator
**Permission Code:** `operation_admin`
**Description:** Permissions necessary for daily operational tasks

| Permission Category | Permission Content | Restrictions |
|-------------|----------|----------|
| **Token Management** | Token creation, distribution, suspension, extension | Cannot delete tokens |
| **User Management** | User information verification, token distribution | Cannot change administrator privileges |
| **Group Management** | Group creation, bulk token operations | Group deletion requires approval |
| **Monitoring & Alerts** | System status monitoring, alert response | Cannot delete logs |
| **External Integration** | External system integration settings and monitoring | Deletion requires approval |
| **Report Generation** | Operational reports and statistics creation | Audit logs are read-only |

### 2.3 Security Administrator
**Permission Code:** `security_admin`
**Description:** Specialized administrative privileges for security-related functions

| Permission Category | Permission Content | Special Privileges |
|-------------|----------|----------|
| **Security Settings** | MFA, IP restrictions, device restriction settings | Security policy changes |
| **HSM Management** | HSM connection, key management, configuration changes | Encryption setting change privileges |
| **Audit & Forensics** | Security log analysis and investigation | Detailed audit trail access |
| **Threat Response** | Anomaly detection, emergency token suspension | Emergency bulk token revocation |
| **Compliance** | Compliance settings and reporting | Regulatory compliance configuration changes |
| **Access Control** | API key management, access restrictions | Security exception settings |

### 2.4 Audit Administrator
**Permission Code:** `audit_admin`
**Description:** Specialized privileges for audit and log management

| Permission Category | Permission Content | Restrictions |
|-------------|----------|----------|
| **Log Management** | All log access, analysis, export | Cannot delete or modify logs |
| **Audit Reports** | Audit report creation and distribution | Cannot make system changes |
| **Compliance** | Compliance report generation | Cannot change configurations |
| **Data Retention** | Log retention period and archive management | Data deletion requires approval |
| **Trail Management** | Audit trail verification and validation | Read-only access |

### 2.5 Read-Only Administrator
**Permission Code:** `readonly_admin`
**Description:** Reference and verification only permissions

| Permission Category | Permission Content | Restrictions |
|-------------|----------|----------|
| **System Status Verification** | System, token, user status verification | No modification operations allowed |
| **Report Verification** | Various reports and statistics verification | Export restrictions apply |
| **Log Verification** | Log verification and search | Download restrictions apply |
| **Configuration Verification** | Configuration content verification | Sensitive information display restricted |

## 3. Permission Tables by Authentication Method

### 3.1 User Authentication Method (Username/Password + MFA)

| Administrator Level | User ID | Password | MFA Required | Session Time | Concurrent Login | Notes |
|---------------------|---------|----------|--------------|--------------|-----------------|-------|
| **System Admin** | Custom ID | Complex password (12+ chars) | ✅ Required | 2 hours | 2 sessions | Hardware token preferred |
| **Operation Admin** | Custom ID | Complex password (12+ chars) | ✅ Required | 4 hours | 3 sessions | SMS/App MFA acceptable |
| **Security Admin** | Custom ID | Complex password (15+ chars) | ✅ Required | 2 hours | 1 session | Hardware token mandatory |
| **Audit Admin** | Custom ID | Complex password (12+ chars) | ✅ Required | 6 hours | 2 sessions | Extended session for reporting |
| **Read-Only Admin** | Custom ID | Standard password (8+ chars) | ⚠️ Optional | 8 hours | 5 sessions | View-only permissions |

### 3.2 Token-Gated Authentication Method

| Administrator Level | Token Type | Token Validity Period | Token Binding | Renewal Method | Token Storage | Notes |
|---------------------|------------|----------------------|---------------|----------------|---------------|-------|
| **System Admin** | admin_access_token | 30 days maximum | Wallet + Device | Manual renewal only | Hardware wallet required | High-security token |
| **Operation Admin** | operation_access_token | 90 days maximum | Wallet binding | Automatic/Manual | Software/Hardware wallet | Operational convenience |
| **Security Admin** | security_access_token | 60 days maximum | Wallet + Device | Manual renewal only | Hardware wallet required | Security-focused token |
| **Audit Admin** | audit_access_token | 180 days maximum | Wallet binding | Automatic renewal | Software wallet acceptable | Long-term audit access |
| **Read-Only Admin** | readonly_access_token | 180 days maximum | Wallet binding | Automatic renewal | Software wallet acceptable | Extended read access |

## 4. Detailed Access Control Matrix

### 4.1 Token Management Operations

| Operation | System Admin | Operation Admin | Security Admin | Audit Admin | Read-Only Admin |
|-----------|--------------|----------------|----------------|-------------|-----------------|
| **Token Creation** | ✅ Full Access | ✅ Standard tokens only | ⚠️ Security tokens only | ❌ No Access | ❌ No Access |
| **Token Distribution** | ✅ Full Access | ✅ Full Access | ⚠️ Security context only | ❌ No Access | ❌ No Access |
| **Token Suspension** | ✅ Full Access | ✅ Full Access | ✅ Full Access | ❌ No Access | ❌ No Access |
| **Token Revocation** | ✅ Full Access | ⚠️ Approval required | ✅ Security context | ❌ No Access | ❌ No Access |
| **Token Extension** | ✅ Full Access | ✅ Standard extensions | ⚠️ Security approval | ❌ No Access | ❌ No Access |
| **Bulk Operations** | ✅ Full Access | ✅ Standard operations | ⚠️ Security review | ❌ No Access | ❌ No Access |
| **Token Deletion** | ✅ Full Access | ❌ No Access | ⚠️ Security context only | ❌ No Access | ❌ No Access |
| **Token History View** | ✅ Full Access | ✅ Full Access | ✅ Full Access | ✅ Full Access | ✅ Read Only |

### 4.2 User Management Operations

| Operation | System Admin | Operation Admin | Security Admin | Audit Admin | Read-Only Admin |
|-----------|--------------|----------------|----------------|-------------|-----------------|
| **User Creation** | ✅ Full Access | ⚠️ Standard users only | ❌ No Access | ❌ No Access | ❌ No Access |
| **User Modification** | ✅ Full Access | ⚠️ Basic info only | ⚠️ Security settings | ❌ No Access | ❌ No Access |
| **User Deletion** | ✅ Full Access | ❌ No Access | ❌ No Access | ❌ No Access | ❌ No Access |
| **Password Reset** | ✅ Full Access | ✅ Standard users | ⚠️ Security review | ❌ No Access | ❌ No Access |
| **MFA Configuration** | ✅ Full Access | ⚠️ Assist users only | ✅ Full Access | ❌ No Access | ❌ No Access |
| **Privilege Assignment** | ✅ Full Access | ❌ No Access | ❌ No Access | ❌ No Access | ❌ No Access |
| **User History View** | ✅ Full Access | ✅ Operational data | ✅ Security events | ✅ Full Access | ✅ Read Only |

### 4.3 System Configuration Operations

| Operation | System Admin | Operation Admin | Security Admin | Audit Admin | Read-Only Admin |
|-----------|--------------|----------------|----------------|-------------|-----------------|
| **System Settings** | ✅ Full Access | ❌ No Access | ⚠️ Security settings | ❌ No Access | ❌ No Access |
| **Network Configuration** | ✅ Full Access | ❌ No Access | ⚠️ Security networks | ❌ No Access | ❌ No Access |
| **HSM Configuration** | ✅ Full Access | ❌ No Access | ✅ Full Access | ❌ No Access | ❌ No Access |
| **Plugin Configuration** | ✅ Full Access | ⚠️ Operational plugins | ⚠️ Security plugins | ❌ No Access | ❌ No Access |
| **Backup Settings** | ✅ Full Access | ❌ No Access | ⚠️ Security backups | ❌ No Access | ❌ No Access |
| **Alert Configuration** | ✅ Full Access | ✅ Operational alerts | ✅ Security alerts | ⚠️ Audit alerts | ❌ No Access |
| **API Configuration** | ✅ Full Access | ❌ No Access | ✅ Security APIs | ❌ No Access | ❌ No Access |

### 4.4 Monitoring and Audit Operations

| Operation | System Admin | Operation Admin | Security Admin | Audit Admin | Read-Only Admin |
|-----------|--------------|----------------|----------------|-------------|-----------------|
| **System Monitoring** | ✅ Full Access | ✅ Operational metrics | ✅ Security metrics | ✅ Audit metrics | ✅ Read Only |
| **Log Access** | ✅ Full Access | ✅ Operational logs | ✅ Security logs | ✅ All logs | ✅ Limited logs |
| **Log Export** | ✅ Full Access | ✅ Operational export | ✅ Security export | ✅ Audit export | ⚠️ Restricted export |
| **Alert Management** | ✅ Full Access | ✅ Operational alerts | ✅ Security alerts | ✅ View only | ✅ View only |
| **Report Generation** | ✅ Full Access | ✅ Operational reports | ✅ Security reports | ✅ Audit reports | ✅ Standard reports |
| **Forensic Analysis** | ✅ Full Access | ⚠️ Basic analysis | ✅ Full Analysis | ✅ Audit analysis | ❌ No Access |

## 5. Emergency Procedures and Privilege Escalation

### 5.1 Emergency Access Procedures
```
Emergency Situation Detected
         │
         ▼
  ┌─────────────────┐
  │ Emergency Token │ ← System generates temporary high-privilege token
  │   Generation    │   Valid for 24 hours maximum
  └─────────────────┘
         │
         ▼
  ┌─────────────────┐
  │  Multi-Factor   │ ← Requires multiple approval factors:
  │   Approval      │   - Physical access to secure location
  └─────────────────┘   - Multiple administrator approvals
         │               - Hardware security key
         ▼
  ┌─────────────────┐
  │  Escalated      │ ← Temporary system admin privileges
  │   Privileges    │   All actions logged and audited
  └─────────────────┘   Auto-revocation after resolution
```

### 5.2 Emergency Privilege Matrix

| Emergency Type | Required Approvals | Escalation Path | Time Limit | Audit Requirements |
|----------------|-------------------|-----------------|------------|-------------------|
| **Security Breach** | Security Admin + 1 System Admin | Immediate escalation | 4 hours | Real-time logging |
| **System Failure** | Operation Admin + 1 System Admin | Standard escalation | 8 hours | Standard audit |
| **Data Recovery** | System Admin + Audit Admin | Controlled escalation | 24 hours | Enhanced audit |
| **Compliance Issue** | Audit Admin + Security Admin | Regulatory escalation | 72 hours | Compliance audit |

### 5.3 Privilege Escalation Safeguards
- **Time-bound Access**: All escalated privileges automatically expire
- **Comprehensive Logging**: Every action during escalation is logged
- **Multiple Approval**: No single person can escalate privileges
- **Post-Incident Review**: Mandatory review of all escalation events
- **Revocation Mechanisms**: Immediate revocation capabilities

## 6. Authentication Method Comparison

### 6.1 Security Comparison

| Aspect | User Authentication | Token-Gated Authentication |
|--------|-------------------|---------------------------|
| **Multi-Factor** | Password + MFA device | Wallet signature + device binding |
| **Credential Storage** | Server-side hashed storage | Blockchain-based verification |
| **Session Management** | Server-side session tokens | Blockchain-verified tokens |
| **Compromise Risk** | Password/MFA device compromise | Private key compromise |
| **Recovery Complexity** | Standard password reset | Key recovery procedures |
| **Audit Trail** | Server logs only | Blockchain + server logs |

### 6.2 Operational Comparison

| Aspect | User Authentication | Token-Gated Authentication |
|--------|-------------------|---------------------------|
| **Setup Complexity** | Standard user account setup | Wallet setup + token issuance |
| **Daily Usage** | Username/password + MFA | Wallet connection + signature |
| **Maintenance** | Password policy enforcement | Token lifecycle management |
| **User Training** | Familiar authentication flow | Blockchain wallet training required |
| **Support Overhead** | Standard helpdesk support | Specialized blockchain support |
| **Integration Effort** | Standard web authentication | Custom blockchain integration |

## 7. Implementation Guidelines

### 7.1 Permission Enforcement Architecture
```typescript
interface PermissionEnforcement {
  // Permission checking middleware
  middleware: {
    authenticate_user: (request: Request) => AuthenticationResult;
    validate_token: (token: string) => TokenValidationResult;
    check_permissions: (user: User, action: Action) => boolean;
    log_access_attempt: (user: User, action: Action, result: boolean) => void;
  };

  // Role-based access control
  rbac: {
    load_user_permissions: (userId: string) => Permission[];
    cache_permissions: (userId: string, permissions: Permission[]) => void;
    refresh_permissions: (userId: string) => Permission[];
    validate_action: (permissions: Permission[], action: Action) => boolean;
  };

  // Audit and compliance
  audit: {
    log_admin_action: (admin: Admin, action: Action, details: any) => void;
    generate_access_report: (timeframe: Timeframe) => AccessReport;
    detect_privilege_abuse: (admin: Admin) => AbuseAlert[];
    compliance_check: () => ComplianceStatus;
  };
}
```

### 7.2 Database Schema for Permissions
```sql
-- Administrator accounts table
CREATE TABLE administrators (
    id UUID PRIMARY KEY,
    username VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255),
    email VARCHAR(255) NOT NULL,
    permission_level admin_permission_level NOT NULL,
    mfa_enabled BOOLEAN DEFAULT FALSE,
    token_address VARCHAR(255), -- For token-gated auth
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    last_login TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);

-- Permission audit trail
CREATE TABLE admin_audit_log (
    id UUID PRIMARY KEY,
    admin_id UUID REFERENCES administrators(id),
    action VARCHAR(255) NOT NULL,
    resource_type VARCHAR(100),
    resource_id VARCHAR(255),
    details JSONB,
    ip_address INET,
    user_agent TEXT,
    timestamp TIMESTAMP DEFAULT NOW(),
    success BOOLEAN NOT NULL
);

-- Emergency access records
CREATE TABLE emergency_access (
    id UUID PRIMARY KEY,
    admin_id UUID REFERENCES administrators(id),
    emergency_type VARCHAR(100) NOT NULL,
    justification TEXT NOT NULL,
    approved_by UUID[] NOT NULL, -- Array of approving admin IDs
    granted_at TIMESTAMP DEFAULT NOW(),
    expires_at TIMESTAMP NOT NULL,
    revoked_at TIMESTAMP,
    revoked_by UUID REFERENCES administrators(id)
);
```

### 7.3 API Permission Decorators
```typescript
// Permission check decorators for API endpoints
function RequirePermission(level: AdminPermissionLevel, action?: string) {
  return function (target: any, propertyName: string, descriptor: PropertyDescriptor) {
    const method = descriptor.value;
    descriptor.value = async function (...args: any[]) {
      const request = args[0];
      const admin = await authenticateAdmin(request);

      if (!hasPermission(admin, level, action)) {
        throw new UnauthorizedError('Insufficient permissions');
      }

      // Log the action
      await logAdminAction(admin, action || propertyName, {
        endpoint: request.url,
        method: request.method,
        params: request.params,
        ip: request.ip
      });

      return method.apply(this, args);
    };
  };
}

// Usage examples
class TokenController {
  @RequirePermission('operation_admin', 'token_create')
  async createToken(request: Request) {
    // Token creation logic
  }

  @RequirePermission('system_admin', 'token_delete')
  async deleteToken(request: Request) {
    // Token deletion logic
  }

  @RequirePermission('readonly_admin', 'token_view')
  async viewTokens(request: Request) {
    // Token viewing logic
  }
}
```

## 8. Testing and Validation

### 8.1 Permission Testing Matrix
- **Positive Testing**: Verify each permission level can perform allowed actions
- **Negative Testing**: Verify each permission level is blocked from forbidden actions
- **Boundary Testing**: Test edge cases and permission transitions
- **Security Testing**: Attempt privilege escalation and unauthorized access

### 8.2 Compliance Validation
- **Regular Audits**: Monthly permission audits and reviews
- **Penetration Testing**: Quarterly security assessments
- **Compliance Reporting**: Automated compliance status reporting
- **Access Reviews**: Semi-annual access right reviews

## Appendix A: Permission Code Reference

### A.1 Permission Level Codes
```typescript
enum AdminPermissionLevel {
  SYSTEM_ADMIN = 'system_admin',
  OPERATION_ADMIN = 'operation_admin',
  SECURITY_ADMIN = 'security_admin',
  AUDIT_ADMIN = 'audit_admin',
  READONLY_ADMIN = 'readonly_admin'
}

enum ActionPermission {
  // Token operations
  TOKEN_CREATE = 'token_create',
  TOKEN_DISTRIBUTE = 'token_distribute',
  TOKEN_SUSPEND = 'token_suspend',
  TOKEN_REVOKE = 'token_revoke',
  TOKEN_DELETE = 'token_delete',
  TOKEN_VIEW = 'token_view',
  TOKEN_EXTEND = 'token_extend',

  // User operations
  USER_CREATE = 'user_create',
  USER_MODIFY = 'user_modify',
  USER_DELETE = 'user_delete',
  USER_VIEW = 'user_view',

  // System operations
  SYSTEM_CONFIG = 'system_config',
  SYSTEM_RESTART = 'system_restart',
  SYSTEM_BACKUP = 'system_backup',

  // Audit operations
  AUDIT_VIEW = 'audit_view',
  AUDIT_EXPORT = 'audit_export',
  LOG_DELETE = 'log_delete'
}
```

### A.2 Emergency Access Codes
```typescript
enum EmergencyType {
  SECURITY_BREACH = 'security_breach',
  SYSTEM_FAILURE = 'system_failure',
  DATA_RECOVERY = 'data_recovery',
  COMPLIANCE_ISSUE = 'compliance_issue',
  NATURAL_DISASTER = 'natural_disaster'
}

interface EmergencyAccess {
  type: EmergencyType;
  severity: 'low' | 'medium' | 'high' | 'critical';
  required_approvals: number;
  max_duration_hours: number;
  auto_audit: boolean;
  notification_required: boolean;
}
```

---

**Document Version:** 1.0
**Last Updated:** 2025-09-16
**Document Status:** Draft
**License:** MIT License