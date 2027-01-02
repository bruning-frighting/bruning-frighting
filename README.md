<div align="center">

# KAiZ3n

**Information Security · Red Team Operations · Malware Research · Detection Engineering**

Turning endpoint, network, and system artifacts into reliable detections and clear investigation workflows.

[Technical Blog](https://bruning-frighting.github.io/KAiZ3nThong/) · [LinkedIn](https://www.linkedin.com/in/kaiz3n/) · [Email](mailto:thongtan967@gmail.com)

</div>

---

## Profile

Information Security student with a defensive-security background, now focusing on Red Team Operations and Malware Research. I document practical research, CTF investigations, malware-analysis notes, and engineering projects built around evidence-driven analysis - including stealthy malware techniques researched against production security stacks such as Elastic Defend, within authorized lab and engagement environments.

My work currently interested in four areas:

- **Red Team Operations**: researching and operating end-to-end Cyber Kill Chain engagements within authorized, client-approved scope - initial foothold then lateral - privilege expansion - to realistically assess an organization's detection and response capability.
- **Malware Development**: building and weaponizing payloads in authorized lab environments to study EDR/SIEM evasion techniques, directly informing detection logic and telemetry-gap analysis.
- **Incident Response** - reconstructing incidents from endpoint, memory, registry, file-system, and network artifacts.
- **Detection Engineering**: designing and tuning behavioral detections from host and network telemetry.

## Technical Stack

| Domain | Capabilities and tooling |
| --- | --- |
| **Host-Based** | Log analysis and endpoint telemetry - process & thread, image-load, registry, memory, file-system, network, and user identity activity. |
| **Network-Based** | Network traffic analysis and visibility/segmentation assessment; tooling across event-driven NSM (Zeek), signature-based IDS/IPS (Suricata), WAF/NGFW-DPI (ModSecurity), and Layer 3/4 firewall telemetry. |
| **SIEM** | ELK Stack, QRadar, and Splunk detection operations; log normalization, correlation rules, use-case development, alert tuning, and investigation workflows. |
| **EDR** | Process-tree and command-line analysis, behavioral detection, endpoint triage, containment. ETW infrastructure, call stack tracing, filesystem minifilter and network filter drivers (WFP), object callbacks (ObRegisterCallbacks), process/thread creation, image load (PsCallBacks) and registry kernel callbacks (CmCallbacks), user-land syscall-stub hooks, memory scanning (VADs, classifying memory regions and applying heuristic). |
| **MITRE ATT&CK** | In-depth ATT&CK TTP matrix knowledge applied to Red Team–Detection pairing across kill chains. Researches techniques/sub-techniques to build attack–detection use cases and assess evasion potential. |
| **APT Profiling** | Mapping documented campaigns to ATT&CK techniques to surface monitoring, correlation, and detection-validation opportunities. |

### Supporting Tools

- **DFIR:** Sysinternals Suite, Eric Zimmerman tools, Volatility, FTK Imager, Autopsy, Wireshark/tshark/tcpdump, FakeNet-NG
- **Malware analysis:** Ghidra, IDA, x64dbg, PEStudio, YARA, FLARE-VM
- **Malware development:** IDA, WinDbg, C/C++, WinAPI, calling/ABI conventions, MASM, x32dbg, x64dbg; C2: Havoc, Sliver, Adaptix, Meterpreter
- **Automation:** Python, PowerShell, Bash, Go

## Current Direction

- Developing detections for malware execution, persistence, and command-and-control activity.
- Building incident timelines across endpoint, memory, registry, and network evidence.
- Improving SOC investigation workflows, SIEM use cases, and response playbooks.
- Publishing concise technical reports from research, labs, and CTF challenges.

---

<div align="center">

<sub>Practical investigation · Reliable detection · Clear documentation</sub>

</div>
