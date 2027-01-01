<p align="center">
  <img src="assets/banner.svg" alt="Awesome Two-Factor Authentication (2FA / MFA) Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔐 Awesome Two-Factor Authentication (2FA / MFA)

## Top Two-Factor Authentication, Multi-Factor Authentication & Passkey Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source 2FA/MFA GitHub Projects**  
*Focused on TOTP/HOTP, WebAuthn/FIDO2 Passkeys, Push MFA, Hardware Security Keys, OTP Verification APIs & Adaptive Multi-Factor Authentication*  
**Last updated: January 2027**

This repository tracks notable **SaaS MFA platforms** and **self-hosted open-source 2FA projects** for **Two-Factor Authentication (2FA)** and **Multi-Factor Authentication (MFA)**. These tools protect user accounts, VPNs, SSH servers, and cloud applications against credential stuffing and phishing using Time-based One-Time Passwords (TOTP, RFC 6238), HMAC-based OTPs (HOTP, RFC 4226), FIDO2/WebAuthn passkeys, hardware security keys, push notifications, and multi-channel OTP verification APIs.



**Examples** include Twilio Authy (2FA & MFA), Cisco Duo, Okta Verify, Microsoft Authenticator, Google Authenticator, 1Password, PingID, Yubico, Telesign, and Vonage Verify (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted MFA servers, PAM/SSH/RADIUS 2FA modules, WebAuthn/FIDO2 libraries, and open-source authenticator apps — ideal for security engineers, IAM architects, systems administrators, and developers building phishing-resistant authentication.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Multi-Factor Authentication (MFA) and 2FA market is estimated at **$17B–$20B+** (growing at ~16%+ CAGR) as Zero Trust mandates and phishing-resistant passkey adoption accelerate. The sector is **moderately fragmented**: hyperscale IAM suites (Microsoft, Cisco, Okta) anchor enterprise workforce security, while specialized CPaaS OTP APIs, hardware key leaders (Yubico), and developer-first passkey platforms compete across consumer and developer-facing authentication.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier Limit | Company Size (Rev / Val) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Entra ID & Authenticator](https://microsoft.com)** | Cloud identity MFA service combining number-matching push approvals, passkeys, FIDO2 security keys, and Conditional Access enforcement. | `$6/user/mo` (Entra ID P1) | `Free tier with Security Defaults` | `~$3.1T market cap` |
| **[Google Authenticator & Cloud Identity](https://google.com)** | Consumer and enterprise 2FA solutions supporting cloud-synced TOTP codes, Google Prompts, Titan Security Keys, and Advanced Protection policies. | `$6/user/mo` (Cloud Identity Premium) | `Free forever (Consumer & Cloud ID Free)` | `~$2.3T market cap` |
| **[Cisco Duo](https://duo.com)** | Cloud-based MFA and Zero Trust access platform providing Duo Push, Verified Duo Push, WebAuthn passkeys, device posture checks, and SSO integrations. | `$3/user/mo` (Duo Essentials) | `Up to 10 users free forever` | `~$230B market cap (Cisco)` |
| **[Okta Verify & Adaptive MFA](https://okta.com)** | Enterprise multi-factor authentication suite offering biometric Okta FastPass, phishing-resistant FIDO2/WebAuthn, push notifications, and risk-based step-up policies. | `$6/user/mo` (Adaptive MFA) | `30-day free trial; 100 MAUs on Dev` | `~$15B market cap / $2.5B+ rev` |
| **[Auth0 Guardian](https://auth0.com)** | Multi-factor authentication service supporting branded mobile push notifications, WebAuthn security keys, TOTP authenticators, and adaptive MFA triggers. | `$35/mo` (Essentials, 500 MAUs) | `Up to 25,000 MAUs free forever` | `~$15B market cap (Okta)` |
| **[Twilio Verify & Authy](https://twilio.com)** | Omnichannel user verification API and authenticator ecosystem supporting SMS, voice, email, WhatsApp, TOTP, and Silent Network Authentication. | `$0.05/verification` (Verify API) | `$15.50 trial credit, no CC required` | `~$14B market cap / $4.4B rev` |
| **[1Password](https://1password.com)** | Enterprise credential and passkey manager featuring integrated TOTP code generation, autofill, and cross-device MFA secret sharing for teams. | `$2.99/mo` (Individual) / `$7.99/user/mo` (Biz) | `14-day free trial, full features` | `$6.8B valuation` |
| **[Vonage Verify API](https://vonage.com)** | Multi-channel user verification service featuring automated failover across Silent Authentication, WhatsApp, SMS, voice, and email OTPs. | `$0.05/verification` (+ channel fees) | `€2 free trial credit, no CC required` | `$6.2B acquisition (Ericsson)` |
| **[PingID (Ping Identity)](https://pingidentity.com)** | Cloud-delivered enterprise MFA solution enabling swipe-to-authenticate push notifications, biometrics, FIDO2 keys, and offline authentication. | `$3/user/mo` (PingID) | `30-day free trial` | `$2.8B acquisition (Thoma Bravo)` |
| **[Stytch](https://stytch.com)** | API-first authentication platform providing drop-in WebAuthn/passkeys, TOTP, SMS/WhatsApp/email OTPs, and biometric MFA primitives. | `$0.01/MAU` (or `$250/mo` Pro) | `Up to 10,000 MAUs free forever` | `$1B+ valuation` |
| **[Yubico (YubiKey & YubiCloud)](https://yubico.com)** | Hardware authentication leader providing phishing-resistant FIDO2/WebAuthn, PIV smart card, OpenPGP, and Yubico OTP validation services. | `$25/key` (Security Key C NFC) | `Free YubiCloud OTP validation API` | `~$800M+ market cap / ~$200M+ rev` |
| **[Telesign](https://telesign.com)** | Global digital identity and CPaaS provider offering multi-channel 2FA verification APIs, phone number intelligence, and SIM-swap fraud detection. | `$0.05/SMS` (Pay-as-you-go) | `Free trial account with test credits` | `~$400M+ est. rev (Proximus)` |



## 🛠️ Open-Source GitHub Projects

- **[Vaultwarden](https://github.com/dani-garcia/vaultwarden)** [![GitHub stars](https://img.shields.io/github/stars/dani-garcia/vaultwarden?style=social&color=white)](https://github.com/dani-garcia/vaultwarden/stargazers)  
  Lightweight open-source Bitwarden-compatible server written in Rust supporting TOTP, WebAuthn/FIDO2 security keys, YubiKey OTP, and Duo MFA.

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Enterprise open-source Identity and Access Management (IAM) platform with native WebAuthn/Passkey MFA, TOTP/HOTP, conditional 2FA flows, and step-up authentication.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Lightweight open-source authentication and authorization server providing TOTP, WebAuthn/FIDO2 security keys, and Duo Push 2FA in front of reverse proxies.

- **[KeePassXC](https://github.com/keepassxreboot/keepassxc)** [![GitHub stars](https://img.shields.io/github/stars/keepassxreboot/keepassxc?style=social&color=white)](https://github.com/keepassxreboot/keepassxc/stargazers)  
  Cross-platform open-source password manager featuring built-in TOTP generation, YubiKey challenge-response database unlocking, and browser integration.

- **[Ente Auth](https://github.com/ente-io/ente)** [![GitHub stars](https://img.shields.io/github/stars/ente-io/ente?style=social&color=white)](https://github.com/ente-io/ente/stargazers)  
  Open-source, end-to-end encrypted 2FA authenticator app with cross-platform sync across iOS, Android, Web, Windows, macOS, and Linux.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Flexible open-source Identity Provider featuring built-in TOTP, WebAuthn device registration, Duo authenticator stages, and conditional MFA policy bindings.

- **[SuperTokens](https://github.com/supertokens/supertokens-core)** [![GitHub stars](https://img.shields.io/github/stars/supertokens/supertokens-core?style=social&color=white)](https://github.com/supertokens/supertokens-core/stargazers)  
  Open-source authentication solution offering built-in MFA with TOTP, SMS/Email OTP, and extensible session management.

- **[Ory Kratos](https://github.com/ory/kratos)** [![GitHub stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Cloud-native, headless user management system supporting TOTP, WebAuthn/FIDO2 hardware keys, passkeys, and backup recovery codes via customizable flows.

- **[Casdoor](https://github.com/casdoor/casdoor)** [![GitHub stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers)  
  Open-source UI-first Identity and Access Management (IAM) / SSO platform with built-in TOTP, SMS/Email 2FA, and WebAuthn support.

- **[Aegis Authenticator](https://github.com/beemdevelopment/Aegis)** [![GitHub stars](https://img.shields.io/github/stars/beemdevelopment/Aegis?style=social&color=white)](https://github.com/beemdevelopment/Aegis/stargazers)  
  Free, secure, and open-source 2FA authenticator app for Android featuring encrypted vaults, biometric unlock, custom icons, and TOTP/HOTP/Steam support.

- **[Hanko](https://github.com/teamhanko/hanko)** [![GitHub stars](https://img.shields.io/github/stars/teamhanko/hanko?style=social&color=white)](https://github.com/teamhanko/hanko/stargazers)  
  Open-source passkey-first authentication backend and web components built around FIDO2/WebAuthn and email passcode verification.

- **[Stratum (Authenticator Pro)](https://github.com/stratumauth/app)** [![GitHub stars](https://img.shields.io/github/stars/stratumauth/app?style=social&color=white)](https://github.com/stratumauth/app/stargazers)  
  Open-source two-factor authentication app for Android supporting TOTP, HOTP, mOTP, and encrypted backups with Wear OS companion support.

- **[Kanidm](https://github.com/kanidm/kanidm)** [![GitHub stars](https://img.shields.io/github/stars/kanidm/kanidm?style=social&color=white)](https://github.com/kanidm/kanidm/stargazers)  
  All-in-one Rust identity platform enforcing phishing-resistant WebAuthn/Passkeys by default without legacy SMS/TOTP weaknesses.

- **[Google Authenticator PAM (`google-authenticator-libpam`)](https://github.com/google/google-authenticator-libpam)** [![GitHub stars](https://img.shields.io/github/stars/google/google-authenticator-libpam?style=social&color=white)](https://github.com/google/google-authenticator-libpam/stargazers)  
  Official open-source Pluggable Authentication Module (PAM) enabling TOTP/HOTP two-factor authentication for SSH logins, `sudo`, and Linux console sessions.

- **[SimpleWebAuthn](https://github.com/MasterKale/SimpleWebAuthn)** [![GitHub stars](https://img.shields.io/github/stars/MasterKale/SimpleWebAuthn?style=social&color=white)](https://github.com/MasterKale/SimpleWebAuthn/stargazers)  
  Leading TypeScript/JavaScript library suite (`@simplewebauthn/server` & `@simplewebauthn/browser`) simplifying FIDO2/WebAuthn passkey and security key implementation.

- **[PyOTP](https://github.com/pyauth/pyotp)** [![GitHub stars](https://img.shields.io/github/stars/pyauth/pyotp?style=social&color=white)](https://github.com/pyauth/pyotp/stargazers)  
  Foundational open-source Python library for generating and verifying RFC 4226 (HOTP) and RFC 6238 (TOTP) multi-factor authentication codes.

- **[go-webauthn (`webauthn`)](https://github.com/go-webauthn/webauthn)** [![GitHub stars](https://img.shields.io/github/stars/go-webauthn/webauthn?style=social&color=white)](https://github.com/go-webauthn/webauthn/stargazers)  
  Comprehensive, FIDO2-compliant open-source WebAuthn library for Go backends supporting attestation, assertion, and passkey credential management.

- **[privacyIDEA](https://github.com/privacyidea/privacyidea)** [![GitHub stars](https://img.shields.io/github/stars/privacyidea/privacyidea?style=social&color=white)](https://github.com/privacyidea/privacyidea/stargazers)  
  Modular, enterprise-grade open-source MFA server supporting TOTP, HOTP, FIDO2/WebAuthn, YubiKeys, SMS/Email gateways, and integration with FreeRADIUS, PAM, and Keycloak.

- **[libfido2 (Yubico)](https://github.com/Yubico/libfido2)** [![GitHub stars](https://img.shields.io/github/stars/Yubico/libfido2?style=social&color=white)](https://github.com/Yubico/libfido2/stargazers)  
  Low-level C library and CLI tools (`fido2-token`, `fido2-assert`) communicating with FIDO2 devices over USB and NFC.

- **[2FAS Auth](https://github.com/twofas/2fas-android)** [![GitHub stars](https://img.shields.io/github/stars/twofas/2fas-android?style=social&color=white)](https://github.com/twofas/2fas-android/stargazers)  
  Open-source, privacy-first two-factor authentication mobile app and browser extension with offline TOTP/HOTP generation and encrypted backups.

- **[OTPAuth](https://github.com/hectorm/otpauth)** [![GitHub stars](https://img.shields.io/github/stars/hectorm/otpauth?style=social&color=white)](https://github.com/hectorm/otpauth/stargazers)  
  Zero-dependency JavaScript/TypeScript library implementing HOTP and TOTP generation, validation, and `otpauth://` URI parsing across Node.js, Deno, and browsers.

- **[webauthn-rs](https://github.com/kanidm/webauthn-rs)** [![GitHub stars](https://img.shields.io/github/stars/kanidm/webauthn-rs?style=social&color=white)](https://github.com/kanidm/webauthn-rs/stargazers)  
  Memory-safe, security-audited WebAuthn implementation written in Rust for high-assurance server-side FIDO2 and passkey verification.

- **[pam-u2f (Yubico)](https://github.com/Yubico/pam-u2f)** [![GitHub stars](https://img.shields.io/github/stars/Yubico/pam-u2f?style=social&color=white)](https://github.com/Yubico/pam-u2f/stargazers)  
  Open-source PAM module allowing Linux and macOS systems to enforce FIDO U2F and FIDO2 hardware security key authentication for SSH, login, and `sudo`.

- **[py_webauthn (Duo Labs)](https://github.com/duo-labs/py_webauthn)** [![GitHub stars](https://img.shields.io/github/stars/duo-labs/py_webauthn?style=social&color=white)](https://github.com/duo-labs/py_webauthn/stargazers)  
  Pythonic open-source library for implementing FIDO2/WebAuthn registration and authentication ceremonies on Python servers.

- **[LinOTP](https://github.com/LinOTP/LinOTP)** [![GitHub stars](https://img.shields.io/github/stars/LinOTP/LinOTP?style=social&color=white)](https://github.com/LinOTP/LinOTP/stargazers)  
  Open-source enterprise two-factor authentication management platform supporting OATH TOTP/HOTP, push tokens, YubiKeys, and RADIUS/PAM plugins.

- **[Duo Unix (`duo_unix`)](https://github.com/duosecurity/duo_unix)** [![GitHub stars](https://img.shields.io/github/stars/duosecurity/duo_unix?style=social&color=white)](https://github.com/duosecurity/duo_unix/stargazers)  
  Open-source PAM and `login_duo` integration enabling two-factor authentication for Unix/Linux SSH sessions.

### ✨ Additional Strong Open-Source Options

- **[FreeOTP](https://github.com/freeotp/freeotp-android)** [![GitHub stars](https://img.shields.io/github/stars/freeotp/freeotp-android?style=social&color=white)](https://github.com/freeotp/freeotp-android/stargazers) — Red Hat's open-source Android and iOS two-factor authenticator supporting standard HOTP and TOTP tokens.
- **[oathtool (OATH Toolkit)](https://gitlab.com/oath-toolkit/oath-toolkit)** — Command-line TOTP/HOTP generation, C libraries (`liboath`), and PAM integration on Linux systems.
- **[FreeRADIUS](https://github.com/FreeRADIUS/freeradius-server)** [![GitHub stars](https://img.shields.io/github/stars/FreeRADIUS/freeradius-server?style=social&color=white)](https://github.com/FreeRADIUS/freeradius-server/stargazers) — Industry-standard open-source RADIUS server for bridging VPN and network equipment logins to backend OTP/MFA engines like privacyIDEA.



**Frameworks for building custom systems**: Combine **Keycloak** or **Ory Kratos** with **privacyIDEA**, **SimpleWebAuthn / webauthn-rs**, and **pam-u2f** to build a phishing-resistant, open-source Multi-Factor Authentication infrastructure across web apps and Linux servers.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Two-Factor-Authentication-2FA-MFA&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Two-Factor-Authentication-2FA-MFA&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Two-Factor Authentication (2FA / MFA)**! If you find this curated list helpful, please consider **starring, forking, and sharing** the repository with your team and community.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
