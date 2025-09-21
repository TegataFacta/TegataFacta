# Management Interface Permission Table
# TegataFacta Token-Gated Authentication System

**Document Version:** 1.0
**Date:** 2025-09-16
**Status:** Draft

## 概要

TegataFacta Web管理インターフェイス用の権限テーブルを定義する。本文書は認証基盤として適切な管理者権限を定義し、ユーザー認証方式とトークンゲート認証方式の両方に対応する。

## 1. 権限設計思想

### 1.1 認証基盤としての権限範囲
TegataFactaは認証基盤であるため、管理インターフェイスの権限は以下に限定：

- **システム運用権限**: 認証基盤自体の運用・保守
- **Token管理権限**: 認証Tokenの発行・管理・無効化
- **監査・ログ権限**: 認証イベントの監視・分析
- **設定管理権限**: 認証システムの設定・構成管理

### 1.2 権限階層
```
システム管理者 (System Administrator)
├─ 運用管理者 (Operation Administrator)
├─ セキュリティ管理者 (Security Administrator)
├─ 監査管理者 (Audit Administrator)
└─ 読み取り専用管理者 (Read-Only Administrator)
```

## 2. 管理者権限レベル定義

### 2.1 システム管理者 (System Administrator)
**権限コード:** `system_admin`
**説明:** TegataFacta認証基盤の完全な管理権限を持つ

| 権限カテゴリ | 権限内容 | 備考 |
|-------------|----------|------|
| **システム制御** | 全システム機能への完全アクセス | システム再起動、停止、設定変更 |
| **Token管理** | 全Token操作（作成・削除・無効化・延長） | 制限なし |
| **ユーザー管理** | 管理者アカウント作成・削除・権限変更 | 他の管理者権限付与可能 |
| **設定管理** | 全システム設定変更 | HSM、ネットワーク、セキュリティ設定 |
| **プラグイン管理** | プラグイン追加・削除・設定変更 | IAM連携設定 |
| **監査・ログ** | 全ログアクセス・設定変更 | ログ削除・アーカイブ権限 |
| **バックアップ・復元** | システムバックアップ・復元実行 | 災害復旧権限 |

### 2.2 運用管理者 (Operation Administrator)
**権限コード:** `operation_admin`
**説明:** 日常的な運用業務に必要な権限

| 権限カテゴリ | 権限内容 | 制限事項 |
|-------------|----------|----------|
| **Token管理** | Token作成・送信・停止・延長 | Token削除は不可 |
| **ユーザー管理** | ユーザー情報確認・Token配布 | 管理者権限変更不可 |
| **Group管理** | Group作成・Token一括操作 | Group削除は承認必要 |
| **監視・アラート** | システム状態監視・アラート対応 | ログ削除不可 |
| **外部連携** | 外部システム連携設定・監視 | 削除は承認必要 |
| **レポート作成** | 運用レポート・統計作成 | 監査ログは閲覧のみ |

### 2.3 セキュリティ管理者 (Security Administrator)
**権限コード:** `security_admin`
**説明:** セキュリティ関連の専門管理権限

| 権限カテゴリ | 権限内容 | 特別権限 |
|-------------|----------|----------|
| **セキュリティ設定** | MFA・IP制限・デバイス制限設定 | セキュリティポリシー変更 |
| **HSM管理** | HSM接続・鍵管理・設定変更 | 暗号化設定変更権限 |
| **監査・フォレンジック** | セキュリティログ分析・調査 | 詳細監査証跡アクセス |
| **脅威対応** | 異常検知・Token緊急停止 | 緊急時一括Token無効化 |
| **コンプライアンス** | コンプライアンス設定・レポート | 規制対応設定変更 |
| **アクセス制御** | APIキー管理・アクセス制限 | セキュリティ例外設定 |

### 2.4 監査管理者 (Audit Administrator)
**権限コード:** `audit_admin`
**説明:** 監査・ログ管理専門権限

