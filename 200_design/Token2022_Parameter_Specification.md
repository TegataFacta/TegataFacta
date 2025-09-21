# Token2022 Parameter Specification
# TegataFacta Token-Gated Authentication System

**Document Version:** 2.0
**Date:** 2025-09-16
**Status:** Draft

## 概要

TegataFactaシステムで利用するSolana Token2022の全パラメータを網羅的に定義する。本文書はIEEE 830準拠のSRS（SRS_draft_Ja.md）の補足技術仕様書として位置づけられる。

各パラメータについて以下の情報を記載：
- **利用有無**: TegataFactaでの使用予定（○：使用、△：条件付き使用、×：使用しない、？：未定）
- **設定値**: TegataFactaシステムでの具体的な設定値または設定方針

## トークン配布モデル

TegataFactaでは以下のユーザ個別トークン作成モデルを採用：

### ユーザ単位トークン管理
- **各ユーザーに対して専用のMintを作成**
- **ユーザ固有の有効期限・配布日時を個別に管理可能**
- **同一権限でも配布時期により異なる有効期限を設定可能**

### Mint命名規則
```
{permission_scope}_{user_identifier}_{issued_date}_mint

例：
- admin_john_doe_20250916_mint
- engineering_alice_smith_20250920_mint
- readonly_bob_wilson_20250925_mint
```

### 配布例
```
John Doe (Admin権限、9/16配布、30日有効):
├─ Mint: admin_john_doe_20250916_mint
├─ expires_at: "2025-10-16T00:00:00Z"
└─ supply: 1

Alice Smith (Engineering権限、9/20配布、90日有効):
├─ Mint: engineering_alice_smith_20250920_mint
├─ expires_at: "2025-12-19T00:00:00Z"
└─ supply: 1

Bob Wilson (複数権限保有):
├─ Mint A: engineering_bob_wilson_20250925_mint (expires: 2025-12-24)
├─ Mint B: readonly_bob_wilson_20250925_mint (expires: 2026-03-25)
└─ 異なる有効期限で複数権限を個別管理
```

### メリット
- **個別有効期限管理**: 配布時点からの個別カウントが可能
- **柔軟な権限管理**: 同一ユーザーの複数権限を個別に管理
- **監査証跡**: ユーザー単位での完全な履歴追跡
- **部分無効化**: 特定ユーザーの特定権限のみ無効化可能

## 1. Token Account Structure（基本トークンアカウント構造）

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `mint` | PublicKey | 32 bytes | ✅ | ○ | 各認証トークンのmint address | トークンミント識別子 |
| `owner` | PublicKey | 32 bytes | ✅ | ○ | ユーザーのウォレットアドレス | トークン所有者のウォレットアドレス |
| `amount` | u64 | 8 bytes | ✅ | ○ | 1 | トークン保有数量（ユーザ専用Mintのため常に1） |
| `delegate` | Option&lt;PublicKey&gt; | 33 bytes | ❌ | × | None | 委任先アドレス（認証用途では使用しない） |
| `state` | AccountState | 1 byte | ✅ | ○ | Initialized/Frozen | アカウント状態（通常時/凍結時） |
| `is_native` | Option&lt;u64&gt; | 12 bytes | ❌ | × | None | SOL用設定（認証用途では使用しない） |
| `delegated_amount` | u64 | 8 bytes | ❌ | × | 0 | 委任数量（認証用途では使用しない） |
| `close_authority` | Option&lt;PublicKey&gt; | 33 bytes | ❌ | ○ | HSM管理のadmin key | アカウント閉鎖権限（セキュリティ用途） |

## 2. Mint Account Structure（ミントアカウント構造）

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `mint_authority` | Option&lt;PublicKey&gt; | 33 bytes | ✅ | ○ | HSM管理の発行権限キー | トークン発行権限（HSMで厳重管理） |
| `supply` | u64 | 8 bytes | ✅ | ○ | 1 | 総発行量（ユーザ専用Mintのため常に1） |
| `decimals` | u8 | 1 byte | ✅ | ○ | 0 | 小数点桁数（認証用では整数のみ） |
| `is_initialized` | bool | 1 byte | ✅ | ○ | true | 初期化状態（必ず初期化済み） |
| `freeze_authority` | Option&lt;PublicKey&gt; | 33 bytes | ✅ | ○ | HSM管理の凍結権限キー | 凍結権限（緊急時無効化用） |

