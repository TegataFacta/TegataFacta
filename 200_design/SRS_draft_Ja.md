# Software Requirements Specification (SRS)
# TegataFacta - Token-Gated Authentication System

## 1. Introduction

### 1.1 Purpose
この文書は、TegataFactaトークンゲート認証システムのソフトウェア要求仕様書（SRS）である。本文書は、開発者、テスター、プロジェクトマネージャー、および利害関係者に向けて、システムの機能要件と非機能要件を明確に定義する。

### 1.2 Document Conventions
- 要求事項は「shall」で記述する
- 各要求事項には一意の識別子を付与する（REQ-XXX-NNN形式）
- 優先度は High/Medium/Low で表記する

### 1.3 Intended Audience and Reading Suggestions
**主要読者:**
- ソフトウェア開発者（セクション4-5を重点的に参照）
- システムアーキテクト（セクション2-3を重点的に参照）
- QA/テスター（セクション5を重点的に参照）
- プロジェクトマネージャー（全セクション参照）

### 1.4 Product Scope
TegataFactaは、企業リソースとコミュニティへのアクセス認証のためのトークンベース認証システムである。プライベートSolanaブロックチェーン上でトークン管理を行い、以下の運用形態をサポートする：

1. **独立運用：** 単体でトークンゲート認証システムとして機能
2. **統合運用：** 既存のOAuth/OIDC認証基盤（Okta, Auth0等）と連携した追加認証レイヤー

**名前の由来:** 国境を越えるために使われた日本古来の証明書「手形」から。本システムも認証用の証明書としてトークンを使用する。

### 1.5 References
- IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements Specifications
- Solana Documentation: https://docs.solana.com/
- Token-2022 Program Documentation
- OAuth 2.0 RFC 6749
- OpenID Connect Core 1.0
- GDPR (General Data Protection Regulation) EU 2016/679
- NIST Cybersecurity Framework

### 1.6 Risk Analysis
**技術リスク:**
- **ブロックチェーン技術の複雑性:** 高度な専門知識要求によるリスク
- **暗号化キー管理:** 秘密鍵の安全な保管・管理の複雑性
- **スケーラビリティ制約:** プライベートネットワークでの性能限界

**セキュリティリスク:**
- **認証トークンの盗用:** 不正アクセスによるトークン悪用リスク
- **プライベートネットワーク侵害:** 内部ネットワークへの攻撃リスク
- **プラグイン脆弱性:** 外部IAMプラグインの脆弱性によるリスク

**運用リスク:**
- **システム停止影響:** 認証基盤停止による業務継続リスク
- **データ損失:** ブロックチェーンデータの不可逆性による復旧困難
- **法規制対応:** GDPR等プライバシー規制への適合リスク

**緩和策:**
- 段階的開発・テスト実装によるリスク軽減
- 多重バックアップとフェイルオーバー機構の実装
- 定期的なセキュリティ監査と侵入テストの実施
- 法的要件に対する専門家コンサルテーション

## 2. Overall Description

### 2.1 Product Perspective
TegataFactaは柔軟な運用形態をサポートする独立したトークンベース認証システムである：

**独立運用時：** 完全に自律したトークンゲート認証システムとして機能し、直接的なリソースアクセス制御を提供する。

**統合運用時：** 企業の既存IAM（Identity and Access Management）システムに対する追加認証レイヤーとして機能し、既存認証基盤と連携してブロックチェーンベースのトークン認証を提供する。

### 2.2 Product Functions
**コア機能（全運用形態共通）:**
- トークンベース認証・認可
- プライベートSolanaチェーン管理
- トークン発行・管理・失効
- Webベース管理インターフェース
- RESTful API提供

**独立運用時の機能:**
- 直接的なリソースアクセス制御
- ユーザー管理機能
- 独立認証フロー

**統合運用時の機能:**
- 既存OAuth/OIDC プロバイダーとの統合
- プラグインアーキテクチャ（Keycloak, Auth0, Okta対応）
- ハイブリッド認証フロー

### 2.3 User Classes and Characteristics
**システム管理者（System Admin）:**
- 技術的専門知識: 高
- システム全体の設定・管理・メンテナンスを実行
- 全機能へのアクセス権限を保有

**運用管理者（Operation Admin）:**
- 技術的専門知識: 高～中
- 日常運用・トークン管理・ユーザー管理を実行
- 運用関連機能へのアクセス権限を保有

**セキュリティ管理者（Security Admin）:**
- 技術的専門知識: 高
- セキュリティ設定・ポリシー管理・脅威対応を実行
- セキュリティ関連機能へのアクセス権限を保有

**監査管理者（Audit Admin）:**
- 技術的専門知識: 中
- ログ・監査レポートの確認・分析を実行
- 監査関連機能へのアクセス権限を保有

**読み取り専用管理者（Readonly Admin）:**
- 技術的専門知識: 中～低
- システム状態・レポートの閲覧のみを実行
- 読み取り専用権限を保有

**エンドユーザー（日常利用）:**
- 技術的専門知識: 中～低
- 認証トークンを使用してリソースにアクセス

**開発者（統合時利用）:**
- 技術的専門知識: 高
- APIとプラグインを使用してシステム統合

