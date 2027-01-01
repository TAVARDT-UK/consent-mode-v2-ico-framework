<p align="center">
  <a href="https://ag.tavardt.com/uk/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Consent Mode v2 & UK GDPR & PECR (ICO) Framework (`@tavardt-uk/consent-mode-v2-framework`)

[![CI](https://github.com/TAVARDT-UK/consent-mode-v2-ico-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-UK/consent-mode-v2-ico-framework/actions/workflows/ci.yml)
[![TAVARDT Web Validator](https://img.shields.io/badge/TAVARDT-Web%20Validator-1e00ff.svg)](https://tools.tavardt.com/uk/consent-mode-v2-checker/)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)](package.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

UK GDPR, Data Protection Act 2018, Privacy and Electronic Communications Regulations 2003 (PECR Reg. 6), and ICO Cookie Consent Guidance: zero-dependency JavaScript runtime + **`npx` CLI Auditor** + **GitHub Action**.

## Local Regulatory Requirements

" + "
".join(f"* {it}" for it in r['checklist_items']) + "

***

## 1. Audit your site in 5 seconds (CLI)

Zero cloning, zero dependencies:

```bash
npx @tavardt-uk/consent-mode-v2-framework https://ag.tavardt.com/uk/
```

### Sample terminal output

```text
==============================================================
  TAVARDT: Consent Mode v2 & UK GDPR & PECR (ICO) Auditor
==============================================================
  Target:  https://ag.tavardt.com/uk/
  Score:   [####################] 100/100 (Grade A+)
  Status:  COMPLIANT (>= 80)
--------------------------------------------------------------
  [OK]    consent default declaration present (+25 pts)
  [OK]    Execution order before GTM / gtag.js (+20 pts)
  [OK]    All 4 mandatory v2 signals set to "denied" (+25 pts)
  [OK]    ads_data_redaction & url_passthrough enabled (+10 pts)
  [OK]    No third-party pixels firing before consent (+15 pts)
  [OK]    UK GDPR & PECR (ICO) / Privacy notice reference detected (+5 pts)
--------------------------------------------------------------
  Web validator: https://tools.tavardt.com/uk/consent-mode-v2-checker/
==============================================================
```

### CLI Options (CI/CD & reporting ready)

* `--markdown`: outputs a clean table ready for Pull Requests, Notion, or client reports.
* `--json`: structured output for automation and monitoring.
* `--strict`: exits with code `1` if score < `80` (fails non-compliant deploys).

***

## 2. GitHub Actions Automation (PR Gate)

Add to `.github/workflows/consent-audit.yml`:

```yaml
name: Consent Mode v2 Audit
on: [push, pull_request]

jobs:
  consent-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-UK/consent-mode-v2-ico-framework@v1
        with:
          target: https://ag.tavardt.com/uk/
          strict: 'true'
          format: 'markdown'
```

***

## 3. Runtime Setup in `<head>`

Load `consent-mode-v2.js` strictly **before** Google Tag Manager or `gtag.js`:

```html
<script src="consent-mode-v2.js"></script>
```

### Declarative blocking for third-party pixels (`Meta`, `TikTok`, `Hotjar`, etc.)

Third-party pixels without native Consent Mode support must use `type="text/plain"` and `data-tavardt-consent`:

```html
<script type="text/plain" data-tavardt-consent="marketing">
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

### Browser / npm API (auto-persistence & TypeScript)

```javascript
window.tavardtUpdateConsent({
  marketing: true,
  analytics: true,
  preferences: false
});

const current = window.tavardtGetConsent();
window.tavardtResetConsent();
```

Or via npm / bundler (includes `index.d.ts`):

```bash
npm install @tavardt-uk/consent-mode-v2-framework
```

```ts
import TAVARDTConsent from '@tavardt-uk/consent-mode-v2-framework';

TAVARDTConsent.updateConsent({ marketing: true, analytics: true, preferences: false });
```

***

## 4. Automated Tests

```bash
npm test
```

***

## 5. Frequently Asked Questions (UK Legal & Technical FAQ)

### 1. Why must `analytics_storage` also start as `denied` under UK GDPR and PECR?

Under Regulation 6 of PECR and ICO Cookie Guidance, analytics cookies are not strictly necessary and require prior informed consent. Starting `analytics_storage` as `denied` ensures no analytics cookies are set before the visitor opts in.

### 2. Does Consent Mode v2 alone satisfy ICO rules on banner design?

No. While this runtime handles technical signal enforcement and script gating, your CMP UI must also present "Accept All" and "Reject All" with equal prominence on the first layer, with no pre-ticked boxes.

### 3. How are Meta, TikTok, or Hotjar scripts prevented from firing before consent?

Wrap non-Google scripts with `type="text/plain" data-tavardt-consent="marketing"` (or `"analytics"`). The auditor CLI also scans initial HTML to flag any unblocked third-party pixels.

### 4. How do UK users withdraw consent with the same ease as granting it?

Invoke `window.tavardtResetConsent()` from your persistent cookie settings trigger to wipe saved preferences and return all non-essential Consent Mode v2 signals to `denied`.

### 5. How can UK teams automate PECR and Consent Mode v2 checks before deploy?

Run `npx @tavardt-uk/consent-mode-v2-framework https://your-site.co.uk --strict` or add the GitHub Action to your deployment workflow.

***

## Useful Links

* **Free Web Validator (Browser):** https://tools.tavardt.com/uk/consent-mode-v2-checker/
* **Corporate Portal:** https://ag.tavardt.com/uk/
* **Technical Checklist:** [checklist.md](checklist.md)
* **Technical Contact:** https://ag.tavardt.com/uk/contact/

***

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
