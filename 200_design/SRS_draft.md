Project name: TegataFacta
The name comes from the old Japanese “Tegata,” a certificate once used to cross borders, since our system will also use tokens as certificates for authentication.

Overview:
- Token-gated system for authentication of company resources and communities
- Works with Okta / Auth0 / OAuth as an additional authentication layer
- Managed on a private Solana-based chain (not public)
- Released as OSS, with optional paid support for plugins and deployment assistance

Key components:
- Blockchain base: Solana (private network deployment possible)
- Token protocol: Token-2022 (chosen for performance and rich token parameters)
- Infrastructure: Docker (for easy deployment as OSS)
- Management UI: Web-based (framework TBD)
- Plugins: Keycloak, Auth0, Okta (integration modules, optional)

Architecture (draft):
```
Docker
 ├── Blockchain (Solana)
 │     ├── RPC nodes (cluster-capable)
 |     ├── Validator nodes (cluster-capable)
 │     └── Plugins (optional)
 ├── Backend
 └── Frontend
```

Business model:
- The core system will be provided as OSS
- Revenue will come from plugins, deployment support, and extended features

Funding plan:
- We plan to apply for NLnet Foundation – NGI Zero Commons Fund
