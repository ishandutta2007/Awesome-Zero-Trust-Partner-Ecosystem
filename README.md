![Awesome Zero Trust Partner Ecosystem Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Zero Trust Partner Ecosystem

## 🌐 Top Zero Trust Partner Ecosystem, AI Security Alliances & SASE Integrations

**Curated List of Enterprise SaaS Platforms & Open-Source Zero Trust GitHub Projects**  
*Focused on Identity Alliances, AI Security Coalitions, SASE/SSE Coexistence & Self-Hosted Partner Integrations*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for the **Zero Trust Partner Ecosystem**. These are the alliances, marketplaces, and open protocols that connect identity providers, endpoint agents, cloud platforms, and security tools—so a policy decision made in one system can drive enforcement in another, and an AI agent can act on a user's behalf without static credentials or consent fatigue.

**Examples** include Zscaler Project AI-Guardian, Okta Cross App Access (XAA), CrowdStrike AI Partner Specialization, ServiceNow Control Tower Alliance, Microsoft SASE Partner Ecosystem, AWS VPC SSE Connect, Google BeyondCorp Alliance, SentinelOne PartnerOne, VMware Technology Alliance Program, Splunk Partner Ecosystem, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the protocol and overlay layers**, though **the alliances themselves are commercial ecosystems**. **OpenZiti** provides the cryptographic identity and dark-by-default connectivity that partners build on—Agora is a native zero-trust overlay for agent-to-agent communication built directly on OpenZiti . **Cross App Access (XAA)** is an open identity protocol built on the IETF's ID-JAG draft—the `xaa` Rust crate implements the client, resource authorization server, and IdP roles, and is pre-release v0.1.0-alpha.1 . **Keycloak** appears in the Okta XAA ecosystem as an identity infrastructure partner—an open-source IdP participating in the protocol. The gap versus commercial ecosystems is **curated, pre-validated integrations and joint go-to-market**—Zscaler's Project AI-Guardian lists AWS, Google Cloud, OpenAI, Databricks, and CoreWeave as technology alliance partners , while open-source projects provide the protocols and overlays that partners build on.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global Zero Trust security and SASE/SSE partner ecosystem market is estimated at **$38B–$45B+**, growing rapidly as enterprises adopt AI agents and workload-to-workload identity. The sector is **moderately fragmented**: hyperscalers and major security platforms (Microsoft, Google, AWS, Broadcom/VMware, Cisco/Splunk) anchor commercial alliances, while specialized identity and AI-security vendors (ServiceNow, CrowdStrike, Zscaler, Okta, SentinelOne) compete through curated partner ecosystems and open protocols.

## ☁️ SaaS/Hosted Platforms

| Platform | Description & Best For | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Google BeyondCorp Alliance](https://cloud.google.com/)** | **Partner ecosystem for zero-trust integration**—BeyondCorp Enterprise with Chrome-native agentless access and signal sharing from Check Point, CrowdStrike, Jamf, Okta, and Palo Alto. Best for Chrome-native zero-trust access. | Starts at $6/user/mo (Chrome Enterprise Premium) | 30-day free trial for Google Workspace / Cloud Identity customers | ~$350B+ annual rev (Alphabet) |
| **[Microsoft SASE Partner Ecosystem](https://learn.microsoft.com/)** | **Four partner categories for Entra Internet/Private Access**—supports integration, coexistence, SD-WAN connectivity (Versa), and template routing (Arista). Best for blending Microsoft SSE with existing network investments. | Starts at $5/user/mo (Entra Internet Access) | 90-day free trial via Microsoft Entra Suite / E5 trial | ~$245B+ annual rev (Microsoft) |
| **[AWS VPC SSE Connect (with Versa)](https://aws.amazon.com/)** | **Marketplace-style SSE deployment from AWS Console**—connects VPCs to Versa SSE Gateways for ZTNA, SWG, CASB, and DLP with AWS billing. Best for AWS customers wanting SSE for VPC apps without leaving AWS procurement. | Starts at ~$7/user/mo (via AWS Marketplace) | 30-day free trial via AWS Marketplace (AWS infrastructure charges apply) | ~$100B+ ARR (AWS) |
| **[Splunk Partner Ecosystem (Kestra integration)](https://www.splunk.com/)** | **Detection-to-response integration**—certified Add-on for Splunk triggers Kestra flows with alert context, CSV results, human approvals, and ServiceNow tickets. Best for Splunk teams wanting automated, governed response. | Starts at $150/GB/day (Splunk Cloud) / $65/mo (Kestra Cloud) | 14-day free trial (Splunk Cloud, 5 GB/day) + Kestra Open Source (Apache 2.0) | ~$53B+ annual rev (Cisco / Splunk) |
| **[VMware Technology Alliance Program](https://www.broadcom.com/)** | **Partner ecosystem for private AI on VMware Cloud Foundation**—validates accelerators (NVIDIA, AMD), MLOps (Kubeflow, ClearML), models (Hugging Face), and SIs. Best for private AI on VMware infrastructure. | Starts at $350/core/yr (VMware Cloud Foundation) | 60-day evaluation license for vSphere and VCF components | ~$51B+ annual rev (Broadcom) |
| **[ServiceNow Control Tower Alliance](https://www.servicenow.com/)** | **Ecosystem for governing enterprise AI**—founding members include Anthropic, AWS, Cisco, NVIDIA, Okta, OpenAI, and Stripe for AI asset discovery, agent identity, and cost controls. Best for curated, pre-tested AI governance. | Starts at ~$100/user/mo (ITSM Standard) | Free Personal Developer Instance (PDI) for non-production testing | ~$11B+ annual rev |
| **[CrowdStrike AI Partner Specialization](https://www.crowdstrike.com/)** | **Partner program for the agentic era**—within CrowdStrike Accelerate, offering Resell, Manage, Build (Charlotte AI AgentWorks), and Deliver paths with Verified Agent certification. Best for building or delivering AI security on Falcon. | Starts at $59.99/device/yr (Falcon Go) | 15-day free trial of Falcon Prevent & Falcon Insight, no CC required | ~$4B+ ARR |
| **[Okta Cross App Access (XAA)](https://www.okta.com/)** | **Open identity protocol for agent-to-agent access**—built on IETF ID-JAG and extended to MCP servers, with Slackbot, Zoom, Glean, and AWS MCP Server integrations. Best for treating AI agents as first-class workload principals. | Starts at $2/user/mo (Workforce Identity) | Free developer edition up to 100 monthly active users (MAUs) | ~$2.6B+ annual rev |
| **[Zscaler Project AI-Guardian](https://www.zscaler.com/)** | **Technology alliance for securing enterprise AI**—expands Zero Trust Exchange and AI Protect to interoperate with AWS, Google Cloud, OpenAI, Databricks, CoreWeave, and GSIs. Best for enterprises wanting a consistent AI control plane. | Starts at ~$5/user/mo (Zscaler Internet Access Business) | 30-day guided evaluation / PoC trial for enterprise teams | ~$2.5B+ ARR |
| **[SentinelOne PartnerOne (AI Security Services)](https://www.sentinelone.com/)** | **Partner-led AI Security and Autonomous SOC practices**—certifications, Authorized Deployment Partner Program, and Singularity ADR early access with LevelBlue, GuidePoint, and WWT. Best for VARs and MSSPs building AI security practices. | Starts at $69.99/endpoint/yr (Singularity Core) | 14-day guided Singularity platform trial for qualified organizations | ~$820M+ ARR |

## 🔓 Open-Source GitHub Projects

- **[Headscale](https://github.com/juanfont/headscale)** [![GitHub_Stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers)  
  **Self-hosted Tailscale control server**—enables a WireGuard mesh with ACLs without Tailscale's hosted coordination plane. **Best for**: teams wanting Tailscale-compatible mesh networking on their own infrastructure.

- **[Keycloak (XAA ecosystem)](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  **Open-source identity and access management**—appears in the Okta XAA ecosystem as an identity infrastructure partner. **Best for**: teams wanting an open-source IdP that participates in the XAA protocol—accepting that XAA support may be emerging.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  **Open-source authentication and authorization server** with FIDO2 WebAuthn and OpenID Connect—companion for reverse proxies like Traefik and Caddy. **Best for**: teams building a self-hosted zero-trust stack around existing proxies.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  **Open-source identity-aware access plane** for SSH, Kubernetes, databases, and internal web apps using short-lived certificates instead of static keys. **Best for**: platform teams unifying infrastructure access under cryptographic identity.

- **[NetBird](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  **Open-source zero-trust networking platform** combining WireGuard peer-to-peer mesh with SSO identity providers and granular network ACLs. **Best for**: teams wanting a self-hosted, identity-driven overlay network.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  **Identity-aware reverse proxy** providing clientless access to internal web apps with per-request authorization against OIDC/SAML. **Best for**: teams wanting zero-trust access to HTTP applications without a full commercial SASE platform.

- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  **Open-source zero-trust networking fabric** (Apache 2.0)—the foundational layer that partner overlays build on. **Identity for everything**: cryptographic identity for users, services, devices, and non-human workloads—**not IP-based**. **No VPNs or open ports**: connections route through the overlay; no inbound firewall rules, no exposed ports. **Three deployment models**: Network Access (edge router), Host Access (tunneler), Embedded SDK (app holds its own identity). **Best for**: teams wanting a fully self-hosted zero-trust fabric—accepting that you operate the controller, routers, and identity management yourself.

- **[SPIFFE / SPIRE](https://github.com/spiffe/spire)** [![GitHub_Stars](https://img.shields.io/github/stars/spiffe/spire?style=social&color=white)](https://github.com/spiffe/spire/stargazers)  
  **Open-source workload identity and attestation framework**—issues short-lived cryptographic SVIDs to workloads across heterogeneous clouds and clusters. **Best for**: organizations standardizing workload-to-workload identity across multi-cloud environments.

- **[Agora](https://pkg.go.dev/module/agora)**  
  **Native zero-trust overlay network for agent-to-agent communication** (Apache 2.0)—built on **OpenZiti** for Layer 0 fabric (cryptographic identity, mutual authentication, end-to-end encryption, dark-by-default connectivity). **Status**: **pre-1.0**—Layer 1 minimum-working, Layer 2 MVP-complete; APIs may change. **Best for**: teams building agent-to-agent systems needing a governed, auditable network substrate.

- **[xaa (Rust crate)](https://crates.io/crates/xaa)**  
  **Rust implementation of Cross App Access (XAA)**—implements **client**, **resource-as**, and **idp** roles as stateless components following `draft-ietf-oauth-identity-assertion-authz-grant-06`. **Status**: **pre-release v0.1.0-alpha.1**. **Best for**: Rust developers implementing XAA roles in their applications.

**Frameworks for building custom systems**: For **a fully self-hosted zero-trust fabric with cryptographic identity for every participant**, **OpenZiti** provides dark-by-default connectivity, three deployment models, and real-time policy revocation—all under Apache 2.0 . For **agent-to-agent communication over a governed network**, **Agora** layers organizations, tunnels, workgroups, and contracts on top of OpenZiti—accepting pre-1.0 maturity . For **implementing Cross App Access roles in Rust**, the **xaa crate** provides client, resource-as, and idp components—accepting pre-release status and that the IETF draft is not final . For **an open-source IdP participating in XAA**, **Keycloak** appears in the Okta XAA ecosystem . **No open-source project matches Zscaler's Project AI-Guardian alliance** (AWS, Google Cloud, OpenAI, Databricks, CoreWeave as signal-enriching partners) or **ServiceNow's Control Tower Alliance** (Anthropic, Cisco, NVIDIA, Okta, Stripe as founding members)—those are commercial coalitions with pre-validated integrations and joint go-to-market .

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Partner ecosystems vs. open protocols are distinct**: **Zscaler Project AI-Guardian**, **CrowdStrike AI Partner Specialization**, **ServiceNow Control Tower Alliance**, **Microsoft SASE Partner Ecosystem**, **Google BeyondCorp Alliance**, **SentinelOne PartnerOne**, **VMware Technology Alliance Program**, and **Splunk Partner Ecosystem** are **commercial alliances**—they curate partners, pre-validate integrations, and offer joint go-to-market . **Cross App Access (XAA)** is an **open identity protocol**—the `xaa` crate implements it, and Keycloak participates in it . **OpenZiti** and **Agora** are **open-source overlays**—they provide the fabric that partner integrations can build on . These solve different problems and are often combined.
- **XAA is an emerging protocol with pre-release implementations**: The `xaa` Rust crate is **v0.1.0-alpha.1**—API may change, and it follows **draft-ietf-oauth-identity-assertion-authz-grant-06**, which is not final . Okta's XAA ecosystem lists **Slackbot, Zoom, and Glean** as new client apps and **AWS MCP Server, Dropbox, HubSpot, monday.com, PagerDuty, Rubrik, ZoomInfo** as resource apps—but some integrations listed "may not yet be available" . Verify availability before planning.
- **Agora is pre-1.0 software**: Layer 1 is minimum-working, Layer 2 is MVP-complete—remaining work is operational hardening, SDK packaging, metrics, and limits . APIs and operational details may still change. It expects **external PostgreSQL and OpenZiti services** matching `etc/demo-controller.yaml` .
- **ServiceNow Control Tower Alliance is governance-first, not networking-first**: Founding members include **Anthropic, AWS, Cisco, HiddenLayer, Kong, NVIDIA, Okta, OpenAI, Stripe, WitnessAI, Zenity**—the focus is **AI asset discovery, agent identity, usage analytics, and cost controls** . It coexists with ServiceNow Store and Workflow Data Network Partner Passport programs—not a replacement for them.
- **Microsoft SASE coexistence requires explicit traffic-direction configuration**: Partners provide **side-by-side deployment guides**—you choose whether to direct **Microsoft traffic, internet traffic, or private network traffic** to Microsoft's SSE or the partner solution . **Versa** offers automated SD-WAN integration; **Arista** offers template-based integration . "Coexistence" is a configuration model, not automatic traffic steering.
- **Google BeyondCorp Alliance partners provide signals, Google provides the broker**: **Check Point, Citrix, CrowdStrike, Jamf, Lookout, Palo Alto Networks, Symantec, Tanium, VMware** integrate zero-trust protection with existing tools—signal sharing and enforcement across Google's 144 edge locations . Google is the access broker; partners are the device/endpoint signal providers.
- **AWS VPC SSE Connect is a launch-partner integration, not a native AWS service**: **Versa SSE** is a launch partner—customers enable it from the AWS Console, billing goes through AWS, and traffic stays on the AWS network . It is "Deployed on AWS" badged—verify current partner availability and regional support before planning.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Zero-Trust-Partner-Ecosystem&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Zero-Trust-Partner-Ecosystem&type=date&legend=top-left)

## 💖 Support

Thank you for exploring the **Awesome Zero Trust Partner Ecosystem**! If you found this curated list helpful, please consider **starring**, **forking**, and **sharing** the repository with your security and platform engineering teams.

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-Buy%20Me%20a%20Coffee-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)

**Made for security architects, partner engineers, and platform teams evaluating Zero Trust partner ecosystems and open identity protocols.**  
Let's make partner ecosystem choices more open, protocol-aware, and honestly scoped.
