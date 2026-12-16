## Security Research

Responsible disclosure in open-source software. Reported vulnerabilities in Silverpeas (fixed in 6.4.9 unless noted):

| Severity | Advisory | Issue |
|---|---|---|
| Critical | [GHSA-58h6-2pcq-52p9](https://github.com/Silverpeas/Silverpeas-Core/security/advisories/GHSA-58h6-2pcq-52p9) | Unauthenticated account takeover via volatile token reuse in password change |
| Critical | [GHSA-56hg-wf7h-wjcc](https://github.com/Silverpeas/Silverpeas-Core/security/advisories/GHSA-56hg-wf7h-wjcc) | Unauthenticated password reset via empty secret-question answer |
| High | [GHSA-v88f-7cqg-f47w](https://github.com/Silverpeas/Silverpeas-Core/security/advisories/GHSA-v88f-7cqg-f47w) | Unauthenticated SSRF in AjaxServletRSS |
| Moderate | [GHSA-xg4w-p72x-72wq](https://github.com/Silverpeas/Silverpeas-Core/security/advisories/GHSA-xg4w-p72x-72wq) | Unauthenticated attachment read via ImageDisplay |
| Moderate | [GHSA-r9fj-w9jm-v24v](https://github.com/Silverpeas/Silverpeas-Core/security/advisories/GHSA-r9fj-w9jm-v24v) | Cross-user personal calendar read |
| Moderate | [GHSA-hfmm-vfgq-fpgq](https://github.com/Silverpeas/Silverpeas-Core/security/advisories/GHSA-hfmm-vfgq-fpgq) | Blind SSRF via synchronized calendar externalUrl |
| Moderate | [GHSA-3qph-f8g3-q866](https://github.com/Silverpeas/Silverpeas-Core/security/advisories/GHSA-3qph-f8g3-q866) | Cross-user notification-address delete/update/reassign |
| Moderate | [GHSA-v7m9-grmr-v5r3](https://github.com/Silverpeas/Silverpeas-Core/security/advisories/GHSA-v7m9-grmr-v5r3) | Cross-user POPUP notification read/delete (fix in 6.5) |
| Low | [GHSA-8m7r-74mx-jmwm](https://github.com/Silverpeas/Silverpeas-Core/security/advisories/GHSA-8m7r-74mx-jmwm) | Reader can rate invisible/draft contribution |