## 3. Token2022 Extensions（拡張機能）

### 3.1 Metadata Extension

| パラメータ名 | データ型 | サイズ制限 | 必須 | 利用有無 | 設定値 | 用途 |
|-------------|----------|-----------|------|---------|-------|------|
| `name` | String | 32 bytes | ✅ | ○ | "TegataFacta Auth Token" | 認証トークン識別名 |
| `symbol` | String | 10 bytes | ✅ | ○ | "TGFT" | トークンシンボル |
| `uri` | String | 200 bytes | ❌ | ○ | メタデータJSONのIPFS/HTTP URL | 詳細メタデータへのリンク |
| `additional_metadata` | Vec&lt;(String, String)&gt; | 1000 bytes | ❌ | ○ | カスタム認証属性 | 認証スコープ、有効期限等 |

### 3.2 Transfer Fee Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `transfer_fee_config_authority` | Option&lt;PublicKey&gt; | 33 bytes | ❌ | × | None | 手数料設定権限（使用しない） |
| `withdraw_withheld_authority` | Option&lt;PublicKey&gt; | 33 bytes | ❌ | × | None | 手数料引出権限（使用しない） |
| `withheld_amount` | u64 | 8 bytes | ❌ | × | 0 | 保留手数料額（認証用途では不要） |
| `older_transfer_fee` | TransferFee | 40 bytes | ❌ | × | Disabled | 旧手数料設定（無効化） |
| `newer_transfer_fee` | TransferFee | 40 bytes | ❌ | × | Disabled | 新手数料設定（無効化） |

### 3.3 Interest Bearing Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `rate_authority` | Option&lt;PublicKey&gt; | 33 bytes | ❌ | × | None | 利率設定権限（使用しない） |
| `initialization_timestamp` | i64 | 8 bytes | ❌ | × | 0 | 初期化タイムスタンプ（使用しない） |
| `pre_update_average_rate` | i16 | 2 bytes | ❌ | × | 0 | 更新前平均利率（使用しない） |
| `last_update_timestamp` | i64 | 8 bytes | ❌ | × | 0 | 最終更新タイムスタンプ（使用しない） |
| `current_rate` | i16 | 2 bytes | ❌ | × | 0 | 現在利率（利息無効化） |

### 3.4 Default Account State Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `state` | AccountState | 1 byte | ❌ | ○ | Initialized | 新規アカウントのデフォルト状態 |

### 3.5 Immutable Owner Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `immutable_owner` | bool | 1 byte | ❌ | ○ | true | 所有者変更不可（セキュリティ強化） |

### 3.6 Non Transferable Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `non_transferable` | bool | 1 byte | ❌ | ○ | true | 転送不可（認証トークンの譲渡防止） |

### 3.7 Transfer Hook Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `authority` | Option&lt;PublicKey&gt; | 33 bytes | ❌ | △ | システム管理者キー | フック権限（将来的な拡張用） |
| `program_id` | Option&lt;PublicKey&gt; | 33 bytes | ❌ | △ | カスタムフックプログラム | 転送時実行プログラム |

### 3.8 Permanent Delegate Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `delegate` | Option&lt;PublicKey&gt; | 33 bytes | ❌ | × | None | 永続委任（認証用途では使用しない） |

### 3.9 Confidential Transfer Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `authority` | Option&lt;PublicKey&gt; | 33 bytes | ❌ | × | None | 秘匿転送権限（認証用途では不要） |
| `auto_approve_new_accounts` | bool | 1 byte | ❌ | × | false | 新規アカウント自動承認（使用しない） |
| `auditor_elgamal_pubkey` | Option&lt;ElGamalPubkey&gt; | 33 bytes | ❌ | × | None | 監査用公開鍵（使用しない） |

### 3.10 Group Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `group` | Option&lt;PublicKey&gt; | 33 bytes | ❌ | ○ | 組織・部署別グループID | トークングループ分類 |
| `max_size` | u32 | 4 bytes | ❌ | ○ | 10000 | グループ内最大トークン数 |

