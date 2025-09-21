# Software Requirements Specification (SRS)
# TegataFacta - Token-Gated Authentication System

## 1. Introduction

### 1.1 Purpose
This document serves as the Software Requirements Specification (SRS) for the TegataFacta token-gated authentication system. This document clearly defines the functional and non-functional requirements of the system for developers, testers, project managers, and stakeholders.

### 1.2 Document Conventions
- Requirements are described using "shall"
- Each requirement is assigned a unique identifier (REQ-XXX-NNN format)
- Priority is indicated as High/Medium/Low

### 1.3 Intended Audience and Reading Suggestions
**Primary Audience:**
- Software Developers (focus on Sections 4-5)
- System Architects (focus on Sections 2-3)
- QA/Testers (focus on Section 5)
- Project Managers (reference all sections)

### 1.4 Product Scope
TegataFacta is a token-based authentication system for enterprise resource and community access authentication. It manages tokens on a private Solana blockchain and supports the following operational modes:

1. **Standalone Operation:** Functions as a complete token-gated authentication system
2. **Integrated Operation:** Works as an additional authentication layer integrated with existing OAuth/OIDC authentication infrastructure (Okta, Auth0, etc.)

**Name Origin:** Derived from "Tegata," historical Japanese certificates used for border crossing. This system similarly uses tokens as authentication certificates.

### 1.5 References
- IEEE Std 830-1998, IEEE Recommended Practice for Software Requirements Specifications
- Solana Documentation: https://docs.solana.com/
- Token-2022 Program Documentation
- OAuth 2.0 RFC 6749
- OpenID Connect Core 1.0
- GDPR (General Data Protection Regulation) EU 2016/679
- NIST Cybersecurity Framework

### 1.6 Risk Analysis
**Technical Risks:**
- **Blockchain Technology Complexity:** Risk from high specialized knowledge requirements
- **Cryptographic Key Management:** Complexity of secure private key storage and management
- **Scalability Constraints:** Performance limitations on private networks

**Security Risks:**
- **Authentication Token Theft:** Risk of token abuse through unauthorized access
- **Private Network Compromise:** Attack risks on internal networks
- **Plugin Vulnerabilities:** Risk from vulnerabilities in external IAM plugins

**Operational Risks:**
- **System Downtime Impact:** Business continuity risk from authentication infrastructure outage
- **Data Loss:** Recovery difficulties due to blockchain data irreversibility
- **Regulatory Compliance:** Risk of non-compliance with privacy regulations like GDPR

**Mitigation Strategies:**
- Risk reduction through phased development and test implementation
- Implementation of multiple backups and failover mechanisms
- Regular security audits and penetration testing
- Professional consultation on legal requirements

## 2. Overall Description

### 2.1 Product Perspective
TegataFacta is an independent token-based authentication system that supports flexible operational modes:

**Standalone Operation:** Functions as a fully autonomous token-gated authentication system, providing direct resource access control.

**Integrated Operation:** Functions as an additional authentication layer for enterprise existing IAM (Identity and Access Management) systems, providing blockchain-based token authentication integrated with existing authentication infrastructure.

### 2.2 Product Functions
**Core Functions (Common to All Operational Modes):**
- Token-based authentication and authorization
- Private Solana chain management
- Token issuance, management, and revocation
- Web-based management interface
- RESTful API provision

**Standalone Operation Functions:**
- Direct resource access control
- User management functionality
- Independent authentication flow

**Integrated Operation Functions:**
- Integration with existing OAuth/OIDC providers
- Plugin architecture (Keycloak, Auth0, Okta support)
- Hybrid authentication flow

### 2.3 User Classes and Characteristics
**System Administrator:**
- Technical expertise: High
- Executes overall system configuration, management, and maintenance
- Holds access rights to all functions

**Operation Administrator:**
- Technical expertise: High to Medium
- Executes daily operations, token management, and user management
- Holds access rights to operation-related functions

**Security Administrator:**
- Technical expertise: High
- Executes security settings, policy management, and threat response
- Holds access rights to security-related functions

**Audit Administrator:**
- Technical expertise: Medium
- Executes log and audit report verification and analysis
- Holds access rights to audit-related functions

**Readonly Administrator:**
- Technical expertise: Medium to Low
- Only executes system status and report viewing
- Holds readonly access rights

**End Users (Daily Use):**
- Technical expertise: Medium to Low
- Access resources using authentication tokens

