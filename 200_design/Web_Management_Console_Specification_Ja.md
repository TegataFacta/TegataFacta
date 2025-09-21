# Web Management Console Specification
# TegataFacta Token-Gated Authentication System

**Document Version:** 1.0
**Date:** 2025-09-16
**Status:** Draft

## 概要

TegataFactaシステムの管理者向けWebコンソール機能要件を定義する。本文書はIEEE 830準拠のSRS（SRS_draft_Ja.md）の補足仕様書として位置づけられる。

## 1. システム概要

### 1.1 目的
- Token2022ベースの認証システムの一元管理
- 管理者による効率的な運用・監視の実現
- セキュリティイベントの可視化と対応支援

### 1.2 アーキテクチャ位置付け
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

## 2. 機能要件

### 2.1 Token管理機能

#### 2.1.1 有効Token一覧表示
**機能ID:** WEB-TOKEN-001

| 項目 | 要件 |
|------|------|
| **表示項目** | Token ID、発行日時、有効期限、所有者、トークンタイプ、状態、チェーン確認状況 |
| **ソート機能** | 発行日時、有効期限、所有者、トークンタイプ、状態（昇順/降順） |
| **フィルタリング** | トークンタイプ、状態（Active/Frozen/Expired）、発行日範囲、所有者検索 |
| **ページネーション** | 50件/100件/200件表示、総件数表示 |
| **リアルタイム更新** | 30秒間隔での自動更新、手動更新ボタン |
| **エクスポート** | CSV/JSON形式での一覧データダウンロード |

#### 2.1.2 Token管理操作
**機能ID:** WEB-TOKEN-002

| 操作 | 要件 | 必要管理者権限 | 確認プロセス |
|------|------|-------------|-------------|
| **Token作成** | メタデータ入力フォーム、既存設定コピー、プレビュー機能 | システム管理者 | ダブル確認ダイアログ |
| **Token送信** | 所有者指定、送信履歴記録、送信通知 | 運用管理者 | 送信先確認 |
| **Token停止** | 個別停止、一括停止、停止理由記録 | 運用管理者 | 影響範囲確認 |
| **Token削除** | 論理削除、物理削除、削除履歴保持 | システム管理者 | 不可逆警告 |
| **送信Token削除** | 送信済みTokenの無効化、受信者への通知 | 運用管理者 | 受信者への影響確認 |
| **Token有効期限延長** | 期限延長、延長理由記録、自動通知 | 運用管理者 | 延長期間確認 |

#### 2.1.3 既存設定からのToken作成機能
**機能ID:** WEB-TOKEN-003

```typescript
interface CopyFromExistingToken {
  // コピー元選択
  source_selection: {
    search_existing_tokens: (filters: TokenSearchCriteria) => TokenListResponse;
    select_template_token: (tokenId: string) => TokenTemplate;
    preview_copied_settings: (template: TokenTemplate) => PreviewData;
  };

  // コピー可能な設定項目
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
    // 自動的にコピーしない項目
    excluded_settings: {
      subject: "常に新規ユーザー情報";
      issued_at: "常に現在時刻";
      expires_at: "新規計算される";
      revocation_id: "新規生成される";
      mint_id: "新規生成される";
    };
  };

  // カスタマイズ編集
  customization: {
    modify_copied_settings: boolean;
    adjust_expiration_period: boolean;
    change_token_type: boolean;
    add_custom_attributes: boolean;
  };
}
```

#### 2.1.4 一括Token作成・送付機能
**機能ID:** WEB-TOKEN-004

| 機能 | 仕様 | 対応形式 |
|------|------|----------|
| **CSV一括読み込み** | ユーザー情報・トークンタイプ・有効期限の一括設定 | CSV, TSV |
| **JSON一括読み込み** | 複雑なトークン設定・カスタム属性の一括設定 | JSON, JSONL |
| **テンプレート提供** | 標準的な一括作成用テンプレートファイル | CSV/JSONテンプレート |
| **バリデーション** | アップロード時のデータ検証・エラー表示 | リアルタイム検証 |
| **プレビュー機能** | 作成前の設定内容確認・修正機能 | 表形式プレビュー |
| **進捗表示** | 一括作成の進捗状況・エラーログ表示 | リアルタイム進捗バー |

```typescript
interface BulkTokenCreation {
  // CSV形式例
  csv_format: {
    required_columns: [
      "user_email",           // ユーザーメールアドレス
      "token_template",       // トークンテンプレート名
      "expire_days"          // 有効期限（日数）
    ];
    optional_columns: [
      "user_name",           // 表示用ユーザー名
      "organization",        // 組織名
      "department",          // 部署名
      "custom_attributes",   // カスタム属性（JSON文字列）
      "ip_restrictions",     // IP制限（JSON配列）
      "mfa_required",        // MFA必須フラグ
      "session_duration",    // セッション時間（秒）
      "notes"               // 備考
    ];
  };

  // JSON形式例
  json_format: {
    structure: {
      tokens: [
        {
          user_email: "string";
          token_template: "string";
          expire_days: number;
          custom_settings?: {
            organization?: "string";
            department?: "string";
            token_type?: "string";
            mfa_required?: boolean;
            ip_restrictions?: "string[]";
            session_duration?: number;
          };
          metadata?: {
            notes?: "string";
            cost_center?: "string";
            manager_approval?: "string";
          };
        }
      ];
    };
  };

  // 処理設定
  processing_options: {
    batch_size: number;              // バッチサイズ（デフォルト: 50）
    processing_delay: number;        // 処理間隔（秒）
    error_handling: "stop" | "continue"; // エラー時の動作
    notification_on_completion: boolean; // 完了通知
    automatic_distribution: boolean;     // 自動配布実行
  };
}
```

