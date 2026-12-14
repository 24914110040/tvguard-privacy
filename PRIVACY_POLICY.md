# TVGuard Privacy Policy

**Effective Date:** December 14, 2026  
**Publisher:** Skystart Digital  
**Contact:** hemanth.godavarthi.ece@gmail.com  

---

## 1. Overview & Local-First Commitment
TVGuard ("we", "our", or "the App") is a local-first privacy protector, DNS ad/tracker/malware blocker, encrypted DNS client, and on-device application firewall built for Android TV, Google TV, Android phones, foldables, and tablets.

- **No TVGuard Accounts:** No sign-up, login, email, phone number, or user profile is required or created by TVGuard.
- **No External VPN Servers:** TVGuard uses Android's local `VpnService` interface solely on your device (`tun0`) to inspect DNS traffic and apply firewall rules locally. Traffic is never routed through remote TVGuard VPN servers.
- **No Advertising ID & Zero TVGuard Analytics:** TVGuard does **not** use the Android Advertising ID (`AD_ID`), third-party advertising SDKs, analytics SDKs, or remote crash-reporting telemetry.

---

## 2. Information Processed Strictly On-Device
TVGuard stores and processes the following data **exclusively on your device** inside private Android storage (`Room` SQLite and `DataStore`):

- **Configuration Preferences:** Your protection toggles (Ads, Trackers, Malware, App Firewall), selected DNS resolver, theme style, automatic startup/recovery flags, and filter update preferences.
- **Filter Lists & Custom Rules:** Downloaded public blocklists, custom allowlist/blocklist domains, and per-app domain rules.
- **Installed App Inventory (`QUERY_ALL_PACKAGES`):** TVGuard reads installed user and system package names, labels, icons, and Android UIDs locally solely to display the **Application Internet Firewall**, enforce local `VpnService` per-app allow/block/bypass routing, and attribute on-device DNS requests on Android 10+. Your installed app list never leaves your device.
- **Optional Local Activity Logs & Statistics:** When enabled, recent blocked/allowed domain queries (capped by your configured limit, default 5,000 entries) and aggregate block counters stay strictly on your device and can be cleared at any time.
- **1-Hour Trial & Local Entitlement Cache:** Local timestamps for the 1-hour free trial and cached Google Play entitlement identifiers.

---

## 3. Outbound Network Connections & Third-Party Services
TVGuard initiates encrypted HTTPS (`TLS`) connections only for the following user-requested or store-required operations:

1. **Encrypted DNS Resolution (DoH):** Permitted (non-blocked) DNS queries are forwarded over encrypted DNS-over-HTTPS directly from your device to your active DNS provider (such as AdGuard DNS, Cloudflare, Quad9, Mullvad, NextDNS, Control D, CleanBrowsing, Google Public DNS, or a custom DoH endpoint you enter). That upstream DNS provider receives the queried domain name and your IP address solely to resolve DNS requests under its own privacy policy. Queries blocked locally by TVGuard never leave your device.
2. **Blocklist Updates:** Enabled public or custom `https://` filter lists are downloaded directly from their upstream maintainers (such as StevenBlack, HaGeZi, OISD, AdGuard, and AdAway).
3. **Google Play Billing (In-App Purchases & Subscriptions):** If you choose to purchase **TVGuard Pro** (`tvguard_pro_lifetime`, `tvguard_pro_annual`, or `tvguard_pro_monthly`) or restore existing purchases after your 1-hour free trial, checkout is processed directly by **Google Play** (`com.android.billingclient:billing-ktx`). Google Play collects and processes **Purchase history** and Play Billing SDK **Diagnostics** (`transport-backend-cct`) over encrypted HTTPS under Google's Privacy Policy to complete transactions and verify active entitlements. TVGuard never accesses or stores your credit card or payment credentials.

---

## 4. Data Sharing & Retention
- **No Sale or Sharing of Personal Data:** Skystart Digital does not sell, rent, trade, or share user browsing history, DNS logs, or installed app lists with third parties.
- **User Control & Deletion:** You can disable Activity Logging, clear local DNS Activity Logs, or uninstall TVGuard at any time to permanently remove all on-device data. Active Google Play subscriptions can be managed or canceled anytime in your Google Play account settings.

---

## 5. Children's Privacy
TVGuard does not knowingly collect personal information from children under 13 (or the applicable age of digital consent in your jurisdiction).

---

## 6. Changes to This Policy & Contact
We may update this Privacy Policy from time to time to reflect app updates or legal requirements. Any changes will be posted on this page with an updated Effective Date.

For privacy questions or support, contact **Skystart Digital** at **hemanth.godavarthi.ece@gmail.com**.