**Developers (Integration Use):**
- Technical expertise: High
- Perform system integration using APIs and plugins

### 2.4 Operating Environment
- **Infrastructure:** Docker containerized deployment
- **OS:** Linux-based containers (Ubuntu 22.04 LTS recommended)
- **Blockchain:** Private Solana network
- **Database:** File-based stateless architecture (no traditional RDBMS)
- **Load Balancer:** NGINX or cloud-native load balancers
- **Monitoring:** Prometheus + Grafana
- **Service Mesh:** Istio (for production clusters)

**Minimum Hardware Requirements:**
- CPU: 4 cores (8 cores recommended for production)
- Memory: 8GB RAM (16GB recommended for production)
- Storage: 100GB SSD (500GB recommended for production)
- Network: 1Gbps bandwidth

**Cluster Configuration:**
- Single node: Development and small-scale environments
- Active/Standby: Standard production environments
- Active/Active: High-availability production environments
- Byzantine Fault Tolerance: Critical enterprise environments

### 2.5 Design and Implementation Constraints
**Technical Constraints:**
- Must use Solana Token-2022 program for token management
- Stateless architecture requirement (no persistent database dependency)
- Container-based deployment using Docker
- gRPC communication for inter-service communication
- MIT License for open source distribution

**Regulatory Constraints:**
- GDPR compliance for European deployment
- Data sovereignty requirements in various jurisdictions
- Financial regulations for token-based systems
- Export control compliance for cryptographic components

**Performance Constraints:**
- Authentication response time must be under 600ms
- Support for 1,000 concurrent users per single node
- Blockchain confirmation time must be under 5 seconds
- API response time must be under 200ms (95th percentile)

**Security Constraints:**
- All communications must be encrypted with TLS 1.3 or higher
- Token private keys must be protected by HSM or equivalent
- Multi-factor authentication (MFA) support required
- Audit trail must be tamper-proof

**Communication Port Configuration:**
- Port 443: HTTPS Web Interface
- Port 8080: Management API
- Port 8899: Solana RPC Node
- Port 9090: Internal gRPC Services

## 3. Implementation Phases

### 3.1 Phase01: Core Component Release
**Target Components:**
- Auth RPC Node: Core token authentication functionality
- Validator Node: Blockchain validation and consensus
- API Proxy: External API integration interface
- Management Interface: Web management console and management functions
- Management RPC Node: Management operation RPC services

**Release Goals:**
- Complete operation of basic token authentication system
- Stable operation in single-node configuration
- Basic operations through management interface
- Individual user token management using Token2022

### 3.2 Phase02: Plugin Release
**Target Components:**
- Plugin Service Layer: Independent plugin containers
- Keycloak Plugin: Keycloak integration functionality
- Auth0 Plugin: Auth0 integration functionality
- Okta Plugin: Okta integration functionality
- Plugin Management API: Plugin management functionality

**Release Goals:**
- Integration functionality with existing IAM systems
- Independent deployment and update functionality for plugins
- Hybrid authentication through OAuth/OIDC integration

### 3.3 Phase03: External System Integration Feature Release
**Target Components:**
- Route RPC Node: Integration node with other TegataFacta instances
- Route Validator Node: Validation node for external system integration
- Inter-System Routing: Inter-system routing functionality
- Trust Management: Trust relationship management functionality

**Release Goals:**
- Mutual integration with other TegataFacta instances
- Construction of distributed authentication network
- Realization of cross-system authentication

### 3.4 Phase04: Additional IAM Integration Feature Construction
**Target Components:**
- Linux SSH Authentication System: SSH authentication integration
- Active Directory Integration: AD integration system
- AWS Cognito Integration: AWS Cognito integration
- Other enterprise IAM integrations

**Release Goals:**
- Comprehensive authentication integration in enterprise environments
- Integration functionality with legacy systems
- Cloud service authentication integration

## 4. System Features

### 4.1 Token Authentication
**Priority:** High
**Description:** Blockchain-based token authentication functionality

**Functional Requirements:**
- REQ-AUTH-001: The system shall issue Token2022-based authentication tokens to individual users
- REQ-AUTH-002: The system shall validate authentication tokens for resource access
- REQ-AUTH-003: The system shall manage token expiration and renewal
- REQ-AUTH-004: The system shall revoke tokens when necessary
- REQ-AUTH-005: The system shall support individual token expiration management per user
- REQ-AUTH-006: The system shall implement tamper-proof token validation using blockchain