#### 2.1.5 Groupトークン単位管理機能
**機能ID:** WEB-TOKEN-005

```typescript
interface GroupTokenManagement {
  // Group定義管理
  group_definition: {
    create_group: {
      group_name: string;              // グループ名
      group_description: string;       // グループ説明
      group_type: "organization" | "department" | "project" | "role"; // グループ種別
      parent_group?: string;           // 親グループID（階層構造用）
      group_policies: {
        auto_expiration: boolean;       // 自動期限切れ
        unified_token_type: boolean;    // 統一トークンタイプ管理
        cascade_operations: boolean;    // 階層操作（親→子）
      };
    };

    // 既存Group一覧・検索
    list_groups: (filters: {
      group_type?: string;
      active_only?: boolean;
      has_tokens?: boolean;
    }) => GroupListResponse;
  };

  // Groupトークン一括操作
  bulk_group_operations: {
    // Group単位での一括有効化
    activate_group: {
      target_group: string;
      activation_options: {
        include_expired: boolean;      // 期限切れトークンも対象
        send_notification: boolean;    // 通知送信
        activation_reason: string;     // 有効化理由
        effective_date?: Date;         // 有効化日時（即時または予約）
      };
    };

    // Group単位での一括無効化
    deactivate_group: {
      target_group: string;
      deactivation_options: {
        immediate: boolean;            // 即座無効化 or 猶予期間
        grace_period_hours?: number;   // 猶予期間（時間）
        send_warning_notification: boolean; // 事前警告通知
        deactivation_reason: string;   // 無効化理由
        allow_reactivation: boolean;   // 再有効化許可
      };
    };

    // Group単位での一括削除
    delete_group: {
      target_group: string;
      deletion_options: {
        delete_type: "soft" | "hard";  // 論理削除 or 物理削除
        archive_metadata: boolean;     // メタデータ保存
        cascade_to_subgroups: boolean; // サブグループも削除
        confirmation_code: string;     // 確認コード
        backup_before_delete: boolean; // 削除前バックアップ
      };
    };
  };

  // Group統計・監視
  group_monitoring: {
    group_statistics: {
      total_tokens: number;           // Group内総トークン数
      active_tokens: number;          // アクティブトークン数
      expired_tokens: number;         // 期限切れトークン数
      users_count: number;            // Group内ユーザー数
      average_expiry_days: number;    // 平均有効期限
    };

    expiration_alerts: {
      tokens_expiring_7days: number;  // 7日以内期限切れ
      tokens_expiring_1day: number;   // 1日以内期限切れ
      expired_today: number;          // 当日期限切れ
    };
  };
}
```

#### 2.1.6 Token有効期限延長機能
**機能ID:** WEB-TOKEN-006

| 延長方式 | 仕様 | 制限事項 |
|----------|------|----------|
| **個別延長** | 特定Tokenの期限を延長 | 最大延長期間制限、承認ワークフロー |
| **Group一括延長** | Group内全Tokenの期限を一括延長 | 権限レベルによる承認要件 |
| **条件指定延長** | 特定条件（部署・役職・期限）での一括延長 | 影響範囲の事前確認必須 |
| **自動延長** | 設定した条件での自動期限延長 | 監査ログ記録、アラート通知 |

```typescript
interface TokenExpirationExtension {
  // 延長操作
  extension_operations: {
    // 個別Token延長
    extend_individual_token: {
      token_id: string;
      extension_type: "fixed_days" | "fixed_date" | "relative_extension";
      extension_value: number | Date;    // 延長日数 or 新期限日時
      extension_reason: string;          // 延長理由
      approver_id?: string;             // 承認者ID（必要時）
      notification_targets: string[];   // 通知対象者
    };

    // 一括延長
    bulk_extension: {
      selection_criteria: {
        token_ids?: string[];           // 特定Token指定
        group_id?: string;             // Group指定
        user_emails?: string[];        // ユーザー指定
        expiring_within_days?: number; // N日以内期限切れ
        token_types?: string[];        // トークンタイプ指定
      };

      extension_settings: {
        extension_days: number;         // 延長日数
        max_total_duration?: number;    // 最大総有効期間制限
        preserve_expiration_time: boolean; // 時刻保持（日付のみ変更）
      };

      approval_workflow: {
        requires_approval: boolean;     // 承認要否
        approver_roles: string[];      // 承認者役職
        approval_timeout_hours: number; // 承認タイムアウト
      };
    };
  };

  // 自動延長設定
  automatic_extension: {
    rules: [
      {
        rule_name: string;
        trigger_condition: {
          days_before_expiry: number;   // 期限N日前にトリガー
          user_activity_required: boolean; // ユーザー活動要件
          token_types: string[];        // 対象トークンタイプ
        };
        extension_action: {
          extension_days: number;       // 自動延長日数
          max_extensions: number;       // 最大延長回数
          notification_required: boolean; // 通知要否
        };
      }
    ];
  };

  // 延長履歴・監査
  extension_audit: {
    log_all_extensions: boolean;       // 全延長操作ログ
    track_extension_chain: boolean;    // 延長チェーン追跡
    alert_on_excessive_extensions: boolean; // 過度な延長アラート
    compliance_reporting: boolean;     // コンプライアンス報告
  };
}
```

#### 2.1.7 Token詳細管理
**機能ID:** WEB-TOKEN-007

