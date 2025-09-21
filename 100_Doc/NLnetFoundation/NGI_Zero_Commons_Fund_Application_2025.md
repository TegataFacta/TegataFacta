# NGI Zero Commons Fund 2025 Application
# TegataFacta - Token-Gated Authentication System

**Application Date:** September 16, 2025
**Deadline:** October 1, 2025 12:00 CEST
**Requested Amount:** €50,000

---

## Contact Information

**Name:** [Applicant Name]
**Email:** [Email Address]
**Phone:** [Phone Number]
**Organisation:** [Organisation Name]
**Country:** Japan

---

## Project Information

### Proposal Name
**TegataFacta: Open-Source Token-Gated Authentication Infrastructure for Digital Commons**

### Website/Wiki
- **Project Repository:** https://github.com/PJ-Akame/TegataFacta
- **Documentation:** (Will be established upon funding approval)

### Abstract

TegataFacta is an innovative open-source authentication infrastructure that leverages blockchain token-gating technology to provide secure, privacy-preserving access control for digital commons, collaborative platforms, and decentralized organizations. Named after the historical Japanese travel certificates "Tegata," the system provides modern digital credentials for secure resource access.

**Core Innovation:**
TegataFacta addresses the emerging need for **digital sovereignty in authentication infrastructure** for organizations managing digital commons, distributed governance, and privacy-sensitive operations. While cost-effective authentication solutions exist, there is a critical gap in systems that provide complete transparency, auditability, and community control without vendor dependency. By utilizing Solana's Token2022 program, we create a privacy-first, collectively-managed authentication system that eliminates vendor lock-in and enables true digital sovereignty.

**Key Features:**
- **Individual Token Management:** Each user receives unique, time-bound authentication tokens with granular expiration control
- **Plugin Architecture:** Seamless integration with existing OAuth/OIDC providers (Keycloak, Auth0, Okta)
- **Stateless Design:** Blockchain-based state management with file-based configuration for maximum portability
- **Privacy-First:** GDPR-compliant, user-managed environments, complete data sovereignty
- **Open Standards:** MIT-licensed, blockchain-agnostic design principles

**Expected Outcomes:**
1. **Digital Commons Sovereignty:** Enable privacy-conscious organizations and digital commons projects to implement transparent, auditable authentication without vendor dependency
2. **European Privacy Contribution:** Provide EU organizations with GDPR-native, locally-controllable authentication infrastructure as a practical implementation example
3. **Collaborative Authentication:** Demonstrate community-controlled authentication patterns for distributed organizations and collaborative platforms
4. **Open Implementation Example:** Contribute to discussions about token-gated authentication that bridges traditional IAM with blockchain technology

**European Dimension:**
This project directly supports the European Commission's Digital Strategy by providing GDPR-compliant, locally-controlled authentication infrastructure. While developed by a Japan-based individual contributor, the open-source nature ensures that all technology and knowledge benefits are freely available to European organizations. The project targets European deployment, enabling EU NGOs, research institutions, and collaborative projects to maintain digital sovereignty while participating in global digital commons.

### Previous Project/Organizational Involvement

**Individual Developer Background:**
As an independent IT consultant and developer based in Japan, I bring practical experience in enterprise infrastructure and blockchain implementation. While I do not represent any major organization or formal Japan-Europe collaboration framework, my motivation stems from a personal commitment to creating accessible, privacy-focused technology that can benefit organizations worldwide, particularly those prioritizing digital sovereignty.

**Development Approach:**
- **Open Source Commitment:** All development conducted under MIT license, ensuring free access for any organization
- **Community-Focused Development:** Seeking to contribute to the global commons of authentication technology
- **Practical Implementation:** Drawing from hands-on experience with enterprise systems and blockchain integration
- **Documentation Focus:** Comprehensive guides and educational resources to enable widespread adoption

**Motivation for European Focus:**
The choice to target European organizations reflects the alignment between the project's privacy-first design principles and Europe's leadership in digital rights and data protection. European organizations' emphasis on digital sovereignty and GDPR compliance makes them ideal early adopters for community-controlled authentication infrastructure.

---

## Requested Support

### Requested Amount
**€50,000** (Maximum first-time application amount)