### 2.4 Operating Environment
- **インフラ:** Docker containerized deployment
- **ブロックチェーン:** Private Solana network
- **設定管理:** ファイルベース (YAML/JSON)
- **ログ管理:** 構造化ログファイル (JSON)
- **対応OS:** Linux (Ubuntu 20.04+, CentOS 8+)
- **ブラウザ:** Chrome 90+, Firefox 88+, Safari 14+

### 2.5 Design and Implementation Constraints
- すべてのソフトウェアコンポーネントはオープンソースライセンス下で公開
- プライベートネットワーク運用（パブリックチェーン使用不可）
- 既存認証システムとの後方互換性維持
- GDPR/個人情報保護法準拠

### 2.6 User Documentation
- システム管理者向けインストール・設定ガイド
- エンドユーザー向け利用マニュアル
- 開発者向けAPI仕様書
- プラグイン開発ガイド

### 2.7 Assumptions and Dependencies
**前提条件:**
- Docker環境の利用可能性
- 基本的なブロックチェーン概念の理解
- 既存OAuth/OIDC認証基盤の存在（統合運用時）

**依存関係:**
- Solana CLI tools
- Token-2022 program
- 外部認証プロバイダー（統合運用時：Okta/Auth0等）

## 3. External Interface Requirements

### 3.1 User Interfaces
- **Web管理コンソール:** React-based SPA
- **エンドユーザー認証画面:** レスポンシブデザイン
- **ダッシュボード:** リアルタイム統計表示

### 3.2 Hardware Interfaces
- 標準的なx86_64サーバー環境
- 最小要件: 2GB RAM, 2 CPU cores, 50GB storage (データベース不要により軽量化)

### 3.3 Software Interfaces
- **Solana RPC API:** ブロックチェーン操作
- **OAuth 2.0/OIDC:** 外部認証プロバイダー統合
- **REST API:** 外部システム統合
- **File System:** 設定ファイル・ログファイルアクセス

### 3.4 Communications Interfaces
- **HTTPS (TLS 1.3+):** すべての外部通信、ポート443
- **WebSocket (WSS):** リアルタイムダッシュボード更新、認証状態通知
- **Solana RPC:** ブロックチェーン通信（JSON-RPC 2.0 over HTTPS）
- **gRPC:** 内部マイクロサービス間通信（高速・低遅延）
- **MQTT over TLS:** IoTデバイス向け軽量通信（オプション）
- **File I/O:** 設定・ログファイルの安全な読み書き
- **Inter-System API:** RESTful API（他社TegataFactaシステム連携用）

**通信ポート構成:**
- Port 443: HTTPS Web Interface
- Port 8080: Management API
- Port 8899: Solana RPC Node
- Port 9090: Internal gRPC Services

## 3. Implementation Phases

### 3.1 Phase01: コア部分リリース
**対象コンポーネント:**
- Auth RPC Node: トークン認証の中核機能
- Validator Node: ブロックチェーン検証とコンセンサス
- API Proxy: 外部APIとの統合インターフェース
- Management Interface: Web管理コンソールと管理機能
- Management RPC Node: 管理操作のRPCサービス

**リリース目標:**
- 基本的なトークン認証システムの完全動作
- 単体ノード構成での安定稼働
- 管理インターフェースによる基本運用
- Token2022による個別ユーザートークン管理

### 3.2 Phase02: プラグインリリース
**対象コンポーネント:**
- Plugin Service Layer: 独立したプラグインコンテナ
- Keycloak Plugin: Keycloak統合機能
- Auth0 Plugin: Auth0統合機能
- Okta Plugin: Okta統合機能
- Plugin Management API: プラグイン管理機能

**リリース目標:**
- 既存IAMシステムとの統合機能
- プラグインの独立デプロイ・更新機能
- OAuth/OIDC統合によるハイブリッド認証

### 3.3 Phase03: 外部システム連携機能リリース
**対象コンポーネント:**
- Route RPC Node: 他社TegataFactaとの連携ノード
- Route Validator Node: 外部システム連携の検証ノード
- Inter-System Routing: システム間ルーティング機能
- Trust Management: 信頼関係管理機能

**リリース目標:**
- 他社TegataFactaインスタンスとの相互連携
- 分散型認証ネットワークの構築
- クロスシステム認証の実現

### 3.4 Phase04: その他IAM連携機能構築
**対象コンポーネント:**
- Linux SSH Authentication System: SSH認証統合
- Active Directory Integration: AD連携システム
- AWS Cognito Integration: AWS Cognito統合
- その他エンタープライズIAM連携

**リリース目標:**
- エンタープライズ環境での包括的認証統合
- レガシーシステムとの連携機能
- クラウドサービス認証統合

## 4. System Features

### 4.1 Token Authentication
**優先度:** High
**説明:** ブロックチェーンベーストークンによる認証機能

**機能要件:**
- REQ-AUTH-001: システムはSolana Token-2022規格でトークン発行を行う
- REQ-AUTH-002: システムはトークン有効性をリアルタイムで検証する
- REQ-AUTH-003: システムはトークン失効機能を提供する

### 4.2 独立認証機能
**優先度:** High
**説明:** 独立運用時の自律認証機能