```yaml
token_detail_view:
  basic_info:
    - token_id: "表示・検索用ID"
    - blockchain_address: "オンチェーンアドレス"
    - creation_date: "発行日時"
    - expiration_date: "有効期限"
    - current_status: "現在の状態"

  metadata_info:
    - token_type: "トークンタイプ"
    - issuer: "発行者情報"
    - subject: "対象者情報"
    - organization: "組織情報"
    - custom_attributes: "カスタム属性"

  activity_log:
    - creation_event: "作成イベント"
    - transfer_history: "移転履歴"
    - freeze_unfreeze: "凍結・解凍履歴"
    - access_attempts: "認証試行履歴"
    - revocation_events: "無効化イベント"
```

### 2.2 ユーザー管理機能

#### 2.2.1 ユーザー一覧表示
**機能ID:** WEB-USER-001

| 表示項目 | データソース | 更新頻度 |
|----------|-------------|----------|
| **ユーザーID** | オンチェーン・オフチェーン統合 | リアルタイム |
| **ステータス** | 有効/無効/一時停止/期限切れ | リアルタイム |
| **管理者フラグ** | システム管理者/運用管理者/一般ユーザー | リアルタイム |
| **有効期限** | Token有効期限からの自動算出 | リアルタイム |
| **Token種別** | 認証・管理・一時・テスト | リアルタイム |
| **最終ログイン** | オフチェーンログから取得 | 1分間隔 |
| **所属組織** | メタデータから取得 | 手動更新 |

#### 2.2.2 ユーザー検索・ソート機能
**機能ID:** WEB-USER-002

```typescript
interface UserSearchCriteria {
  // 基本検索
  userId?: string;
  email?: string;
  organization?: string;

  // ステータス絞り込み
  status?: ('active' | 'inactive' | 'suspended' | 'expired')[];

  // 管理者権限絞り込み
  adminLevel?: ('system_admin' | 'operation_admin' | 'regular_user')[];

  // Token種別絞り込み
  tokenTypes?: ('auth' | 'management' | 'temporary' | 'test')[];

  // 日付範囲
  createdFrom?: Date;
  createdTo?: Date;
  expiresFrom?: Date;
  expiresTo?: Date;
  lastLoginFrom?: Date;
  lastLoginTo?: Date;

  // ソート設定
  sortBy?: 'userId' | 'status' | 'permissions' | 'expiration' | 'lastLogin';
  sortOrder?: 'asc' | 'desc';

  // ページネーション
  page?: number;
  pageSize?: number;
}
```

### 2.3 プラグイン管理機能

#### 2.3.1 プラグイン一覧・ステータス管理
**機能ID:** WEB-PLUGIN-001

| プラグイン情報 | 管理操作 | 監視項目 |
|----------------|----------|----------|
| **Keycloak連携** | 有効化/無効化、設定更新、接続テスト | 応答時間、認証成功率、エラー率 |
| **Auth0連携** | 有効化/無効化、設定更新、接続テスト | 応答時間、認証成功率、エラー率 |
| **Okta連携** | 有効化/無効化、設定更新、接続テスト | 応答時間、認証成功率、エラー率 |
| **カスタムプラグイン** | 登録/削除、バージョン管理、設定管理 | ヘルスチェック、パフォーマンス |

#### 2.3.2 プラグイン設定管理
**機能ID:** WEB-PLUGIN-002

```yaml
plugin_configuration:
  keycloak:
    connection:
      - base_url: "KeycloakサーバーベースURL"
      - realm: "認証対象レルム"
      - client_id: "クライアントID"
      - client_secret: "クライアントシークレット（暗号化保存）"

    mapping:
      - role_mapping: "Keycloak役割 → TegataFacta権限マッピング"
      - attribute_mapping: "ユーザー属性マッピング設定"

    security:
      - ssl_verify: "SSL証明書検証有効/無効"
      - timeout_seconds: "接続タイムアウト"
      - retry_count: "リトライ回数"

  auth0:
    connection:
      - domain: "Auth0ドメイン"
      - client_id: "クライアントID"
      - client_secret: "クライアントシークレット"

    configuration:
      - audience: "APIオーディエンス"
      - scope: "要求スコープ"
      - callback_url: "コールバックURL"
```

### 2.4 外部システム連携機能

#### 2.4.1 外部システム申請管理
**機能ID:** WEB-EXTERNAL-001

| 申請段階 | 管理機能 | 承認プロセス |
|----------|----------|-------------|
| **申請作成** | システム情報入力、連携種別選択、権限レベル設定 | 申請者による初期入力 |
| **申請審査** | 申請内容確認、セキュリティ評価、リスク評価 | 管理者による審査 |
| **申請承認** | 承認/却下決定、承認条件設定、有効期限設定 | super_adminによる承認 |
| **連携設定** | API Key発行、接続設定、テスト実行 | 自動/手動設定 |
| **連携監視** | 接続状況監視、使用量監視、異常検知 | 継続的監視 |

#### 2.4.2 外部システム連携状況管理
**機能ID:** WEB-EXTERNAL-002

```typescript
interface ExternalSystemConnection {
  // 基本情報
  systemId: string;
  systemName: string;
  organizationName: string;
  contactEmail: string;

  // 連携設定
  connectionType: 'oauth2' | 'api_key' | 'saml' | 'custom';
  endpointUrl: string;
  authenticationMethod: string;

  // ステータス
  status: 'pending' | 'approved' | 'active' | 'suspended' | 'revoked';
  lastHealthCheck: Date;
  lastSuccessfulConnection: Date;

  // 権限・制限
  permissionLevel: 'readonly' | 'standard' | 'elevated';
  rateLimit: number;
  allowedOperations: string[];

  // 監視データ
  connectionCount24h: number;
  errorRate24h: number;
  averageResponseTime: number;

  // 履歴
  approvalDate?: Date;
  approvedBy?: string;
  expirationDate?: Date;
  revocationReason?: string;
}
```