### Budget Breakdown

| Category | Amount (EUR) | Description |
|----------|--------------|-------------|
| **Core Development** | €25,000 | Auth RPC Node, Management Interface, Token2022 integration |
| **Plugin Architecture** | €12,000 | Keycloak, Auth0, Okta plugin development |
| **Security Implementation** | €8,000 | IP access control, audit logging, basic security features |
| **Documentation & Testing** | €3,000 | User guides, API documentation, automated testing |
| **Infrastructure & Tools** | €2,000 | Development servers, testing environment, CI/CD setup |
| **Total** | **€50,000** | |

### Budget Usage Explanation

**Core Development (€25,000):**
- Development of blockchain-based authentication core using Rust
- Implementation of Token2022 individual token management system
- Creation of web-based management interface for system administration
- Integration with Solana blockchain infrastructure

**Plugin Architecture (€12,000):**
- Design and implementation of containerized plugin system
- Development of basic integration plugins (starting with one primary IAM system)
- Creation of plugin management and deployment system
- API framework for future plugin development

**Security Implementation (€8,000):**
- Implementation of IP/network access control systems
- Comprehensive audit logging and monitoring systems
- Basic cryptographic key management
- Security testing and vulnerability assessments
- (Note: HSM integration planned for future development phases)

**Documentation & Testing (€3,000):**
- Comprehensive user and administrator documentation
- API documentation using OpenAPI 3.0 standards
- Development of automated test suites (90%+ coverage)
- Creation of deployment guides and best practices

**Infrastructure & Tools (€2,000):**
- Cloud infrastructure for development and testing
- Continuous Integration/Continuous Deployment pipeline
- Development tools and licenses
- Testing blockchain network setup

### Other Funding Sources
Currently no other funding sources. This NLnet grant would be the primary funding to initiate the project development.

### Task Breakdown with Effort and Rates

| Phase | Task Description | Duration | Effort (Days) | Rate (EUR/day) | Amount (EUR) |
|-------|------------------|----------|---------------|----------------|--------------|
| **Phase 1** | Core Authentication System | 3 months | 45 | €556 | €25,000 |
| | - Auth RPC Node development | | 25 | | |
| | - Token2022 integration | | 15 | | |
| | - Management interface | | 5 | | |
| **Phase 2** | Plugin Architecture | 2 months | 22 | €545 | €12,000 |
| | - Plugin framework design | | 12 | | |
| | - Primary IAM integration (Keycloak) | | 10 | | |
| **Phase 3** | Security & Access Control | 1.5 months | 15 | €533 | €8,000 |
| | - Basic key management | | 6 | | |
| | - IP access control | | 5 | | |
| | - Audit logging | | 4 | | |
| **Phase 4** | Documentation & Testing | 1 month | 6 | €500 | €3,000 |
| | - User documentation | | 2 | | |
| | - API documentation | | 2 | | |
| | - Test suite development | | 2 | | |
| **Infrastructure** | Development Infrastructure | 6 months | 4 | €500 | €2,000 |
| **Total** | | **7.5 months** | **92 dev days** | **€543 avg** | **€50,000** |

### Current Market Challenges in Token-Gating Authentication

**Critical Limitations of Existing Solutions:**

**1. Consumer-Focused Token-Gating (Guild.xyz, Collab.Land, TokenProof):**
- **Enterprise Incompatibility:** Discord/Telegram bot integration inadequate for enterprise security requirements
- **Wallet-Dependent UX:** Mandatory wallet connections create friction in corporate environments
- **Limited Integration:** No OAuth/OIDC support for existing enterprise identity infrastructure
- **Verification-Only Model:** Can only verify existing tokens, cannot issue organization-specific authentication tokens

**2. Traditional Enterprise IAM Gaps:**
- **Vendor Lock-in:** Cloud-dependent systems compromise organizational autonomy
- **Transparency Deficit:** Proprietary systems provide no audit trail visibility
- **Regulatory Conflicts:** GDPR compliance added as afterthought rather than core design
- **Centralized Control:** Administrative hierarchies incompatible with distributed governance models