**機能要件:**
- REQ-STANDALONE-001: システムは独立したユーザー認証フローを提供する
- REQ-STANDALONE-002: システムは直接的なリソースアクセス制御を行う
- REQ-STANDALONE-003: システムはユーザー登録・管理機能を持つ

### 4.3 OAuth/OIDC Integration
**優先度:** High（統合運用時）
**説明:** 既存認証プロバイダーとの統合

**機能要件:**
- REQ-OAUTH-001: システムはOAuth 2.0フローをサポートする
- REQ-OAUTH-002: システムはOkta, Auth0, Keycloak統合を提供する
- REQ-OAUTH-003: システムはSAML 2.0もサポートする

### 4.4 API Proxy機能
**優先度:** High
**説明:** API通信の統合管理と認証処理の中継

**機能要件:**
- REQ-PROXY-001: システムは全てのAPI通信を一元的に受信する
- REQ-PROXY-002: システムは認証ジョブをAuth RPC Nodeに適切に転送する
- REQ-PROXY-003: システムは認証時のUIを動的に生成・送付する
- REQ-PROXY-004: システムはAPI応答の適切なフォーマット変換を行う
- REQ-PROXY-005: システムは許可IPアドレス/ネットワークからの接続のみを受け入れる
- REQ-PROXY-006: システムはIP/ネットワークアクセス制御リストの動的設定変更を支援する
- REQ-PROXY-007: システムは不許可IPからの接続試行をログ記録し、アラートを生成する

### 4.5 Management Interface機能
**優先度:** High
**説明:** システム管理用の統合Webインターフェイス

**機能要件:**
- REQ-MGMT-001: システムは管理者用のWebベースインターフェイスを提供する
- REQ-MGMT-002: システムはフロントエンド・バックエンド統合型アーキテクチャを持つ
- REQ-MGMT-003: システムはプラグイン機能の有効/無効設定を提供する
- REQ-MGMT-004: システムはリアルタイムシステム監視機能を持つ
- REQ-MGMT-005: システムはユーザー・トークン管理機能を提供する
- REQ-MGMT-006: システムは5段階の管理者権限レベル（システム管理者・運用管理者・セキュリティ管理者・監査管理者・読み取り専用管理者）を提供する
- REQ-MGMT-007: システムはユーザー認証とトークンゲート認証の両方式による管理者認証を提供する
- REQ-MGMT-008: システムは管理者操作の包括的な監査ログを記録する
- REQ-MGMT-009: システムは許可IPアドレス/ネットワークからの管理インターフェースアクセスのみを受け入れる
- REQ-MGMT-010: システムは管理インターフェース用のIP/ネットワークアクセス制御リストの設定変更機能を提供する
- REQ-MGMT-011: システムは不許可IPからの管理インターフェースアクセス試行をログ記録し、セキュリティアラートを生成する

**詳細仕様:** Web管理コンソールの具体的な機能仕様については別途「Web_Management_Console_Specification_Ja.md」を参照。

**管理者権限:** 管理インターフェイスの権限体系については別途「Management_Interface_Permission_Table_Ja.md」を参照。

### 4.6 Inter-System Routing機能
**優先度:** Medium
**説明:** 他社TegataFactaシステムとの連携ルーティング

**機能要件:**
- REQ-ROUTE-001: システムは他社TegataFactaインスタンスとの通信を管理する
- REQ-ROUTE-002: システムは信頼されたシステム間でのトークン検証を提供する
- REQ-ROUTE-003: システムはルーティングポリシーの動的設定を支援する

### 4.7 Data Storage Strategy機能
**優先度:** High
**説明:** オンチェーン・オフチェーンデータの適切な配置管理

**オンチェーン保存要件:**
- REQ-ONCHAIN-001: システムはToken2022メタデータ（ID、有効期限、権限スコープ、署名）をチェーンに保存する
- REQ-ONCHAIN-002: システムは重要認証イベント（発行・権限変更・無効化）の履歴をチェーンに記録する
- REQ-ONCHAIN-003: システムは他社システム連携用の信頼関係データをチェーンに保存する
- REQ-ONCHAIN-004: システムは監査証跡として改ざん耐性が必要なデータのみをチェーンに記録する

**オフチェーン保存要件:**
- REQ-OFFCHAIN-001: システムは高頻度変更データ（セッション、一時状態）をオフチェーンで管理する
- REQ-OFFCHAIN-002: システムは詳細ログ・統計データをファイルベースで保存する
- REQ-OFFCHAIN-003: システムは設定・管理データをYAML/JSON形式で保存する
- REQ-OFFCHAIN-004: システムはGDPR準拠のオフチェーンデータ保持ポリシーを実装する

**データ分類基準:**
- REQ-CLASSIFY-001: 改ざん耐性が必要なデータは必ずオンチェーンに保存する
- REQ-CLASSIFY-002: 高頻度変更データは効率性を重視してオフチェーンに保存する
- REQ-CLASSIFY-003: 大容量データはコスト効率を考慮してオフチェーンに保存する

### 4.8 Configuration Management機能
**優先度:** High
**説明:** ステートレスアーキテクチャによる設定・状態管理

**機能要件:**
- REQ-CONFIG-001: システムはYAML/JSON形式の設定ファイルを使用する
- REQ-CONFIG-002: システムは設定変更の動的読み込み機能を持つ
- REQ-CONFIG-003: システムは設定ファイルの暗号化保存をサポートする
- REQ-CONFIG-004: システムは構造化ログ（JSON形式）を出力する
- REQ-CONFIG-005: システムはGDPR準拠のログ保持ポリシーを実装する

