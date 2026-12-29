# UK GDPR, PECR & ICO Cookie Governance Checklist

**Regulatory Framework:** UK GDPR, Data Protection Act 2018, Privacy and Electronic Communications Regulations 2003 (PECR Reg. 6), and ICO Cookie Consent Guidance  
**Maintained by:** [TAVARDT United Kingdom](https://ag.tavardt.com/uk/)

---

## Mandatory Technical & Legal Controls

* **PECR Reg. 6 (Strict Prior Consent):** Non-essential cookies (including Google Analytics) must remain `denied` until explicit affirmative consent is given.
* **ICO Equal Prominence Rule:** "Reject All" must be as prominent as "Accept All" on the first layer without pre-ticked boxes or dark patterns.
* **Consent Mode v2 Signals:** Declare `ad_storage`, `ad_user_data`, `ad_personalization`, and `analytics_storage` as `denied` before GTM executes.
* **Third-Party Pixel Gating:** Defer Meta, TikTok, LinkedIn, and session-replay scripts with `type="text/plain" data-tavardt-consent="..."`.

---

## Online Diagnostic Tools

Validate your tag governance using TAVARDT diagnostics:

* [Consent Mode v2 & UK GDPR & PECR (ICO) Validator](https://tools.tavardt.com/uk/consent-mode-v2-checker/)
* [TAVARDT United Kingdom Diagnostic Portal](https://tools.tavardt.com/uk/)

---

## Specialized Advisory

For UK GDPR, PECR, and ICO compliance engineering in the United Kingdom, contact **[TAVARDT United Kingdom](https://ag.tavardt.com/uk/contact/)**.