### 2.5 ログ管理機能

#### 2.5.1 ログ設定管理
**機能ID:** WEB-LOG-001

| 設定カテゴリ | 設定項目 | 選択肢/設定値 |
|-------------|----------|--------------|
| **出力レベル** | ログレベル | DEBUG, INFO, WARN, ERROR, FATAL |
| **出力先設定** | 送付先 | ローカルファイル, Syslog, 外部ログサーバー, クラウドログ |
| **ローテート設定** | ファイルサイズ | 10MB, 50MB, 100MB, 500MB, 1GB |
| **ローテート設定** | 保存期間 | 7日, 30日, 90日, 365日, 無制限 |
| **ローテート設定** | 圧縮設定 | gzip, なし |
| **フィルタリング** | 除外パターン | 正規表現によるログ除外設定 |

#### 2.5.2 ログ送付先詳細設定
**機能ID:** WEB-LOG-002

```yaml
log_destinations:
  local_file:
    path: "/var/log/tegatafacta/"
    filename_pattern: "tegatafacta_%Y%m%d.log"
    permissions: "644"
    owner: "tegatafacta:tegatafacta"

  syslog:
    protocol: "tcp" # udp, tcp
    host: "syslog.example.com"
    port: 514
    facility: "local0"
    tag: "tegatafacta"

  external_server:
    type: "elasticsearch" # elasticsearch, splunk, datadog
    endpoint: "https://logs.example.com:9200"
    index_pattern: "tegatafacta-%Y.%m.%d"
    authentication:
      method: "api_key" # basic, api_key, oauth2
      credentials: "encrypted_credentials"

  cloud_logging:
    provider: "aws" # aws, azure, gcp
    service: "cloudwatch" # cloudwatch, azure_logs, stackdriver
    region: "us-east-1"
    log_group: "tegatafacta"
    log_stream: "auth-events"
```

#### 2.5.3 ログ内容カテゴリ設定
**機能ID:** WEB-LOG-003

| ログカテゴリ | DEBUG | INFO | WARN | ERROR |
|-------------|-------|------|------|-------|
| **認証イベント** | 詳細認証フロー | 成功/失敗結果 | 異常パターン | 認証エラー |
| **Token操作** | 全操作詳細 | 作成/削除/更新 | 期限切れ間近 | 操作失敗 |
| **システム連携** | API通信詳細 | 連携成功 | レスポンス遅延 | 連携エラー |
| **管理操作** | 全管理操作詳細 | 重要操作 | 権限警告 | 操作失敗 |
| **パフォーマンス** | メトリクス詳細 | 性能サマリ | 閾値超過 | 性能問題 |
| **セキュリティ** | セキュリティチェック | セキュリティイベント | 脅威検知 | セキュリティ違反 |

### 2.6 モニタリング機能

#### 2.6.1 リアルタイムダッシュボード
**機能ID:** WEB-MONITOR-001

```typescript
interface MonitoringDashboard {
  // システム状態
  system_status: {
    overall_health: 'healthy' | 'warning' | 'critical';
    blockchain_sync_status: 'synced' | 'syncing' | 'error';
    rpc_node_status: 'online' | 'degraded' | 'offline';
    plugin_status: Record<string, 'active' | 'inactive' | 'error'>;
  };

  // 統計情報（リアルタイム）
  statistics: {
    active_tokens: number;
    active_users: number;
    authentications_last_hour: number;
    success_rate_last_hour: number;
    average_response_time: number;
  };

  // アラート・通知
  alerts: {
    active_alerts: Alert[];
    recent_warnings: Warning[];
    system_notifications: Notification[];
  };

  // パフォーマンスグラフ
  performance_charts: {
    authentication_rate: TimeSeriesData;
    response_time_trend: TimeSeriesData;
    error_rate_trend: TimeSeriesData;
    token_creation_trend: TimeSeriesData;
  };
}
```

#### 2.6.2 ログモニタリング・分析
**機能ID:** WEB-MONITOR-002

| モニタリング項目 | 監視内容 | アラート条件 | 対応アクション |
|------------------|----------|-------------|---------------|
| **ログ配信状況** | ログ送付先への配信成功率 | 配信失敗率 > 5% | 送付先接続確認、代替手段実行 |
| **ログ容量監視** | ディスク使用量、ログファイルサイズ | 使用量 > 80% | ローテート強制実行、古いファイル削除 |
| **ログ内容分析** | エラー頻度、異常パターン検知 | エラー率 > 1% | アラート通知、詳細調査開始 |
| **ログローテート** | ローテート実行状況 | ローテート失敗 | 手動ローテート、設定見直し |

#### 2.6.3 アラート・通知機能
**機能ID:** WEB-MONITOR-003

```yaml
alert_configuration:
  severity_levels:
    - info: "情報通知のみ"
    - warning: "注意が必要"
    - error: "対応が必要"
    - critical: "即座の対応が必要"

  notification_channels:
    email:
      - recipients: ["admin@example.com", "security@example.com"]
      - templates: "カスタマイズ可能な通知テンプレート"

    slack:
      - webhook_url: "Slack webhook URL"
      - channel: "#tegatafacta-alerts"
      - mention: "@here for critical alerts"

    webhook:
      - custom_endpoint: "https://monitoring.example.com/webhook"
      - authentication: "API key or Bearer token"

  alert_rules:
    authentication_failure:
      condition: "failure_rate > 10% in 5 minutes"
      severity: "warning"
      cooldown: "15 minutes"

    system_down:
      condition: "rpc_node offline for > 30 seconds"
      severity: "critical"
      cooldown: "5 minutes"

    token_expiry:
      condition: "tokens expiring in < 7 days"
      severity: "info"
      cooldown: "24 hours"
```