### 4.9 Security & Encryption機能
**優先度:** High
**説明:** 包括的なセキュリティと暗号化

**機能要件:**
- REQ-SEC-001: システムはAES-256暗号化でデータを保護する
- REQ-SEC-002: システムはRSA-4096またはECC-P384鍵管理を行う
- REQ-SEC-003: システムは利用者選択HSMとの統合によるハードウェアベース鍵保護を提供する
- REQ-SEC-004: システムは多要素認証（MFA）をサポートする
- REQ-SEC-005: システムは侵入検知・防止機能を内蔵する

### 4.10 Monitoring & Logging機能
**優先度:** High
**説明:** システム監視と包括的ログ管理

**機能要件:**
- REQ-MON-001: システムはリアルタイムパフォーマンス監視を提供する
- REQ-MON-002: システムは異常検知アラート機能を持つ
- REQ-MON-003: システムは構造化ログ（JSON形式）を出力する
- REQ-MON-004: システムはログ集約・分析ダッシュボードを提供する
- REQ-MON-005: システムは法的要件に応じたログ保持を行う

### 4.11 Backup & Recovery機能
**優先度:** High
**説明:** データ保護と災害復旧

**機能要件:**
- REQ-BACKUP-001: システムは自動増分バックアップを実行する
- REQ-BACKUP-002: システムはブロックチェーン状態の定期スナップショットを作成する
- REQ-BACKUP-003: システムはポイントインタイム復旧機能を提供する
- REQ-BACKUP-004: システムは地理的に分散したバックアップ保存を行う
- REQ-BACKUP-005: システムは復旧手順の自動テストを実施する

### 4.12 Plugin Service Layer機能
**優先度:** High
**説明:** 分離されたプラグインサービスの管理・統合

**機能要件:**
- REQ-PLUGIN-001: システムはプラグインコンテナの独立管理を行う
- REQ-PLUGIN-002: システムはプラグインの動的有効/無効切り替えを提供する
- REQ-PLUGIN-003: システムはプラグイン間の負荷分散を行う
- REQ-PLUGIN-004: システムはプラグインヘルスチェック機能を持つ
- REQ-PLUGIN-005: システムはプラグイン障害時の自動復旧を実行する
- REQ-PLUGIN-006: システムはAuth RPC NodeとのgRPC通信を管理する

### 4.13 Cluster Management機能
**優先度:** High
**説明:** 各ノードのクラスター構成管理

**機能要件:**
- REQ-CLUSTER-001: システムは各RPC Nodeの単体動作を保証する
- REQ-CLUSTER-002: システムはActive/Active クラスター構成をサポートする
- REQ-CLUSTER-003: システムはActive/Standby クラスター構成をサポートする
- REQ-CLUSTER-004: システムはクラスター内ノード間のヘルスチェックを実行する
- REQ-CLUSTER-005: システムは障害ノードの自動切り離し機能を持つ
- REQ-CLUSTER-006: システムはクラスター状態のリアルタイム監視を提供する
- REQ-CLUSTER-007: システムは負荷分散アルゴリズム（Round Robin, Weighted, Least Connections）を選択可能とする

### 4.14 Blockchain Management
**優先度:** High
**説明:** プライベートSolanaネットワーク管理

**機能要件:**
- REQ-CHAIN-001: システムはプライベートSolanaクラスター管理を行う
- REQ-CHAIN-002: システムはバリデーターノードのByzantine Fault Tolerance機能を提供する
- REQ-CHAIN-003: システムはValidatorノード間のコンセンサス機構を管理する
- REQ-CHAIN-004: システムは自動フェイルオーバー機能を持つ

## 5. Development Standards and Code Design

### 5.1 Programming Languages and Frameworks
**Core Services (Auth RPC Node, Validator Node, Management RPC Node):**
- **Language:** Rust
- **Framework:** Tokio (async runtime), Actix-web (HTTP server), Tonic (gRPC)
- **Reasoning:** Memory safety, performance, concurrency, blockchain ecosystem compatibility

**Plugin Service Layer:**
- **Language:** Rust or Go
- **Framework:** Tokio/Actix (Rust) or Gin (Go), gRPC
- **Reasoning:** Language flexibility for plugin developers, strong gRPC support

**Management Interface (Web Console):**
- **Frontend:** TypeScript + React
- **Backend API:** Rust (Actix-web) or Node.js + Express
- **Reasoning:** Modern web development standards, type safety

**Route RPC Node:**
- **Language:** Rust
- **Framework:** Tokio, Tonic (gRPC), custom networking stack
- **Reasoning:** Network performance, reliability for inter-system communication

### 5.2 Architecture Patterns
**Microservices Architecture:**
- Each component (Auth RPC, Management RPC, Plugins) as independent services
- Container-based deployment with Docker
- Service mesh communication (Istio/Linkerd for production)

**Event-Driven Architecture:**
- Event sourcing for audit trails
- Message queues for asynchronous processing (Redis/RabbitMQ)
- CQRS pattern for read/write separation

