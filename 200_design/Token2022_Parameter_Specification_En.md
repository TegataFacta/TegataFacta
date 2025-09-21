# Token2022 Parameter Specification
# TegataFacta Token-Gated Authentication System

**Document Version:** 2.0
**Date:** 2025-09-16
**Status:** Draft

## Overview

This document comprehensively defines all Solana Token2022 parameters used in the TegataFacta system. This document is positioned as a supplementary technical specification for the IEEE 830 compliant SRS (SRS_draft_En.md).

The following information is provided for each parameter:
- **Usage Status**: Planned usage in TegataFacta (○: Used, △: Conditionally used, ×: Not used, ?: Undetermined)
- **Configuration Value**: Specific configuration values or policies in the TegataFacta system

## Token Distribution Model

TegataFacta adopts the following individual user token creation model:

### Per-User Token Management
- **Create dedicated Mint for each user**
- **Individual management of user-specific expiration dates and distribution timestamps**
- **Set different expiration dates based on distribution timing even for same permissions**

### Mint Naming Convention
```
{authentication_scope}_{user_identifier}_{issued_date}_mint

Examples:
- admin_john_doe_20250916_mint
- engineering_alice_smith_20250920_mint
- readonly_bob_wilson_20250925_mint
```

### Distribution Examples
```
John Doe (Admin permission, distributed 9/16, valid for 30 days):
├─ Mint: admin_john_doe_20250916_mint
├─ expires_at: "2025-10-16T00:00:00Z"
└─ supply: 1

Alice Smith (Engineering permission, distributed 9/20, valid for 90 days):
├─ Mint: engineering_alice_smith_20250920_mint
├─ expires_at: "2025-12-19T00:00:00Z"
└─ supply: 1

Bob Wilson (multiple permissions):
├─ Mint A: engineering_bob_wilson_20250925_mint (expires: 2025-12-24)
├─ Mint B: readonly_bob_wilson_20250925_mint (expires: 2026-03-25)
└─ Individual management of multiple permissions with different expiration dates
```

## Token2022 Parameter Specifications

### 1. Core Token Parameters

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **mint_authority** | ○ | TegataFacta System Keypair | Authority to mint new tokens |
| **freeze_authority** | ○ | TegataFacta System Keypair | Authority to freeze token accounts |
| **supply** | ○ | 1 (Individual user tokens) | Fixed at 1 for individual user tokens |
| **decimals** | ○ | 0 | No fractional tokens allowed |
| **is_initialized** | ○ | true | All mints are properly initialized |

### 2. Metadata Extension Parameters

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **name** | ○ | "TegataFacta {scope} Access Token" | Human-readable token name |
| **symbol** | ○ | "TF{SCOPE}" | Token symbol (e.g., "TFADM", "TFENG") |
| **uri** | △ | IPFS/HTTP URL | Optional metadata URI for additional info |
| **additional_metadata** | ○ | Custom fields | Extended metadata for authentication |

**Additional Metadata Fields:**
```json
{
  "user_id": "john.doe@example.com",
  "issued_at": "2025-09-16T12:00:00Z",
  "expires_at": "2025-10-16T00:00:00Z",
  "authentication_scope": "admin",
  "token_type": "access",
  "version": "2.0",
  "issuer": "TegataFacta System",
  "distribution_channel": "web_console",
  "emergency_contact": "security@tegatafacta.org"
}
```

### 3. Transfer Hook Extension

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **program_id** | × | N/A | Not used - no transfer restrictions |
| **authority** | × | N/A | Transfers are unrestricted |

*Note: Transfer hooks not used as TegataFacta focuses on authentication verification, not transfer control.*

### 4. Transfer Fee Extension

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **transfer_fee_config_authority** | × | N/A | No transfer fees for authentication tokens |
| **withdraw_withheld_authority** | × | N/A | Not applicable |
| **transfer_fee_basis_points** | × | 0 | No fees charged |
| **maximum_fee** | × | 0 | No maximum fee |