**3. Systemic Technical Challenges:**
- **Scalability Bottlenecks:** Existing blockchain auth systems struggle with enterprise-scale user bases
- **Integration Complexity:** Complex middleware required for legacy system integration
- **Security Vulnerabilities:** Wallet-based authentication exposed to phishing and private key management risks
- **Operational Overhead:** Continuous blockchain expertise required for maintenance and troubleshooting

**4. Compliance and Governance Issues:**
- **Data Sovereignty Conflicts:** Cross-border data transfers violate organizational control requirements
- **Immutability vs. Privacy Rights:** Blockchain permanence conflicts with GDPR "right to be forgotten"
- **Regulatory Uncertainty:** Token-based access controls face unclear legal frameworks in regulated industries

### Project Comparison with Existing Efforts

**TegataFacta's Distinctive Solutions:**

1. **Vs. Consumer Token-Gating Solutions:**
   - **Enterprise-Native Design:** OAuth/OIDC integration vs. social platform bots
   - **Individual Token Minting:** Per-user dedicated mints vs. shared token verification
   - **Corporate Governance:** Five-tier administrative hierarchy vs. community-only management
   - **Compliance-Ready:** Built-in audit trails and data sovereignty vs. consumer-focused features

2. **Vs. Traditional Enterprise IAM:**
   - **Complete Transparency:** Blockchain-based audit trails vs. proprietary logging systems
   - **Digital Sovereignty:** Organization-controlled infrastructure vs. vendor dependency
   - **Hybrid Integration:** Plugin architecture for gradual migration vs. all-or-nothing replacement
   - **Privacy by Design:** GDPR-native architecture vs. compliance as add-on feature

3. **Vs. Existing Blockchain Authentication:**
   - **Simplified State Management:** Blockchain-based state storage vs. complex database systems
   - **Enterprise UX:** Web-based administration vs. wallet-only interfaces
   - **Legacy Compatibility:** Seamless integration with existing systems vs. crypto-only environments
   - **Individual Token Control:** Unique mint per user enabling granular expiration management

**Innovation Points:**
- **Individual Token Expiration:** Unique per-user expiration management using blockchain interest calculation
- **Plugin Separation Architecture:** Independent containers for IAM integration without core system coupling
- **Blockchain-Based State Management:** Elimination of traditional database dependencies through blockchain storage
- **European Privacy-First Design:** GDPR compliance built into the core architecture

### State Management Architecture

**Blockchain-Based State Storage:**
TegataFacta eliminates traditional database dependencies by leveraging blockchain as the primary state storage mechanism:

- **Token State:** All authentication tokens and their metadata stored on-chain through Solana Token2022 program
- **User Management:** User identities and permissions managed through blockchain token ownership
- **Configuration State:** System configuration stored in versioned files, synchronized across nodes
- **Session Management:** Stateless authentication validation using blockchain token verification
- **Audit Trails:** Immutable logging through blockchain transaction history

**Web Interface Implementation:**
The management interface operates as a stateless application that queries blockchain state in real-time:
- **Real-time Queries:** Direct blockchain queries for current system state
- **Local Caching:** Temporary caching of frequently accessed data for performance
- **File Configuration:** Administrative settings stored in human-readable configuration files
- **No Persistent Storage:** Web interface maintains no local database or persistent storage

This architecture ensures complete portability, transparency, and eliminates single points of failure while maintaining enterprise-grade functionality.

### Technical Challenges

**Challenge 1: Individual Token Expiration Management**
- **Problem:** Solana Token2022 doesn't natively support per-token expiration
- **Solution:** Leverage Token2022 interest calculation mechanism to implement time-based token validity
- **Innovation:** Create unique mint per user to enable individual expiration control

**Challenge 2: Plugin Architecture Security**
- **Problem:** Maintaining security isolation between core system and third-party plugins
- **Solution:** Container-based plugin separation with gRPC communication and strict API boundaries
- **Innovation:** Dynamic plugin loading without compromising core system security

**Challenge 3: Enterprise Integration Without Complexity**
- **Problem:** Existing solutions require complete system replacement or complex middleware for enterprise integration
- **Solution:** Plugin separation architecture enabling gradual integration with existing OAuth/OIDC infrastructure
- **Innovation:** Transparent integration layer preserving existing workflows while adding blockchain authentication