**Clean Architecture:**
- Domain-driven design (DDD) principles
- Hexagonal architecture for testability
- Dependency injection for loose coupling

### 5.3 Code Quality Standards
**Code Style and Formatting:**
- Rust: rustfmt with default configuration
- TypeScript: Prettier + ESLint with Airbnb style guide
- Go: gofmt + golangci-lint

**Testing Requirements:**
- Unit test coverage: minimum 90%
- Integration tests for all API endpoints
- End-to-end tests for critical authentication flows
- Property-based testing for cryptographic functions

**Documentation Standards:**
- API documentation: OpenAPI 3.0 specification
- Code documentation: inline comments for public APIs
- Architecture documentation: C4 model diagrams
- Deployment documentation: Docker Compose and Kubernetes manifests

### 5.4 Security Development Guidelines
**Secure Coding Practices:**
- Input validation and sanitization for all external inputs
- Parameterized queries to prevent injection attacks
- Proper error handling without information leakage
- Secrets management through environment variables and vaults

**Cryptographic Standards:**
- Use established libraries: ring (Rust), sodium (multi-language)
- Key generation: cryptographically secure random number generators
- Hash functions: SHA-256 minimum, Argon2 for password hashing
- Encryption: AES-256-GCM for symmetric, RSA-4096/ECC-P384 for asymmetric

**Security Testing:**
- Static code analysis: Clippy (Rust), SonarQube
- Dependency vulnerability scanning: cargo audit, npm audit
- Container security scanning: Trivy, Snyk
- Penetration testing for authentication flows

### 5.5 Development Workflow
**Version Control:**
- Git with GitHub as central repository
- Individual developer branches for feature development
- Main branch protection with merge requirements
- Conventional commits for standardized commit messages

**Branch Strategy:**
- `main`: Production-ready code, protected branch
- `develop`: Integration branch for ongoing development
- `feature/<developer-name>/<feature-name>`: Individual developer feature branches
- `hotfix/<issue-id>`: Emergency fixes for production issues

**Merge Process:**
- All work performed in individual developer branches
- Pull requests required for merging to develop/main branches
- Code review mandatory for all changes
- Automated CI/CD checks must pass before merge
- Squash and merge for clean commit history

**Continuous Integration/Continuous Deployment:**
- Automated testing on all pull requests
- Automated security scanning and code quality checks
- Blue-green deployment for zero-downtime updates
- Automated rollback on deployment failures

**Monitoring and Observability:**
- Structured logging in JSON format
- Distributed tracing with OpenTelemetry
- Metrics collection with Prometheus
- Error tracking with Sentry or similar

### 5.6 API Design Standards
**RESTful API Guidelines:**
- HTTP methods: GET (read), POST (create), PUT (update), DELETE (remove)
- Status codes: proper use of 2xx, 4xx, 5xx responses
- Content negotiation: JSON as default, support for msgpack
- Versioning: URL path versioning (/api/v1/)

**gRPC Service Design:**
- Protocol Buffers v3 for service definitions
- Streaming for real-time data (authentication events, logs)
- Error handling with proper gRPC status codes
- Service discovery and load balancing

**Authentication API Specifications:**
- Token-based authentication with JWT
- Rate limiting: 1000 requests/minute per client
- Request/response logging for audit
- Circuit breaker pattern for external dependencies

## 6. Other Nonfunctional Requirements

### 6.1 Performance Requirements
- REQ-PERF-001: 認証レスポンス時間は600ms以下とする（Plugin分離による通信オーバーヘッド考慮）
- REQ-PERF-002: 単体ノードは1,000並行ユーザーをサポートする
- REQ-PERF-003: Active/Activeクラスター構成時は線形スケーラビリティを提供する
- REQ-PERF-004: ブロックチェーン確認時間は5秒以内とする
- REQ-PERF-005: API応答時間は95%ile で200ms以下とする
- REQ-PERF-006: クラスター構成時のスループットは単体ノード性能×ノード数の80%以上とする
- REQ-PERF-007: 設定ファイル読み込み時間は50ms以下とする
- REQ-PERF-008: クラスター内ノード間通信遅延は10ms以下とする

### 6.2 Security Requirements
- REQ-SEC-006: すべての通信はTLS 1.3以上で暗号化する
- REQ-SEC-007: トークン秘密鍵はHSM等で保護する
- REQ-SEC-008: システムは侵入検知機能を持つ
- REQ-SEC-009: 監査ログを改ざん不能形式で保存する
- REQ-SEC-010: パスワードポリシーは最小12文字、複雑性要件を満たす
- REQ-SEC-011: セッション管理はJWT with refresh tokenを使用する

### 6.3 Safety Requirements
- REQ-SAFE-001: システム障害時の自動復旧機能を持つ
- REQ-SAFE-002: データバックアップを自動実行する
- REQ-SAFE-003: 緊急停止機能を提供し、30秒以内にシステム停止する
- REQ-SAFE-004: データ損失防止機能により重要データの消失を防ぐ

### 6.4 Software Quality Attributes
**可用性:** 99.9% uptime（年間8.77時間未満のダウンタイム）
**スケーラビリティ:** 水平スケーリング対応（自動負荷分散）
**メンテナンス性:** モジュラー設計、マイクロサービスアーキテクチャ
**互換性:** 既存システムとの統合、後方互換性保証