| 権限カテゴリ | 権限内容 | 制限事項 |
|-------------|----------|----------|
| **ログ管理** | 全ログアクセス・分析・エクスポート | ログ削除・改変不可 |
| **監査レポート** | 監査レポート作成・配布 | システム変更不可 |
| **コンプライアンス** | コンプライアンスレポート生成 | 設定変更不可 |
| **データ保持** | ログ保持期間・アーカイブ管理 | データ削除は承認必要 |
| **証跡管理** | 監査証跡確認・検証 | 読み取り専用 |

### 2.5 読み取り専用管理者 (Read-Only Administrator)
**権限コード:** `readonly_admin`
**説明:** 参照・確認のみの権限

| 権限カテゴリ | 権限内容 | 制限事項 |
|-------------|----------|----------|
| **システム状態確認** | システム・Token・ユーザー状態確認 | 変更操作一切不可 |
| **レポート確認** | 各種レポート・統計確認 | エクスポート制限あり |
| **ログ確認** | ログ確認・検索 | ダウンロード制限あり |
| **設定確認** | 設定内容確認 | 機密情報は表示制限 |

## 3. 認証方式別権限テーブル

### 3.1 ユーザー認証方式 (Username/Password + MFA)

| 管理者レベル | ユーザーID | パスワード | MFA必須 | セッション時間 | 同時ログイン | 備考 |
|-------------|-----------|-----------|---------|---------------|-------------|------|
| `system_admin` | 必須 | 複雑性要件（16文字以上） | 必須 | 2時間 | 1セッション | 緊急時専用 |
| `operation_admin` | 必須 | 複雑性要件（12文字以上） | 必須 | 4時間 | 2セッション | 日常運用 |
| `security_admin` | 必須 | 複雑性要件（16文字以上） | 必須 | 1時間 | 1セッション | セキュリティ専門 |
| `audit_admin` | 必須 | 複雑性要件（12文字以上） | 必須 | 8時間 | 1セッション | 監査専門 |
| `readonly_admin` | 必須 | 標準要件（8文字以上） | 推奨 | 8時間 | 3セッション | 参照のみ |

#### 3.1.1 ユーザー認証設定例
```yaml
username_password_auth:
  system_admin:
    username_format: "admin_[name]"
    password_policy:
      min_length: 16
      require_uppercase: true
      require_lowercase: true
      require_numbers: true
      require_symbols: true
      password_history: 24
      password_expire_days: 60

    mfa_settings:
      required: true
      methods: ["totp", "hardware_key"]
      backup_codes: 10

    session_settings:
      timeout_minutes: 120
      max_concurrent_sessions: 1
      idle_timeout_minutes: 30

  operation_admin:
    username_format: "ops_[name]"
    password_policy:
      min_length: 12
      require_uppercase: true
      require_lowercase: true
      require_numbers: true
      require_symbols: true
      password_history: 12
      password_expire_days: 90

    mfa_settings:
      required: true
      methods: ["totp", "sms"]
      backup_codes: 8

    session_settings:
      timeout_minutes: 240
      max_concurrent_sessions: 2
      idle_timeout_minutes: 60
```

### 3.2 トークンゲート認証方式 (TegataFacta Token)

| 管理者レベル | Token種別 | 有効期限 | 更新可否 | 制限事項 | 監査レベル |
|-------------|----------|----------|----------|----------|-----------|
| `system_admin` | `admin_system` | 30日 | 手動更新のみ | IP制限・デバイス制限 | 全操作記録 |
| `operation_admin` | `admin_operation` | 90日 | 自動更新可 | 時間帯制限 | 重要操作記録 |
| `security_admin` | `admin_security` | 14日 | 手動更新のみ | 厳格なIP制限 | 全操作記録 |
| `audit_admin` | `admin_audit` | 180日 | 自動更新可 | 読み取り制限 | 参照操作記録 |
| `readonly_admin` | `admin_readonly` | 365日 | 自動更新可 | 参照のみ | 基本操作記録 |

