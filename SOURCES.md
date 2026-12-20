[🏠 Главная](README.md) › 📚 Источники

# 📚 Источники

Все источники, на которые ссылаются материалы проекта, сгруппированы по типу. В колонке «Разделы» числа обозначают темы из раздела [«Угрозы»](threats/README.md). Для других разделов указаны названия тем.

> [!NOTE]
> **Как проверять.** Предпочтение отдаётся первоисточникам: стандартам, официальным отчётам, сообщениям госорганов и самих пострадавших компаний. СМИ и вторичные источники используются, только если первоисточник недоступен или не содержит нужных данных. Доступность ссылок по угрозам проверялась в ноябре 2026 года.
>
> Некоторые сайты (FBI, FCC, GAO, SEC, Senate.gov, NSA, NY DFS, Medium, Cloudflare, Coinbase, Uber, Computer Weekly) блокируют автоматические запросы, но открываются в обычном браузере. Сайты ФСТЭК могут быть недоступны из-за рубежа.

**Навигация:** [Российские нормативные документы и организации](#российские-нормативные-документы-и-организации) · [MITRE: ATT&CK, ATLAS, CWE](#mitre-attck-atlas-cwe) · [NIST](#nist) · [OWASP](#owasp) · [Отчёты об угрозах](#отчёты-об-угрозах) · [Госорганы и правоохранители](#госорганы-и-правоохранители) · [Компании (официальные разборы и документация)](#компании-официальные-разборы-и-документация) · [Исследования и независимые источники](#исследования-и-независимые-источники) · [СМИ](#сми) · [Защищённые операционные системы](#защищённые-операционные-системы)

---

## Российские нормативные документы и организации

| Источник | Разделы |
|---|:-:|
| [Банк данных угроз ФСТЭК России](https://bdu.fstec.ru/threat) | [обзор](threats/README.md) |
| [Банк России: Информационная безопасность и противодействие мошенничеству](https://www.cbr.ru/information_security/) | [2](threats/02-social-engineering.md) |
| [ГОСТ Р 50922-2006. Защита информации. Основные термины и определения](https://docs.cntd.ru/document/1200058320) | [обзор](threats/README.md), [0](threats/00-basics.md) |
| [ГОСТ Р 51275-2006. Факторы, воздействующие на информацию](https://docs.cntd.ru/document/1200057516) | [обзор](threats/README.md), [12](threats/12-physical.md) |
| [Методика оценки угроз безопасности информации, ФСТЭК России, 05.02.2021](https://www.consultant.ru/document/cons_doc_LAW_378330/) | [обзор](threats/README.md), [0](threats/00-basics.md) |

## MITRE: ATT&CK, ATLAS, CWE

| Источник | Разделы |
|---|:-:|
| [Credential Access (TA0006)](https://attack.mitre.org/tactics/TA0006/) | [3](threats/03-credentials.md), [8](threats/08-apt.md) |
| [G0007](https://attack.mitre.org/groups/G0007/) | [8](threats/08-apt.md) |
| [MITRE ATLAS](https://atlas.mitre.org/) | [11](threats/11-ai.md) |
| [MITRE ATT&CK](https://attack.mitre.org/) | [8](threats/08-apt.md) |
| [MITRE ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) | [8](threats/08-apt.md) |
| [MITRE ATT&CK. Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) | [обзор](threats/README.md), [8](threats/08-apt.md) |
| [MITRE ATT&CK: Cloud Matrix](https://attack.mitre.org/matrices/enterprise/cloud/) | [9](threats/09-cloud.md) |
| [MITRE ATT&CK: Groups](https://attack.mitre.org/groups/) | [8](threats/08-apt.md) |
| [MITRE ATT&CK: Initial Access (TA0001)](https://attack.mitre.org/tactics/TA0001/) | [1](threats/01-malware.md), [8](threats/08-apt.md) |
| [MITRE ATT&CK: Mobile Matrix](https://attack.mitre.org/matrices/mobile/) | [10](threats/10-mobile-iot.md) |
| [MITRE ATT&CK: T1040 Network Sniffing](https://attack.mitre.org/techniques/T1040/) | [4](threats/04-network.md) |
| [MITRE ATT&CK: T1059 Command and Scripting Interpreter](https://attack.mitre.org/techniques/T1059/) | [1](threats/01-malware.md) |
| [MITRE ATT&CK: T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/) | [3](threats/03-credentials.md) |
| [MITRE ATT&CK: T1091 Replication Through Removable Media](https://attack.mitre.org/techniques/T1091/) | [12](threats/12-physical.md) |
| [MITRE ATT&CK: T1110 Brute Force](https://attack.mitre.org/techniques/T1110/) | [3](threats/03-credentials.md) |
| [MITRE ATT&CK: T1189 Drive-by Compromise](https://attack.mitre.org/techniques/T1189/) | [2](threats/02-social-engineering.md) |
| [MITRE ATT&CK: T1190 Exploit Public-Facing Application](https://attack.mitre.org/techniques/T1190/) | [4](threats/04-network.md), [5](threats/05-web.md), [6](threats/06-supply-chain.md) |
| [MITRE ATT&CK: T1195 Supply Chain Compromise](https://attack.mitre.org/techniques/T1195/) | [6](threats/06-supply-chain.md) |
| [MITRE ATT&CK: T1199 Trusted Relationship](https://attack.mitre.org/techniques/T1199/) | [6](threats/06-supply-chain.md) |
| [MITRE ATT&CK: T1200 Hardware Additions](https://attack.mitre.org/techniques/T1200/) | [12](threats/12-physical.md) |
| [MITRE ATT&CK: T1486 Data Encrypted for Impact](https://attack.mitre.org/techniques/T1486/) | [1](threats/01-malware.md) |
| [MITRE ATT&CK: T1498 Network Denial of Service](https://attack.mitre.org/techniques/T1498/) | [4](threats/04-network.md) |
| [MITRE ATT&CK: T1530 Data from Cloud Storage](https://attack.mitre.org/techniques/T1530/) | [9](threats/09-cloud.md) |
| [MITRE ATT&CK: T1539 Steal Web Session Cookie](https://attack.mitre.org/techniques/T1539/) | [3](threats/03-credentials.md) |
| [MITRE ATT&CK: T1552 Unsecured Credentials](https://attack.mitre.org/techniques/T1552/) | [9](threats/09-cloud.md) |
| [MITRE ATT&CK: T1557 Adversary-in-the-Middle](https://attack.mitre.org/techniques/T1557/) | [3](threats/03-credentials.md), [4](threats/04-network.md) |
| [MITRE ATT&CK: T1566 Phishing](https://attack.mitre.org/techniques/T1566/) | [2](threats/02-social-engineering.md) |
| [MITRE ATT&CK: T1598 Phishing for Information](https://attack.mitre.org/techniques/T1598/) | [2](threats/02-social-engineering.md) |
| [MITRE ATT&CK: T1621 Multi-Factor Authentication Request Generation](https://attack.mitre.org/techniques/T1621/) | [3](threats/03-credentials.md) |
| [MITRE CWE: CWE-352 CSRF](https://cwe.mitre.org/data/definitions/352.html) | [5](threats/05-web.md) |
| [MITRE CWE: CWE-79 XSS](https://cwe.mitre.org/data/definitions/79.html) | [5](threats/05-web.md) |
| [MITRE CWE: CWE-89 SQL Injection](https://cwe.mitre.org/data/definitions/89.html) | [5](threats/05-web.md) |
| [MITRE CWE: CWE-918 SSRF](https://cwe.mitre.org/data/definitions/918.html) | [5](threats/05-web.md) |
| [T1078.001](https://attack.mitre.org/techniques/T1078/001/) | [3](threats/03-credentials.md) |
| [T1078.004](https://attack.mitre.org/techniques/T1078/004/) | [9](threats/09-cloud.md) |
| [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | [3](threats/03-credentials.md) |
| [T1110.002](https://attack.mitre.org/techniques/T1110/002/) | [3](threats/03-credentials.md) |
| [T1110.003](https://attack.mitre.org/techniques/T1110/003/) | [3](threats/03-credentials.md) |
| [T1110.004](https://attack.mitre.org/techniques/T1110/004/) | [3](threats/03-credentials.md) |
| [T1111](https://attack.mitre.org/techniques/T1111/) | [3](threats/03-credentials.md) |
| [T1195.001](https://attack.mitre.org/techniques/T1195/001/) | [6](threats/06-supply-chain.md) |
| [T1195.002](https://attack.mitre.org/techniques/T1195/002/) | [6](threats/06-supply-chain.md) |
| [T1195.003](https://attack.mitre.org/techniques/T1195/003/) | [6](threats/06-supply-chain.md) |
| [T1451 (Mobile)](https://attack.mitre.org/techniques/T1451/) | [3](threats/03-credentials.md) |
| [T1485 Data Destruction](https://attack.mitre.org/techniques/T1485/) | [1](threats/01-malware.md) |
| [T1490 Inhibit System Recovery](https://attack.mitre.org/techniques/T1490/) | [1](threats/01-malware.md) |
| [T1496](https://attack.mitre.org/techniques/T1496/) | [9](threats/09-cloud.md) |
| [T1499 Endpoint Denial of Service](https://attack.mitre.org/techniques/T1499/) | [4](threats/04-network.md) |
| [T1552.001](https://attack.mitre.org/techniques/T1552/001/) | [9](threats/09-cloud.md) |
| [T1552.005](https://attack.mitre.org/techniques/T1552/005/) | [9](threats/09-cloud.md) |
| [T1595 Active Scanning](https://attack.mitre.org/techniques/T1595/) | [4](threats/04-network.md) |
| [TA0002](https://attack.mitre.org/tactics/TA0002/) | [8](threats/08-apt.md) |
| [TA0003](https://attack.mitre.org/tactics/TA0003/) | [8](threats/08-apt.md) |
| [TA0004](https://attack.mitre.org/tactics/TA0004/) | [8](threats/08-apt.md) |
| [TA0005](https://attack.mitre.org/tactics/TA0005/) | [8](threats/08-apt.md) |
| [TA0007](https://attack.mitre.org/tactics/TA0007/) | [8](threats/08-apt.md) |
| [TA0008](https://attack.mitre.org/tactics/TA0008/) | [8](threats/08-apt.md) |
| [TA0009](https://attack.mitre.org/tactics/TA0009/) | [8](threats/08-apt.md) |
| [TA0010](https://attack.mitre.org/tactics/TA0010/) | [8](threats/08-apt.md) |
| [TA0011](https://attack.mitre.org/tactics/TA0011/) | [8](threats/08-apt.md) |
| [TA0040](https://attack.mitre.org/tactics/TA0040/) | [8](threats/08-apt.md) |
| [TA0042](https://attack.mitre.org/tactics/TA0042/) | [8](threats/08-apt.md) |
| [TA0043](https://attack.mitre.org/tactics/TA0043/) | [8](threats/08-apt.md) |

## NIST

| Источник | Разделы |
|---|:-:|
| [NIST AI 100-2 E2025. Adversarial Machine Learning: A Taxonomy and Terminology](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) | [11](threats/11-ai.md) |
| [NIST Glossary](https://csrc.nist.gov/glossary) | [0](threats/00-basics.md) |
| [NIST Glossary: Advanced Persistent Threat](https://csrc.nist.gov/glossary/term/advanced_persistent_threat) | [8](threats/08-apt.md) |
| [NIST SP 800-12 Rev. 1. An Introduction to Information Security](https://csrc.nist.gov/pubs/sp/800/12/r1/final) | [обзор](threats/README.md), [0](threats/00-basics.md) |
| [NIST SP 800-161 Rev. 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) | [6](threats/06-supply-chain.md) |
| [NIST SP 800-30 Rev. 1. Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) | [0](threats/00-basics.md) |
| [NIST SP 800-34 Rev. 1. Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) | [13](threats/13-non-malicious.md) |
| [NIST SP 800-63B-4. Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) | [3](threats/03-credentials.md) |
| [NVD: CVE-2017-5638](https://nvd.nist.gov/vuln/detail/CVE-2017-5638) | [5](threats/05-web.md) |
| [NVD: CVE-2021-44228 (Log4Shell)](https://nvd.nist.gov/vuln/detail/CVE-2021-44228) | [6](threats/06-supply-chain.md) |
| [NVD: CVE-2024-3094 (xz)](https://nvd.nist.gov/vuln/detail/CVE-2024-3094) | [6](threats/06-supply-chain.md) |

## OWASP

| Источник | Разделы |
|---|:-:|
| [Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) | [5](threats/05-web.md) |
| [Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) | [5](threats/05-web.md) |
| [Cryptographic Failures](https://owasp.org/Top10/2025/A04_2025-Cryptographic_Failures/) | [5](threats/05-web.md) |
| [Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) | [5](threats/05-web.md) |
| [Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/) | [5](threats/05-web.md) |
| [Mishandling of Exceptional Conditions](https://owasp.org/Top10/2025/A10_2025-Mishandling_of_Exceptional_Conditions/) | [5](threats/05-web.md) |
| [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/) | [5](threats/05-web.md) |
| [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) | [5](threats/05-web.md) |
| [OWASP Internet of Things Project](https://owasp.org/www-project-internet-of-things/) | [10](threats/10-mobile-iot.md) |
| [OWASP LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) | [11](threats/11-ai.md) |
| [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/) | [10](threats/10-mobile-iot.md) |
| [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/) | [11](threats/11-ai.md) |
| [OWASP Top 10:2025](https://owasp.org/Top10/2025/) | [5](threats/05-web.md) |
| [Security Logging and Alerting Failures](https://owasp.org/Top10/2025/A09_2025-Security_Logging_and_Alerting_Failures/) | [5](threats/05-web.md) |
| [Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) | [5](threats/05-web.md) |
| [Software or Data Integrity Failures](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/) | [5](threats/05-web.md) |
| [Software Supply Chain Failures](https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/) | [5](threats/05-web.md) |

## Отчёты об угрозах

| Источник | Разделы |
|---|:-:|
| [Cloud Security Alliance: Top Threats to Cloud Computing 2024](https://cloudsecurityalliance.org/artifacts/top-threats-to-cloud-computing-2024) | [9](threats/09-cloud.md) |
| [ENISA Threat Landscape 2025](https://www.enisa.europa.eu/publications/enisa-threat-landscape-2025) | [обзор](threats/README.md), [1](threats/01-malware.md), [2](threats/02-social-engineering.md) |
| [Help Net Security: Verizon DBIR 2026](https://www.helpnetsecurity.com/2026/05/25/lessons-from-verizon-dbir-2026-findings/) | [11](threats/11-ai.md) |
| [Verizon Data Breach Investigations Report](https://www.verizon.com/business/resources/reports/dbir/) | [обзор](threats/README.md), [13](threats/13-non-malicious.md) |

## Госорганы и правоохранители

| Источник | Разделы |
|---|:-:|
| [CISA #StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide) | [1](threats/01-malware.md) |
| [CISA AA20-352A: SolarWinds](https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-352a) | [6](threats/06-supply-chain.md) |
| [CISA AA24-038A: Volt Typhoon](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-038a) | [8](threats/08-apt.md) |
| [CISA ICS Alert: Cyber-Attack Against Ukrainian Critical Infrastructure](https://www.cisa.gov/news-events/ics-alerts/ir-alert-h-16-056-01) | [8](threats/08-apt.md) |
| [CISA, NIST: Defending Against Software Supply Chain Attacks](https://www.cisa.gov/resources-tools/resources/defending-against-software-supply-chain-attacks) | [6](threats/06-supply-chain.md) |
| [CISA, NSA, FBI, MS-ISAC: Phishing Guidance: Stopping the Attack Cycle at Phase One](https://www.cisa.gov/resources-tools/resources/phishing-guidance-stopping-attack-cycle-phase-one) | [2](threats/02-social-engineering.md) |
| [CISA: Apache Log4j Vulnerability Guidance](https://www.cisa.gov/news-events/news/apache-log4j-vulnerability-guidance) | [6](threats/06-supply-chain.md) |
| [CISA: Avoiding Social Engineering and Phishing Attacks](https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks) | [2](threats/02-social-engineering.md) |
| [CISA: Defining Insider Threats](https://www.cisa.gov/topics/physical-security/insider-threat-mitigation/defining-insider-threats) | [7](threats/07-insiders.md) |
| [CISA: Heightened DDoS Threat Posed by Mirai and Other Botnets](https://www.cisa.gov/news-events/alerts/2016/10/14/heightened-ddos-threat-posed-mirai-and-other-botnets) | [4](threats/04-network.md) |
| [CISA: Implementing Phishing-Resistant MFA](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf) | [3](threats/03-credentials.md) |
| [CISA: Indicators Associated With WannaCry Ransomware](https://www.cisa.gov/news-events/alerts/2017/05/12/indicators-associated-wannacry-ransomware) | [1](threats/01-malware.md) |
| [CISA: Insider Threat Mitigation Guide](https://www.cisa.gov/resources-tools/resources/insider-threat-mitigation-guide) | [7](threats/07-insiders.md) |
| [CISA: Kaseya VSA Supply-Chain Ransomware Attack](https://www.cisa.gov/news-events/news/kaseya-ransomware-attack-guidance-affected-msps-and-their-customers) | [6](threats/06-supply-chain.md) |
| [CISA: Petya Ransomware (TA17-181A)](https://www.cisa.gov/news-events/alerts/2017/07/01/petya-ransomware) | [1](threats/01-malware.md) |
| [CISA: Physical Security](https://www.cisa.gov/topics/physical-security) | [12](threats/12-physical.md) |
| [CISA: Remediating Networks Affected by the SolarWinds and Active Directory/M365 Compromise](https://www.cisa.gov/news-events/news/remediating-networks-affected-solarwinds-and-active-directorym365-compromise) | [6](threats/06-supply-chain.md) |
| [CISA: The Attack on Colonial Pipeline](https://www.cisa.gov/news-events/news/attack-colonial-pipeline-what-weve-learned-what-weve-done-over-past-two-years) | [1](threats/01-malware.md) |
| [CISA: Understanding and Responding to DDoS Attacks](https://www.cisa.gov/resources-tools/resources/understanding-and-responding-distributed-denial-service-attacks) | [4](threats/04-network.md) |
| [CISA: xz Utils](https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094) | [6](threats/06-supply-chain.md) |
| [ETSI: Consumer IoT Security (EN 303 645)](https://www.etsi.org/technologies/consumer-iot-security) | [10](threats/10-mobile-iot.md) |
| [Europol: World's most dangerous malware EMOTET disrupted](https://www.europol.europa.eu/media-press/newsroom/news/world%E2%80%99s-most-dangerous-malware-emotet-disrupted-through-global-action) | [1](threats/01-malware.md) |
| [FBI IC3 PSA (май 2025)](https://www.ic3.gov/PSA/2025/PSA250515) | [11](threats/11-ai.md) |
| [FBI IC3 PSA250123: North Korean IT Workers](https://www.ic3.gov/PSA/2025/PSA250123) | [7](threats/07-insiders.md) |
| [FBI: Business Email Compromise](https://www.fbi.gov/how-we-can-help-you/scams-and-safety/common-frauds-and-scams/business-email-compromise) | [2](threats/02-social-engineering.md) |
| [FCC: Juice Jacking](https://www.fcc.gov/juice-jacking-tips-to-avoid-it) | [10](threats/10-mobile-iot.md) |
| [NSA: Mobile Device Best Practices](https://media.defense.gov/2020/Jul/28/2002465535/-1/-1/0/MOBILE_DEVICE_BEST_PRACTICES_FINAL_V3%20-%20COPY.PDF) | [10](threats/10-mobile-iot.md) |
| [NY DFS: Twitter Investigation Report](https://www.dfs.ny.gov/Twitter_Report) | [2](threats/02-social-engineering.md) |
| [SolarWinds Form 8-K (SEC, 14.12.2020)](https://www.sec.gov/Archives/edgar/data/1739942/000162828020017451/swi-20201214.htm) | [6](threats/06-supply-chain.md) |
| [US DOJ: Former Seattle tech worker convicted](https://www.justice.gov/usao-wdwa/pr/former-seattle-tech-worker-convicted-wire-fraud-and-computer-intrusions) | [5](threats/05-web.md) |
| [US DOJ: Two Former Twitter Employees and a Saudi National Charged](https://www.justice.gov/opa/pr/two-former-twitter-employees-and-saudi-national-charged-acting-illegal-agents-saudi-arabia) | [7](threats/07-insiders.md) |
| [US GAO: Actions Taken by Equifax (GAO-18-559)](https://www.gao.gov/products/gao-18-559) | [5](threats/05-web.md) |
| [Сенат США: показания CEO Colonial Pipeline об отсутствии MFA](https://www.hsgac.senate.gov/media/reps/portman-presses-president-and-ceo-of-colonial-pipeline-on-gaps-in-cybersecurity-practices/) | [1](threats/01-malware.md) |

## Компании (официальные разборы и документация)

| Источник | Разделы |
|---|:-:|
| [Apple: App security on a Mac](https://support.apple.com/guide/deployment/app-security-on-a-mac-dep323ab8aa3/web) | [macOS](threats/macos-malware.md) |
| [Apple: Safely open apps on your Mac](https://support.apple.com/en-us/102445) | [macOS](threats/macos-malware.md) |
| [ESET: DazzleSpy](https://welivesecurity.com/2022/01/25/watering-hole-deploys-new-macos-malware-dazzlespy-asia/) | [macOS](threats/macos-malware.md) |
| [ESET: цепочка поставок 3CX](https://welivesecurity.com/2023/04/20/linux-malware-strengthens-links-lazarus-3cx-supply-chain-attack) | [macOS](threats/macos-malware.md) |
| [Malwarebytes: Atomic Stealer и поддельные обновления](https://malwarebytes.com/blog/threat-intel/2023/11/atomic-stealer-distributed-to-mac-users-via-fake-browser-updates/) | [macOS](threats/macos-malware.md) |
| [Malwarebytes: Atomic Stealer и вредоносная реклама](https://malwarebytes.com/blog/threat-intel/2023/09/atomic-macos-stealer-delivered-via-malvertising/) | [macOS](threats/macos-malware.md) |
| [Red Canary: Silver Sparrow](https://redcanary.com/blog/clipping-silver-sparrows-wings/) | [macOS](threats/macos-malware.md) |
| [Unit 42: KeRanger](https://unit42.paloaltonetworks.com/new-os-x-ransomware-keranger-infected-transmission-bittorrent-client-installer/) | [macOS](threats/macos-malware.md) |
| [23andMe: Addressing Data Security Concerns](https://blog.23andme.com/articles/addressing-data-security-concerns) | [3](threats/03-credentials.md) |
| [Apple: About Lockdown Mode](https://support.apple.com/en-us/105120) | [10](threats/10-mobile-iot.md), [macOS](threats/macos-malware.md) |
| [AWS: Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) | [9](threats/09-cloud.md) |
| [Cloudflare Learning Center (на русском)](https://www.cloudflare.com/ru-ru/learning/) | [4](threats/04-network.md) |
| [Cloudflare: Что такое DDoS-атака?](https://www.cloudflare.com/ru-ru/learning/ddos/what-is-a-ddos-attack/) | [4](threats/04-network.md) |
| [Cloudflare: Что такое атака «человек посередине»?](https://www.cloudflare.com/ru-ru/learning/security/threats/man-in-the-middle-attack/) | [4](threats/04-network.md) |
| [Cloudflare: Что такое отравление кеша DNS?](https://www.cloudflare.com/ru-ru/learning/dns/dns-cache-poisoning/) | [4](threats/04-network.md) |
| [Coinbase: Protecting Our Customers — Standing Up to Extortionists](https://www.coinbase.com/blog/protecting-our-customers-standing-up-to-extortionists) | [7](threats/07-insiders.md) |
| [CrowdStrike: Falcon Update for Windows Hosts — Technical Details](https://www.crowdstrike.com/en-us/blog/falcon-update-for-windows-hosts-technical-details/) | [13](threats/13-non-malicious.md) |
| [GitHub Blog: February 28th DDoS Incident Report](https://github.blog/news-insights/company-news/ddos-incident-report/) | [4](threats/04-network.md) |
| [GitLab: Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/) | [13](threats/13-non-malicious.md) |
| [Google Cloud / Mandiant: UNC5537 Targets Snowflake Customer Instances](https://cloud.google.com/blog/topics/threat-intelligence/unc5537-snowflake-data-theft-extortion) | [3](threats/03-credentials.md), [9](threats/09-cloud.md) |
| [Lockheed Martin: Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html) | [8](threats/08-apt.md) |
| [Microsoft Security Bulletin MS17-010](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010) | [1](threats/01-malware.md) |
| [Microsoft. Threat Modeling Tool: STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) | [обзор](threats/README.md) |
| [Microsoft: AiTM phishing campaign](https://www.microsoft.com/en-us/security/blog/2022/07/12/from-cookie-theft-to-bec-attackers-use-aitm-phishing-sites-as-entry-point-to-further-financial-fraud/) | [3](threats/03-credentials.md) |
| [Microsoft: Helping our customers through the CrowdStrike outage](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/) | [13](threats/13-non-malicious.md) |
| [Microsoft: Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility) | [9](threats/09-cloud.md) |
| [MSRC: Microsoft mitigated exposure of internal information](https://msrc.microsoft.com/blog/2023/09/microsoft-mitigated-exposure-of-internal-information-in-a-storage-account-due-to-overly-permissive-sas-token/) | [9](threats/09-cloud.md) |
| [Securelist: Operation Triangulation (рус.)](https://securelist.ru/operation-triangulation/107001/) | [8](threats/08-apt.md) |
| [Securelist: The last (?) secret of Operation Triangulation](https://securelist.com/operation-triangulation-the-last-hardware-mystery/111669/) | [8](threats/08-apt.md) |
| [SLSA: Supply-chain Levels for Software Artifacts](https://slsa.dev/) | [6](threats/06-supply-chain.md) |
| [Uber Newsroom: Security update](https://www.uber.com/newsroom/security-update/) | [3](threats/03-credentials.md) |
| [Wiz: 38TB of data accidentally exposed](https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers) | [9](threats/09-cloud.md) |

## Исследования и независимые источники

| Источник | Разделы |
|---|:-:|
| [Objective-See: Silver Sparrow](https://objective-see.org/blog/blog_0x6B.html) | [macOS](threats/macos-malware.md) |
| [Objective-See: заражённое приложение 3CX](https://objective-see.org/blog/blog_0x73.html) | [macOS](threats/macos-malware.md) |
| [Alex Birsan: Dependency Confusion](https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610) | [6](threats/06-supply-chain.md) |
| [Amnesty International: Forensic Methodology Report (Pegasus)](https://www.amnesty.org/en/latest/research/2021/07/forensic-methodology-report-how-to-catch-nso-groups-pegasus/) | [10](threats/10-mobile-iot.md) |
| [CERT/SEI Carnegie Mellon: Common Sense Guide to Mitigating Insider Threats, 7th ed.](https://insights.sei.cmu.edu/library/common-sense-guide-to-mitigating-insider-threats-seventh-edition/) | [7](threats/07-insiders.md) |
| [Citizen Lab: FORCEDENTRY](https://citizenlab.ca/2021/09/forcedentry-nso-group-imessage-zero-click-exploit-captured-in-the-wild/) | [10](threats/10-mobile-iot.md) |
| [David Bianco: The Pyramid of Pain](https://detect-respond.blogspot.com/2013/03/the-pyramid-of-pain.html) | [8](threats/08-apt.md) |
| [Have I Been Pwned](https://haveibeenpwned.com/) | [3](threats/03-credentials.md) |
| [RIPE NCC: YouTube Hijacking — A RIPE NCC RIS case study](https://www.ripe.net/about-us/news/youtube-hijacking-a-ripe-ncc-ris-case-study/) | [4](threats/04-network.md) |
| [Security Affairs: оценка Kaseya](https://securityaffairs.com/119759/cyber-crime/kaseya-attack-impacted-1500-businesses.html) | [6](threats/06-supply-chain.md) |
| [Simon Willison: Prompt injection attacks against GPT-3 (2022)](https://simonwillison.net/2022/Sep/12/prompt-injection/) | [11](threats/11-ai.md) |
| [Tischer et al. Users Really Do Plug in USB Drives They Find (IEEE S&P 2016)](https://zakird.com/papers/usb.pdf) | [12](threats/12-physical.md) |
| [Сообщение Андреса Фройнда в рассылке oss-security](https://www.openwall.com/lists/oss-security/2024/03/29/4) | [6](threats/06-supply-chain.md) |

## Защищённые операционные системы

**Содержание раздела** · [Обзор](#обзор-операционных-систем) · [GrapheneOS и KasperskyOS](#grapheneos-и-kasperskyos) · [Windows](#защищённые-варианты-windows) · [Kali Linux](#kali-linux) · [Российские ОС](#российские-ос-debian-и-ubuntu) · [Сроки обновления](#сроки-обновления-ос) · [Сравнение редакций](#сравнение-редакций-ос) · [Сборки РЕД ОС](#даты-сборки-ред-ос) · [Сборки всех ОС](#сборки-исправленных-пакетов)

### Обзор операционных систем

| Источник | Разделы |
|---|:-:|
| **Astra Linux Special Edition** — [Варианты применения](https://astralinux.ru/products/astra-linux-special-edition/) · [Доступ по меткам](https://docs.astralinux.ru/latest/szi/szi/mac/) · [Ограничения для администратора](https://docs.astralinux.ru/latest/szi/szi/mic/) | [Защита · ОС](protection/secure-os.md#российские-ос) |
| **РЕД ОС 8** — [Настройки после установки](https://redos.red-soft.ru/base/redos-8_0/8_0-install/8_0-after-install/) · [Проверка программ при запуске](https://redos.red-soft.ru/base/redos-8_0/8_0-security/8_0-ima-gost/) | [Защита · ОС](protection/secure-os.md#российские-ос) |
| **Альт СП** — [Варианты установки и встроенные средства защиты](https://www.basealt.ru/altsp) | [Защита · ОС](protection/secure-os.md#российские-ос) |
| **ОС Аврора** — [Поддерживаемые устройства](https://auroraos.ru/devices) · [Проверка приложений](https://auroraos.ru/aurora_security) | [Защита · ОС](protection/secure-os.md#российские-ос) |
| **Qubes OS** — [Изоляция и одноразовые среды](https://doc.qubes-os.org/en/latest/introduction/intro.html) · [Требования к компьютеру](https://doc.qubes-os.org/en/latest/user/hardware/system-requirements.html) | [Защита · ОС](protection/secure-os.md) |
| **Tails** — [Работа с флешки и хранение данных](https://tails.net/about/index.en.html) · [Совместимость](https://tails.net/doc/about/requirements/index.en.html) | [Защита · ОС](protection/secure-os.md) |
| **Whonix** — [Варианты установки](https://www.whonix.org/wiki/About) · [Устройство двух виртуальных машин](https://www.whonix.org/wiki/Technical_Introduction) | [Защита · ОС](protection/secure-os.md) |
| **GrapheneOS** — [Поддерживаемые устройства](https://grapheneos.org/faq#supported-devices) · [Ограничения для приложений](https://grapheneos.org/features) | [Защита · ОС](protection/secure-os.md) |
| **OpenBSD** — [Платформы](https://www.openbsd.org/plat.html) · [Настройки по умолчанию](https://www.openbsd.org/security.html) · [Фильтр сетевых соединений PF](https://www.openbsd.org/faq/pf/) | [Защита · ОС](protection/secure-os.md) |
| **KasperskyOS** — [Примеры устройств](https://os.kaspersky.ru/) · [Изоляция компонентов](https://os.kaspersky.ru/technologies/microkernel/) | [Защита · ОС](protection/secure-os.md) |

### GrapheneOS и KasperskyOS

Подробные разборы [GrapheneOS](protection/grapheneos.md#источники) и [KasperskyOS](protection/kasperskyos.md#источники).

| Источник | Разделы |
|---|---|
| [GrapheneOS — функции](https://grapheneos.org/features) · [Руководство](https://grapheneos.org/usage) · [FAQ](https://grapheneos.org/faq) · [Установка](https://grapheneos.org/install/web) | [GrapheneOS](protection/grapheneos.md) |
| [AOSP — безопасность](https://source.android.com/docs/security) · [Песочница](https://source.android.com/docs/security/app-sandbox) · [Auditor](https://attestation.app/about) | [GrapheneOS](protection/grapheneos.md) |
| [Europol и Eurojust — цифровые доказательства](https://www.europol.europa.eu/cms/sites/default/files/documents/Common_Challenges_in_Cybercrime_2024.pdf) · [Заявление GrapheneOS о Франции](https://grapheneos.social/%40GrapheneOS/115584160910016309) · [Интервью Clubic](https://www.clubic.com/actualite-590299-l-etat-francais-a-menace-de-nous-poursuivre-et-il-propage-des-idees-entierement-fausses-grapheneos-s-explique.html) | [GrapheneOS и криминалистика](protection/grapheneos.md#почему-grapheneos-привлекает-внимание-правоохранительных-органов) |
| [Notebookcheck — сообщения о Каталонии](https://www.notebookcheck.net/Catalan-cops-link-Google-Pixel-phones-to-organized-crime.1050210.0.html) · [Судебное дело United States v. Tunick](https://www.courtlistener.com/docket/71998357/united-states-v-tunick/) · [Ars Technica — обстоятельства дела](https://arstechnica.com/gadgets/2026/07/activist-charged-with-felony-after-giving-border-agent-duress-code-that-wiped-his-phone/) | [Примеры реакции властей](protection/grapheneos.md#что-происходило-в-разных-странах) |
| [KasperskyOS — микроядро](https://os.kaspersky.ru/technologies/microkernel/) · [KSS](https://os.kaspersky.ru/technologies/kaspersky-security-system/) · [Подход к безопасности](https://os.kaspersky.ru/why-kasperskyos/) · [FAQ](https://os.kaspersky.ru/faq-general/) | [KasperskyOS](protection/kasperskyos.md) |
| [Тонкий клиент](https://os.kaspersky.ru/solutions/kaspersky-thin-client/) · [Community Edition SDK](https://os.kaspersky.ru/download-community-edition/) · [Сертификация](https://os.kaspersky.ru/soczialnye-seti/bezopasnost-na-urovne/) | [KasperskyOS](protection/kasperskyos.md) |

### Защищённые варианты Windows

| Источник | Разделы |
|---|---|
| [Microsoft — Secured-core PC](https://learn.microsoft.com/en-us/windows/security/hardware-security/secured-core-pc) · [Security Baselines](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-security-baselines) · [Enterprise LTSC](https://learn.microsoft.com/windows/whats-new/ltsc/overview) · [IoT Enterprise](https://learn.microsoft.com/en-us/windows/iot/iot-enterprise/commercialization/iot-ent-device-lockdown-features) | [Защищённая Windows](protection/windows-security.md) |
| [BitLocker](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/) · [HVCI](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/oem-hvci-enablement) · [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/) · [App Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol-and-applocker-overview) · [Sandbox](https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview) | [Механизмы Windows](protection/windows-security.md#основные-механизмы-защиты) |
| [S mode](https://support.microsoft.com/en-us/windows/experience/platform-variants/windows-10-and-windows-11-in-s-mode-faq) · [Server Core](https://learn.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core) · [Secured-core server](https://learn.microsoft.com/en-us/windows-server/security/secured-core-server) | [Варианты Windows](protection/windows-security.md#какие-варианты-существуют) |

### Kali Linux

| Источник | Разделы |
|---|---|
| [Kali — назначение](https://www.kali.org/docs/introduction/what-is-kali-linux/) · [Debian](https://www.kali.org/docs/policy/kali-linux-relationship-with-debian/) · [Варианты установки](https://www.kali.org/get-kali/) · [Инструменты](https://www.kali.org/tools/) | [Kali Linux](protection/kali-linux.md) |
| [Политика служб](https://www.kali.org/docs/policy/kali-linux-network-service-policy/) · [Пользователи](https://www.kali.org/docs/policy/kali-linux-user-policy/) · [Обновления](https://www.kali.org/docs/policy/kali-linux-security-update-policies/) · [Forensic Mode](https://www.kali.org/docs/general-use/kali-linux-forensics-mode/) · [Шифрованное хранилище](https://www.kali.org/docs/usb/usb-persistence-encryption/) | [Kali Linux](protection/kali-linux.md) |

### Российские ОС, Debian и Ubuntu

| Источник | Разделы |
|---|:-:|
| **Debian** — [AppArmor](https://wiki.debian.org/AppArmor/HowToUse) · [SELinux с уровнями доступа](https://packages.debian.org/en/stable/admin/selinux-policy-mls) · [IMA](https://packages.debian.org/en/stable/utils/ima-evm-utils) · [Проверка при установке](https://manpages.debian.org/trixie/apt/apt-secure.8.en.html) | [Сравнение ОС](protection/os-comparison.md) |
| **Ubuntu** — [Профили AppArmor](https://ubuntu.com/os/docs/latest/how-to/security/apparmor/) · [Сертификация Common Criteria](https://ubuntu.com/security/cc) | [Сравнение ОС](protection/os-comparison.md) |
| **Linux** — [Очистка памяти при освобождении, параметр init_on_free](https://docs.kernel.org/admin-guide/kernel-parameters.html) | [Сравнение ОС](protection/os-comparison.md) |
| **Astra Linux** — [PARSEC и ядро](https://docs.astralinux.ru/latest/szi/api/info/) · [Установка 1.8.3, с. 35–36](https://wiki.astralinux.ru/download/attachments/371802537/1.8.3_Ruk_admin_2_Installation.pdf?api=v2#page=36) · [Сертификация 1.8](https://astralinux.ru/press-center/podtverzhdena-sovmestimost-servera-delta-serval-6-i-astra-linux-server/) | [Сравнение ОС](protection/os-comparison.md) |
| **РЕД ОС** — [Сборка и хранение пакетов](https://redos.red-soft.ru/product/red-os/) · [Сертификация версии 8](https://redos.red-soft.ru/about/news/novosti/red-os-8-sertifitsirovana-fstek-rossii/) | [Сравнение ОС](protection/os-comparison.md) |
| **Альт** — [Система управления Alterator](https://www.basealt.ru/booklet) · [Руководство по защите, с. 86](https://www.basealt.ru/fileadmin/user_upload/manual/lknv.11100-01-99-03-rukovodstvo-po-ksz.pdf#page=86) | [Сравнение ОС](protection/os-comparison.md) |
| **ОС Аврора** — [Сертификат № 4220](https://www.omp.ru/tpost/rir529c6z1-fstek-rossii-prodlila-sertifikat-na-os-a) | [Сравнение ОС](protection/os-comparison.md) |
| **KasperskyOS** — [Результаты сертификации](https://os.kaspersky.ru/soczialnye-seti/bezopasnost-na-urovne/) | [Сравнение ОС](protection/os-comparison.md) |

### Сроки обновления ОС

| Источник | Разделы |
|---|:-:|
| **ФСТЭК** — [Приказ № 55, пп. 71–75](https://sudact.ru/law/prikaz-fstek-rossii-ot-03042018-n-55/polozhenie-o-sisteme-sertifikatsii-sredstv/iii/vnesenie-izmenenii-v-sertifitsirovannoe-sredstvo/) · [Изменения 2026 года](https://www.consultant.ru/law/hotdocs/93727.html) | [Сроки обновлений](protection/update-timing.md) |
| **Порядок обновления** — [Astra Linux SE](https://docs.astralinux.ru/latest/guide/compound/repo/) · [РЕД ОС](https://redos.red-soft.ru/support/secure/) · [Альт СП](https://www.basealt.ru/altsp) | [Сроки обновлений](protection/update-timing.md) |
| **Firefox** — [Mozilla MFSA 2024-51](https://www.mozilla.org/en-US/security/advisories/mfsa2024-51/) · [БДУ 2024-07929 через CIRCL](https://vulnerability.circl.lu/vuln/CVE-2024-9680?page=1) | [Сроки обновлений](protection/update-timing.md) |
| **sudo** — [Публикация и версии Ubuntu](https://ubuntu.com/security/CVE-2025-32463) · [Оценки в NVD](https://nvd.nist.gov/vuln/detail/cve-2025-32463) | [Сроки обновлений](protection/update-timing.md) |
| **OpenSSL** — [Релиз OpenSSL](https://openssl-library.org/news/openssl-3.6-notes/) · [Оценки в NVD](https://nvd.nist.gov/vuln/detail/cve-2025-15467) · [БДУ 2026-00890 через SECURITM](https://service.securitm.ru/vm/vulnerability/fstec/show/BDU%3A2026-00890) | [Сроки обновлений](protection/update-timing.md) |
| **Debian 12** — [DSA-5788-1](https://www.debian.org/security/2024/dsa-5788) · [sudo в bookworm](https://security-tracker.debian.org/tracker/CVE-2025-32463) · [DSA-6113-1](https://lists.debian.org/debian-security-announce/2026/msg00022.html) | [Сроки обновлений](protection/update-timing.md) |
| **Ubuntu** — [USN-7065-1](https://ubuntu.com/security/notices/USN-7065-1) · [USN-7604-1](https://ubuntu.com/security/notices/USN-7604-1) · [USN-7980-1 в карточке Ubuntu](https://ubuntu.com/security/CVE-2025-15467) | [Сроки обновлений](protection/update-timing.md) |
| **РЕД ОС 7.3** — [Firefox](https://redos.red-soft.ru/support/secure/uyazvimosti/mnozhestvennye-uyazvimosti-firefox-cve-2024-11694-cve-2024-9680/) · [sudo](https://redos.red-soft.ru/support/secure/uyazvimosti/mnozhestvennye-uyazvimosti-sudo-cve-2025-32463-cve-2025-32462/) · [OpenSSL 3](https://redos.red-soft.ru/support/secure/uyazvimosti/uyazvimost-openssl3-cve-2025-15467-7.3/) | [Сроки обновлений](protection/update-timing.md) |
| **Альт СП 10** — [Firefox в c10f1](https://cve.basealt.ru/tag/bdu2024-07929.html) · [sudo в c10f2](https://cve.basealt.ru/report-02072025-c10f2-c9f2.html) | [Сроки обновлений](protection/update-timing.md) |
| **Astra Linux SE** — [Каталог бюллетеней](https://astra.ru/support/security-bulletins/) · [Протокол для 1.8.1.UU.2](https://astra.ru/upload/parser_jira/certs/cert_se18_rdy-28446.pdf#page=2) · [Протокол для 1.8.5](https://astra.ru/upload/parser_jira/certs/Prot_se18_rdy-32773.pdf#page=1) | [Сроки обновлений](protection/update-timing.md) |
| **Термины** — [CVE Program](https://www.cve.org/About/Overview) · [FIRST, шкала CVSS](https://www.first.org/cvss/v3.1/specification-document) | [Сроки обновлений](protection/update-timing.md) |

### Сравнение редакций ОС

В [таблицах исследования](protection/update-editions-data.md) каждая дата ведёт к соответствующей записи. Ниже перечислены архивы, из которых взяты данные, и документы о редакциях.

| Источник | Разделы |
|---|---|
| [CVE Program, архив записей](https://github.com/CVEProject/cvelistV5) · [Журнал Debian DSA](https://salsa.debian.org/security-tracker-team/security-tracker/-/blob/master/data/DSA/list) · [Ubuntu USN](https://ubuntu.com/security/notices) | [Сроки по общим CVE](protection/update-editions.md#сроки-сообщений-по-одним-и-тем-же-cve) |
| [Ветки «Альта»](https://errata.altlinux.org/branches/) · [Исправления за 2026 год](https://errata.altlinux.org/index/2026) · [Сборки](https://packages.altlinux.org/) · [Рассылка p10](https://lists.altlinux.org/pipermail/sisyphus-cybertalk/) · [Отчёты c10f2](https://cve.basealt.ru/tag/c10f2.html) | [Восемь пар выпусков](protection/update-editions-data.md#восемь-пар-выпусков-альта) |
| [Редакции РЕД ОС](https://redos.red-soft.ru/base/update/version-and-term/) · [Каналы обновлений](https://redos.red-soft.ru/base/update/notification-about-updates-sert-redos/) | [Индексы репозиториев и контрольные суммы](protection/update-editions-data.md#проверка-журналов-ред-ос) |
| [Поддержка Astra Linux Common Edition](https://dev.astra.ru/products/astra-linux) · [Бюллетень 1.7](https://wiki.astralinux.ru/astra-linux-se17-bulletin-2026-0616SE17HF) · [Бюллетень 1.8.7](https://wiki.astralinux.ru/astra-linux-se18-bulletin-2026-1029SE18) · [Данные БДУ через CIRCL](https://vulnerability.circl.lu/vuln/CVE-2026-23918?page=0) | [Astra Linux](protection/update-editions.md#astra-linux) |

### Даты сборки РЕД ОС

| Источник | Разделы |
|---|---|
| [Теги RPM](https://rpm.org/docs/latest/manual/tags) · [Поля даты сборки и изменения файла в метаданных RPM](https://docs.pulpproject.org/pulp_rpm_client/RpmPackageResponse/) | [Методика](protection/redos-builds.md#источники-и-способ-проверки) |
| [Зеркала РЕД ОС](https://redos.red-soft.ru/base/redos-7_3/7_3-administation/7_3-repo/7_3-create-repo/) · [Порядок публикации обновлений](https://redos.red-soft.ru/base/update/notification-about-updates-sert-redos/) · [Индексы и журналы](protection/update-editions-data.md#проверка-журналов-ред-ос) | [Все 28 файлов RPM](protection/redos-builds.md#пакеты-обеих-редакций) |

### Сборки исправленных пакетов

| Источник | Разделы |
|---|---|
| [Архив записей CVE](https://github.com/CVEProject/cvelistV5) · [Сведения о сборках Debian](https://buildinfos.debian.net/) · [Трекер Debian](https://security-tracker.debian.org/tracker/) · [Ubuntu](https://ubuntu.com/security/cves) · [Launchpad](https://launchpad.net/ubuntu) | [Интервалы и версии пакетов](protection/build-timing-data.md) |
| [RPM BUILDTIME](https://rpm.org/docs/latest/manual/tags) · [Пакеты «Альта»](https://packages.altlinux.org/) · [Формат DEB и SOURCE_DATE_EPOCH](https://manpages.debian.org/bookworm/dpkg/dpkg-deb.1.en.html) | [Сравнение дат сборки](protection/build-timing.md) |

## СМИ

| Источник | Разделы |
|---|:-:|
| [CNN, май 2024: компания подтвердила, что это Arup](https://edition.cnn.com/2024/05/16/tech/arup-deepfake-scam-loss-hong-kong-intl-hnk) | [2](threats/02-social-engineering.md), [11](threats/11-ai.md) |
| [CNN, февраль 2024](https://edition.cnn.com/2024/02/04/asia/deepfake-cfo-scam-hong-kong-intl-hnk/index.html) | [2](threats/02-social-engineering.md) |
| [Computer Weekly: OVHCloud fire](https://www.computerweekly.com/news/252497578/OVHCloud-confirms-no-casualties-following-fire-at-Strasbourg-datacentre-campus) | [13](threats/13-non-malicious.md) |
| [The Register (март 2022): отчёт пожарной службы](https://www.theregister.com/2022/03/22/ovhcloud_fire_datacenter_report/) | [13](threats/13-non-malicious.md) |

---

<div align="center">

[🏠 Главная](README.md) · [⚠️ Угрозы](threats/README.md) · [📖 Глоссарий](glossary.md)

</div>
