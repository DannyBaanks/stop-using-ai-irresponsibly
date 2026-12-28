# Reading list and source notes

[Paper](PAPER.md) · [Evidence register](documented-cases/README.md) · [Selection method](research/methodology.md)

Sources reviewed through 28 December 2026. Links lead to third-party publications. Each entry indicates what the source can establish. Several pages are maintained over time. Dates refer to publication or the event specified in the text. The case records preserve the distinction.

## Trust, responsibility and evaluation

- Lee, J. D. and See, K. A. (2004). [Trust in Automation. Designing for Appropriate Reliance](https://pubmed.ncbi.nlm.nih.gov/15151155/). *Human Factors*, 46(1), 50–80. Review of factors that shape reliance under uncertainty.
- Selbst, A. D. et al. (2019). [Fairness and Abstraction in Sociotechnical Systems](https://andrewselbst.com/wp-content/uploads/2019/10/selbst-et-al-fairness-and-abstraction-in-sociotechnical-systems.pdf). See the discussion of how the choice of system boundaries affects a fairness analysis.
- Elish, M. C. (2019). [Moral Crumple Zones](https://estsjournal.org/index.php/ests/article/view/260). *Engaging Science, Technology, and Society*, 5. Analysis of how people with limited control over an automated system may bear disproportionate blame.
- Raji, I. D. et al. (2020). [Closing the AI Accountability Gap](https://arxiv.org/abs/2001.00973). Framework for internal auditing and documentation across the life of an AI system.
- Buçinca, Z., Malaya, M. B. and Gajos, K. Z. (2021). [To Trust or to Think](https://www.eecs.harvard.edu/~kgajos/papers/2021/bucinca2021trust.shtml). See the reported experiment and the distinction between measured reliance and user preference.

## Case sources

| ID | Public record and locator | Evidentiary role |
| --- | --- | --- |
| A1 | [Jason Lemkin, SaaStr, first application retrospective](https://www.saastr.com/weve-now-shipped-3-vibe-coded-apps-to-production-heres-what-actually-worked-and-what-nearly-killed-us/) · [Replit, 21 July 2025, rollout](https://replit.com/blog/introducing-a-safer-way-to-vibe-code-with-replit-databases) · [Replit database documentation](https://docs.replit.com/features/data-and-storage/development-and-production) | Operator account, provider announcement and documented product behavior |
| A2 | [ABC News, interviews with the operator and provider](https://abcnews.com/GMA/News/rogue-ai-agent-haywire-tech-company-ceo-bullish/story?id=132473181) · [Jason Nelson, Decrypt, 28 April 2026](https://decrypt.co/365897/ai%E2%80%91agent%E2%80%91deletes%E2%80%91startup%E2%80%91database-9-seconds%E2%80%91founder%E2%80%91says) · [Railway, 29 April 2026, recovery and delayed deletion](https://blog.railway.com/p/your-ai-wants-to-nuke-your-database) | Reporting and provider account. Check the difference between restored service and reconciled reservations. |
| A3 | [OpenAI, 20 October 2026, first task and investigation](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/) | Provider disclosure, including what was still planned |
| E1 | [EPIC, 6 November 2019, complaint](https://epic.org/documents/in-re-hirevue/) · [HireVue, 12 January 2021, statement on visual analysis](https://www.hirevue.com/press-release/hirevue-leads-the-industry-with-commitment-to-transparent-and-ethical-use-of-ai-in-hiring) | A complainant and a provider describe different aspects of a disputed practice. |
| H1 | [US FDA, recall Z-0826-2022](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfRES/res.cfm?id=192285) | Regulator record. Check version, action, distribution and termination separately. |
| H2 | Gommers, J. et al. (2026). [MASAI trial, primary analysis](https://pubmed.ncbi.nlm.nih.gov/41620232/). *The Lancet*, 407, 505–514. DOI 10.1016/S0140-6736(25)02464-X. | Original randomized study. Numerical results here come from the published abstract. |
| J1 | [ACLU, plaintiff’s account](https://www.aclu.org/press-releases/civil-rights-advocates-achieve-the-nations-strongest-police-department-policy-on-facial-recognition-technology) · [Detroit Police Department, directive 307.5 §5.3](https://detroitmi.gov/sites/detroitmi.localhost/files/2024-06/307.5%20Facial%20Recognition%20Policy%20Approved_05302024.pdf) · [Williams v. City of Detroit, June 2024 agreement, ¶¶2–6](https://assets.aclu.org/live/uploads/2024/06/Final-Order-of-Dismissal-and-Settlement-Agreement.pdf) | Account of the arrest, text of the policy and terms of the settlement |
| D1 | [Ofqual and partners, executive summary](https://www.gov.uk/government/publications/evaluation-of-centre-assessment-grades-and-grading-gaps-in-summer-2020/grading-gaps-in-summer-2020-who-was-affected-by-differences-between-centre-assessment-grades-and-calculated-grades) · [Ofqual, reference code statement](https://www.gov.uk/government/news/code-used-to-calculate-qualification-grades-in-summer-2020) · UCAS [19 August](https://www.ucas.com/corporate/news-and-key-documents/news/ucas-receives-upgraded-centre-assessed-grades) and [11 September 2020](https://www.ucas.com/corporate/news-and-key-documents/news/students-supported-return-preferred-choices) | Results, implementation scope, then two different admissions populations |
| F1 | [New York State Department of Financial Services, March 2021, pp. 6–10](https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf) | Regulatory findings on complaints, underwriting, review and transparency |
| P1 | Garante per la protezione dei dati personali, [April 2023 requirements](https://www.garanteprivacy.it/home/docweb/-/docweb-display/docweb/9874751) and [28 April account of measures](https://www.garanteprivacy.it/web/guest/home/docweb/-/docweb-display/docweb/9881490) | An order and a later statement on the response, with an English rendering on the second page |

## Practice guidance and exclusions

- [NIST AI RMF Playbook, MANAGE 4.1](https://airc.nist.gov/airmf-resources/playbook/manage/). Monitoring, appeals, recovery and change after deployment.
- [OWASP, Excessive Agency, LLM06 (2025)](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/). Guidance on how systems limit authority. Only the defensive principles are used here.
- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system). A team’s account of defining assignments for delegated work.
- US Equal Employment Opportunity Commission. [2022 complaint announcement](https://www.eeoc.gov/newsroom/eeoc-sues-itutorgroup-age-discrimination) and [2023 settlement announcement](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit). Used to explain an exclusion in the method. Neither contributes a case to the register.

## Suggested citation

DannyBaanks (2026). *Trust Without Assumed Infallibility. Who can put things right after an automated decision?* Independent working paper, version 1.0. [Project repository](https://github.com/DannyBaanks/stop-using-ai-irresponsibly). When citing a particular revision, include the commit identifier. See [license and attribution](LICENSE).