### 2.7 システム設定・構成管理機能

#### 2.7.1 ブロックチェーン・ネットワーク設定
**機能ID:** WEB-SYSTEM-001

| 設定カテゴリ | 設定項目 | 管理機能 |
|-------------|----------|----------|
| **RPCエンドポイント** | Auth RPC Node, Manage RPC Node, Route RPC Node | エンドポイントURL設定、接続テスト、ヘルスチェック |
| **Validator設定** | ノード識別子、コンセンサス設定、投票権重 | Validator追加・削除、設定変更、状態監視 |
| **ネットワーク構成** | クラスターID、ジェネシスハッシュ、チェーンパラメータ | ネットワーク初期化、パラメータ調整、リセット機能 |
| **クラスター管理** | Active/Active, Active/Standby設定 | 構成変更、フェイルオーバー設定、負荷分散 |
| **ネットワークアクセス制御** | 許可IP/ネットワークリスト | IP範囲設定、動的追加・削除、接続試行ログ監視 |

#### 2.7.2 HSM・暗号化設定管理
**機能ID:** WEB-SYSTEM-002

```typescript
interface HSMConfiguration {
  // HSM基本設定
  hsm_type: 'pkcs11' | 'aws_cloudhsm' | 'azure_keyvault' | 'thales' | 'utimaco';
  connection_params: {
    library_path?: string;
    slot_id?: number;
    cluster_id?: string;
    endpoint_url?: string;
  };

  // セキュリティ設定
  authentication: {
    method: 'pin' | 'certificate' | 'api_key';
    credentials: string; // 暗号化保存
    mfa_required: boolean;
  };

  // 運用設定
  performance: {
    connection_pool_size: number;
    timeout_seconds: number;
    retry_count: number;
    health_check_interval: number;
  };

  // 監視・アラート
  monitoring: {
    performance_alerts: boolean;
    security_alerts: boolean;
    maintenance_notifications: boolean;
  };
}
```

#### 2.7.3 IP・ネットワークアクセス制御設定
**機能ID:** WEB-SYSTEM-003

**設定対象:**
- API Proxyへのアクセス制御
- 管理インターフェースへのアクセス制御
- 内部gRPCサービス間通信制御

```typescript
interface IPAccessControl {
  // アクセス制御設定
  access_rules: {
    api_proxy: {
      allowed_ips: string[];          // 許可IP（CIDR記法対応）
      blocked_ips: string[];          // 拒否IP（CIDR記法対応）
      default_action: 'allow' | 'deny'; // デフォルトアクション
      whitelist_mode: boolean;        // ホワイトリストモード
    };

    management_interface: {
      allowed_networks: string[];     // 管理画面アクセス許可ネットワーク
      admin_ip_ranges: string[];      // 管理者専用IP範囲
      emergency_access_ips: string[]; // 緊急時アクセス許可IP
      geo_restrictions: {
        enabled: boolean;
        allowed_countries: string[];  // ISO 3166-1 alpha-2 codes
        blocked_countries: string[];
      };
    };
  };

  // 動的制御機能
  dynamic_controls: {
    auto_block_suspicious: boolean;   // 疑わしいアクセスの自動ブロック
    rate_limit_enforcement: boolean;  // レート制限の実施
    temporary_allow_list: {           // 一時許可リスト
      ip: string;
      expires_at: DateTime;
      reason: string;
      approved_by: string;
    }[];
  };

  // 監視・ログ機能
  monitoring: {
    log_all_attempts: boolean;        // 全接続試行ログ
    alert_on_blocked: boolean;        // ブロック時アラート
    failed_attempt_threshold: number; // 失敗試行アラート閾値
    notification_channels: string[];  // 通知チャネル
  };
}
```

**管理操作:**
| 操作 | 機能 | 必要権限 |
|------|------|----------|
| **IP範囲設定** | CIDR記法でのIP/ネットワーク範囲設定 | システム管理者・セキュリティ管理者 |
| **動的IP追加** | 実行時のIP許可・拒否追加 | 運用管理者以上 |
| **緊急アクセス設定** | 緊急時の一時的アクセス許可 | システム管理者のみ |
| **接続ログ確認** | アクセス試行履歴確認・分析 | 監査管理者以上 |
| **地域制限設定** | 国・地域単位でのアクセス制御 | セキュリティ管理者 |
| **自動ブロック設定** | 異常検知による自動ブロック設定 | セキュリティ管理者 |

**設定例:**
```yaml
# API Proxy アクセス制御設定例
api_proxy_access:
  allowed_networks:
    - "10.0.0.0/8"          # 内部ネットワーク
    - "192.168.1.0/24"      # オフィスネットワーク
    - "203.0.113.0/24"      # パートナー企業

  blocked_ips:
    - "198.51.100.0/24"     # 既知の攻撃元
    - "203.0.113.100"       # 特定の悪意あるIP

  rate_limiting:
    per_ip_limit: "100/minute"
    burst_limit: "200/minute"

# 管理インターフェース アクセス制御設定例
management_interface_access:
  admin_networks:
    - "10.0.1.0/24"         # 管理者専用ネットワーク
    - "192.168.10.0/24"     # セキュアオフィス

  geo_restrictions:
    allowed_countries: ["JP", "US", "DE"]  # 日本・米国・ドイツのみ

  emergency_access:
    - ip: "203.0.113.50"
      expires_at: "2025-09-17T12:00:00Z"
      reason: "System maintenance"
      approved_by: "admin@company.com"
```