*Note: Transfer fees not implemented as authentication tokens don't require fee mechanisms.*

### 5. Close Mint Extension

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **close_authority** | ○ | TegataFacta System Keypair | Authority to close mint after expiration |

*Used for cleanup of expired token mints to maintain system hygiene.*

### 6. Interest Bearing Extension

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **rate_authority** | × | N/A | Not used for authentication tokens |
| **initialization_timestamp** | × | N/A | Not applicable |
| **pre_update_average_rate** | × | N/A | Not applicable |
| **last_update_timestamp** | × | N/A | Not applicable |
| **current_rate** | × | 0 | No interest for authentication tokens |

*Note: Interest bearing functionality not used as authentication tokens don't require yield generation.*

### 7. Permanent Delegate Extension

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **delegate** | △ | TegataFacta Emergency Authority | Optional emergency delegate for critical situations |

*May be used in emergency situations for token recovery or revocation.*

### 8. Non Transferable Extension

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **non_transferable** | △ | Configurable | May be enabled for high-security tokens |

*Can be enabled for tokens requiring strict user binding.*

### 9. Default Account State Extension

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **account_state** | ○ | Initialized | All token accounts start as initialized |

### 10. Memo Required Extension

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **require_incoming_transfer_memos** | × | false | Memos not required for authentication tokens |
| **require_outgoing_transfer_memos** | × | false | Not applicable |

### 11. Immutable Owner Extension

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **immutable_owner** | ○ | true | Token accounts cannot change ownership |

*Ensures authentication tokens remain bound to original recipients.*

### 12. Confidential Transfer Extension

| Parameter | Usage | Configuration Value | Description |
|---|---|---|---|
| **authority** | × | N/A | Not used - transparency preferred for auditing |
| **auto_approve_new_accounts** | × | N/A | Not applicable |
| **auditor_encryption_pubkey** | × | N/A | Not applicable |

*Note: Confidential transfers not used to maintain audit transparency.*

## Authentication-Specific Configuration

### Token Validation Process
1. **Existence Check**: Verify mint exists and is properly initialized
2. **Expiration Check**: Validate `expires_at` against current timestamp
3. **Scope Verification**: Check `authentication_scope` matches required access level
4. **User Binding**: Verify token is held by correct user wallet
5. **Revocation Check**: Ensure token hasn't been revoked (check blockchain state)

### Token Lifecycle Management

#### Token Issuance
```yaml
Mint Creation:
  - Generate unique mint keypair
  - Set mint_authority to system keypair
  - Set freeze_authority to system keypair
  - Initialize with supply: 1, decimals: 0
  - Add metadata extension with user info
  - Create associated token account for user
  - Mint single token to user account
```

#### Token Validation
```yaml
Authentication Check:
  - Query mint metadata for expiration
  - Verify current time < expires_at
  - Check token balance in user account
  - Validate authentication_scope permissions
  - Log access attempt for audit
```

#### Token Revocation
```yaml
Revocation Process:
  - Freeze associated token account
  - Update metadata to mark as revoked
  - Log revocation event on-chain
  - Optional: Close mint if cleanup desired
```

#### Token Expiration
```yaml
Expiration Handling:
  - Automated check of expires_at timestamp
  - Automatic freeze of expired token accounts
  - Cleanup process for old expired mints
  - User notification of expiration
```

## Security Considerations

### Key Management
- **System Keypairs**: Stored in HSM or secure key management system
- **User Keypairs**: Generated and managed by user wallets
- **Backup Strategy**: Multiple backup copies of system keys in geographically distributed secure locations

### Access Control
- **Admin Tokens**: Short expiration (30 days max)
- **Regular Tokens**: Medium expiration (90 days typical)
- **Readonly Tokens**: Longer expiration (180 days max)
- **Emergency Tokens**: Very short expiration (24 hours max)