### 3.11 Group Member Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `group` | PublicKey | 32 bytes | ❌ | ○ | 所属グループID | グループメンバーシップ |
| `member_number` | u32 | 4 bytes | ❌ | ○ | シーケンシャル番号 | グループ内メンバー番号 |

### 3.12 CPI Guard Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `lock_cpi` | bool | 1 byte | ❌ | ○ | true | CPI呼び出し制限（セキュリティ強化） |

### 3.13 Memo Transfer Extension

| パラメータ名 | データ型 | サイズ | 必須 | 利用有無 | 設定値 | 説明 |
|-------------|----------|------|------|---------|-------|------|
| `require_incoming_transfer_memos` | bool | 1 byte | ❌ | ○ | true | 転送時メモ必須（監査証跡用） |

## 4. TegataFacta専用カスタム属性（additional_metadataの詳細）

| 属性名 | データ型 | 最大サイズ | 必須 | 利用有無 | 設定値例 | 説明 |
|--------|----------|-----------|------|---------|----------|------|
| `token_type` | String | 50 bytes | ✅ | ○ | "access", "identity", "temporary" | 認証トークン種別 |
| `issued_at` | String (i64) | 16 bytes | ✅ | ○ | "1726502400" | 発行時刻（Unix timestamp） |
| `expires_at` | String (i64) | 16 bytes | ✅ | ○ | "1758038400" | 有効期限（Unix timestamp） |
| `issuer` | String | 50 bytes | ✅ | ○ | "tegatafacta_v1.0" | 発行者識別子 |
| `subject` | String | 100 bytes | ✅ | ○ | "user123@example.com" | 認証対象者識別子 |
| `organization` | String | 100 bytes | ❌ | ○ | "example_corp" | 組織識別子 |
| `department` | String | 50 bytes | ❌ | ○ | "engineering" | 部署識別子 |
| `revocation_id` | String | 64 bytes | ✅ | ○ | "rev_abc123def456" | 無効化用一意ID |
| `chain_id` | String | 20 bytes | ✅ | ○ | "solana_mainnet" | チェーン識別子 |
| `plugin_config` | String (JSON) | 300 bytes | ❌ | △ | IAM連携設定 | プラグイン固有設定 |
| `mfa_required` | String (bool) | 5 bytes | ❌ | ○ | "true" | 多要素認証要求フラグ |
| `ip_restrictions` | String (JSON) | 200 bytes | ❌ | △ | '["192.168.1.0/24"]' | IP制限設定 |
| `device_binding` | String | 100 bytes | ❌ | △ | "device_fingerprint_hash" | デバイス紐づけ |
| `session_duration` | String (i64) | 16 bytes | ❌ | ○ | "3600" | セッション持続時間（秒） |
| `renewal_count` | String (u32) | 10 bytes | ❌ | ○ | "0" | 更新回数カウンタ |
| `parent_token` | String | 64 bytes | ❌ | △ | "parent_token_id" | 親トークンID（階層管理用） |
| `compliance_flags` | String (JSON) | 100 bytes | ❌ | ○ | '["gdpr", "sox"]' | コンプライアンス適用フラグ |
| `audit_trail` | String | 64 bytes | ❌ | ○ | "audit_session_id" | 監査証跡識別子 |

## 5. Token2022 Instructions（命令セット）

