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

## The author’s own incident

[S1](documented-cases/autonomous-agents/my-monorepo.md) is a self-report outside the nine response records. Its sources were read on 29 December 2026.

- DannyBaanks, [issue 118331 in the Claude Code repository](https://github.com/anthropics/claude-code/issues/118331), opened 17 December 2026 in Mexico City (18 December UTC), with [the 19 December account of the second deletion](https://github.com/anthropics/claude-code/issues/118331#issuecomment-7875917502). The operator’s account of both deletions, the permission modes and the recovery.
- DannyBaanks, [issue 120560](https://github.com/anthropics/claude-code/issues/120560), 25 December 2026. The operator’s count of blocked commands, with its method and limits. It mentions one deletion where the earlier thread documents two, and S1 corrects its description of the ten blocks.

## A fraud test in Claude Desktop

[P2](documented-cases/privacy/umber-finch.md) is outside the nine response records. Its sources were read on 30 December 2026.

- Anthropic, [Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude). The provider’s account of the dates, scope, data collected, corrected versions and what it says it did not read. The page can change.
- DannyBaanks, [De-Umber Finch, findings](https://github.com/DannyBaanks/De-Umber-Finch/blob/main/docs/FINDINGS.md) and [package manifest](https://github.com/DannyBaanks/De-Umber-Finch/blob/main/docs/versiones.tsv) (column names in Spanish). Our own analysis, with its limits and corrections. It shows what the Linux code could do. It can’t show what was collected from a person.

## Practice guidance and exclusions

- [NIST AI RMF Playbook, MANAGE 4.1](https://airc.nist.gov/airmf-resources/playbook/manage/). Monitoring, appeals, recovery and change after deployment.
- [OWASP, Excessive Agency, LLM06 (2025)](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/). Guidance on how systems limit authority. Only the defensive principles are used here.
- [Anthropic, How we built our multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system). A team’s account of defining assignments for delegated work.
- US Equal Employment Opportunity Commission. [2022 complaint announcement](https://www.eeoc.gov/newsroom/eeoc-sues-itutorgroup-age-discrimination) and [2023 settlement announcement](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit). Used to explain an exclusion in the method. Neither contributes a case to the register.

## Policy comparison added in version 1.1

[Who does the safeguard protect?](research/who-does-the-safeguard-protect.md) examines a separate policy question. The original response register and its denominators are unchanged.

- Anthropic, [18 December 2026, rationale and internal exceptions](https://www.anthropic.com/news/expanding-safeguards-ai-research), [21 December launch, section on LLM pretraining](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) and [system card](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf). The launch description distinguishes the two public models. [Claude Help Center](https://support.claude.com/en/articles/16049681-why-claude-switched-models-in-your-conversation-with-opus-models) documents the user experience and feedback route.
- Anthropic, [internal Model 8 policy, redacted 16 December text, p. 2](https://assets.claude.com/cc7421e93110db606b0674a071fc50a947456496.pdf) and [21 December pilot results and footnotes](https://www.anthropic.com/news/piloting-a-speed-limit). Read the rule and subsequent changes together. The efficacy estimates are the provider’s own.
- [Anthropic’s proposal for independent evaluation](https://www.anthropic.com/news/policy-principles-embedded-evaluators) and [METR’s 22 December assessment, scope and model coverage](https://metr.org/blog/2026-12-22-anthropic-control-assessment/). Institutional context only. METR did not evaluate the comparison drawn here.
- [Stanford Encyclopedia of Philosophy, Paternalism, section 2](https://plato.stanford.edu/entries/paternalism/). Conceptual definition and mixed motives.
- [UK Competition and Markets Authority, AI Foundation Models technical update, paragraph 4.1 and figure 31](https://assets.publishing.service.gov.uk/media/661e5a4c7469198185bd3d62/AI_Foundation_Models_technical_update_report.pdf). Principles for evaluating access and choice, published in 2024.

## Voice interfaces and delegated action

[When the microphone becomes an execution channel](research/when-the-microphone-becomes-an-execution-channel.md) examines the distinction between speaking, steering and authorizing. The note separates product documentation, a circulated livestream clip whose outcome is unconfirmed, and a study of prompt-based programming that does not test infrastructure safety.

- OpenAI, [Introducing Skydive](https://openai.com/index/meet-skydive/) and [Using Skydive](https://help.openai.com/en/articles/20001745-using-skydive-on-mac-and-windows). Product descriptions and documentation of interaction behavior. These sources establish documented product behavior, not the safety or failure rate of every workflow.
- Loka Tech, [Do the Git Thing](https://techblog.loka.com/do-the-git-thing/). Secondary reconstruction of the xQc livestream episode and prior concerns. The circulated clip appears edited; the claimed restart is not confirmed by the available account. Treat this as an illustrative threat model, not a verified successful incident.
- Net Influencer, [xQc Vibe Codes Live as AI Companies Join Stream](https://www.netinfluencer.com/xqc-vibe-coding-live-show-ai-companies-join-stream/). Secondary reporting on public reactions and industry participation. Do not use it to attribute a specific engineering endorsement unless the original statement is independently verified.
- [Say What? Examining Text and Voice Input Modalities for Prompt-Based Programming](https://arxiv.org/abs/2607.05808). Study of 919 students. Its tasks concern introductory prompt-based programming, not computer control, production infrastructure or security. The findings support investigating transcript review, not a general claim that voice is unsafe.

### The opportunity to correct a draft

The [companion analysis](research/time-to-correct.md) in version 1.2 looks at what the worker could rely on before a correction. The original case register is unchanged.

- Levelt, W. J. M. (1983). [Monitoring and self-repair in speech](https://www.mpi.nl/world/materials/publications/Levelt/1983_Levelt.pdf). *Cognition*, 14, 41–104. See pp. 41–44 for the sequence of repair and the elicitation task. The observations concern speakers describing patterns.
- For the Riegel et al. study above, see the [full text, version 1](https://arxiv.org/html/2607.05808v1). Section 3 describes the transcription interface and how students chose their input method. Table 1 gives the group sizes. Section 4.1 reports the first-attempt analysis. The authors report exploratory tests with unadjusted p-values.
- W3C Web Accessibility Initiative. [Understanding WCAG 2.2 Success Criterion 3.3.4](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html). The web guidance describes alternative ways to prevent errors in certain significant submissions. The recommendation for voice agents is the author’s extension.

## Questions about power and review

[Who authorizes the auditor?](research/who-authorizes-the-auditor.md) is a philosophical essay accompanying the collection. Its scheduling dispute is fictional. These readings clarify the concepts used in the argument.

- *Stanford Encyclopedia of Philosophy*, [Russell’s Paradox, section 1](https://plato.stanford.edu/entries/russell-paradox/). The membership condition that yields a contradiction and the corresponding structure for a general relation.
- *Stanford Encyclopedia of Philosophy*, [Authority, section 1](https://plato.stanford.edu/entries/authority/) and [Political Legitimacy, section 1](https://plato.stanford.edu/entries/legitimacy/). Different accounts of the power to make decisions, the right to rule and the justification of authority. The application to agents and workplace scheduling is my own.

## Professional responsibility and public demonstrations

The [personal essay](research/what-i-owe-my-users.md) and [discussion of public demonstrations](research/when-hype-outruns-reasoning.md) draw on professional guidance. Their examples are fictional and the proposed exercise has no reported results.

- Association for Computing Machinery. [ACM Code of Ethics and Professional Conduct](https://www.acm.org/binaries/content/assets/about/acm-code-of-ethics-booklet.pdf), also in [Spanish](https://www.acm.org/binaries/content/assets/about/codigo-de-etica-y-conducta-profesional-de-acm.pdf). Sections 2.5 and 3.7 address assessment of risk and the changing duties of teams whose systems become part of society’s infrastructure. The introduction to section 3 includes informal influence in its discussion of leadership. These are professional ethics guidelines. They establish no finding about a particular person or product.
- National Institute of Standards and Technology. [AI Risk Management Framework Playbook, MAP 1.1 and 5.1](https://airc.nist.gov/airmf-resources/playbook/map/). Guidance on identifying the context of use and assessing the likelihood and magnitude of effects, including effects downstream. The comparison between two demonstration setups is this project’s proposal.

## Color and the meaning of a warning

- W3C. [Web Content Accessibility Guidelines 2.2, success criterion 1.4.1, Use of Color](https://www.w3.org/TR/WCAG22/#use-of-color) and [the accompanying explanation](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html). The criterion addresses reliance on color alone as a visual cue. The [essay](research/the-expanding-ouroboros.md) and [proposed exercise](resources/for-developers.md#what-does-the-button-mean) ask a further question about the recipient a person expected. The metaphor and the three dimensions of reality are the author’s proposal.

## Suggested citation

DannyBaanks (2026). *Trust Without Assumed Infallibility. Who can put things right after an automated decision?* Independent working paper, version 1.2. [Project repository](https://github.com/DannyBaanks/stop-using-ai-irresponsibly). When citing a particular revision, include the commit identifier. See [license and attribution](LICENSE).
