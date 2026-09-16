# 08 Detection, Monitoring, and Threat Intelligence

[Back to the main catalog](../README.md)

**104 resources**

## Detection Engineering

- [Adversary Emulation Library](<https://github.com/center-for-threat-informed-defense/adversary_emulation_library>) - ATTACK-mapped emulation plans for threat-informed defense
- [Apache Caldera](<https://github.com/apache/caldera>) - Automated adversary emulation for controlled detection labs
- [Atomic Red Team](<https://github.com/redcanaryco/atomic-red-team>) - Small controlled ATTACK-mapped tests for validating detections in a lab
- [ATTACK Navigator](<https://github.com/mitre-attack/attack-navigator>) - Visualize annotate and compare ATTACK technique coverage
- [Elastic Detection Rules](<https://github.com/elastic/detection-rules>) - Detection content and validation tooling for Elastic Security
- [Falco Rules](<https://github.com/falcosecurity/rules>) - Official runtime detection rules for Falco
- [Fenrir](<https://github.com/Neo23x0/Fenrir>) - Simple IOC and YARA scanner for Unix systems
- [Indicator of Kit (IOK)](<https://github.com/phish-report/IOK>) - ODbL detection language and reviewed rules for phishing kits actor tooling anti-analysis behavior and malicious panels; live-site scans contact suspected infrastructure so prefer archived content or authorized isolation
- [Invoke-AtomicRedTeam](<https://github.com/redcanaryco/invoke-atomicredteam>) - Orchestrate authorized Atomic Red Team tests
- [LOKI](<https://github.com/Neo23x0/Loki>) - IOC and YARA-based endpoint scanner for triage
- [Microsoft Sentinel Content](<https://github.com/Azure/Azure-Sentinel>) - Microsoft Sentinel detections hunting queries workbooks and playbooks
- [MITRE CAR](<https://github.com/mitre-attack/car>) - Cyber Analytics Repository of detection ideas and implementations
- [mitreattack-python](<https://github.com/mitre-attack/mitreattack-python>) - Access and work with MITRE ATTACK data programmatically
- [Panther Analysis](<https://github.com/panther-labs/panther-analysis>) - Open detection rules tests and data models
- [Phishing Kit YARA Rules](<https://github.com/t4d/PhishingKit-Yara-Rules>) - AGPL offline detection signatures for lawfully acquired phishing-kit archives; contains rules rather than deployable kits
- [PhishIntention](<https://github.com/lindsey98/PhishIntention>) - Research implementation for visual brand-impersonation and credential-page detection; prefer archived evidence because live collection contacts suspected sites
- [pySigma](<https://github.com/SigmaHQ/pySigma>) - Library for parsing validating and converting Sigma rules
- [Sigma CLI](<https://github.com/SigmaHQ/sigma-cli>) - Current command-line conversion and validation tool for Sigma
- [Sigma Rules](<https://github.com/SigmaHQ/sigma>) - Vendor-neutral behavioral log detection rule corpus
- [Sigma Specification](<https://github.com/SigmaHQ/sigma-specification>) - Canonical Sigma rule and correlation specification
- [signature-base](<https://github.com/Neo23x0/signature-base>) - Community YARA Sigma and IOC signature collection
- [Splunk Security Content](<https://github.com/splunk/security_content>) - Analytic detections stories and tests for Splunk
- [Sublime Rules](<https://github.com/sublime-security/sublime-rules>) - Detection-as-code rules for credential phishing BEC spoofing lookalike domains HTML smuggling attachments and email threat hunting
- [Sublime Static Files](<https://github.com/sublime-security/static-files>) - Defensive reference lists for disposable mail free subdomains suspicious subjects content TLDs and URL shorteners
- [Suricata Update](<https://github.com/OISF/suricata-update>) - Manage and update Suricata rule sources
- [yarGen](<https://github.com/Neo23x0/yarGen>) - Generate candidate YARA rules from malware and goodware corpora

## Honeypots Deception

- [Canarytokens](<https://github.com/thinkst/canarytokens>) - Self-hosted tripwire tokens for detecting unauthorized access
- [Conpot](<https://github.com/mushorg/conpot>) - ICS and SCADA honeypot with industrial protocol profiles
- [Cowrie](<https://github.com/cowrie/cowrie>) - SSH and Telnet honeypot with session and command telemetry
- [Dionaea](<https://github.com/DinoTools/dionaea>) - Low-interaction multi-protocol malware collection honeypot
- [Endlessh](<https://github.com/skeeto/endlessh>) - Defensive SSH tarpit that consumes automated scanner time
- [Heralding](<https://github.com/johnnykv/heralding>) - Credential-capturing multi-protocol honeypot for defensive telemetry
- [Honeytrap](<https://github.com/honeytrap/honeytrap>) - Extensible service honeypot and event framework
- [Maltrail](<https://github.com/stamparm/maltrail>) - Detect malicious traffic using public trail indicators and heuristics
- [OpenCanary](<https://github.com/thinkst/opencanary>) - Low-resource network service honeypot and alerting daemon
- [SSHesame](<https://github.com/jaksi/sshesame>) - Simple fake SSH server recording interaction attempts

## Security Monitoring Endpoint

- [AIDE](<https://github.com/aide/aide>) - File and directory integrity monitoring
- [CrowdSec](<https://github.com/crowdsecurity/crowdsec>) - Collaborative behavior detection and remediation engine
- [EveBox](<https://github.com/jasonish/evebox>) - Suricata alert and event viewer and manager
- [Fail2ban](<https://github.com/fail2ban/fail2ban>) - Detect abusive log patterns and apply temporary blocks
- [Linux Audit Userspace](<https://github.com/linux-audit/audit-userspace>) - Linux audit collection search and reporting utilities
- [OpenEDR](<https://github.com/ComodoSecurity/openedr>) - Open endpoint detection telemetry and response platform
- [OpenSnitch](<https://github.com/evilsocket/opensnitch>) - Interactive application-level outbound firewall and monitor
- [OSSEC HIDS](<https://github.com/ossec/ossec-hids>) - Host intrusion detection log monitoring and active response
- [Sysmon for Linux](<https://github.com/microsoft/SysmonForLinux>) - System activity telemetry using a Sysmon-compatible schema
- [Wazuh](<https://github.com/wazuh/wazuh>) - Host monitoring log analysis integrity monitoring and detections

## Threat Intelligence Ioc

- [AbuseIPDB](<https://www.abuseipdb.com/>) - Community IP abuse reputation and reports; IP ownership and reputation change over time
- [AlienVault OTX](<https://otx.alienvault.com/>) - Community indicators pulses and observable enrichment; independently validate contributor claims
- [C2IntelFeeds](<https://github.com/drb-ra/C2IntelFeeds>) - Frequently updated C2 infrastructure and configuration metadata; prefer verified feeds and revalidate before alerting or blocking; noncommercial license
- [CERT Polska AdBlock Domain List](<https://github.com/CERT-Polska/adblock-domain-list>) - Official browser-compatible publication of CERT Polska phishing and dangerous-domain data; use current entries and never browse listed domains directly
- [CERT Polska Warning List](<https://cert.pl/en/warning-list/>) - Official frequently updated phishing-domain feed in multiple v2 formats; remove expired entries and never browse listed domains directly
- [CERT.PL Warning List Tools](<https://github.com/CERT-Polska/warning-list-tools>) - Official integrations for the CERT Polska phishing-domain warning list; use current v2 feeds and remove expired entries
- [CISA KEV Data](<https://github.com/cisagov/kev-data>) - Machine-readable Known Exploited Vulnerabilities catalog
- [Cortex Analyzers](<https://github.com/TheHive-Project/Cortex-Analyzers>) - Observable analyzers and response actions for Cortex
- [cti-python-stix2](<https://github.com/oasis-open/cti-python-stix2>) - Create parse and manipulate STIX 2 threat intelligence
- [CVE List V5](<https://github.com/CVEProject/cvelistV5>) - Official CVE records in CVE JSON 5 format
- [DGArchive](<https://dgarchive.caad.fkie.fraunhofer.de/>) - Fraunhofer FKIE database of malware domain-generation-algorithm domains; institutional vetting and terms apply and domains must not be browsed directly
- [ESET Malware IOC](<https://github.com/eset/malware-ioc>) - Official ESET investigation indicators and detection rules including malware C2 infrastructure; revalidate aging indicators
- [Feodo Tracker](<https://feodotracker.abuse.ch/>) - Recent botnet command-and-control IP blocklists and metadata; revalidate before blocking
- [IBM X-Force Exchange](<https://exchange.xforce.ibmcloud.com/>) - Threat reports indicators relationships and reputation with account features; revalidate community and aging data
- [IntelMQ](<https://github.com/certtools/intelmq>) - Automate collection normalization and distribution of security feeds
- [iocextract](<https://github.com/pedramamini/iocextract>) - Extract encoded and defanged indicators from text
- [ioc-finder](<https://github.com/fhightower/ioc-finder>) - Find and normalize indicators in unstructured text
- [Malpedia](<https://malpedia.caad.fkie.fraunhofer.de/>) - Fraunhofer FKIE malware-family actor reference YARA and restricted sample service; account access is vetted and all TLP terms and isolation requirements apply
- [Malpedia Client](<https://github.com/malpedia/malpediaclient>) - Officially referenced Malpedia API client with metadata YARA and restricted sample endpoints; protect API tokens honor TLP and terms and keep any sample retrieval isolated
- [MalwareBazaar](<https://bazaar.abuse.ch/>) - Malware sample metadata hashes and controlled download access; downloads require an isolated analysis lab and authorization
- [MISP](<https://github.com/MISP/MISP>) - Collect correlate share and operationalize threat intelligence
- [MISP Galaxy](<https://github.com/MISP/misp-galaxy>) - Structured and source-referenced threat-actor malware ransomware botnet and tool clusters; attribution relationships may be probabilistic
- [MISP Warning Lists](<https://github.com/MISP/misp-warninglists>) - Known benign cloud CDN scanner and service ranges for suppressing false positives during indicator correlation
- [MITRE ATTACK STIX Data](<https://github.com/mitre-attack/attack-stix-data>) - Official ATTACK knowledge-base releases in STIX format
- [MSTIC Notebooks](<https://github.com/microsoft/msticnb>) - Reusable notebooklets for security investigation workflows
- [MSTICPy](<https://github.com/microsoft/msticpy>) - Investigation enrichment visualization and threat hunting library
- [OpenCTI](<https://github.com/OpenCTI-Platform/opencti>) - Threat intelligence knowledge graph for observables entities and relationships
- [OpenPhish Community Feed](<https://openphish.com/phishing_feeds.html>) - Limited community phishing URL feed updated every 12 hours; accept and observe its terms of use
- [OpenTAXII](<https://github.com/EclecticIQ/OpenTAXII>) - TAXII server implementation for exchanging CTI
- [Phishing.Database](<https://github.com/Phishing-Database/Phishing.Database>) - Regularly updated phishing domains URLs and IPs with active-state files and checksums; revalidate false positives and never browse indicators directly
- [PhishStats](<https://phishstats.info/>) - Searchable phishing URL domain IP ASN geography TLS screenshot and scoring metadata; observe quotas cache results and never browse indicators directly
- [PhishTank Data Feeds](<https://phishtank.org/developer_info.php>) - Cisco Talos-operated hourly verified phishing URL feeds; application key rate limits and terms apply and URLs must not be browsed directly
- [phishunt.io](<https://phishunt.io/>) - Automated high-recall suspected-phishing TXT and JSON feeds under CC0 with a false-positive process; cross-validate findings and never browse listed URLs directly
- [Pulsedive](<https://pulsedive.com/>) - Indicator enrichment risk scoring and community feeds; revalidate before operational use
- [PyMISP](<https://github.com/MISP/PyMISP>) - Official Python client for MISP automation
- [RansomLook](<https://github.com/RansomLook/RansomLook>) - Self-hosted ransomware intelligence aggregator whose collectors can access attacker infrastructure and victim-derived metadata; use metadata only and disable direct leak-site retrieval unless specifically authorized
- [RansomLook Online](<https://www.ransomlook.io/>) - Open ransomware actor and leak-site metadata; use the metadata or API only and do not follow onion links contact actors or retrieve victim data
- [SANS DShield Threat Intelligence Feed](<https://isc.sans.edu/feeds/threatintel.txt>) - Labeled IP threat-intelligence feed; attribute SANS ISC do not resell fetch no more than hourly and exclude credential-bearing honeypot feeds
- [Shadowserver Network Reports](<https://www.shadowserver.org/what-we-do/network-reporting/get-reports/>) - Free vetted remediation reports scoped to networks or constituencies you control including malware and C2 observations; registration and API key required
- [Spamhaus Botnet Controller List](<https://www.spamhaus.com/data-access/intelligence-api/>) - Vetted dedicated and compromised botnet C2 IP intelligence; account access licensing and usage terms apply
- [Spamhaus Domain Blocklist](<https://www.spamhaus.org/blocklists/domain-blocklist/>) - Phishing fraud malware spam and botnet C2 domain reputation; low-volume noncommercial fair-use or account terms apply
- [SSLBL](<https://sslbl.abuse.ch/>) - Recent botnet C2 IP-port malicious TLS certificate and JA3 feeds with Suricata rules; avoid aggressive historical lists
- [Talos Intelligence](<https://talosintelligence.com/>) - Cisco Talos IP domain file and sender reputation research; do not directly browse returned indicators
- [Threat Bus](<https://github.com/tenzir/threatbus>) - Publish and subscribe layer connecting threat intelligence and detection tools
- [ThreatFox](<https://threatfox.abuse.ch/>) - Recent malware indicators including botnet C2; free Auth-Key fair-use terms and indicator expiration apply
- [ThreatIngestor](<https://github.com/pedramamini/ThreatIngestor>) - Extract and route indicators from feeds reports and APIs
- [Unit 42 Threat Intelligence Article Data](<https://github.com/PaloAltoNetworks/Unit42-Threat-Intelligence-Article-Information>) - Official supporting indicators and research data for Unit 42 reports including C2 and phishing campaigns; preserve report context and dates
- [URLhaus](<https://urlhaus.abuse.ch/>) - Active malware URL tracking feeds and lookup; never browse listed URLs directly
- [urlscan.io](<https://urlscan.io/>) - Website requests DOM screenshots and infrastructure pivots; scans may become public and submitted URLs may be live
- [VirusTotal](<https://www.virustotal.com/gui/home/search>) - Hash URL domain IP relationship and sample lookup; never upload confidential evidence or retrieve samples outside an isolated lab
- [vt-cli](<https://github.com/VirusTotal/vt-cli>) - Official VirusTotal command-line client for authorized queries
- [VX Underground Threat Intelligence Discord Bot](<https://github.com/vxunderground/ThreatIntelligenceDiscordBot>) - Source-only monitor for RSS ransomware-domain and Telegram updates; configured sources may be actor-controlled and Telegram mode can download images, so use allowlisted feeds, disable image collection, isolate credentials and outbound traffic, and never retrieve attachments or follow actor links
- [VXDB Client](<https://github.com/backchannelinc/vxdb>) - API client for querying VX Underground virus.exchange metadata and relationships; its CLI also exposes file fetch and upload operations, so restrict use to metadata queries, protect credentials, and never retrieve or upload objects through the toolbox workflow
- [VXDB Notebooks](<https://github.com/backchannelinc/vxdb-notebooks>) - Starter notebooks for exploring virus.exchange metadata through VXDB; review every cell before execution, restrict queries to metadata, protect API credentials, and disable any object or file retrieval
- [YARA Forge](<https://yarahq.github.io/>) - Curated distributions of public YARA rules for threat detection
- [YARAify](<https://yaraify.abuse.ch/>) - YARA signature hash and sample-metadata service; Auth-Key fair-use terms apply and confidential evidence must not be uploaded
- [Yeti](<https://github.com/yeti-platform/yeti>) - Organize enrich and analyze threat observables and entities
- [Zeek Intelligence Feeds](<https://github.com/CriticalPathSecurity/Zeek-Intelligence-Feeds>) - Frequently refreshed Zeek-formatted C2 phishing and malware indicators; honor each upstream source license and revalidate before blocking