**Challenge 4: GDPR-Compliant Blockchain Integration**
- **Problem:** Blockchain immutability vs. GDPR right to be forgotten conflicts prevent enterprise adoption
- **Solution:** Hybrid storage separating immutable audit trails from deletable personal data
- **Innovation:** First authentication system to achieve both blockchain integrity and complete GDPR compliance

**Challenge 5: Scalable Architecture for Mid-Size Organizations**
- **Problem:** Traditional blockchain authentication requires complex state management limiting scalability for mid-size organizations
- **Solution:** Blockchain-based state management with efficient file-based configuration for organizations with 100-1,000 users
- **Innovation:** Practical enterprise-grade authentication system optimized for European digital commons and collaborative organizations

### Addressing Market-Wide Authentication Challenges

**Enterprise Token-Gating Gap Analysis:**

Current market research reveals critical gaps in authentication infrastructure for organizations requiring both security and sovereignty:

**Gap 1: Enterprise-Consumer Divide**
- Existing token-gating solutions (Guild.xyz, Collab.Land) designed for social media integration
- No enterprise-grade solutions supporting corporate governance and compliance requirements
- TegataFacta bridges this gap with OAuth/OIDC integration and enterprise administrative hierarchies

**Gap 2: Blockchain Adoption Barriers**
- 2025 research shows 36% of enterprises cite "integration complexity" as primary blockchain adoption barrier
- Traditional solutions require specialized blockchain expertise for maintenance
- TegataFacta eliminates this barrier through file-based configuration and Docker deployment

**Gap 3: Regulatory Compliance Vacuum**
- GDPR compliance in blockchain systems identified as unsolved technical challenge
- No existing authentication system successfully balances blockchain immutability with data protection rights
- TegataFacta provides first compliant solution through hybrid storage architecture

**Gap 4: Vendor Lock-in Resistance**
- 2025 enterprise surveys show 78% prioritize vendor independence in authentication infrastructure
- Cloud-dependent solutions compromise organizational autonomy
- TegataFacta addresses this through open-source, self-hosted architecture

### Project Ecosystem and Engagement Strategy

**Primary Target Communities:**

**Focus: European Digital Commons and Collaborative Organizations (50-1,000 users)**

TegataFacta specifically targets organizations that require community-controlled authentication infrastructure while maintaining enterprise-grade security:

1. **Digital Commons Projects:** European open-source communities, collaborative platforms (e.g., Wikipedia chapters, OpenStreetMap local communities), and distributed organizations requiring transparent governance
2. **Privacy-Conscious NGOs:** European organizations handling sensitive data, cross-border operations, or operating in privacy-sensitive environments
3. **Academic Research Institutions:** European universities and research centers needing auditable access control for collaborative projects and cross-institutional research
4. **Mid-Size Collaborative Organizations:** European cultural institutions, maker spaces, and community organizations requiring secure yet community-controlled access management
5. **European Privacy-First Organizations:** Entities prioritizing GDPR compliance and data sovereignty, seeking alternatives to US-based authentication providers

**Engagement Approach:**
1. **Open Development:** All development conducted in public GitHub repository
2. **Community Feedback:** Seek feedback through GitHub discussions and documentation
3. **Documentation First:** Comprehensive guides for adoption and contribution
4. **Community Participation:** Contribute to relevant open-source authentication discussions
5. **Knowledge Sharing:** Share implementation experience through technical blogs and documentation

**Ecosystem Integration:**
- **Solana Ecosystem:** Contribute documentation and implementation examples to Solana authentication community
- **Open Source Communities:** Share learnings with existing authentication projects
- **European Context:** Ensure alignment with EU digital strategy and GDPR requirements
- **Community Engagement:** Seek input from European open-source and privacy communities

---

## Technical Implementation Details

### Architecture Overview
**Reference:** Detailed architecture diagrams available in project repository at `400_assets/diagrams/ArchitectureDiagram.drawio`