| 命令名 | 利用有無 | 使用目的 | 必要権限 | 実装優先度 |
|--------|---------|----------|----------|------------|
| `InitializeMint` | ○ | 新規トークンミント作成 | mint_authority | High |
| `InitializeMint2` | ○ | 拡張機能付きミント作成 | mint_authority | High |
| `InitializeAccount` | ○ | トークンアカウント初期化 | owner | High |
| `InitializeAccount2` | ○ | 改良版アカウント初期化 | owner | High |
| `InitializeAccount3` | ○ | 最新版アカウント初期化 | owner | High |
| `Transfer` | × | トークン転送（認証用途では禁止） | owner/delegate | - |
| `Approve` | × | 委任承認（認証用途では使用しない） | owner | - |
| `Revoke` | × | 委任取消（認証用途では使用しない） | owner | - |
| `MintTo` | ○ | トークン発行 | mint_authority | High |
| `Burn` | ○ | トークン破棄 | owner/mint_authority | High |
| `CloseAccount` | ○ | アカウント閉鎖 | owner/close_authority | Medium |
| `FreezeAccount` | ○ | アカウント凍結 | freeze_authority | High |
| `ThawAccount` | ○ | アカウント凍結解除 | freeze_authority | High |
| `TransferChecked` | × | 検証付き転送（認証用途では禁止） | owner/delegate | - |
| `MintToChecked` | ○ | 検証付き発行 | mint_authority | High |
| `BurnChecked` | ○ | 検証付き破棄 | owner | High |
| `SyncNative` | × | SOL同期（認証用途では不要） | - | - |
| `GetAccountDataSize` | ○ | アカウントサイズ取得 | - | Medium |
| `InitializeImmutableOwner` | ○ | 不変所有者設定 | - | High |
| `InitializeNonTransferableMint` | ○ | 転送不可設定 | mint_authority | High |
| `InitializeTransferFeeConfig` | × | 手数料設定（使用しない） | mint_authority | - |
| `WithdrawWithheldTokensFromMint` | × | 手数料引出（使用しない） | withdraw_authority | - |
| `WithdrawWithheldTokensFromAccounts` | × | 手数料引出（使用しない） | withdraw_authority | - |
| `InitializePermanentDelegate` | × | 永続委任設定（使用しない） | mint_authority | - |
| `InitializeTransferHook` | △ | 転送フック設定 | mint_authority | Low |
| `UpdateTransferHook` | △ | 転送フック更新 | authority | Low |
| `InitializeMetadataPointer` | ○ | メタデータポインタ初期化 | mint_authority | High |
| `UpdateMetadataPointer` | ○ | メタデータポインタ更新 | authority | Medium |
| `InitializeGroupPointer` | ○ | グループポインタ初期化 | mint_authority | Medium |
| `UpdateGroupPointer` | ○ | グループポインタ更新 | authority | Medium |
| `InitializeGroupMemberPointer` | ○ | グループメンバーポインタ初期化 | mint_authority | Medium |
| `UpdateGroupMemberPointer` | ○ | グループメンバーポインタ更新 | authority | Medium |

## 6. Error Codes（エラーコード一覧）

| エラーコード | エラー名 | 利用有無 | 対応方針 | 説明 |
|-------------|----------|---------|----------|------|
| `0x0` | `InvalidInstruction` | ○ | エラーログ出力・再試行 | 無効な命令 |
| `0x1` | `InsufficientFunds` | ○ | SOL残高確認要求 | 残高不足 |
| `0x2` | `InvalidMint` | ○ | ミント設定確認 | 無効なミント |
| `0x3` | `MintMismatch` | ○ | トークン種別確認 | ミント不一致 |
| `0x4` | `OwnerMismatch` | ○ | 所有者権限確認 | 所有者不一致 |
| `0x5` | `FixedSupply` | × | - | 供給量固定（使用しない） |
| `0x6` | `AlreadyInUse` | ○ | 別アカウント使用 | アカウント使用中 |
| `0x7` | `InvalidNumberOfProvidedSigners` | ○ | 署名確認 | 署名者数不正 |
| `0x8` | `InvalidNumberOfRequiredSigners` | ○ | 署名要件確認 | 必要署名者数不正 |
| `0x9` | `UninitializedState` | ○ | 初期化実行 | 未初期化状態 |
| `0xA` | `NativeNotSupported` | ○ | 設定確認 | ネイティブ未対応 |
| `0xB` | `NonNativeHasBalance` | ○ | 残高確認 | 非ネイティブに残高 |
| `0xC` | `InvalidInstruction` | ○ | 命令確認 | 無効命令 |
| `0xD` | `InvalidState` | ○ | 状態確認・修正 | 無効状態 |
| `0xE` | `Overflow` | ○ | 数値範囲確認 | オーバーフロー |
| `0xF` | `AuthorityTypeNotSupported` | ○ | 権限タイプ確認 | 権限タイプ未対応 |
| `0x10` | `MintCannotFreeze` | × | - | 凍結不可（使用しない） |
| `0x11` | `AccountFrozen` | ○ | 凍結解除またはアラート | アカウント凍結中 |
| `0x12` | `MintDecimalsMismatch` | ○ | 小数点設定確認 | 小数点桁数不一致 |
| `0x13` | `NonTransferable` | ○ | 想定内動作 | 転送不可（正常） |