### 4.2 Management Interface
**Priority:** High
**Description:** Web-based system management and monitoring

**Functional Requirements:**
- REQ-MGMT-001: The system shall provide a responsive web management console
- REQ-MGMT-002: The system shall support individual user token issuance and management
- REQ-MGMT-003: The system shall provide group-based token management functionality
- REQ-MGMT-004: The system shall support bulk token operations (issuance, revocation, extension)
- REQ-MGMT-005: The system shall provide comprehensive audit logging and reporting
- REQ-MGMT-006: The system shall provide five levels of administrator privileges (System Admin, Operation Admin, Security Admin, Audit Admin, Readonly Admin)
- REQ-MGMT-007: The system shall provide administrator authentication through both user authentication and token-gated authentication methods
- REQ-MGMT-008: The system shall record comprehensive audit logs of administrator operations
- REQ-MGMT-009: The system shall accept management interface access only from authorized IP addresses/networks
- REQ-MGMT-010: The system shall provide configuration functionality for IP/network access control lists for management interface
- REQ-MGMT-011: The system shall log and generate security alerts for management interface access attempts from unauthorized IPs

### 4.3 Plugin Service Layer
**Priority:** High
**Description:** Separated plugin architecture for IAM integration

**Functional Requirements:**
- REQ-PLUGIN-001: The system shall provide independent plugin containers for IAM integration
- REQ-PLUGIN-002: The system shall support Keycloak, Auth0, and Okta plugins
- REQ-PLUGIN-003: The system shall enable independent deployment and updates of plugins
- REQ-PLUGIN-004: The system shall provide gRPC-based communication between core system and plugins
- REQ-PLUGIN-005: The system shall manage plugin lifecycle (start, stop, update, health check)
- REQ-PLUGIN-006: The system shall provide plugin configuration management through APIs

### 4.4 API Proxy
**Priority:** High
**Description:** External system integration and API management

**Functional Requirements:**
- REQ-API-001: The system shall provide RESTful APIs for authentication operations
- REQ-API-002: The system shall support OAuth 2.0/OIDC integration
- REQ-API-003: The system shall provide rate limiting and throttling
- REQ-API-004: The system shall implement API request/response logging
- REQ-API-005: The system shall support API versioning
- REQ-API-006: The system shall provide OpenAPI 3.0 specification documentation
- REQ-API-007: The system shall accept connections only from authorized IP addresses/networks
- REQ-API-008: The system shall support dynamic configuration of IP/network access control lists
- REQ-API-009: The system shall log and generate alerts for connection attempts from unauthorized IPs

### 4.5 Cluster Management
**Priority:** Medium
**Description:** Multi-node cluster configuration and management

**Functional Requirements:**
- REQ-CLUSTER-001: The system shall support single-node standalone operation
- REQ-CLUSTER-002: The system shall support Active/Standby cluster configuration
- REQ-CLUSTER-003: The system shall support Active/Active cluster configuration
- REQ-CLUSTER-004: The system shall provide automatic failover functionality
- REQ-CLUSTER-005: The system shall implement Byzantine Fault Tolerance for validator nodes
- REQ-CLUSTER-006: The system shall provide cluster health monitoring and alerting

### 4.6 Blockchain Management
**Priority:** High
**Description:** Private Solana blockchain operation and management

**Functional Requirements:**
- REQ-CHAIN-001: The system shall operate a private Solana blockchain network
- REQ-CHAIN-002: The system shall provide Byzantine Fault Tolerance functionality for validator nodes
- REQ-CHAIN-003: The system shall manage consensus mechanisms between validator nodes
- REQ-CHAIN-004: The system shall provide automatic recovery functionality

### 4.7 Inter-System Routing
**Priority:** Medium
**Description:** Integration routing with other TegataFacta systems

**Functional Requirements:**
- REQ-ROUTE-001: The system shall manage communication with other TegataFacta instances
- REQ-ROUTE-002: The system shall provide token validation between trusted systems
- REQ-ROUTE-003: The system shall support dynamic routing policy configuration

### 4.8 Data Storage Strategy
**Priority:** High
**Description:** Appropriate placement management of on-chain and off-chain data

**On-Chain Storage Requirements:**
- REQ-ONCHAIN-001: The system shall store Token2022 metadata (ID, expiration, authentication scope, signature) on-chain
- REQ-ONCHAIN-002: The system shall record critical authentication events (issuance, permission changes, revocation) history on-chain
- REQ-ONCHAIN-003: The system shall store trust relationship data for inter-company system integration on-chain
- REQ-ONCHAIN-004: The system shall record only data requiring tamper resistance for audit trails on-chain

