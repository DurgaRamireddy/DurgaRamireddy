# Hey there, I'm Durga!
<a href="https://www.linkedin.com/in/durga-ramireddy/"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>


I'm a cybersecurity master's graduate studying how reliably AI models can triage security alerts. My lab work covers detection engineering, threat intelligence, applied cryptography, and OT/ICS security, and I document it here.

## 🛠 Skills & Tools

- **SIEM & Threat Detection:** Splunk Enterprise, SPL, HTTP Event Collector (HEC), Security Onion, Kibana, Zeek, Suricata, IDS/IPS, Microsoft Defender for Business, Cloud EDR, Incident Triage, Alert Correlation  
- **Incident Response & Forensics:** Windows Event Log Analysis, Linux Log Analysis, PowerShell Forensics, Packetbeat, IOC Extraction, Attack Timeline Reconstruction, EDR Detection Gap Analysis, Incident Graph Analysis, C2 Detection  
- **Threat Intelligence:** MITRE ATT&CK (Enterprise + ICS), APT Research, Attack Reconstruction, Threat Reporting
- **Network & Endpoint Security:** Wireshark, Nmap, Packet Analysis, Firewall Concepts, TCP/IP  
- **OT / ICS Security:** SCADA Systems, Modbus Protocol, LogixPro, Security Onion for OT
- **Offensive Tools (Lab Use):** Kali Linux, Hydra, GoPhish, Metasploit concepts, MITRE Caldera, SandCat Agent, Adversary Emulation
- **Cryptography:** AES, Classical Cipher Analysis, CrypTool 2, OpenSSL
- **Cloud & Platforms:** AWS (Cloud Practitioner), Ubuntu, Windows 10, VMware

## 📂 Projects
### 🔬 AI-Assisted Security Research
- [AI-Powered Alert Triage with Claude API](https://github.com/DurgaRamireddy/AI-Powered-Alert-Triage-with-Claude-API) - Fed 38 attack-generated Splunk alerts to the Claude API for Tier 1 triage and compared its verdicts and confidence with analyst verdicts in a dashboard. Documented a high-confidence error where the model misread an AES encryption type as RC4.
- [Custom SOAR Pipeline with AI Triage](https://github.com/DurgaRamireddy/Custom-SOAR-Pipeline-with-AI-Triage) - Extended the work into a SOAR pipeline using Claude, VirusTotal and AbuseIPDB. In my tests, enrichment moved one alert's estimated false-positive probability from 45% to 4%, and the model hedged on honeytoken alerts, which led to a rule-based bypass.
### **SOC & Network Analysis**
- <a href="https://github.com/DurgaRamireddy/Enterprise-Threat-Detection-Lab---Caldera-C2-vs-Microsoft-Defender">Enterprise Threat Detection Lab - Caldera C2 vs Microsoft Defender</a> - Built an Active Directory lab (Windows Server 2022, domain-joined Windows 10, MITRE Caldera C2 on Kali Linux), executed three adversary profiles mapped to MITRE ATT&CK, and triaged the resulting incidents in Microsoft Defender for Business. In this lab, Defender did not alert on some post-compromise staging techniques (T1074, T1560, T1083).
- <a href="https://github.com/DurgaRamireddy/Splunk-HOME-SOC-Detection-Lab---End-to-End-Alert-Lifecycle">Splunk HOME SOC Detection Lab - End-to-End Alert Lifecycle</a> - Deployed Splunk Enterprise on Ubuntu as a SIEM, engineered a Windows log forwarding pipeline via HTTP Event Collector (HEC), simulated a multi-stage attack chain from Kali Linux (brute force + PowerShell persistence), detected all attack stages using SPL queries, and documented findings in a formal incident report mapped to MITRE ATT&CK (T1110, T1078, T1059.001, T1547).
- <a href="https://github.com/DurgaRamireddy/Phishing-Simulation-SOC-Investigation-Lab">Phishing Simulation & SOC Investigation Lab</a> -  Deployed GoPhish on Ubuntu to run a credential harvesting campaign against a Windows victim, captured credentials via a spoofed IT portal, and investigated the full attack chain in Splunk using EventID 4688 parent-child process analysis. Mapped to MITRE ATT&CK T1566.002, T1204.001, T1078, T1056.003.
- <a href="https://github.com/DurgaRamireddy/Home-SOC-Lab---Simulated-Intrusion-Privilege-Escalation-Investigation">Home SOC Lab - Simulated Intrusion & Privilege Escalation Investigation</a> - Simulated intrusion using Kali and Ubuntu to investigate SSH brute-force activity, analyze authentication logs, and detect privilege escalation through sudo misconfiguration.
- <a href="https://github.com/DurgaRamireddy/Security-Onion-Lab">Security Onion Lab </a> - Network monitoring and IDS deployment using Zeek and Suricata to analyze network traffic and detect potential attacks. 
- <a href="https://github.com/DurgaRamireddy/PowerShell-LotL-Investigation-Lab">PowerShell Lotl Investigaton Lab </a> - Host-based attack investigation focusing on persistence techniques and IOC identification.  
- <a href="https://github.com/DurgaRamireddy/Vulnerable-Web-Server-Traffic-Analysis-Lab">Vulnerable Web Server Traffic Analysis Lab </a> - Malicious traffic investigation using Kibana and Packetbeat with remediation recommendations.

### **Threat Intelligence**
- <a href="https://github.com/DurgaRamireddy/Sandworm-APT-Analysis">Sandworm APT Analysis </a> - Research and technical analysis of the Sandworm threat group, including attack reconstruction and MITRE ATT&CK mapping.

## **Security Risk & Governance**
- <a href="https://github.com/DurgaRamireddy/Crown-Jewel-Security-Analysis---Insider-Data-Theft-at-Tesla">Crown Jewel Security Analysis </a> - Insider threat risk analysis of Tesla intellectual property using the Bowtie risk model to evaluate threats, consequences, and security controls.

### **Applied Cryptography**
-  <a href="https://github.com/DurgaRamireddy/AES-Image-Encryption-Analysis">AES Image Encryption Analysis </a> - Implementation and analysis of AES encryption applied to digital images.
-  <a href="https://github.com/DurgaRamireddy/Classical-Cryptanalysis-Lab">Classical Cryptanalysis Lab </a> - Analysis and decryption of classical ciphers including Caesar, Beaufort, and substitution ciphers.
### **OT / ICS Security**
- <a href="https://github.com/DurgaRamireddy/SCADA-Modbus-Attack-Detection-with-Security-Onion">SCADA Modbus Attack Detection with Security Onion </a> - Simulation of Modbus packet injection attacks and detection using Security Onion monitoring tools.

  
## Certifications
<div>
<img src="https://img.shields.io/badge/-Security%2B-FF0000?&style=for-the-badge&logo=CompTIA&logoColor=white" />
<img src="https://img.shields.io/badge/-AWS%20CCP-232F3E?&style=for-the-badge&logo=amazon-aws&logoColor=FF9900" />
</div>

## 📫 Connect with Me

- LinkedIn: [Durga Ramireddy](https://www.linkedin.com/in/durga-ramireddy/)  
- Email: [Durga Sai Sri Ramireddy](mailto:durga.ramireddy03@gmail.com)  