### 6.5 Availability Requirements
- REQ-AVAIL-001: 単体ノード構成では99.9%以上の稼働率を維持する
- REQ-AVAIL-002: クラスター構成では99.99%以上の稼働率を維持する
- REQ-AVAIL-003: Active/Standby構成時のフェイルオーバー時間は30秒以内とする
- REQ-AVAIL-004: Active/Active構成時の単一ノード障害は無停止で継続動作する
- REQ-AVAIL-005: 計画メンテナンスはローリングアップデートにより無停止で実行する
- REQ-AVAIL-006: 障害時の平均復旧時間（MTTR）は15分以内とする
- REQ-AVAIL-007: 災害復旧時のRTO（目標復旧時間）は2時間以内とする
- REQ-AVAIL-008: データ復旧のRPO（目標復旧時点）は5分以内とする

### 6.6 Maintainability Requirements
- REQ-MAINT-001: システムはマイクロサービスアーキテクチャで構成する
- REQ-MAINT-002: 各コンポーネント（プラグイン含む）は独立してデプロイ可能とする
- REQ-MAINT-003: プラグインの個別更新は10分以内で完了する
- REQ-MAINT-004: システム全体の更新は30分以内で完了する
- REQ-MAINT-005: 自動テストカバレッジは90%以上とする（プラグイン含む）
- REQ-MAINT-006: API仕様書は自動生成され、常に最新状態を維持する

### 6.7 Portability Requirements
- REQ-PORT-001: システムはDocker containerized deploymentを使用する
- REQ-PORT-002: 主要クラウドプラットフォーム（AWS, Azure, GCP）で動作する
- REQ-PORT-003: オンプレミス環境での展開をサポートする
- REQ-PORT-004: 異なるLinuxディストリビューション（Ubuntu, CentOS, RHEL）で動作する
- REQ-PORT-005: 設定ファイルは複数形式（YAML, JSON, TOML）をサポートする

## 6. Other Requirements

### 6.1 Legal Requirements
- REQ-LEGAL-001: GDPR（EU一般データ保護規則）完全準拠
- REQ-LEGAL-002: 個人情報保護法（日本）への準拠
- REQ-LEGAL-003: SOX法（米国企業統制法）対応（該当組織向け）
- REQ-LEGAL-004: オープンソースライセンス（MIT License）での全コード公開
- REQ-LEGAL-005: 暗号化規制（輸出管理規則）への準拠

### 6.2 Business Model
- コアシステムはOSS（オープンソースソフトウェア）として提供
- 収益源：プラグイン開発、導入支援サービス、拡張機能、技術サポート
- フリーミアムモデル：基本機能は無料、エンタープライズ機能は有償

### 6.3 Funding Plan
- NLnet Foundation – NGI Zero Commons Fund申請予定
- 欧州連合Horizon Europeプログラムへの参画検討
- オープンソース開発支援財団からの助成金申請

### 6.4 Change Management
- REQ-CHANGE-001: 仕様変更はバージョン管理システムで管理する
- REQ-CHANGE-002: 重要な変更は利害関係者の承認を必要とする
- REQ-CHANGE-003: 変更影響分析を実施し、文書化する
- REQ-CHANGE-004: 後方互換性を最大限維持する

## Appendix A: Data Classification Guidelines

### データ分類・保存判断基準

以下の判断ロジックに従い、データの保存先を決定する：

| 判断条件 | 判定結果 | 決定ロジック |
|----------|----------|-------------|
| **改ざん耐性が必要** + **法的証拠性が必要** | 🟦 **オンチェーン** | 監査証跡・認証履歴・権限変更等において不変性が法的・技術的に必須の場合はオンチェーンを選択。ブロックチェーンの改ざん不能性により証拠能力を確保。 |
| **永続保存が必要** + **小容量データ（1MB以下）** | 🟦 **オンチェーン** | トークンメタデータ・認証状態等の重要データで長期保存が必要かつ容量が小さい場合はオンチェーンを選択。チェーン負荷を考慮し小容量に限定。 |
| **高頻度の変更** + **大容量データ（1MB超）** | 🟨 **オフチェーン** | セッション管理・一般ログ・統計データ等で頻繁な更新が発生し容量も大きい場合はオフチェーンを選択。コスト効率とパフォーマンスを重視。 |
| **複雑な検索・集計が必要** | 🟨 **オフチェーン** | 運用データ・監視データ・ダッシュボード情報等でSQL的な複雑クエリや分析処理が必要な場合はオフチェーンを選択。ブロックチェーンの検索制約を回避。 |
| **高速アクセスが必要（1秒未満）** | 🟨 **オフチェーン** | 設定データ・キャッシュ・一時的な認証状態等でリアルタイム応答が必要な場合はオフチェーンを選択。ブロックチェーン確認時間（5秒程度）を回避。 |
| **一時的データ** + **バックアップ不要** | 🟨 **オフチェーン** | デバッグログ・パフォーマンス統計・アラート等で一時的保存で十分かつ消失リスクが許容される場合はオフチェーンを選択。コスト最適化を図る。 |

### 具体的データ分類

