![BLACKARCH OPS | BlackArch Monero Installation Guide](file_0000000031b481f5812ed5374dd763ae.png)

<h1 align="center">BlackArch Monero Installation Guide</h1>

<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
<img alt="Linux" src="https://img.shields.io/badge/Linux-101015?style=for-the-badge&amp;logo=linux&amp;logoColor=E82127">
<img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127">
<img alt="Monero" src="https://img.shields.io/badge/Monero-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=monero">
<img alt="Privacy" src="https://img.shields.io/badge/Privacy-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
</p>

[Español](README.es.md) · [Official Monero downloads](https://www.getmonero.org/downloads/) · [Official Monero documentation](https://www.getmonero.org/resources/user-guides/)

An independent, preservation-first installation and verification guide for Monero on BlackArch Linux (Arch-based). **This revision has not been independently installation-tested.**

## Configuration map

| **MODULE** | **PURPOSE** | **SAFETY** |
|:---|:---|:---|
| **01 / Environment** | Inspect OS and installed Monero tools | Read-only |
| **02 / Packages** | Discover distribution packages | Read-only |
| **03 / Downloads** | Obtain official software | User-controlled |
| **04 / Verification** | Check release hashes and signatures | Read-only |
| **05 / Wallet** | Configure CLI or GUI wallet | Explicit user action |
| **06 / Node** | Choose local or remote node | Explicit user action |

## 1. Inspect the existing environment

```bash
cat /etc/os-release
uname -m
command -v monerod || true
command -v monero-wallet-cli || true
command -v monero-wallet-gui || true
pacman -Q monero monero-gui 2>/dev/null || true
```

Do not reinstall or overwrite an existing wallet or node merely to follow this guide.

## 2. Discover packages (read-only)

```bash
pacman -Ss '^monero' || true
pacman -Si monero 2>/dev/null || true
```

Check package origin, version, maintainer, and dependencies before installation. BlackArch uses Arch tooling, but package availability and naming can change. Avoid system-wide upgrades during active research.

## 3. Official software and authenticity

Get current CLI or GUI releases only from [getmonero.org/downloads](https://www.getmonero.org/downloads/). Follow current release-specific verification instructions and independently authenticate the signing key. For a downloaded archive:

```bash
sha256sum /path/to/downloaded-monero-archive
```

Compare against authenticated official release materials. A matching SHA-256 hash alone does not prove the authenticity of the source of the hash. Verify signatures where available. **Stop if verification fails; do not execute the archive.**

## 4. Wallet security

- Use verified software. Keep recovery seeds offline, never in screenshots or cloud notes.
- Never commit seeds, private keys, wallet files, passwords, or RPC credentials to GitHub.
- Test recovery safely before relying on a wallet for significant funds.
- Do not expose wallet RPC or node RPC to the public internet by default.
- Remote nodes introduce privacy and trust dependencies; local nodes consume storage, bandwidth, and compute.

## 5. Node selection and continuity

Before starting `monerod`, inspect free disk space, memory pressure, and active research workloads. Do not modify VPN, DNS, firewall, routes, services, or startup configuration without explicit approval.

## 6. Troubleshooting

Record Monero version, package source, exact error message, and verification results. Redact sensitive information from logs. Never paste a recovery seed into an issue.

## Scope and independence

BLACKARCH OPS is an independent research identity, not affiliated with or endorsed by Monero, BlackArch, or Arch Linux. Educational material, not financial advice. Check current upstream documentation before acting.