## 7. 設定ファイル例

### 7.1 Token Mint設定例

```yaml
# ユーザ個別トークンMint作成設定例
individual_token_mint_config:
  # 基本設定テンプレート
  base_config:
    mint_authority: "HSM_MANAGED_KEY_ID"
    freeze_authority: "HSM_MANAGED_KEY_ID"
    decimals: 0
    supply: 1  # 常に1（ユーザ専用Mintのため）

    # 共通拡張機能
    extensions:
      default_account_state:
        state: "Initialized"
      immutable_owner: true
      non_transferable: true
      cpi_guard:
        lock_cpi: true
      memo_transfer:
        require_incoming_transfer_memos: true

  # 権限テンプレート
  permission_templates:
    super_admin:
      metadata:
        name_template: "TegataFacta Super Admin - {user_name}"
        symbol_template: "TGFT-SA-{user_id}"
        uri_template: "https://metadata.tegatafacta.com/super_admin/{mint_id}.json"

      additional_metadata:
        token_type: "access"
        session_duration: "7200"
        mfa_required: "true"

      security:
        max_concurrent_tokens: 5  # 同時存在可能な Super Admin トークン数
        require_approval: true

    engineering:
      metadata:
        name_template: "TegataFacta Engineering - {user_name}"
        symbol_template: "TGFT-ENG-{user_id}"
        uri_template: "https://metadata.tegatafacta.com/engineering/{mint_id}.json"

      additional_metadata:
        token_type: "access"
        organization: "example_corp"
        department: "engineering"
        session_duration: "3600"
        mfa_required: "false"

    readonly:
      metadata:
        name_template: "TegataFacta Readonly - {user_name}"
        symbol_template: "TGFT-RO-{user_id}"
        uri_template: "https://metadata.tegatafacta.com/readonly/{mint_id}.json"

      additional_metadata:
        token_type: "access"
        session_duration: "3600"
        mfa_required: "false"

  # Mint命名規則
  naming_convention:
    mint_id_format: "{token_type}_{user_identifier}_{issued_date}_mint"
    user_identifier_format: "sanitized_email_prefix"  # john_doe (from john.doe@example.com)
    date_format: "YYYYMMDD"

  # 個別トークン作成例
  sample_token_creation:
    # John Doeにアクセストークンを30日間付与
    john_access_token:
      mint_id: "access_john_doe_20250916_mint"
      user_email: "john.doe@example.com"
      token_template: "access_token"
      issued_at: "2025-09-16T10:00:00Z"
      expires_at: "2025-10-16T10:00:00Z"  # 30日後

      # 個別メタデータ
      additional_metadata:
        subject: "john.doe@example.com"
        token_type: "access"
        issued_at: "1726484400"  # Unix timestamp
        expires_at: "1729076400"  # Unix timestamp
        revocation_id: "rev_john_access_20250916"
        audit_trail: "access_token_creation_20250916_001"

    # Alice Smithに部署情報付きアクセストークンを90日間付与
    alice_dept_token:
      mint_id: "access_alice_smith_20250920_mint"
      user_email: "alice.smith@example.com"
      token_template: "departmental_access"
      issued_at: "2025-09-20T14:30:00Z"
      expires_at: "2025-12-19T14:30:00Z"  # 90日後

      additional_metadata:
        subject: "alice.smith@example.com"
        token_type: "access"
        organization: "example_corp"
        department: "engineering"
        issued_at: "1726836600"
        expires_at: "1734622200"
        revocation_id: "rev_alice_access_20250920"
        audit_trail: "access_token_creation_20250920_002"
```

### 7.2 個別トークン配布管理設定例