### 2.8 セキュリティ・認証管理機能

#### 2.8.1 管理者アカウント管理（Token統合型）
**機能ID:** WEB-SECURITY-001

| 認証方式 | 管理機能 | 権限設定 |
|----------|----------|----------|
| **TegataFacta Token** | Token発行・更新・無効化、管理者専用Token管理 | システム管理者, 運用管理者 |
| **従来認証（併用）** | ユーザー名・パスワード、多要素認証 | 緊急時アクセス用バックアップ認証 |
| **API認証** | APIキー管理、アクセストークン発行・管理 | プログラマティックアクセス制御 |

```typescript
interface AdminAccount {
  // 基本情報
  admin_id: string;
  admin_name: string;
  email: string;
  department?: string;

  // Token認証設定
  tegatafacta_token: {
    token_id: string;
    issued_at: Date;
    expires_at: Date;
    admin_level: ('system_admin' | 'operation_admin')[];
    token_status: 'active' | 'suspended' | 'expired';
  };

  // 従来認証設定（バックアップ用）
  traditional_auth?: {
    username: string;
    password_hash: string;
    mfa_enabled: boolean;
    mfa_secret?: string;
    last_password_change: Date;
  };

  // アクセス制御
  access_control: {
    allowed_ip_ranges: string[];
    session_timeout: number;
    max_concurrent_sessions: number;
    access_restrictions: {
      time_based: boolean;
      location_based: boolean;
      device_based: boolean;
    };
  };

  // 監査情報
  audit_info: {
    created_at: Date;
    created_by: string;
    last_login: Date;
    login_count: number;
    failed_login_attempts: number;
    account_status: 'active' | 'locked' | 'disabled';
  };
}
```

#### 2.8.2 APIキー・アクセス管理
**機能ID:** WEB-SECURITY-002

| 管理機能 | 設定項目 | セキュリティ機能 |
|----------|----------|-----------------|
| **APIキー管理** | 生成・更新・削除・有効期限設定 | 暗号化保存、使用履歴追跡 |
| **アクセス制御** | IP制限、レート制限、スコープ制限 | 異常アクセス検知・自動ブロック |
| **セッション管理** | タイムアウト設定、同時セッション数制限 | 強制ログアウト、セッション監視 |

### 2.9 システム運用・メンテナンス機能

#### 2.9.1 システム制御機能
**機能ID:** WEB-MAINTENANCE-001

```typescript
interface SystemControl {
  // システム制御操作
  system_operations: {
    restart_system: (components?: string[]) => Promise<OperationResult>;
    shutdown_system: (maintenance_message?: string) => Promise<OperationResult>;
    start_maintenance_mode: (estimated_duration: number) => Promise<OperationResult>;
    exit_maintenance_mode: () => Promise<OperationResult>;
  };

  // コンポーネント別制御
  component_control: {
    restart_rpc_nodes: (node_types: ('auth' | 'manage' | 'route')[]) => Promise<OperationResult>;
    restart_plugins: (plugin_names?: string[]) => Promise<OperationResult>;
    reload_configuration: (config_sections?: string[]) => Promise<OperationResult>;
  };

  // 緊急時機能
  emergency_operations: {
    emergency_shutdown: () => Promise<OperationResult>;
    force_freeze_all_tokens: (reason: string) => Promise<OperationResult>;
    activate_disaster_recovery: () => Promise<OperationResult>;
  };
}
```

#### 2.9.2 バックアップ・復元管理
**機能ID:** WEB-MAINTENANCE-002

| バックアップ対象 | バックアップ方式 | 復元機能 |
|------------------|------------------|----------|
| **設定ファイル** | YAML/JSON設定の完全バックアップ | 設定復元・ロールバック機能 |
| **オフチェーンDB** | 増分・フルバックアップ | 特定時点復元・部分復元 |
| **ログファイル** | 圧縮アーカイブ、外部ストレージ転送 | ログ検索・分析・復元 |
| **暗号化キー** | HSM統合バックアップ（マスターキーは除外） | セキュアな鍵復元プロセス |

#### 2.9.3 システムアップデート管理
**機能ID:** WEB-MAINTENANCE-003

```yaml
update_management:
  update_sources:
    - official_repository: "TegataFacta公式リポジトリ"
    - security_patches: "セキュリティパッチ配信"
    - custom_updates: "カスタマイズされた更新パッケージ"

  update_process:
    preparation:
      - backup_current_system: "現行システムのバックアップ"
      - validate_update_package: "更新パッケージの検証"
      - check_compatibility: "互換性チェック"

    deployment:
      - staged_deployment: "段階的デプロイメント"
      - rollback_capability: "自動ロールバック機能"
      - health_monitoring: "アップデート後ヘルスチェック"

  notification:
    - admin_notifications: "管理者への更新通知"
    - user_notifications: "利用者へのメンテナンス通知"
    - status_reporting: "更新進捗レポート"
```

### 2.10 パフォーマンス・リソース管理機能

#### 2.10.1 リソース監視・管理
**機能ID:** WEB-PERFORMANCE-001

| 監視項目 | 監視内容 | アラート設定 | 自動対応 |
|----------|----------|-------------|----------|
| **CPU使用率** | プロセス別・全体使用率 | 80%超過でWarning、90%超過でCritical | プロセス優先度調整、負荷分散 |
| **メモリ使用量** | 物理・仮想メモリ、スワップ使用量 | 85%超過でWarning、95%超過でCritical | メモリクリーンアップ、キャッシュ最適化 |
| **ディスク容量** | システム・データ・ログ領域 | 80%超過でWarning、90%超過でCritical | 古いファイル削除、ログローテート |
| **ネットワーク** | 帯域使用率、接続数、パケット損失 | 閾値超過時アラート | 接続制限、トラフィック制御 |