**Off-Chain Storage Requirements:**
- REQ-OFFCHAIN-001: The system shall manage high-frequency changing data (sessions, temporary state) off-chain
- REQ-OFFCHAIN-002: The system shall store detailed logs and statistical data in file-based format
- REQ-OFFCHAIN-003: The system shall store configuration and management data in YAML/JSON format
- REQ-OFFCHAIN-004: The system shall implement GDPR-compliant off-chain data retention policies

**Data Classification Criteria:**
- REQ-CLASSIFY-001: Data requiring tamper resistance must be stored on-chain
- REQ-CLASSIFY-002: High-frequency changing data should be stored off-chain prioritizing efficiency
- REQ-CLASSIFY-003: Large-capacity data should be stored off-chain considering cost efficiency

### 4.9 Configuration Management
**Priority:** High
**Description:** Configuration and state management through stateless architecture

**Functional Requirements:**
- REQ-CONFIG-001: The system shall use YAML/JSON format configuration files
- REQ-CONFIG-002: The system shall provide dynamic loading functionality for configuration changes
- REQ-CONFIG-003: The system shall support encrypted storage of configuration files
- REQ-CONFIG-004: The system shall output structured logs (JSON format)
- REQ-CONFIG-005: The system shall implement GDPR-compliant log retention policies

### 4.10 Security & Encryption
**Priority:** High
**Description:** Comprehensive security and encryption

**Functional Requirements:**
- REQ-SEC-001: The system shall protect data with AES-256 encryption
- REQ-SEC-002: The system shall perform RSA-4096 or ECC-P384 key management
- REQ-SEC-003: The system shall provide hardware-based key protection through user-selected HSM integration
- REQ-SEC-004: The system shall support multi-factor authentication (MFA)
- REQ-SEC-005: The system shall implement comprehensive intrusion detection functionality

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
- REQ-PERF-001: Authentication response time shall be under 600ms (considering plugin separation communication overhead)
- REQ-PERF-002: Single node shall support 1,000 concurrent users
- REQ-PERF-003: Active/Active cluster configuration shall provide linear scalability
- REQ-PERF-004: Blockchain confirmation time shall be under 5 seconds
- REQ-PERF-005: API response time shall be under 200ms at 95th percentile
- REQ-PERF-006: Cluster configuration throughput shall be 80% or more of single node performance × number of nodes
- REQ-PERF-007: Configuration file loading time shall be under 50ms
- REQ-PERF-008: Inter-node communication latency within cluster shall be under 10ms

### 6.2 Security Requirements
- REQ-SEC-006: All communications shall be encrypted with TLS 1.3 or higher
- REQ-SEC-007: Token private keys shall be protected by HSM or equivalent
- REQ-SEC-008: The system shall have intrusion detection functionality
- REQ-SEC-009: Audit logs shall be stored in tamper-proof format
- REQ-SEC-010: Password policy shall meet minimum 12 characters with complexity requirements
- REQ-SEC-011: Session management shall use JWT with refresh token

### 6.3 Safety Requirements
- REQ-SAFE-001: The system shall have automatic recovery functionality during system failures
- REQ-SAFE-002: Data backups shall be executed automatically
- REQ-SAFE-003: Emergency stop functionality shall be provided, stopping the system within 30 seconds
- REQ-SAFE-004: Data loss prevention functionality shall prevent critical data loss

### 6.4 Software Quality Attributes
**Availability:** 99.9% uptime (less than 8.77 hours downtime per year)
**Scalability:** Horizontal scaling support (automatic load balancing)
**Maintainability:** Modular design, microservices architecture
**Compatibility:** Integration with existing systems, backward compatibility guarantee

### 6.5 Availability Requirements
- REQ-AVAIL-001: Single node configuration shall maintain 99.9% or higher uptime
- REQ-AVAIL-002: Cluster configuration shall maintain 99.99% or higher uptime
- REQ-AVAIL-003: Failover time in Active/Standby configuration shall be within 30 seconds
- REQ-AVAIL-004: Single node failure in Active/Active configuration shall continue operation without downtime
- REQ-AVAIL-005: Planned maintenance shall be executed without downtime through rolling updates
- REQ-AVAIL-006: Mean time to recovery (MTTR) during failures shall be within 15 minutes
- REQ-AVAIL-007: Recovery time objective (RTO) during disaster recovery shall be within 2 hours
- REQ-AVAIL-008: Recovery point objective (RPO) for data recovery shall be within 5 minutes