```yaml
individual_token_distribution_config:
  # デフォルト属性
  default_attributes:
    issuer: "tegatafacta_v1.0"
    chain_id: "solana_mainnet"
    renewal_count: "0"
    compliance_flags: '["gdpr", "sox"]'

  # 個別トークン管理ポリシー
  individual_token_policy:
    # 各ユーザーに専用Mintを作成
    create_individual_mint: true

    # 有効期限は配布時点から計算
    expiration_from_issuance: true

    # 同一ユーザーの複数権限は別々のMintで管理
    separate_mints_for_different_permissions: true

    # 同一権限の更新時は古いMintをBurn
    burn_old_on_renewal: true

  # 配布シナリオ例
  distribution_scenarios:
    # シナリオ1: 新入社員への認証トークン付与
    new_employee_onboarding:
      - user_email: "new_hire@example.com"
        token_template: "temporary_access"
        expire_days: 30
        mint_id: "temporary_new_hire_20250916_mint"
        issued_at: "2025-09-16T09:00:00Z"
        expires_at: "2025-10-16T09:00:00Z"

    # シナリオ2: 部署別認証トークン配布
    departmental_tokens:
      - user_email: "dev1@example.com"
        token_template: "departmental_access"
        expire_days: 365
        department: "engineering"
        mint_id: "access_dev1_20250920_mint"
        issued_at: "2025-09-20T10:00:00Z"
        expires_at: "2026-09-20T10:00:00Z"

      - user_email: "dev2@example.com"
        token_template: "departmental_access"
        expire_days: 180  # 異なる有効期限
        department: "engineering"
        mint_id: "access_dev2_20250920_mint"
        issued_at: "2025-09-20T10:30:00Z"
        expires_at: "2026-03-19T10:30:00Z"

    # シナリオ3: ユーザーへの複数トークン付与（種類別）
    manager_multiple_tokens:
      - user_email: "manager@example.com"
        token_template: "identity_token"
        expire_days: 365
        mint_id: "identity_manager_20250925_mint"
        issued_at: "2025-09-25T14:00:00Z"
        expires_at: "2026-09-25T14:00:00Z"

      - user_email: "manager@example.com"
        token_template: "access_token"
        expire_days: 90  # アクセストークンは短期間
        mint_id: "access_manager_20250925_mint"
        issued_at: "2025-09-25T14:05:00Z"
        expires_at: "2025-12-24T14:05:00Z"

  # トークン管理統計
  token_management_monitoring:
    # アクティブMint数の監視
    active_mint_count_limits:
      access: 10000      # Access Token最大10000個
      identity: 1000     # Identity Token最大1000個
      temporary: 500     # Temporary Token最大500個

    # 有効期限監視
    expiration_monitoring:
      warning_days_before_expiry: 7  # 7日前にアラート
      cleanup_expired_tokens: true   # 期限切れトークン自動削除
      archive_expired_metadata: true # 期限切れメタデータのアーカイブ

    # ユーザー別トークン制限
    per_user_limits:
      max_concurrent_tokens: 10      # 1ユーザー最大10個のトークン
      max_same_permission_tokens: 1  # 同一権限は1個まで
      renewal_cooldown_hours: 1      # 更新間隔は1時間以上

  # 一括操作設定
  batch_operations:
    max_batch_mint_creation: 50     # 一度に作成できるMint数
    batch_processing_delay: 2       # バッチ処理間隔（秒）
    concurrent_mint_operations: 5   # 並行Mint操作数
```

## 8. 変更履歴

| バージョン | 日付 | 変更内容 | 担当者 |
|-----------|------|----------|--------|
| 1.0 | 2025-09-16 | 初版作成 | Claude Code |
| 2.0 | 2025-09-16 | 全パラメータ網羅版に更新、利用有無・設定値追加 | Claude Code |
| 3.0 | 2025-09-16 | ユーザ個別トークン作成モデルに変更、個別有効期限管理対応 | Claude Code |

## 9. 参考資料

- [Solana Token2022 Program Documentation](https://spl.solana.com/token-2022)
- [Solana Program Library Extensions](https://github.com/solana-labs/solana-program-library/tree/master/token/program-2022)
- [Token2022 Extension Guide](https://solana-labs.github.io/solana-program-library/token-2022/extensions)
- [TegataFacta SRS Document](./SRS_draft_Ja.md)