#### 2.10.2 パフォーマンス・チューニング
**機能ID:** WEB-PERFORMANCE-002

```typescript
interface PerformanceTuning {
  // システムパフォーマンス設定
  system_tuning: {
    thread_pool_size: number;
    connection_pool_size: number;
    cache_size: number;
    gc_settings: string;
  };

  // ブロックチェーン最適化
  blockchain_tuning: {
    block_time: number;
    transaction_batch_size: number;
    consensus_timeout: number;
    sync_strategy: 'full' | 'fast' | 'light';
  };

  // ネットワーク最適化
  network_tuning: {
    max_connections: number;
    keep_alive_timeout: number;
    request_timeout: number;
    rate_limiting: {
      requests_per_minute: number;
      burst_size: number;
    };
  };
}
```

### 2.11 監査・コンプライアンス機能

#### 2.11.1 監査ログ管理
**機能ID:** WEB-AUDIT-001

| 監査カテゴリ | ログ内容 | 保存期間 | エクスポート機能 |
|-------------|----------|----------|-----------------|
| **管理操作** | 全管理者操作、設定変更、システム制御 | 7年（法的要件） | CSV、JSON、PDF形式 |
| **認証イベント** | ログイン・ログアウト、管理者権限変更、Token操作 | 5年 | 検索・フィルタ機能付き |
| **セキュリティ** | 異常アクセス、侵入試行、管理者権限昇格試行 | 永続保存 | リアルタイムアラート連携 |
| **システム変更** | 設定変更、アップデート、メンテナンス作業 | 3年 | 変更履歴トレーサビリティ |

#### 2.11.2 コンプライアンスレポート生成
**機能ID:** WEB-AUDIT-002

```typescript
interface ComplianceReporting {
  // 規制対応レポート
  regulatory_reports: {
    gdpr_compliance: {
      data_processing_activities: DataProcessingReport[];
      consent_management: ConsentReport[];
      data_breach_incidents: IncidentReport[];
      data_retention_compliance: RetentionReport[];
    };

    sox_compliance: {
      access_control_review: AccessControlReport[];
      change_management_log: ChangeManagementReport[];
      financial_system_access: FinancialAccessReport[];
    };

    iso27001_compliance: {
      security_control_status: SecurityControlReport[];
      risk_assessment: RiskAssessmentReport[];
      incident_response: IncidentResponseReport[];
    };
  };

  // カスタムレポート
  custom_reports: {
    report_templates: ReportTemplate[];
    scheduled_reports: ScheduledReport[];
    ad_hoc_reports: AdHocReport[];
  };
}
```

#### 2.11.3 データ保持・削除ポリシー管理
**機能ID:** WEB-AUDIT-003

```yaml
data_retention_policies:
  personal_data:
    retention_period: "法的要件に基づく期間"
    automatic_deletion: "保持期間経過後の自動削除"
    deletion_verification: "削除完了の検証・記録"

  operational_data:
    log_retention: "ログの保持期間設定"
    backup_retention: "バックアップの保持期間"
    archive_policy: "アーカイブデータの管理方針"

  compliance_data:
    audit_log_retention: "監査ログの長期保存"
    regulatory_reporting: "規制報告用データの管理"
    legal_hold: "法的保全要求への対応"
```

## 3. 非機能要件

### 3.1 セキュリティ要件

| 項目 | 要件 |
|------|------|
| **認証** | TegataFacta Tokenベース認証、MFA対応 |
| **認可** | Role-Based Access Control (RBAC) |
| **暗号化** | HTTPS通信、機密データ暗号化保存 |
| **監査ログ** | 全管理操作のログ記録・改ざん検知 |
| **セッション** | セッションタイムアウト（30分）、自動ログアウト |

### 3.2 性能要件

| 項目 | 要件 |
|------|------|
| **応答時間** | 一覧表示 < 3秒、操作応答 < 5秒 |
| **同時接続** | 最大100管理者の同時接続 |
| **データ更新** | リアルタイムデータ < 30秒遅延 |
| **可用性** | 99.9%稼働率（ダウンタイム < 8.76時間/年） |

### 3.3 UI/UX要件

| 項目 | 要件 |
|------|------|
| **レスポンシブ** | デスクトップ、タブレット対応 |
| **ブラウザ対応** | Chrome 100+, Firefox 100+, Safari 15+, Edge 100+ |
| **国際化** | 日本語、英語対応 |
| **アクセシビリティ** | WCAG 2.1 AA レベル準拠 |

## 4. 技術仕様

### 4.1 アーキテクチャ

```yaml
frontend:
  framework: "未定 (Modern JavaScript Framework with TypeScript)"
  state_management: "未定 (適切な状態管理ライブラリ)"
  ui_library: "未定 (企業向けUIコンポーネントライブラリ)"
  build_tool: "未定 (モダンなビルドツール)"

backend:
  runtime: "未定 (高性能ランタイム環境)"
  framework: "未定 (RESTful API対応フレームワーク)"
  database: "None (stateless, blockchain-based)"
  caching: "未定 (セッション・一時データ用キャッシュシステム)"

communication:
  api_protocol: "REST API + WebSocket for real-time updates"
  blockchain_integration: "gRPC to Auth RPC Node"
  authentication: "JWT + TegataFacta Token verification"
```

### 4.2 API設計例