The system consists of five core layers:
1. **User Layer:** Token-holding users and web interface interactions
2. **Application Layer:** API Proxy and Management Interface
3. **Core TegataFacta Layer:** Auth RPC Node, Management RPC Node, Route RPC Node
4. **Blockchain Layer:** Solana Validator Nodes and Token2022 program
5. **Plugin Service Layer:** Independent IAM integration plugins

### Development Standards
- **Programming Language:** Rust for core services (memory safety, performance)
- **Frontend:** TypeScript + React for management interface
- **Communication:** gRPC for inter-service communication
- **Deployment:** Docker containerization with Kubernetes support
- **Testing:** 90%+ automated test coverage requirement
- **Documentation:** OpenAPI 3.0 for all APIs

### Security Design
- **Cryptography:** AES-256 encryption, standard key management practices
- **Access Control:** Multi-tier administrator permission system
- **Audit:** Comprehensive tamper-proof audit logging via blockchain
- **Network Security:** IP/network access control systems
- **Future Enhancements:** HSM integration and advanced security features planned for subsequent phases

---

## Deliverables and Timeline

### Phase 1: Core System (Months 1-3)
**Deliverables:**
- ✅ Functional Auth RPC Node with Token2022 integration
- ✅ Individual token management with per-user expiration
- ✅ Basic web management interface
- ✅ Docker deployment configuration
- ✅ Initial security implementation

### Phase 2: Plugin Architecture (Months 4-5)
**Deliverables:**
- ✅ Plugin service layer framework
- ✅ Keycloak integration plugin
- ✅ Auth0 integration plugin
- ✅ Okta integration plugin
- ✅ Plugin management API and interface

### Phase 3: Security & Compliance (Months 6-7)
**Deliverables:**
- ✅ HSM integration and key management
- ✅ IP/network access control system
- ✅ Comprehensive audit logging
- ✅ GDPR compliance features
- ✅ Security testing and validation

### Phase 4: Documentation & Release (Month 8)
**Deliverables:**
- ✅ Complete user and administrator documentation
- ✅ API documentation and developer guides
- ✅ Deployment guides and best practices
- ✅ Automated test suite (90%+ coverage)
- ✅ Initial community release

**Final Outcome:**
Production-ready, open-source authentication infrastructure enabling European organizations to implement secure, privacy-compliant, blockchain-based authentication systems while contributing to blockchain technology maturation and educational advancement across the European technology commons.

---

## European Dimension and Impact

### European Digital Strategy Alignment
1. **Digital Sovereignty:** Enables EU organizations to control their authentication infrastructure
2. **GDPR Compliance:** Built-in privacy protection and data sovereignty
3. **Open Standards:** Promotes vendor-independent, interoperable solutions
4. **Innovation Support:** Empowers European startups and NGOs with enterprise-grade tools

### Societal Impact
1. **Digital Sovereignty Advancement:** Enables organizations to maintain control over critical infrastructure without vendor dependency
2. **Privacy Leadership:** Sets new standards for transparent, auditable privacy-preserving authentication systems
3. **Collective Governance Innovation:** Provides technical foundation for distributed decision-making in digital communities
4. **Democratic Technology Access:** Reduces barriers to implementing community-controlled digital infrastructure

### Economic Benefits
1. **Infrastructure Independence:** Reduces long-term dependency on external authentication service providers
2. **Innovation Catalyst:** Enables new business models based on transparent, community-controlled digital infrastructure
3. **European Technology Leadership:** Positions Europe as a leader in privacy-first, sovereignty-focused authentication technology
4. **Skilled Workforce Development:** Creates opportunities for European blockchain and privacy technology specialists
5. **Blockchain Technology Maturation:** Demonstrates practical enterprise blockchain applications, moving the technology from experimental to mainstream infrastructure

---

## Risk Management and Mitigation

### Technical Risks
1. **Blockchain Complexity:** Mitigated by focusing on proven Solana Token2022 program
2. **Integration Challenges:** Addressed through modular plugin architecture
3. **Security Vulnerabilities:** Managed through comprehensive testing and security audits

### Project Risks
1. **Timeline Delays:** Buffer time included in each phase for unexpected challenges
2. **Scope Creep:** Clear deliverables and requirements documentation
3. **Community Adoption:** Extensive documentation and engagement strategy