#### 3.2.1 管理者Token設定例
```yaml
admin_token_config:
  # システム管理者Token
  admin_system:
    token_metadata:
      token_type: "admin_system"
      session_duration: "7200"  # 2 hours
      mfa_required: "true"

    security_restrictions:
      ip_restrictions: ["192.168.1.0/24", "10.0.0.0/8"]
      device_binding: true
      location_restriction: true
      time_restriction: false

    access_control:
      max_concurrent_tokens: 2
      require_approval_for_renewal: true
      emergency_revocation_enabled: true

  # 運用管理者Token
  admin_operation:
    token_metadata:
      token_type: "admin_operation"
      session_duration: "14400"  # 4 hours
      mfa_required: "true"

    security_restrictions:
      ip_restrictions: ["192.168.0.0/16"]
      device_binding: false
      location_restriction: false
      time_restriction: ["09:00-18:00"]

    access_control:
      max_concurrent_tokens: 3
      auto_renewal_enabled: true
      emergency_revocation_enabled: true

  # セキュリティ管理者Token
  admin_security:
    token_metadata:
      token_type: "admin_security"
      session_duration: "3600"  # 1 hour
      mfa_required: "true"

    security_restrictions:
      ip_restrictions: ["192.168.10.100/32"]  # 固定IP
      device_binding: true
      location_restriction: true
      time_restriction: false

    access_control:
      max_concurrent_tokens: 1
      require_approval_for_renewal: true
      emergency_revocation_enabled: false  # 緊急時でも保護
```

## 4. 機能別アクセス制御マトリックス

### 4.1 Token管理機能

| 機能 | system_admin | operation_admin | security_admin | audit_admin | readonly_admin |
|------|--------------|-----------------|----------------|-------------|----------------|
| **Token一覧表示** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Token詳細表示** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Token作成** | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Token送信** | ✅ | ✅ | ❌ | ❌ | ❌ |
| **Token停止** | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Token削除** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Token延長** | ✅ | ✅ | ❌ | ❌ | ❌ |
| **一括操作** | ✅ | ✅ | ✅ | ❌ | ❌ |
| **緊急停止** | ✅ | ❌ | ✅ | ❌ | ❌ |

### 4.2 ユーザー管理機能

| 機能 | system_admin | operation_admin | security_admin | audit_admin | readonly_admin |
|------|--------------|-----------------|----------------|-------------|----------------|
| **ユーザー一覧** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **ユーザー詳細** | ✅ | ✅ | ✅ | ✅ | ⚠️ 制限あり |
| **管理者作成** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **管理者削除** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **権限変更** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **パスワードリセット** | ✅ | ❌ | ✅ | ❌ | ❌ |

### 4.3 システム設定機能

| 機能 | system_admin | operation_admin | security_admin | audit_admin | readonly_admin |
|------|--------------|-----------------|----------------|-------------|----------------|
| **システム設定表示** | ✅ | ✅ | ✅ | ✅ | ⚠️ 制限あり |
| **ネットワーク設定** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **HSM設定** | ✅ | ❌ | ✅ | ❌ | ❌ |
| **セキュリティ設定** | ✅ | ❌ | ✅ | ❌ | ❌ |
| **ログ設定** | ✅ | ✅ | ✅ | ✅ | ❌ |
| **プラグイン設定** | ✅ | ✅ | ❌ | ❌ | ❌ |

### 4.4 監視・ログ機能

| 機能 | system_admin | operation_admin | security_admin | audit_admin | readonly_admin |
|------|--------------|-----------------|----------------|-------------|----------------|
| **ダッシュボード** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **リアルタイム監視** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **ログ確認** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **ログエクスポート** | ✅ | ✅ | ✅ | ✅ | ⚠️ 制限あり |
| **ログ削除** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **アラート設定** | ✅ | ✅ | ✅ | ❌ | ❌ |

## 5. API権限マッピング

### 5.1 Token管理API権限

