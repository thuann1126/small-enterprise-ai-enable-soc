# This is 10 weekend lab simulating Security Operation Center activities against insider and external cyber attack with AI agent support. Here is step by step how to implement the lab.
you can see my demo here: link

# Instruction
Home SOC Lab Build Guide
Nov 28, 2026
·
Ted
Overview
One Windows 11 PC runs the whole SOC lab in VMware Workstation, with a local AI on theRTX 3060 that triages alerts and writes daily health and vulnerability advice. Plan on about10 weekends from bare host to automated case handling.
Host hardware:
AMD Ryzen 7 5700X (8 cores / 16 threads), 32 GB RAM, NVIDIA RTX 306012 GB, SATA SSD, Windows 11 Home build 26300, Wi-Fi uplink.
OPNsense is the only path between networks; Wazuh is the only thing that talks to the AI.
IP plan
lab architecture · 3 networks, 1 firewall, local AI
Network
VMwareadapter
Subnet
Gateway(OPNsense)
Members
WAN
VMnet8(NAT)
DHCP fromVMware
–
OPNsense WAN only
Home SOC Lab Build Guide
Page 1 of 15
The Windows host gets 10.10.30.2 on VMnet4 so SOC VMs can reach Ollama. Turn off thehost's adapters on VMnet2 and VMnet3 so the host stays out of the attack path.
Resource budget
Always-on VMs use 19 GB; with the host's ~5 GB that leaves room for Kali or TheHive, notboth at full size. Disk total is about 400 GB.
Network
VMwareadapter
Subnet
Gateway(OPNsense)
Members
Outside(simulatedinternet)
VMnet5(host-only)
203.0.113.0/24
203.0.113.1
External Kali .50
Victim
VMnet2(host-only)
10.10.10.0/24
10.10.10.1
DC .10, Win11 client .20,Ubuntu web .30
Attack(insider)
VMnet3(host-only)
10.10.20.0/24
10.10.20.1
Kali .10
SOC
VMnet4(host-only)
10.10.30.0/24
10.10.30.1
Wazuh .10,TheHive/Shuffle .20,Windows host .2
VM
OS
RAM (GB)
vCPU
Disk(GB)
Runs
OPNsense
OPNsense 25.x
2
2
20
always
Wazuh all-in-one
Ubuntu Server 24.04
8
4
100
always
Windows ServerDC
Windows Server 2022/2025eval
4
2
60
always
Windows 11 client
Windows 11 Enterprise eval
4
2
64
always
Web target
Ubuntu Server 24.04 +DVWA
1
1
20
always
Kali
Kali Linux
3
2
50
attacksessions
TheHive + Shuffle
Ubuntu Server 24.04 +Docker
4
2
60
Phase 6 on
Ollama (host)
Windows native
~1 (model sits inVRAM)
shared
25
on demand
Home SOC Lab Build Guide
Page 2 of 15
Phase 0: Prepare the host (1 evening)
Goal: a host that runs VMs at full speed and has every installer downloaded.
1.
Check virtualization.
Task Manager → Performance → CPU should say "Virtualization:Enabled". If not, enable SVM Mode in the BIOS (Advanced → CPU Configuration).
2.
Decide on Memory Integrity.
Virtualization-based security is running on your host,which makes VMware run on top of Windows' hypervisor and costs 10–20% speed.For full speed: Windows Security → Device security → Core isolation → Memoryintegrity Off, then reboot. This slightly weakens host security; leaving it on also works.
3.
Make room.
Keep at least 400 GB free on the SSD. Create
D:\Lab\VMs
and
D:\Lab\ISOs
(or the same on C:).
4.
Raise the page file.
It is only 2.4 GB now. System → Advanced system settings →Performance → Advanced → Virtual memory: set 8192–16384 MB on the SSD. Thisstops crashes when RAM peaks.
5.
Update the NVIDIA driver
to the latest Game Ready or Studio driver, then confirm
nvidia-smi
in a terminal shows the RTX 3060 with 12288 MiB.
6.
Install VMware Workstation Pro
(free for personal use, download from the Broadcomsupport portal after making a free account).
7.
Download the installers
into
ISOs
:
OPNsense DVD image (amd64)
Ubuntu Server 24.04 LTS
Windows Server 2022 or 2025 evaluation (180 days) and Windows 11 Enterpriseevaluation (90 days), from the Microsoft Evaluation Center
Kali Linux installer (or the prebuilt VMware image)
Ollama for Windows
8.
Set VMware preferences.
Edit → Preferences → Memory: reserve about 26 GB andchoose "Fit all virtual machine memory into reserved host RAM". Set the default VMfolder to
Lab\VMs
.
Done when:
VMware opens,
nvidia-smi
works, and every ISO is downloaded.
Phase 1: Virtual networks and OPNsense (weekend 1)
Goal: three isolated networks that reach the internet only through OPNsense, with theattack network fenced in.
1.1 Create the virtual networks
1.
Run VMware as administrator → Edit → Virtual Network Editor → Change Settings.
Home SOC Lab Build Guide
Page 3 of 15
2.
Add VMnet2, VMnet3 and VMnet4. Set each to
Host-only
, untick "Use local DHCPservice" (OPNsense will hand out addresses).
3.
Subnets: VMnet2 10.10.10.0, VMnet3 10.10.20.0, VMnet4 10.10.30.0, mask255.255.255.0.
4.
Untick "Connect a host virtual adapter" on VMnet2 and VMnet3. Leave it ticked onVMnet4.
5.
In Windows, Settings → Network → Advanced → VMware Network Adapter VMnet4 →set a static IP 10.10.30.2/24, no gateway.
1.2 Build the OPNsense VM
1.
New VM → Custom → Other → FreeBSD 14 64-bit. 2 vCPU, 2 GB RAM, 20 GB disk.
2.
Network adapters, in this order: Adapter 1 NAT (WAN), Adapter 2 VMnet2, Adapter 3VMnet3, Adapter 4 VMnet4.
3.
Boot the OPNsense ISO, log in as
installer
/
opnsense
, install to the disk (UFS isfine), remove the ISO, reboot.
4.
Console menu option 1 (assign interfaces): WAN = em0, LAN = em1, OPT1 = em2, OPT2= em3.
5.
Option 2 (set IPs): LAN 10.10.10.1/24, OPT1 10.10.20.1/24, OPT2 10.10.30.1/24. Turn onDHCP for each with ranges .100–.200.
6.
From the host, browse to https://10.10.30.1 is not yet allowed; first open the web UIfrom a temporary VM on VMnet2 at https://10.10.10.1 (root / your password), or allowthe GUI on OPT2 in Firewall → Rules → OPT2.
7.
Rename interfaces: LAN → VICTIM, OPT1 → ATTACK, OPT2 → SOC.
1.3 Firewall rules
Interface
Action
Source
Destination
Purpose
SOC
Pass
SOC net
any
SOC tools reach everythingand the internet
VICTIM
Pass
VICTIMnet
10.10.30.10 ports 1514,1515, 55000
Wazuh agents enroll andreport
VICTIM
Pass
VICTIMnet
any (not RFC1918)
updates from the internet
VICTIM
Block
VICTIMnet
SOC net
victims can't touch SOC
Home SOC Lab Build Guide
Page 4 of 15
Create an alias
RFC1918
(10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) and use "invertdestination" for the internet-only rules. This keeps Kali off your real home network.
1.4 Turn on Suricata and log shipping
1.
Services → Intrusion Detection → Administration: enable, interfaces VICTIM andATTACK, pattern matcher Hyperscan, keep IPS mode off for now.
2.
Download tab: enable ET Open rulesets, then Download & Update.
3.
System → Settings → Logging → Remote: add target 10.10.30.10, UDP 514, applicationsfilter + suricata. (Wazuh will listen in Phase 2.)
1.5 Outside network (simulated internet)
203.0.113.0/24 is a range reserved for documentation, so it never clashes with realaddresses. Anything here is "the internet" as far as the lab is concerned.
1.
Virtual Network Editor: add VMnet5, Host-only, subnet 203.0.113.0/24, no DHCP,untick "Connect a host virtual adapter".
2.
OPNsense VM settings: add Adapter 5 on VMnet5. In the console, assign it as OPT3 =em4, IP 203.0.113.1/24; rename it OUTSIDE.
3.
Publish one service, like a real company would: Firewall → NAT → Port Forward,interface OUTSIDE, destination "OUTSIDE address" port 80 → redirect to 10.10.10.30port 80. Tick "Log packets". OPNsense adds the matching pass rule.
4.
Leave no other rule on OUTSIDE: everything else hits the default block. Turn onFirewall → Settings → Logging → "Log packets matched from the default block rules"so scans show up in Wazuh.
5.
Services → Intrusion Detection: add OUTSIDE to the Suricata interfaces.
6.
Reuse your Kali VM instead of building a second one: switch its adapter from VMnet3to VMnet5 and set 203.0.113.50/24, gateway 203.0.113.1. Snapshot both setups ("kali-insider", "kali-outside"). This saves 3 GB of RAM.
Interface
Action
Source
Destination
Purpose
ATTACK
Pass
ATTACKnet
VICTIM net
attacks land on targets
ATTACK
Pass
ATTACKnet
any (not RFC1918)
Kali updates; turn off duringexercises
ATTACK
Block
ATTACKnet
any
everything else, incl. SOC andyour home LAN
Home SOC Lab Build Guide
Page 5 of 15
From outside, the attacker sees one address (203.0.113.1) with one open port (80), as onthe real internet.
Done when:
a VM on each network gets a DHCP address and internet, and a ping fromATTACK to SOC fails.
Phase 2: Wazuh SIEM (weekend 2)
Goal: a working Wazuh dashboard receiving OPNsense and Suricata logs.
2.1 Build the VM
1.
New VM: Ubuntu Server 24.04, 4 vCPU, 8 GB RAM, 100 GB disk, network adapterVMnet4.
2.
During install set a static IP: 10.10.30.10/24, gateway 10.10.30.1, DNS 10.10.30.1. Tick"Install OpenSSH server".
3.
After first boot:
sudo apt update && sudo apt full-upgrade -y && sudo reboot
.
4.
From the Windows host, connect with
ssh youruser@10.10.30.10
. Take a VMwaresnapshot named "clean-ubuntu".
2.2 Install Wazuh (all-in-one)
1.
Open the Quickstart page on documentation.wazuh.com and copy the current installcommand. It has this shape:
curl -sO https://packages.wazuh.com/<version>/wazuh-install.shsudo bash ./wazuh-install.sh -a
2.
The install takes 10–20 minutes. Save the
admin
password it prints at the end.
3.
Cap the indexer's memory so it fits in 8 GB: edit
/etc/wazuh-indexer/jvm.options
,set
-Xms2g
and
-Xmx2g
, then
sudo systemctl restart wazuh-indexer
.
4.
Browse from the host to https://10.10.30.10 and log in as
admin
.
2.3 Receive OPNsense and Suricata logs
1.
In
/var/ossec/etc/ossec.conf
, inside
<ossec_config>
, add:
<remote> <connection>syslog</connection> <port>514</port> <protocol>udp</protocol> <allowed-ips>10.10.30.1</allowed-ips></remote>
Home SOC Lab Build Guide
Page 6 of 15
2.
sudo systemctl restart wazuh-manager
.
3.
Check: Wazuh dashboard → Threat Hunting → Events, filter
location: 10.10.30.1
.Firewall blocks from Phase 1 should appear.
2.4 Check the built-in features
Vulnerability detection
is on by default in recent 4.x releases; confirm
<vulnerability-detection>
is
<enabled>yes</enabled>
in
ossec.conf
.
Security Configuration Assessment (SCA)
runs CIS benchmark checks on eachagent automatically.
Take a snapshot named "wazuh-working".
Done when:
the dashboard loads and shows OPNsense events.
Phase 3: Victim environment (weekends 3–4)
Goal: a small Active Directory domain and a vulnerable web server, all reporting to Wazuhwith rich Windows telemetry.
3.1 Domain controller
1.
New VM: Windows Server 2022/2025 evaluation, 2 vCPU, 4 GB RAM, 60 GB, adapterVMnet2. Choose "Desktop Experience" for your first build.
2.
Static IP 10.10.10.10/24, gateway 10.10.10.1, DNS 127.0.0.1. Rename the server to
DC01
and reboot.
3.
PowerShell as admin:
Install-WindowsFeature AD-Domain-Services -IncludeManagementToolsInstall-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB"
4.
After the reboot, create test users and one deliberately weak setup (for later attacks):
New-ADUser -Name "alice" -AccountPassword (Read-Host -AsSecureString) -Enabled $trueNew-ADUser -Name "svc_sql" -AccountPassword (Read-Host -AsSecureString) -Enabled $truesetspn -A MSSQLSvc/dc01.lab.local:1433 LAB\svc_sql
svc_sql
with a weak password makes a Kerberoasting target.
5.
Turn on advanced auditing: Group Policy Management → Default Domain Policy →Advanced Audit Policy: logon, account logon, account management, process creation(success + failure). Also enable "Include command line in process creation events".
Home SOC Lab Build Guide
Page 7 of 15
3.2 Windows 11 client
1.
New VM: Windows 11 Enterprise evaluation, 2 vCPU, 4 GB, 64 GB, adapter VMnet2.Add a vTPM in VM settings (Windows 11 requires it; VMware encrypts the VM to addone).
2.
Static IP 10.10.10.20, gateway 10.10.10.1, DNS 10.10.10.10. Join
lab.local
and log in as
LAB\alice
.
3.3 Sysmon and the Wazuh agent (both Windows VMs)
1.
Download Sysmon from Microsoft Sysinternals and the
sysmonconfig.xml
from OlafHartong's sysmon-modular repository on GitHub. Install:
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
2.
In the Wazuh dashboard → Agents → Deploy new agent → Windows, server address10.10.30.10. Run the command it gives you in admin PowerShell, then
NET STARTWazuh
.
3.
On the Wazuh server, collect Sysmon events for Windows agents by adding to theagent group config (Agents management → Groups → default → agent.conf):
<agent_config os="Windows"> <localfile> <location>Microsoft-Windows-Sysmon/Operational</location> <log_format>eventchannel</log_format> </localfile></agent_config>
3.4 Ubuntu web target
1.
New VM: Ubuntu Server 24.04, 1 vCPU, 1 GB, 20 GB, VMnet2, static 10.10.10.30.
2.
Install Docker, then run DVWA:
sudo docker run -d -p 80:80 --restart unless-stopped vulnerables/web-dvwa
.
3.
Install the Wazuh Linux agent the same way as 3.3 and add the Apache access log ifyou want web-attack alerts.
3.5 Snapshots
Snapshot every victim as "clean-baseline". Revert to it after each attack exercise.
Done when:
the Wazuh dashboard shows 3 active agents and Sysmon event ID 1 (processcreation) arrives from both Windows VMs.
Home SOC Lab Build Guide
Page 8 of 15
Phase 4: Local AI advisor (weekend 5)
Goal: an AI on the RTX 3060 that explains every serious alert and writes a daily health andvulnerability report with fixes. It advises; you apply the fixes.
4.1 Install Ollama on the Windows host
1.
Install Ollama for Windows. It detects the RTX 3060 automatically.
2.
Pull the two models:
ollama pull llama3.1:8b # fast alert triage, ~5 GB VRAMollama pull qwen2.5:14b # deeper daily reports, ~9 GB VRAM
3.
Test:
ollama run llama3.1:8b "Explain Windows event ID 4625 in twosentences"
. Run
nvidia-smi
in another window; GPU memory use should jump.
4.
Let SOC VMs reach it: System Properties → Environment Variables → new systemvariable
OLLAMA_HOST
=
0.0.0.0
. Quit Ollama from the tray and start it again.
5.
Allow only the SOC network (admin PowerShell):
New-NetFirewallRule -DisplayName "Ollama SOC only" -Direction Inbound -Protocol TCP -LocalPort 11434 -RemoteAddress 10.10.30.0/24 -Action Allow
6.
Check from the Wazuh VM:
curl http://10.10.30.2:11434/api/tags
lists bothmodels.
4.2 Job 1: Real-time alert triage
The
custom-ollama
script (sent in chat) sends each alert of level 10 or higher to
llama3.1:8b
and writes back a summary, severity, MITRE techniques, false-positivelikelihood and response steps.
1.
Copy it to the Wazuh server:
scp custom-ollama youruser@10.10.30.10:/tmp/
,then:
sudo mv /tmp/custom-ollama /var/ossec/integrations/sudo chown root:wazuh /var/ossec/integrations/custom-ollamasudo chmod 750 /var/ossec/integrations/custom-ollama
2.
Add to
ossec.conf
:
Home SOC Lab Build Guide
Page 9 of 15
<integration> <name>custom-ollama</name> <hook_url>http://10.10.30.2:11434/api/generate</hook_url> <level>10</level> <alert_format>json</alert_format></integration><localfile> <log_format>json</log_format> <location>/var/ossec/logs/ollama-advice.json</location></localfile>
3.
Add a rule in
/var/ossec/etc/rules/local_rules.xml
so the advice shows on thedashboard:
<group name="ai_triage,"> <rule id="100900" level="3"> <decoded_as>json</decoded_as> <field name="ai_triage.rule_id">\.+</field> <description>AI triage: $(ai_triage.summary)</description> </rule></group>
4.
sudo systemctl restart wazuh-manager
. Test with five wrong passwords on theWindows client, then filter
rule.groups: ai_triage
.
4.3 Job 2 and 3: Daily vulnerability and health report
A Python script on the Wazuh VM, run by cron at 07:00:
1.
Calls the Wazuh server API (port 55000) for: agent status and last keep-alive, SCAfailed checks per agent, and the vulnerability index (Critical and High per agent).
2.
Sends that data to
qwen2.5:14b
with a prompt asking for: top 5 risks ranked byexploitability and exposure, one fix per risk with the exact command or setting, andagent health problems.
3.
Writes
report-YYYY-MM-DD.md
to
/var/ossec/reports/
and logs a one-linesummary that Wazuh picks up.
Ask Claude for this script once Phase 3 is done; it needs your real API user.
4.4 Guardrails
The AI never runs commands. Every fix goes through you.
Check every CVE and fix it names against the CVE record or the vendor advisory;small models can invent details.
Home SOC Lab Build Guide
Page 10 of 15
Keep the Ollama port closed to everything except 10.10.30.0/24.
Optional: install Open WebUI in Docker on the host to chat with the models about analert.
Done when:
a failed-logon burst produces an
ai_triage
event with sensible advicewithin a minute.
Phase 5: Attack and detect (weekends 6–8)
Goal: run real attack techniques, confirm Wazuh sees each one, and write a rule whereverit doesn't.
5.1 Kali
1.
Import the prebuilt Kali VMware image, 2 vCPU, 3 GB, adapter VMnet3, static10.10.20.10, gateway 10.10.20.1.
2.
sudo apt update && sudo apt full-upgrade -y
, snapshot "kali-clean".
5.2 Atomic Red Team on the Windows client
1.
Revert the client to "clean-baseline". In admin PowerShell:
Set-MpPreference -DisableRealtimeMonitoring $true # lab only; re-enable afterIEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing)Install-AtomicRedTeam -getAtomics
2.
Run one technique at a time, e.g.
Invoke-AtomicTest T1003.001
(LSASS dump), then
Invoke-AtomicTest T1003.001 -Cleanup
.
5.3 The detection loop (repeat for each technique)
1.
Run the test and note the time.
2.
Search Wazuh events for that time window. Did an alert fire? At what level? Did the AItriage it?
3.
If not, find the raw Sysmon or Security event that shows it and write a rule in
local_rules.xml
(IDs 100000–109999).
4.
Run the test again to prove the rule fires, then revert the snapshot.
5.
Record the result in the tracker below and colour the technique in the MITRE ATT&CKNavigator.
Home SOC Lab Build Guide
Page 11 of 15
5.4 Starter techniques
5.5 Outsider attack scenario
Run these in order with Kali on VMnet5. This is a full intrusion from outside: recon, break-in, foothold, call home. For each step, find which SOC layer caught it.
ATT&CKID
Technique
How to run it
Detected?
T1110.001
Password guessing
Kali:
crackmapexec smb 10.10.10.20-u alice -p rockyou-small.txt
T1003.001
LSASS memory dump
Atomic test on client
T1547.001
Registry Run keypersistence
Atomic test on client
T1059.001
Malicious PowerShell
Atomic test on client
T1558.003
Kerberoasting
Kali:
impacket-GetUserSPNslab.local/alice -request
T1046
Network scan
Kali:
nmap -sV 10.10.10.0/24
(Suricata)
T1190
Web exploit
Kali:
sqlmap
against DVWA
Step
ATT&CKID
From Kali (outside)
Where theSOC shouldsee it
1. Recon
T1595
nmap -sS -p- 203.0.113.1
OPNsensedefault-blocklogs(thousands ofblockedports),Suricata scanalerts
Home SOC Lab Build Guide
Page 12 of 15
Step 6 should succeed at first, because the VICTIM rules allow any non-privatedestination. That is the lesson: write a Wazuh alert for "web server starts an outboundconnection", then fix the firewall so the web target can only answer inbound requests.Run the scenario again to prove both the detection and the fix.
Step
ATT&CKID
From Kali (outside)
Where theSOC shouldsee it
2. Webprobing
T1595.003
nikto -h http://203.0.113.1
Suricata web-scannersignatures,Apacheaccess log onthe webtarget
3. Loginbruteforce
T1110.001
hydra
against the DVWA login
Burst of failedlogins inApache logs;write a Wazuhfrequencyrule
4. Exploit
T1190
sqlmap -u"http://203.0.113.1/vulnerabilities/sqli/?id=1&Submit=Submit" --cookie=...
Suricata SQL-injectionalerts, Apachelogs with
UNIONSELECT
5.Foothold
T1059.004
DVWA command injection:
; id
then a reverseshell to 203.0.113.50:4444
Wazuh agenton the webtarget:
www-data
spawning
sh
;auditd ifenabled
6. Callhome
T1071
Listener on Kali
nc -lvnp 4444
Outboundconnectionfrom10.10.10.30 to203.0.113.50 inOPNsenselogs
Home SOC Lab Build Guide
Page 13 of 15
Compare with the insider scenario (5.4): insiders skip the firewall, so endpoint telemetry(Sysmon, Wazuh agents) does the catching. Outsiders have to pass through it, so thefirewall and Suricata see them first.
Done when:
every row above has a working detection and an AI triage note.
Phase 6: TheHive and Shuffle (weekends 9–10)
Goal: every serious alert becomes a case automatically, with the AI's triage attached.
1.
New VM: Ubuntu Server 24.04, 2 vCPU, 4 GB, 60 GB, VMnet4, static 10.10.30.20. InstallDocker and Docker Compose.
2.
TheHive:
deploy with the official Docker Compose setup from StrangeBee'sdocumentation (TheHive plus Cassandra and Elasticsearch). Limit Elasticsearch to 1GB heap. Log in at http://10.10.30.20:9000 and create an organisation and an API user.
3.
Shuffle:
deploy with the docker-compose file from the Shuffle GitHub repository. Login at https://10.10.30.20:3443.
4.
Wire them up:
a.
In Shuffle, create a workflow with a Webhook trigger and copy its URL.
b.
In Wazuh
ossec.conf
, add an
<integration>
named
shuffle
with that URL as
hook_url
and
<level>10</level>
.
c.
In the workflow, add TheHive app → Create alert, mapping rule description, agentname and level. Add a step that fetches the matching
ai_triage
record and putsit in the alert description.
5.
Shut down Kali while TheHive runs if RAM gets tight; check Task Manager stays below~90% memory.
Done when:
a Kerberoasting run creates a TheHive alert with the AI's summary andresponse steps.
Operating tips and troubleshooting
Daily start order:
OPNsense → Wazuh → DC → client and web target → Kali or TheHive.Suspend rather than shut down to resume quickly.
Evaluation licences:
Windows Server lasts 180 days, Windows 11 Enterprise 90 days.Run
slmgr /rearm
before expiry, or rebuild from your snapshots and notes.
Wazuh dashboard won't load:
usually the indexer ran out of memory.
sudo systemctlstatus wazuh-indexer
; lower the heap or give the VM more RAM.
Agent shows disconnected:
check the VICTIM → 10.10.30.10 ports 1514/1515 rule inOPNsense and the VM's DNS.
Home SOC Lab Build Guide
Page 14 of 15
No AI triage events:
from the Wazuh VM run
curlhttp://10.10.30.2:11434/api/tags
. No reply means the
OLLAMA_HOST
variable orthe Windows firewall rule is wrong. Then check
/var/ossec/logs/integrations.log
.
AI is slow:
only one model should be loaded at once;
ollama ps
shows what's inVRAM. Close games or GPU-heavy apps.
Host feels sluggish:
Memory over 90% in Task Manager means swapping; suspendKali or TheHive.
Backups:
export the Wazuh rules (
/var/ossec/etc/rules/
),
ossec.conf
and theOPNsense config (System → Configuration → Backups) to the host weekly.
Portfolio:
keep a short write-up for each detection (technique, evidence, rule, AIadvice). It is strong material for SOC and GRC interviews.
Home SOC Lab Build Guide
