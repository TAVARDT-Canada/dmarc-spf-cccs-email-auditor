<p align="center">
  <a href="https://ag.tavardt.com/ca/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# DMARC, SPF & DKIM Auditor (CCCS ITSP.40.065)

[![CI](https://github.com/TAVARDT-Canada/dmarc-spf-cccs-email-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Canada/dmarc-spf-cccs-email-auditor/actions/workflows/ci.yml)
[![TAVARDT Web Diagnostics](https://img.shields.io/badge/TAVARDT-Web%20Diagnostics-1e00ff.svg)](https://tools.tavardt.com/ca/dmarc-checker/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Canadian Centre for Cyber Security (CCCS ITSP.40.065) email authentication guidance (DMARC p=reject, SPF, DKIM) and CASL trust.

***

## 1. Technical & Anti-Spoofing Scope

Audits `v=DMARC1` (`p=reject`/`quarantine`/`rua`), `v=spf1` (`-all`), and public `DKIM` keys over DNS-over-HTTPS with zero external dependencies.

***

## 2. Quick Start (Zero-Dependency CLI)

```bash
python guardian.py your-domain.ca
python guardian.py your-domain.ca --selector google --markdown --strict
```

```text
============================================================================
  TAVARDT: DMARC, SPF & DKIM Auditor (CCCS ITSP.40.065)
============================================================================
  Domain: your-domain.ca
  Score:  [####################] 100/100 (Grade A+)
  Status: PROTECTED (>= 80)
============================================================================
```

***

## 3. GitHub Actions Automation (CI/CD)

```yaml
name: DMARC & SPF Audit
on: [push, pull_request]

jobs:
  email-auth:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Canada/dmarc-spf-cccs-email-auditor@v1
        with:
          target: your-domain.ca
          selector: "google"
          strict: "true"
          format: "markdown"
```

***

## 4. Automated Tests

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Frequently Asked Questions (Legal & Technical FAQ)

### 1. How does this align with CCCS ITSP.40.065?

CCCS ITSP.40.065 recommends SPF (`-all`), DKIM signing, and DMARC (`p=reject`) with `rua=` reporting to defend Canadian domains against spoofing.

### 2. Why does `+all` in SPF score 0 points?

`+all` explicitly permits any IP on the Internet to send email as your domain.

### 3. Are external dependencies required?

No. DNS queries run over HTTPS using Python standard library only.

### 4. How do I test Google Workspace or Microsoft 365 DKIM?

Pass `--selector google` or `--selector selector1`.

### 5. Can Canadian teams automate this in CI/CD?

Yes, using the GitHub Action with `strict: "true"`.

***

## Useful Links

* **Free Web Checker:** https://tools.tavardt.com/ca/dmarc-checker/
* **Corporate Portal:** https://ag.tavardt.com/ca/
* **Technical Contact:** https://ag.tavardt.com/ca/contact/

***

## License

Distributed under the MIT License. See [LICENSE](LICENSE).

© 2027 TAVARDT. All rights reserved.