#### **オンチェーン保存データ**
- **Token2022メタデータ:** ID、有効期限、権限スコープ、発行者署名、無効化状態
- **重要認証イベント:** トークン発行・権限変更・無効化の履歴
- **システム間信頼関係:** 他社システム連携用認証情報
- **監査証跡:** 法的要件・コンプライアンス対応記録

#### **オフチェーン保存データ**
- **セッション管理:** JWT、refresh token、一時認証状態
- **詳細ログ:** アクセスログ、パフォーマンス統計、デバッグ情報
- **設定・管理:** システム設定、プラグイン設定、ユーザー設定
- **運用データ:** 監視データ、アラート、ダッシュボード情報

### Token2022活用方針
- **メタデータ拡張:** カスタム属性による権限詳細定義
- **有効期限管理:** 自動失効によるセキュリティ強化
- **権限制御:** 細かなアクセス制御とスコープ管理
- **凍結・解凍:** 緊急時のトークン無効化機能

**詳細仕様:** Token2022の具体的なパラメータ仕様については別途「Token2022_Parameter_Specification.md」を参照。

## Appendix B: Glossary
- **Token-2022:** Solanaの次世代トークン標準、豊富なメタデータと機能拡張をサポート
- **HSM:** Hardware Security Module - ハードウェアベースの暗号化キー管理装置
- **OIDC:** OpenID Connect - OAuth 2.0ベースの認証プロトコル
- **TLS:** Transport Layer Security - ネットワーク通信の暗号化プロトコル
- **GDPR:** General Data Protection Regulation - EU一般データ保護規則
- **RTO:** Recovery Time Objective - 目標復旧時間
- **RPO:** Recovery Point Objective - 目標復旧時点
- **MTTR:** Mean Time To Recovery - 平均復旧時間
- **JWT:** JSON Web Token - 認証情報を格納するトークン形式
- **gRPC:** Google Remote Procedure Call - 高性能RPC通信プロトコル
- **IAM:** Identity and Access Management - ID・アクセス管理システム
- **MFA:** Multi-Factor Authentication - 多要素認証
- **API:** Application Programming Interface - アプリケーション間の通信仕様

## Appendix B: Architecture Overview

### システム全体構成 (Plugin分離アーキテクチャ)

**アーキテクチャ図:** `400_assets/diagrams/ArchitectureDiagram.drawio` のシート1を参照

TegataFacta認証システムは以下の階層構造で構成：
- **ユーザー層**: Token保持ユーザー、WebインターフェースとのInteraction
- **ユーザー管理環境**: 顧客のローカル・クラウド専用空間でのコンテナ化された展開
- **アプリケーション層**: API Proxy、管理インターフェース
- **Solanaブロックチェーン層**: RPC Nodes（Auth/Manage/Route）、Validator Nodes
- **プラグインサービス層**: 独立したIAM統合プラグイン（Keycloak、Auth0、Okta）
- **外部IAMサービス**: OAuth/OIDCプロバイダーとの統合（Integration Mode時）

### コンポーネント詳細

#### **User-Managed Environment (Private A)**
- **概要:** 各導入組織が準備・管理する専用環境（オンプレミス・クラウドVPC等）での運用
- **特徴:** 利用者完全管理によるプライベートネットワーク環境での展開
- **セキュリティ:** 外部ネットワークから隔離され、利用者が統制する安全な運用環境
- **データ主権:** 利用者が完全にデータ管理権を保持、GDPR等規制要件に対応

#### **アプリケーションレイヤー**
- **API Proxy:**
  - 各種API通信の受信処理
  - 認証関連ジョブのキック（実際の認証処理はAuth RPC Nodeで実行）
  - 認証時のUI送付機能
- **Management Interface:**
  - 管理者専用Webインターフェイス
  - Frontend/Backend統合型アーキテクチャ
  - システム設定・監視・ユーザー管理機能

#### **専用ノード構成とクラスター対応**

**Auth RPC Node:**
- 認証処理専用のRPCエンドポイント
- Plugin Service Layerとの gRPC 通信管理
- **単体動作:** スタンドアロン構成での完全動作
- **クラスター対応:** Active/Active および Active/Standby 構成サポート
- **負荷分散:** 複数ノード間での認証要求分散

**Manage RPC Node:**
- システム管理・設定用RPCエンドポイント
- **単体動作:** 独立した管理操作実行
- **クラスター対応:** Active/Standby 構成（管理操作の一意性確保）

**Route RPC Node:**
- 他社TegataFactaシステム連携時のルーティング処理
- **単体動作:** 独立したルーティング処理
- **クラスター対応:** Active/Active 構成（高スループット対応）

**Auth Validator Node:**
- 認証トランザクション検証用バリデーター
- **単体動作:** 単一ノードでの完全検証機能
- **クラスター対応:** 複数バリデーターによるコンセンサス形成
- **冗長性:** Byzantine Fault Tolerance 対応

**Route Validator Node:**
- ルーティング処理検証用バリデーター
- **単体動作:** 独立した検証処理
- **クラスター対応:** Active/Active 構成での分散検証

#### **プラグイン分離アーキテクチャ**
- **独立コンテナ設計:** 各プラグインは独立したDockerコンテナで動作
- **gRPC通信:** Auth RPC NodeとPlugin Service Layer間でgRPC通信
- **動的管理:** プラグインの個別起動・停止・更新が可能
- **負荷分散:** プラグインごとの独立スケーリングとリソース最適化
- **障害隔離:** 一つのプラグイン障害が他に影響しない設計