```typescript
// Token管理API
interface TokenManagementAPI {
  // Token一覧取得
  GET("/api/v1/tokens", {
    query: TokenSearchCriteria
  }): Promise<TokenListResponse>;

  // Token作成
  POST("/api/v1/tokens", {
    body: CreateTokenRequest
  }): Promise<TokenResponse>;

  // 既存設定からToken作成
  POST("/api/v1/tokens/copy", {
    body: CopyTokenRequest
  }): Promise<TokenResponse>;

  // Token状態更新
  PUT("/api/v1/tokens/{tokenId}/status", {
    body: UpdateTokenStatusRequest
  }): Promise<TokenResponse>;

  // Token有効期限延長
  PUT("/api/v1/tokens/{tokenId}/extend", {
    body: ExtendTokenRequest
  }): Promise<TokenResponse>;

  // Token削除
  DELETE("/api/v1/tokens/{tokenId}"): Promise<DeleteTokenResponse>;

  // 一括Token作成
  POST("/api/v1/tokens/bulk", {
    body: BulkTokenCreationRequest
  }): Promise<BulkTokenResponse>;

  // 一括Token送付
  POST("/api/v1/tokens/bulk-distribute", {
    body: BulkDistributeRequest
  }): Promise<BulkDistributeResponse>;

  // CSV/JSONファイル一括処理
  POST("/api/v1/tokens/bulk-upload", {
    body: FormData // file upload
  }): Promise<BulkUploadResponse>;
}

// Groupトークン管理API
interface GroupTokenManagementAPI {
  // Group一覧取得
  GET("/api/v1/groups"): Promise<GroupListResponse>;

  // Group作成
  POST("/api/v1/groups", {
    body: CreateGroupRequest
  }): Promise<GroupResponse>;

  // Group単位一括有効化
  PUT("/api/v1/groups/{groupId}/activate", {
    body: ActivateGroupRequest
  }): Promise<GroupOperationResponse>;

  // Group単位一括無効化
  PUT("/api/v1/groups/{groupId}/deactivate", {
    body: DeactivateGroupRequest
  }): Promise<GroupOperationResponse>;

  // Group単位一括削除
  DELETE("/api/v1/groups/{groupId}", {
    body: DeleteGroupRequest
  }): Promise<GroupOperationResponse>;

  // Group統計取得
  GET("/api/v1/groups/{groupId}/statistics"): Promise<GroupStatisticsResponse>;

  // Group内Token一覧取得
  GET("/api/v1/groups/{groupId}/tokens"): Promise<TokenListResponse>;
}

// Token有効期限延長API
interface TokenExpirationAPI {
  // 個別Token延長
  PUT("/api/v1/tokens/{tokenId}/extend", {
    body: ExtendTokenRequest
  }): Promise<ExtensionResponse>;

  // 一括Token延長
  PUT("/api/v1/tokens/bulk-extend", {
    body: BulkExtendRequest
  }): Promise<BulkExtensionResponse>;

  // 自動延長ルール設定
  POST("/api/v1/extension-rules", {
    body: AutoExtensionRuleRequest
  }): Promise<ExtensionRuleResponse>;

  // 延長履歴取得
  GET("/api/v1/tokens/{tokenId}/extension-history"): Promise<ExtensionHistoryResponse>;
}

// ユーザー管理API
interface UserManagementAPI {
  // ユーザー一覧取得
  GET("/api/v1/users", {
    query: UserSearchCriteria
  }): Promise<UserListResponse>;

  // ユーザー詳細取得
  GET("/api/v1/users/{userId}"): Promise<UserDetailResponse>;

  // ユーザー保有Token一覧
  GET("/api/v1/users/{userId}/tokens"): Promise<UserTokenListResponse>;
}

// ファイル処理API
interface FileProcessingAPI {
  // CSVテンプレートダウンロード
  GET("/api/v1/templates/csv/token-creation"): Promise<Blob>;

  // JSONテンプレートダウンロード
  GET("/api/v1/templates/json/token-creation"): Promise<Blob>;

  // アップロードファイル検証
  POST("/api/v1/files/validate", {
    body: FormData
  }): Promise<FileValidationResponse>;

  // 処理進捗確認
  GET("/api/v1/operations/{operationId}/status"): Promise<OperationStatusResponse>;
}
```

## 5. 実装フェーズ

### Phase 1: 基本機能 (MVP)
- Token一覧表示・基本操作
- ユーザー一覧表示
- 基本的なログ表示
- システム状態監視
- 個別Token作成・削除
- Token有効期限延長（個別）

### Phase 2: 高度なToken管理機能
- **既存設定からのToken作成（コピー機能）**
- **CSV/JSON一括Token作成・送付**
- **Group定義・管理機能**
- **Group単位でのToken一括操作（有効・無効・削除）**
- **一括有効期限延長機能**
- **自動延長ルール設定**
- バリデーション・エラーハンドリング強化
- 進捗表示・非同期処理対応

### Phase 3: システム管理機能強化
- プラグイン管理機能
- 外部システム連携機能
- 詳細ログ管理・設定
- HSM・暗号化設定管理
- システム運用・メンテナンス機能

### Phase 4: 高度な監視・分析・コンプライアンス
- リアルタイムダッシュボード
- 高度なログ分析
- アラート・通知システム
- 性能監視・最適化
- 監査・コンプライアンスレポート
- データ保持・削除ポリシー管理

### Phase 5: エンタープライズ機能
- 承認ワークフロー機能
- 階層的権限管理
- 高度なセキュリティ機能
- 災害復旧・バックアップ自動化
- 詳細監査証跡・フォレンジック対応

## 6. 変更履歴

| バージョン | 日付 | 変更内容 | 担当者 |
|-----------|------|----------|--------|
| 1.0 | 2025-09-16 | 初版作成 | Claude Code |