# Awesome-Two-Factor-Authentication-2FA-MFA

# Top Two-Factor Authentication (2FA / MFA) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on TOTP/HOTP, WebAuthn/FIDO2 Passkeys, Push MFA, Hardware Security Keys, OTP Verification APIs & Adaptive Multi-Factor Authentication*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Two-Factor Authentication (2FA / MFA)**. These tools protect user accounts, VPNs, SSH servers, and cloud applications against credential stuffing and phishing using Time-based One-Time Passwords (TOTP, RFC 6238), HMAC-based OTPs (HOTP, RFC 4226), FIDO2/WebAuthn passkeys, hardware security tokens, push notifications, and multi-channel OTP delivery APIs.

**Examples** include Twilio Authy (2FA & MFA), Cisco Duo, Okta Verify, Microsoft Authenticator, Google Authenticator, 1Password, PingID, Yubico, Telesign, and Vonage Verify (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted MFA servers, PAM/SSH/RADIUS 2FA modules, WebAuthn/FIDO2 libraries, and open-source authenticator apps — ideal for security engineers, IAM architects, systems administrators, and developers building phishing-resistant authentication.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Twilio Verify & Authy (2FA & MFA)](https://twilio.com)**  
  Omnichannel user verification API and authenticator ecosystem supporting SMS, voice, email, WhatsApp, TOTP, and Silent Network Authentication.

- **[Cisco Duo](https://duo.com)**  
  Cloud-based MFA and Zero Trust access platform providing Duo Push, Verified Duo Push, WebAuthn passkeys, device posture checks, and SSO integrations.

- **[Okta Verify & Adaptive MFA](https://okta.com)**  
  Enterprise multi-factor authentication suite offering biometric Okta FastPass, phishing-resistant FIDO2/WebAuthn, push notifications, and risk-based step-up policies.

- **[Microsoft Entra ID & Microsoft Authenticator](https://microsoft.com)**  
  Cloud identity MFA service combining number-matching push approvals, passkeys, FIDO2 security keys, and Conditional Access enforcement.

- **[Google Authenticator & Google Cloud Identity MFA](https://google.com)**  
  Consumer and enterprise 2FA solutions supporting cloud-synced TOTP codes, Google Prompts, Titan Security Keys, and Advanced Protection policies.

- **[1Password (Watchtower & Built-in 2FA / Passkeys)](https://1password.com)**  
  Enterprise credential and passkey manager featuring integrated TOTP code generation, autofill, and cross-device MFA secret sharing for teams.

- **[PingID (Ping Identity)](https://pingidentity.com)**  
  Cloud-delivered enterprise MFA solution enabling swipe-to-authenticate push notifications, biometrics, FIDO2 keys, and offline authentication for workforce and VPNs.

- **[Yubico (YubiKey & YubiCloud)](https://yubico.com)**  
  Hardware authentication leader providing phishing-resistant FIDO2/WebAuthn, PIV smart card, OpenPGP, and Yubico OTP validation services.

- **[Telesign](https://telesign.com)**  
  Global digital identity and CPaaS provider offering multi-channel 2FA verification APIs, phone number intelligence, and SIM-swap fraud detection.

- **[Vonage Verify API](https://vonage.com)**  
  Multi-channel user verification service featuring automated failover across Silent Authentication, WhatsApp, SMS, voice, and email OTPs.

- **[Stytch](https://stytch.com)**  
  API-first authentication platform providing drop-in WebAuthn/passkeys, TOTP, SMS/WhatsApp/email OTPs, and biometric MFA primitives.

- **[Auth0 Guardian](https://auth0.com)**  
  Multi-factor authentication service supporting branded mobile push notifications, WebAuthn security keys, TOTP authenticators, and adaptive MFA triggers.

## Open-Source GitHub Projects

- **[privacyIDEA](https://github.com)**  
  Modular, enterprise-grade open-source MFA server supporting TOTP, HOTP, FIDO2/WebAuthn, YubiKeys, SMS/Email gateways, and integration with FreeRADIUS, PAM, and Keycloak.

- **[Authelia](https://github.com)**  
  Lightweight open-source authentication and authorization server providing TOTP, WebAuthn/FIDO2 security keys, and Duo Push 2FA in front of reverse proxies.

- **[Keycloak](https://github.com)**  
  Enterprise open-source Identity and Access Management (IAM) platform with native WebAuthn/Passkey MFA, TOTP/HOTP, conditional 2FA flows, and step-up authentication.

- **[Ory Kratos](https://github.com)**  
  Cloud-native, headless user management system supporting TOTP, WebAuthn/FIDO2 hardware keys, passkeys, and backup recovery codes via customizable flows.

- **[Authentik](https://github.com)**  
  Flexible open-source Identity Provider featuring built-in TOTP, WebAuthn device registration, Duo authenticator stages, and conditional MFA policy bindings.

- **[Hanko](https://github.com)**  
  Open-source passkey-first authentication backend and web components built around FIDO2/WebAuthn and email passcode verification.

- **[LinOTP](https://github.com)**  
  Open-source enterprise two-factor authentication management platform supporting OATH TOTP/HOTP, push tokens, YubiKeys, and RADIUS/PAM plugins.

- **[Google Authenticator PAM (`google-authenticator-libpam`)](https://github.com)**  
  Official open-source Pluggable Authentication Module (PAM) enabling TOTP/HOTP two-factor authentication for SSH logins, `sudo`, and Linux console sessions.

- **[pam-u2f (Yubico)](https://github.com)**  
  Open-source PAM module allowing Linux and macOS systems to enforce FIDO U2F and FIDO2 hardware security key authentication for SSH, login, and `sudo`.

- **[Duo Unix (`duo_unix`)](https://github.com)**  
  Open-source PAM and `login_duo` integration enabling two-factor authentication for Unix/Linux SSH sessions.

- **[SimpleWebAuthn](https://github.com)**  
  Leading TypeScript/JavaScript library suite (`@simplewebauthn/server` & `@simplewebauthn/browser`) simplifying FIDO2/WebAuthn passkey and security key implementation.

- **[go-webauthn (`webauthn`)](https://github.com)**  
  Comprehensive, FIDO2-compliant open-source WebAuthn library for Go backends supporting attestation, assertion, and passkey credential management.

- **[py_webauthn (Duo Labs)](https://github.com)**  
  Pythonic open-source library for implementing FIDO2/WebAuthn registration and authentication ceremonies on Python servers.

- **[webauthn-rs](https://github.com)**  
  Memory-safe, security-audited WebAuthn implementation written in Rust for high-assurance server-side FIDO2 and passkey verification.

- **[PyOTP](https://github.com)**  
  Foundational open-source Python library for generating and verifying RFC 4226 (HOTP) and RFC 6238 (TOTP) multi-factor authentication codes.

- **[OTPAuth](https://github.com)**  
  Zero-dependency JavaScript/TypeScript library implementing HOTP and TOTP generation, validation, and `otpauth://` URI parsing across Node.js, Deno, and browsers.

- **[Aegis Authenticator](https://github.com)**  
  Free, secure, and open-source 2FA authenticator app for Android featuring encrypted vaults, biometric unlock, custom icons, and TOTP/HOTP/Steam support.

- **[Ente Auth](https://github.com)**  
  Open-source, end-to-end encrypted 2FA authenticator app with cross-platform sync across iOS, Android, Web, Windows, macOS, and Linux.

- **[2FAS Auth](https://github.com)**  
  Open-source, privacy-first two-factor authentication mobile app and browser extension with offline TOTP/HOTP generation and encrypted backups.

- **[KeePassXC](https://github.com)**  
  Cross-platform open-source password manager featuring built-in TOTP generation, YubiKey challenge-response database unlocking, and browser integration.

- **[Vaultwarden](https://github.com)**  
  Lightweight open-source Bitwarden-compatible server written in Rust supporting TOTP, WebAuthn/FIDO2 security keys, YubiKey OTP, and Duo MFA.

### Additional Strong Open-Source Options

- **[FreeOTP](https://github.com)** for Red Hat's open-source Android and iOS two-factor authenticator supporting standard HOTP and TOTP tokens.
- **[oathtool (OATH Toolkit)](https://gitlab.com)** for command-line TOTP/HOTP generation, C libraries (`liboath`), and PAM integration on Linux systems.
- **[libfido2 (Yubico)](https://github.com)** for low-level C library and CLI tools (`fido2-token`, `fido2-assert`) communicating with FIDO2 devices over USB and NFC.
- **[Coturn + FreeRADIUS](https://github.com)** for bridging RADIUS-based VPN and network equipment logins to backend OTP/MFA engines like privacyIDEA.
- **[Kanidm](https://github.com)** for an all-in-one Rust identity platform enforcing phishing-resistant WebAuthn/Passkeys by default without legacy SMS/TOTP weaknesses.

**Frameworks for building custom systems**: Combine **Keycloak** or **Ory Kratos** with **privacyIDEA**, **SimpleWebAuthn / webauthn-rs**, and **pam-u2f** to build a phishing-resistant, open-source Multi-Factor Authentication infrastructure across web apps and Linux servers.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