```typescript
interface TokenAPIPermissions {
  "GET /api/v1/tokens": {
    system_admin: "unlimited",
    operation_admin: "unlimited",
    security_admin: "unlimited",
    audit_admin: "unlimited",
    readonly_admin: "read-only"
  },

  "POST /api/v1/tokens": {
    system_admin: "unlimited",
    operation_admin: "unlimited",
    security_admin: "denied",
    audit_admin: "denied",
    readonly_admin: "denied"
  },

  "DELETE /api/v1/tokens/{id}": {
    system_admin: "unlimited",
    operation_admin: "denied",
    security_admin: "denied",
    audit_admin: "denied",
    readonly_admin: "denied"
  },

  "POST /api/v1/tokens/bulk": {
    system_admin: "unlimited",
    operation_admin: "limited",  // max 100 tokens
    security_admin: "denied",
    audit_admin: "denied",
    readonly_admin: "denied"
  }
}
```

### 5.2 Group管理API権限

```typescript
interface GroupAPIPermissions {
  "GET /api/v1/groups": {
    all_levels: "unlimited"
  },

  "POST /api/v1/groups": {
    system_admin: "unlimited",
    operation_admin: "unlimited",
    security_admin: "denied",
    audit_admin: "denied",
    readonly_admin: "denied"
  },

  "DELETE /api/v1/groups/{id}": {
    system_admin: "unlimited",
    operation_admin: "requires_approval",
    security_admin: "emergency_only",
    audit_admin: "denied",
    readonly_admin: "denied"
  }
}
```

## 6. セキュリティ・監査要件

### 6.1 操作ログ要件

| 管理者レベル | ログレベル | 記録内容 | 保存期間 |
|-------------|-----------|----------|----------|
| `system_admin` | `CRITICAL` | 全操作詳細 + システム変更 | 7年 |
| `operation_admin` | `HIGH` | Token操作 + 管理操作 | 5年 |
| `security_admin` | `CRITICAL` | セキュリティ操作 + 設定変更 | 7年 |
| `audit_admin` | `MEDIUM` | ログアクセス + レポート操作 | 3年 |
| `readonly_admin` | `LOW` | 参照操作のみ | 1年 |

### 6.2 アラート設定

```yaml
security_alerts:
  failed_login_attempts:
    threshold: 3
    window_minutes: 15
    action: "account_lock_30min"

  privilege_escalation_attempt:
    detection: "unauthorized_api_call"
    action: "immediate_session_revoke"

  bulk_operations:
    threshold: 50
    requires_approval: true
    approvers: ["system_admin"]

  suspicious_activity:
    off_hours_access: "alert_security_admin"
    unknown_ip_access: "require_additional_verification"
    multiple_failed_mfa: "escalate_to_system_admin"
```

## 7. 緊急時権限

### 7.1 緊急事態対応権限

| 緊急事態 | 対応可能管理者 | 特別権限 | 承認要件 |
|----------|---------------|----------|----------|
| **システム侵害** | `system_admin`, `security_admin` | 全Token即座無効化 | 事後報告 |
| **Token大量漏洩** | `system_admin`, `security_admin` | 一括Token無効化 | 事後報告 |
| **システム障害** | `system_admin`, `operation_admin` | 緊急メンテナンス | リアルタイム通知 |
| **データ漏洩** | `system_admin`, `security_admin` | ログ凍結・証拠保全 | 事後監査 |

### 7.2 緊急時権限昇格

```typescript
interface EmergencyEscalation {
  trigger_conditions: [
    "system_compromise_detected",
    "mass_token_abuse",
    "critical_vulnerability_exploit"
  ];

  escalation_process: {
    step1: "automatic_threat_containment";
    step2: "emergency_admin_notification";
    step3: "temporary_privilege_elevation";
    step4: "incident_response_activation";
  };

  temporary_privileges: {
    duration: "2_hours";
    auto_revoke: true;
    require_justification: true;
    audit_trail: "comprehensive";
  };
}
```

## 8. 変更履歴

| バージョン | 日付 | 変更内容 | 担当者 |
|-----------|------|----------|--------|
| 1.0 | 2025-09-16 | 初版作成、ユーザー認証・トークンゲート認証対応権限テーブル | Claude Code |

## 9. 参考資料

- [TegataFacta SRS Document](./SRS_draft_Ja.md)
- [Web Management Console Specification](./Web_Management_Console_Specification_Ja.md)
- [Token2022 Parameter Specification](./Token2022_Parameter_Specification.md)