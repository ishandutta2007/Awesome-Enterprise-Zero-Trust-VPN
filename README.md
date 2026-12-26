<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Zero-Trust VPN Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Category-Zero%20Trust%20VPN%20%2F%20ZTNA-blue?style=flat-square" alt="Category" />
  <img src="https://img.shields.io/badge/Updated-December%202026-orange?style=flat-square" alt="Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Enterprise Zero-Trust VPN

> **Curated List of Enterprise Zero-Trust Network Access (ZTNA) SaaS Platforms & Open-Source WireGuard Mesh VPN Projects**  
> *Focused on Zero-Trust Network Access (ZTNA), Peer-to-Peer WireGuard Mesh Overlay Networks, Identity-Aware Reverse Proxies, Software-Defined Perimeters (SDP) & Self-Hosted VPN Gateways*  
> **Last updated: December 2026**

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Zero Trust VPNs**. These modern mesh overlay networks, Zero-Trust Network Access (ZTNA) brokers, and cryptographic tunnel engines replace legacy perimeter VPN concentrators—delivering WireGuard-speed peer-to-peer encryption, identity-driven SSO/MFA device authentication, micro-segmented least-privilege ACLs, NAT traversal, and zero open inbound firewall ports.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted ZTNA & SASE Platforms](#️-saas--hosted-ztna--sase-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [📈 Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global pure-play **Zero Trust Network Access (ZTNA)** market is valued at **$1.6B–$2.4B in 2026** (and **$47.45B** when including broader SASE and identity-led enterprise security frameworks), expanding at an **18%–25% CAGR** as enterprises retire legacy IPsec/SSL VPN appliances.
- **Market Concentration:** The sector is **moderately concentrated** at the enterprise core—dominated by SASE/cloud security giants like Zscaler, Cloudflare, Palo Alto Networks, and Check Point—while **fragmented** at the edge, where agile specialists (Tailscale, Twingate) and open-source WireGuard mesh overlays compete on developer experience, self-hosting, and identity-provider integration.

---

## ☁️ SaaS / Hosted ZTNA & SASE Platforms

*(Sorted descending by company valuation / annual revenue)*

| Product | Description | Company Size (Valuation / Revenue) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare Virtual Private Network (Cloudflare One & WARP)](https://cloudflare.com)** | Cloud-native Zero Trust Network Access (ZTNA) and WireGuard/MASQUE-powered WARP client routing enterprise traffic across Cloudflare's global edge with device posture checks and identity-based policies. | **~$134B–$143B** market cap (~$2.73B–$3B rev) | $7/user/month (Pay-as-you-go) | **Free forever:** Up to 50 users, unlimited devices/user, 24h log retention, 3 gateway locations, 2 CASB integrations, 10 DEX tests/day |
| **[Zscaler Private Access (ZPA)](https://zscaler.com)** | Enterprise cloud ZTNA service connecting authorized users directly to private internal applications using inside-out outbound connectors without ever placing users on the corporate network. | **~$33B–$46B** market cap (~$3.35B rev) | ~$6–$12+/user/month ($140–$375+/user/year, quote-based) | **No public free tier:** Guided Proof of Concept (PoC) / temporary evaluation trials available via Zscaler sales |
| **[Perimeter 81 (Check Point Harmony SASE)](https://perimeter81.com)** | Cloud-native Secure Access Service Edge (SASE) and ZTNA platform delivering software-defined perimeters, zero-trust application access, and Firewall-as-a-Service (FWaaS). | **~$18B** market cap (~$2.76B rev) | ~$10/user/month (Essentials) | **No public free tier:** Restricted Proof of Concept (PoC) / guided demo evaluations available upon request via Check Point sales |
| **[Cato Networks SASE Cloud](https://catonetworks.com)** | Single-pass cloud-native SASE platform converging SD-WAN, Zero Trust Network Access (ZTNA), SWG, CASB, and FWaaS on a global private backbone. | **$4.8B** valuation (~$415M+ ARR) | Quote-based (scales by site bandwidth & user count) | **No public free tier:** Custom Proof of Concept (PoC) evaluations and guided test drives available via sales |
| **[NordLayer (by Nord Security)](https://nordlayer.com)** | Cloud-based network access security and SASE platform featuring dedicated static IPs, site-to-site tunnels, Smart Remote Access, device posture monitoring, and SSO integration. | **$3B** valuation (>$1.13B group rev) | $8/user/month (Lite, billed annually) | **No free tier:** 14-day money-back guarantee on paid plans; custom PoC trials available via sales for qualifying teams (11+ employees) |
| **[Tailscale](https://tailscale.com)** | Zero-config, identity-native WireGuard mesh VPN platform connecting laptops, servers, containers, and cloud VPCs peer-to-peer with SSO/MFA, Tailscale SSH, Funnel, and declarative ACLs. | **$1.5B** valuation (~$80M ARR) | $8/user/month (Standard) | **Free forever (Personal):** Up to 6 users, unlimited devices, 3 ACL groups, 50 tagged resources, 1,000 ephemeral minutes/month |
| **[Twingate](https://twingate.com)** | Modern Zero Trust Network Access platform replacing legacy VPN gateways with split-tunnel identity-verified connectors, phishing-resistant MFA, and granular resource-level access policies. | **~$134M–$188M** valuation (~$27M ARR) | $5/user/month (Teams) | **Free forever (Starter):** Up to 5 users, multiple devices per user, and basic zero-trust access to a limited set of resources |
| **[OpenVPN CloudConnexa](https://openvpn.net)** | Cloud-delivered secure networking and ZTNA platform built on OpenVPN offering meshed site-to-site routing, cyber-threat DNS filtering, and identity-driven access controls. | **Private** (~$10M–$50M est. rev) | $7/connection/month (Standard) | **Free forever:** Up to 5 seats/connections (self-hosted Access Server offers 2 free concurrent connections) |
| **[Mullvad VPN](https://mullvad.net)** | Privacy-benchmark WireGuard and OpenVPN provider featuring DAITA (Defense Against AI-guided Traffic Analysis), multi-hop routing, RAM-only servers, and anonymous account numbering. | **Private** (~$4M–$5M est. rev) | €5/month (flat rate, 10% off with crypto) | **No free tier or trial:** 14-day money-back guarantee on digital/crypto payments (cash payments exempt) |
| **[WireGuard Enterprise Solutions (Pro Custodibus / Tailscale / NetBird Cloud)](https://wireguard.com)** | Commercial enterprise management planes built around the modern, auditable Linux-kernel WireGuard protocol offering centralized key rotation, SSO, compliance logging, and SLA support. | **Private** (SMB / Bootstrapped) | $5/monitored host/month (Pro Custodibus SaaS Standard) | **Free forever:** Up to 4 monitored hosts (<5 hosts) on Pro Custodibus SaaS Standard (self-hosted Community Edition also free) |

---

## 🔓 Open-Source GitHub Projects

*(Sorted descending by GitHub_Stars)*

- **[Headscale (`juanfont/headscale`)](https://github.com/juanfont/headscale)** [![GitHub_Stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers)  
  Popular open-source, self-hosted implementation of the Tailscale coordination server written in Go—allowing organizations to connect official Tailscale clients to their own private control plane.

- **[Tailscale Client (`tailscale/tailscale`)](https://github.com/tailscale/tailscale)** [![GitHub_Stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers)  
  Open-source cross-platform WireGuard mesh client implementing MagicDNS, DERP relay fallback, Tailscale SSH, exit nodes, and subnet routers across Linux, macOS, Windows, iOS, and Android.

- **[NetBird (`netbirdio/netbird`)](https://github.com/netbirdio/netbird)** [![GitHub_Stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  Premier open-source Zero-Trust peer-to-peer VPN and network security platform uniting WireGuard, automated NAT traversal (ICE/STUN/TURN), OIDC SSO/MFA, device posture checks, and granular ACLs.

- **[Algo VPN (`trailofbits/algo`)](https://github.com/trailofbits/algo)** [![GitHub_Stars](https://img.shields.io/github/stars/trailofbits/algo?style=social&color=white)](https://github.com/trailofbits/algo/stargazers)  
  Set of Ansible scripts by Trail of Bits to rapidly deploy a personal or team IPsec/WireGuard VPN in the cloud with minimal attack surface and secure defaults.

- **[wg-easy (`wg-easy/wg-easy`)](https://github.com/wg-easy/wg-easy)** [![GitHub_Stars](https://img.shields.io/github/stars/wg-easy/wg-easy?style=social&color=white)](https://github.com/wg-easy/wg-easy/stargazers)  
  The easiest way to run WireGuard VPN with a clean, containerized Web-based Admin UI for managing client configs, QR codes, and real-time traffic stats.

- **[Pangolin (`fosrl/pangolin`)](https://github.com/fosrl/pangolin)** [![GitHub_Stars](https://img.shields.io/github/stars/fosrl/pangolin?style=social&color=white)](https://github.com/fosrl/pangolin/stargazers)  
  Modern, self-hosted open-source tunneled reverse proxy management server combining WireGuard site-to-site tunnels with Traefik and SSO authentication to expose private services securely without port forwarding.

- **[Teleport (`gravitational/teleport`)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source Zero-Trust Infrastructure Access platform replacing traditional VPNs and static SSH/database keys with short-lived identity certificates, WebAuthn MFA, and full session audit recordings.

- **[Nebula (`slackhq/nebula`)](https://github.com/slackhq/nebula)** [![GitHub_Stars](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers)  
  Scalable open-source peer-to-peer overlay networking tool created at Slack using mutually authenticated X.509 certificates, embedded security-group firewall rules, and lighthouse NAT punch-through.

- **[OpenVPN (`OpenVPN/openvpn`)](https://github.com/OpenVPN/openvpn)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenVPN/openvpn?style=social&color=white)](https://github.com/OpenVPN/openvpn/stargazers)  
  Industry-standard, battle-tested open-source SSL/TLS VPN daemon supporting X.509 PKI certificates, TCP/UDP transport, TLS-Crypt obfuscation, and universal enterprise client compatibility.

- **[SoftEther VPN (`SoftEtherVPN/SoftEtherVPN`)](https://github.com/SoftEtherVPN/SoftEtherVPN)** [![GitHub_Stars](https://img.shields.io/github/stars/SoftEtherVPN/SoftEtherVPN?style=social&color=white)](https://github.com/SoftEtherVPN/SoftEtherVPN/stargazers)  
  Powerful, multi-protocol open-source VPN server supporting SSL-VPN (HTTPS), OpenVPN, L2TP/IPsec, and SSTP with high throughput and strong firewall-traversal capabilities.

- **[Netmaker (`gravitl/netmaker`)](https://github.com/gravitl/netmaker)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitl/netmaker?style=social&color=white)](https://github.com/gravitl/netmaker/stargazers)  
  High-performance open-source WireGuard mesh automation platform written in Go creating fast virtual overlay networks across cloud VPCs, Kubernetes clusters, data centers, and remote clients.

- **[Firezone (`firezone/firezone`)](https://github.com/firezone/firezone)** [![GitHub_Stars](https://img.shields.io/github/stars/firezone/firezone?style=social&color=white)](https://github.com/firezone/firezone/stargazers)  
  Modern, self-hostable open-source Zero-Trust access platform built on WireGuard and Rust/Elixir featuring resource-level split tunneling, OIDC/SAML SSO, and policy-based routing.

- **[Innernet (`tonarino/innernet`)](https://github.com/tonarino/innernet)** [![GitHub_Stars](https://img.shields.io/github/stars/tonarino/innernet?style=social&color=white)](https://github.com/tonarino/innernet/stargazers)  
  Rust-built open-source private network system utilizing WireGuard and CIDR-based access control lists inspired by Tailscale and Nebula for self-hosted infrastructure teams.

- **[Pritunl (`pritunl/pritunl`)](https://github.com/pritunl/pritunl)** [![GitHub_Stars](https://img.shields.io/github/stars/pritunl/pritunl?style=social&color=white)](https://github.com/pritunl/pritunl/stargazers)  
  Enterprise-grade open-source distributed OpenVPN and WireGuard server featuring a clean web management console, multi-cloud VPC peering, RADIUS/SSO/2FA, and horizontal clustering.

- **[Pomerium (`pomerium/pomerium`)](https://github.com/pomerium/pomerium)** [![GitHub_Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  CNCF open-source identity-aware reverse proxy (BeyondCorp/ZPA alternative) enforcing continuous OIDC/SAML authentication, device identity, and fine-grained authorization in front of internal web apps and TCP services.

- **[WireGuard Go (`WireGuard/wireguard-go`)](https://github.com/WireGuard/wireguard-go)** [![GitHub_Stars](https://img.shields.io/github/stars/WireGuard/wireguard-go?style=social&color=white)](https://github.com/WireGuard/wireguard-go/stargazers)  
  Userspace Go implementation of the modern WireGuard cryptographic VPN protocol for platforms without native kernel module support.

- **[OpenZiti (`openziti/ziti`)](https://github.com/openziti/ziti)** [![GitHub_Stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  Comprehensive open-source Zero Trust Network Access (ZTNA) overlay platform enabling applications and hosts to embed mutual-TLS encrypted zero-trust connectivity with zero open inbound ports.

- **[Defguard (`DefGuard/defguard`)](https://github.com/DefGuard/defguard)** [![GitHub_Stars](https://img.shields.io/github/stars/DefGuard/defguard?style=social&color=white)](https://github.com/DefGuard/defguard/stargazers)  
  Enterprise open-source Zero-Trust access platform in Rust delivering true WireGuard 2FA/MFA, SSO, hardware security key (YubiKey) provisioning, and multi-site gateway management.

- **[WireGuard Linux (`WireGuard/wireguard-linux`)](https://github.com/WireGuard/wireguard-linux)** [![GitHub_Stars](https://img.shields.io/github/stars/WireGuard/wireguard-linux?style=social&color=white)](https://github.com/WireGuard/wireguard-linux/stargazers)  
  Flagship, modern, high-speed cryptographic VPN protocol built into the Linux kernel using Noise protocol framework, ChaCha20-Poly1305, and Curve25519 in under 4,000 lines of auditable code.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Zero-Trust-VPN&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Zero-Trust-VPN&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Zero-Trust VPN**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute updates
- 📢 **Share** it with your SecOps, DevOps, and networking teams
- ☕ **Buy me a coffee / Sponsor** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing table/list formatting.

## ⚠️ Disclaimer

Pricing, valuations, and Stars_Counts are approximate and subject to change. Always verify current terms and pricing directly with the respective vendors.