### 6.6 Maintainability Requirements
- REQ-MAINT-001: The system shall be configured with microservices architecture
- REQ-MAINT-002: Each component (including plugins) shall be independently deployable
- REQ-MAINT-003: Individual plugin updates shall complete within 10 minutes
- REQ-MAINT-004: Overall system updates shall complete within 30 minutes
- REQ-MAINT-005: Automated test coverage shall be 90% or higher (including plugins)
- REQ-MAINT-006: API specifications shall be automatically generated and maintained in current state

### 6.7 Portability Requirements
- REQ-PORT-001: The system shall operate on multiple Linux distributions (Ubuntu, CentOS, RHEL)
- REQ-PORT-002: The system shall support deployment on major cloud platforms (AWS, Azure, GCP)
- REQ-PORT-003: The system shall support on-premises deployment
- REQ-PORT-004: Container images shall be platform-independent (multi-architecture support)
- REQ-PORT-005: The system shall support migration between different environments without data loss

## 7. Other Requirements

### 7.1 Internationalization Requirements
- REQ-I18N-001: The system shall support UTF-8 character encoding
- REQ-I18N-002: Management interface shall support multiple languages (English, Japanese)
- REQ-I18N-003: Error messages and logs shall be provided in English
- REQ-I18N-004: Date and time shall be displayed in ISO 8601 format with timezone support

### 7.2 Legal and Compliance Requirements
- REQ-LEGAL-001: The system shall comply with GDPR requirements for data protection
- REQ-LEGAL-002: The system shall provide data portability functionality
- REQ-LEGAL-003: The system shall support right to be forgotten (data deletion)
- REQ-LEGAL-004: The system shall maintain audit trails for compliance reporting
- REQ-LEGAL-005: The system shall be released under MIT License

### 7.3 Documentation Requirements
- REQ-DOC-001: User documentation shall be provided in English and Japanese
- REQ-DOC-002: API documentation shall be automatically generated from code
- REQ-DOC-003: Installation and deployment guides shall be provided
- REQ-DOC-004: Security guidelines and best practices shall be documented
- REQ-DOC-005: Troubleshooting guides shall be provided for common issues

## Appendix A: Glossary

**Token2022:** Enhanced token program on Solana blockchain with advanced features like transfer fees, interest rates, and metadata extensions

**HSM (Hardware Security Module):** Physical computing device that safeguards and manages digital keys and performs cryptographic operations

**Byzantine Fault Tolerance:** Property of systems that can continue operating correctly even when some components fail or act maliciously

**gRPC:** High-performance, open-source universal RPC framework developed by Google

**JWT (JSON Web Token):** Compact, URL-safe means of representing claims to be transferred between two parties

**CQRS (Command Query Responsibility Segregation):** Pattern that separates read and update operations for a data store

**Private Environment:** User-managed blockchain environments for specific organizations or communities

## Appendix B: Document References

- **Token2022 Parameter Specification:** Detailed parameter specifications for Token2022 implementation
- **Web Management Console Specification:** Comprehensive specifications for the web-based management interface
- **Management Interface Permission Table:** Five-level permission matrix for administrator access control
- **Architecture Diagrams:** System architecture and component interaction diagrams (see `400_assets/diagrams/ArchitectureDiagram.drawio` Sheet 1)
- **API Specifications:** OpenAPI 3.0 specifications for all RESTful endpoints

## Appendix C: System Architecture Overview

**Architecture Diagram:** Reference `400_assets/diagrams/ArchitectureDiagram.drawio` Sheet 1

The TegataFacta authentication system consists of the following layered architecture:
- **User Layer**: Token-holding users and web interface interactions
- **User-Managed Environment**: Containerized deployment in customer's local/cloud dedicated space
- **Application Layer**: API Proxy and Management Interface
- **Solana Blockchain Layer**: RPC Nodes (Auth/Management/Route) and Validator Nodes
- **Plugin Service Layer**: Independent IAM integration plugins (Keycloak, Auth0, Okta)
- **External IAM Services**: Integration with OAuth/OIDC providers (Integration Mode)

---

**Document Version:** 1.0
**Last Updated:** 2025-09-16
**Document Status:** Draft
**License:** MIT License