### Compliance Risks
1. **Regulatory Changes:** Modular architecture allows rapid compliance adaptation
2. **Privacy Requirements:** GDPR-first design philosophy ensures ongoing compliance

---

## Long-term Sustainability

### Maintenance and Support
- **Open Source Community:** Build active contributor community for ongoing maintenance
- **Documentation:** Comprehensive guides enable community self-support
- **Modular Design:** Individual components can be maintained independently

### Future Development
- **Phase 2 Funding:** Plan for subsequent NLnet applications for advanced features
- **Commercial Support:** Optional professional services without compromising open-source nature
- **Academic Partnerships:** Ongoing research collaboration with European universities

### Standards Contribution
- **W3C DID Working Group:** Contribute decentralized identifier standards
- **IETF Security Area:** Participate in authentication protocol standardization
- **European Blockchain Partnership:** Share learnings with EU blockchain initiatives
- **Technology Commons Education:** Provide comprehensive documentation and implementation patterns to advance blockchain technology understanding across European tech communities

### Advancing Blockchain Technology Commons

**Educational Impact and Infrastructure Maturation**

Beyond its primary authentication capabilities, TegataFacta contributes significantly to blockchain technology advancement within the European technology commons:

**1. Demystifying Enterprise Blockchain Implementation**
- **Practical Demonstration:** Shows how blockchain can serve as reliable infrastructure rather than experimental technology
- **Documentation Commons:** Comprehensive guides transform specialized blockchain knowledge into accessible IT practice
- **Implementation Patterns:** Establishes reusable patterns for blockchain integration in traditional enterprise environments

**2. Technology Maturation Catalyst**
- **From Experimental to Operational:** Demonstrates blockchain's transition from proof-of-concept to production-ready infrastructure
- **Developer Education:** Open-source codebase provides learning resource for European blockchain developers
- **Best Practices Documentation:** Creates knowledge commons for enterprise blockchain deployment patterns

**3. Ecosystem Development**
Research indicates that 90% of global enterprises have begun blockchain experimentation, but most lack practical implementation guidance. TegataFacta aims to contribute to addressing this gap by:
- **Practical Example:** Providing a working example of blockchain integration with traditional enterprise systems
- **Open Documentation:** Sharing implementation experience through comprehensive documentation
- **Community Contribution:** Contributing to open discussions about practical blockchain authentication patterns

**4. NGI Commons Alignment**
This project aims to support NGI's mission to "deliver, mature and scale new internet commons" by:
- **Open Source Contribution:** Making authentication technology freely available as a commons resource
- **Knowledge Sharing:** Providing documentation and implementation examples for others to build upon
- **Accessibility Focus:** Creating tools that smaller organizations can realistically deploy and maintain

---

## Conclusion

TegataFacta addresses a critical gap in the European digital infrastructure by providing an open-source, privacy-first, blockchain-based authentication system. This project directly supports the NGI vision of empowering users and promoting digital sovereignty while maintaining the highest standards of security and privacy protection.

Beyond solving immediate authentication challenges, TegataFacta aims to contribute to the broader European technology commons by providing a practical example of blockchain authentication implementation, offering educational resources through comprehensive documentation, and sharing implementation patterns for community reference.

The €50,000 investment will deliver a working prototype system that can serve as a foundation for European digital commons organizations and collaborative platforms (20-200 users initially), providing a practical example of community-controlled authentication without vendor lock-in, while contributing to the European blockchain ecosystem through open-source development and educational documentation.

**Key Success Metrics:**
- 2-3 European digital commons or privacy-conscious organizations testing the system within 12 months
- 50+ active tokens deployed across pilot communities within 18 months (targeting small-to-mid organizations with 20-100 users each)
- 3+ community contributors providing feedback and contributions within 24 months
- Compatibility demonstration with 1+ existing European digital commons platform
- 50+ downloads of implementation documentation and educational resources within 12 months
- Active participation in European open-source communities through documentation and technical discussions

This project represents a practical contribution to democratizing secure authentication infrastructure and supporting European digital sovereignty through open-source blockchain implementation.

---

**Application Submitted:** [Date]
**Contact for Inquiries:** [Email]
**Project Repository:** https://github.com/PJ-Akame/TegataFacta