### Audit Trail
- **All mint operations logged on-chain**
- **Validation attempts recorded**
- **Revocation events permanently stored**
- **Regular audit reports generated**

## Integration with TegataFacta Components

### Auth RPC Node Integration
- Validates tokens during authentication requests
- Checks expiration and scope permissions
- Logs validation results for audit

### Management Interface Integration
- Creates new mints through admin interface
- Displays token status and expiration info
- Provides bulk operations for token management

### Plugin Integration
- Validates TegataFacta tokens alongside IAM system tokens
- Supports hybrid authentication flows
- Maintains consistent token format across plugins

## Future Extensions

### Planned Features (Phase 2+)
- **Group Token Types**: Shared tokens for team access
- **Time-Based Access**: Tokens valid only during specific hours
- **Location-Based Access**: Tokens with geographic restrictions
- **Multi-Factor Tokens**: Tokens requiring additional verification

### Potential Token2022 Extensions
- **Custom Program Integration**: Future extensions for specialized validation
- **Automated Renewal**: Smart contracts for token lifecycle automation
- **Cross-Chain Bridging**: Future interoperability with other blockchains

## Appendix A: Token2022 Extension Compatibility

| Extension | Compatibility | Notes |
|---|---|---|---|
| Metadata Extension | ✅ Full Support | Core requirement for authentication info |
| Transfer Hook | ❌ Not Used | Unnecessary for authentication use case |
| Transfer Fee | ❌ Not Used | No economic model required |
| Close Mint | ✅ Full Support | Used for cleanup |
| Interest Bearing | ❌ Not Used | Authentication tokens don't need yield |
| Permanent Delegate | ⚠️ Limited Use | Emergency scenarios only |
| Non Transferable | ⚠️ Optional | High-security configurations |
| Default Account State | ✅ Full Support | Standard initialization |
| Memo Required | ❌ Not Used | Unnecessary complexity |
| Immutable Owner | ✅ Full Support | Security requirement |
| Confidential Transfer | ❌ Not Used | Transparency preferred |

## Appendix B: Example Token Configurations

### Admin Token Example
```json
{
  "mint_authority": "TeGaTA1authenticat1onSy5tem9Keypair",
  "freeze_authority": "TeGaTA1authenticat1onSy5tem9Keypair",
  "supply": "1",
  "decimals": 0,
  "extensions": {
    "metadata": {
      "name": "TegataFacta Admin Access Token",
      "symbol": "TFADM",
      "additional_metadata": {
        "user_id": "john.doe@company.com",
        "issued_at": "2025-09-16T12:00:00Z",
        "expires_at": "2025-10-16T12:00:00Z",
        "authentication_scope": "admin",
        "token_type": "access",
        "emergency_contact": "security@company.com"
      }
    },
    "close_mint": {
      "close_authority": "TeGaTA1authenticat1onSy5tem9Keypair"
    },
    "immutable_owner": {}
  }
}
```

### Engineering Token Example
```json
{
  "mint_authority": "TeGaTA1authenticat1onSy5tem9Keypair",
  "freeze_authority": "TeGaTA1authenticat1onSy5tem9Keypair",
  "supply": "1",
  "decimals": 0,
  "extensions": {
    "metadata": {
      "name": "TegataFacta Engineering Access Token",
      "symbol": "TFENG",
      "additional_metadata": {
        "user_id": "alice.smith@company.com",
        "issued_at": "2025-09-20T09:30:00Z",
        "expires_at": "2025-12-19T09:30:00Z",
        "authentication_scope": "engineering",
        "token_type": "access",
        "project_access": "backend-services",
        "emergency_contact": "engineering@company.com"
      }
    },
    "close_mint": {
      "close_authority": "TeGaTA1authenticat1onSy5tem9Keypair"
    },
    "immutable_owner": {}
  }
}
```

---

**Document Version:** 2.0
**Last Updated:** 2025-09-16
**Document Status:** Draft
**License:** MIT License