### 運用形態別アーキテクチャ

#### **独立運用 (Standalone Mode)**
```
User ←→ Token ←→ TegataFacta (User-Managed Environment)
                      ↓
              Direct Resource Access
```

#### **統合運用 (Integration Mode)**
```
User ←→ External IAM ←→ TegataFacta (User-Managed Environment) ←→ Token
                             ↓
                    Enhanced Resource Access
```

## Appendix C: To Be Determined List

### 技術的未決定事項
- **TBD-001:** フロントエンドフレームワーク選択（React vs Vue.js vs Angular）
- **TBD-002:** HSM統合インターフェース標準化（PKCS#11 vs Microsoft CNG API vs ベンダー固有API）
- **TBD-003:** ログ集約システム選定（ELK Stack vs Fluentd + Grafana）
- **TBD-004:** 監視システム選定（Prometheus + Grafana vs DataDog）
- **TBD-005:** コンテナオーケストレーション（Kubernetes vs Docker Swarm）
- **TBD-006:** 開発・テスト用HSM実装（SoftHSM vs HashiCorp Vault）

### ビジネス的未決定事項
- **TBD-007:** エンタープライズ版の具体的価格設定
- **TBD-008:** サポートサービスレベル（SLA）の詳細
- **TBD-009:** 地域別展開戦略（アジア太平洋地域優先度）

### 法的・規制未決定事項
- **TBD-010:** 国別データローカライゼーション要件対応
- **TBD-011:** 金融機関向け規制（PCI DSS等）対応範囲

## Appendix D: Issues List

### 高優先度課題
- **ISSUE-001:** Solanaネットワーク分裂時のデータ整合性確保方法
- **ISSUE-002:** 大規模トークン発行時のガス料金最適化
- **ISSUE-003:** 既存レガシーシステムとの統合における認証フロー複雑性
- **ISSUE-004:** 利用者のHSM選定要件の標準化と互換性保証

## Appendix E: HSM選定ガイドライン

### 利用者向けHSM選定要件

#### **必須要件**
- **REQ-HSM-001:** FIPS 140-2 Level 3以上の認証取得
- **REQ-HSM-002:** Common Criteria EAL4+認証（政府・金融機関向け）
- **REQ-HSM-003:** PKCS#11インターフェース対応
- **REQ-HSM-004:** RSA-4096およびECC-P384鍵生成・管理機能
- **REQ-HSM-005:** 改ざん検知・自動鍵消去機能
- **REQ-HSM-006:** 24/7運用サポート体制

#### **推奨要件**
- **REQ-HSM-007:** 高可用性構成対応（クラスタリング機能）
- **REQ-HSM-008:** 負荷分散機能
- **REQ-HSM-009:** 遠隔管理・監視機能
- **REQ-HSM-010:** API接続レート制限機能

#### **環境別選択指針**

**エンタープライズ・オンプレミス環境**
- **推奨:** Thales SafeNet Network HSM, Utimaco SecurityServer
- **特徴:** 物理的セキュリティ最大化、完全利用者管理
- **コスト:** 高（初期導入費用、運用コスト）

**クラウド環境**
- **推奨:** AWS CloudHSM, Azure Dedicated HSM, Google Cloud HSM
- **特徴:** マネージドサービス、スケーラビリティ
- **コスト:** 従量課金、運用負荷軽減

**開発・テスト環境**
- **推奨:** SoftHSM（オープンソース）, HashiCorp Vault
- **特徴:** 低コスト、迅速セットアップ
- **制約:** 本番環境使用不可

#### **性能要件指針**
- **RSA-2048署名:** 1,000 ops/sec以上
- **ECC-P256署名:** 2,000 ops/sec以上
- **鍵生成:** 100鍵/分以上
- **同時セッション:** 100セッション以上

#### **統合アーキテクチャ**
```yaml
hsm_config:
  # HSMタイプ選択
  type: "pkcs11" # pkcs11, aws-cloudhsm, azure-keyvault, vault

  # PKCS#11設定例
  pkcs11:
    library_path: "/usr/lib/libCryptoki2.so"
    slot_id: 0
    pin: "${HSM_PIN}"

  # AWS CloudHSM設定例
  aws_cloudhsm:
    cluster_id: "cluster-xxxxx"
    crypto_user: "crypto_user"

  # 性能設定
  connection_pool_size: 10
  timeout_seconds: 30
```

### 中優先度課題
- **ISSUE-004:** マルチテナント環境でのデータ分離戦略
- **ISSUE-005:** プラグイン開発者向けSDKの仕様策定
- **ISSUE-006:** 災害復旧時のブロックチェーン状態復元手順

### 低優先度課題
- **ISSUE-007:** IoTデバイス向け軽量認証プロトコルの実装範囲
- **ISSUE-008:** 国際化（i18n）対応言語の優先順位
- **ISSUE-009:** アクセシビリティ標準（WCAG 2.1）適合レベル

### 解決済み課題
- **ISSUE-010:** [解決済み] 初期アーキテクチャ設計とコンポーネント分離
- **ISSUE-011:** [解決済み] プライベートネットワーク運用のセキュリティ要件定義
