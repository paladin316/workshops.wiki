# Welcome to the Workshops wiki! 
(Note this document is still in Draft - Just jotting down some ideas for now)

<p align="center">
<img src="https://user-images.githubusercontent.com/15706462/215912622-b134a0ce-c4c2-496e-9f5d-3769d2520103.png" width=75% height=75%>
</p>

First off, I would like to give a Big **Thanks** to those in the community who either developed or contributed to the projects used in this project. Without their community contributions many  projects like this one would not exist.
Thank you to the following:
* Remux - Lenny Zeltser and team - https://github.com/REMnux
* Velociraptor - Velocidex team - https://github.com/Velocidex/velociraptor
* FlareVM - Flare Team - https://github.com/mandiant/flare-vm
* AtomicRedTeam - Red Ccanary Team - https://github.com/redcanaryco/atomic-red-team
* Sysinternals - Mark Russinovich - https://github.com/Sysinternals
* sysmon-modular - Olaf Hartong - https://github.com/olafhartong/sysmon-modular
* Norbien - Brian Baskin - https://github.com/Rurik/Noriben
* Kape - Eric Zimmerman - https://github.com/EricZimmerman/KapeFiles
* Disable Defender Script - https://github.com/jeremybeaume/tools/blob/master/disable-defender.ps1

## Goals of this Project
The goal of this series of workshops is to help people learn how to build a Threat Research Environment to expand and learn about the various disciplines within Cyber Security. A secondary goal, is to build this system with little to no investment costs. Aside from already having a monitor, keyboard and mouse, the hardware I used for this project cost $200. Everything else used in this project is free!

Here are the specs for the system I used to build this project. I found this one on Amazon, the first mini pc I tested cost $150 but had a smaller hard drive that would not be enough for this project unless you added in a USB drive to supplement drive storage space:

* Lenovo ThinkCentre M900 Tiny Desktop - Example: [This is the system I used for this project](https://www.amazon.com/Lenovo-ThinkCentre-M900-Tiny-Desktop/dp/B084X4JVNL/ref=sr_1_4?keywords=lenovo+tiny&qid=1675185661&sr=8-4)
* Quad Core i7 6700T 2.8Ghz
* 16GB DDR4
* 512GB SSD Hard Drive
* External 5g wireless adapter 

The workshops will build off of each other to demonstrate how this discipline can be leveraged in day to day operation of a Blue/Red Team member. Examples of this of research will be covered in the different workshops presented as part of this project. The first workshop is this series is to build a Threat Research System, then build upon that.

**Minimum System Requirements:**
* Disk Space >= 200GB
* Memory >=8GB

### The Workshops for this project are:

1. Create Analysis System (This is the foundation of this project) 
2. Malware Analysis
3. Red Team Operations (RTO)
4. Forensics
5. Cyber Threat Intelligence (CTI)
6. Threat Hunting and Detection Engineering


# Workshop 1 - Create Analysis System

**Note: Here are the installation steps for building out the [Threat Research Analysis System](https://github.com/paladin316/workshops). This is a prerequisite for Workshop 2.**

## Why are we doing this?
Learning how to build a system like this covers various disciplines in Cyber Security and understanding these fundamentals can easily translate to other areas within the Cyber Security arena once you become proficient in these areas. There is also a direct relationship that links each of these areas together and that can be chained together to learn the concepts and practice end-to-end. The idea here, is if you understand the offensive techniques you can apply these to defense and vice versa. Learn the cause and effect or action/reaction, you can learn how these things work and how to identify/defend against the activity being researched. As a Red Teamer, you can learn how to apply evasion techniques to avoid being detected by the Blue Team. 

### Paladin316 Active Defense Principles: 

**Life-cycle of the Active Defense Process**

1. Active Preparation  - what is this?
2. Research  - what is this?
3. Data Analysis - what is this?
4. Defense - what is this?


Topics:
1. Review install scripts, talk about what they do.

2. High level review of the tools and use cases 
      * Sysmon / Splunk Logging 
      * Malware Analysis, 
, CaptureBat Python 
      * Remnux
      * FlareVM
      * Atomic Red Team
      * RTO
      * Velocirptor
      * Threat Hunting 
      * Detection Engineering 

3. Discuss Dos and Don'ts , talk about OpSec
      * Use a VPN to hide your true IP - why? Methods?
      * Do not connect or interact directly with attacker infrastructure - why ?
      * Don't tip off the Threat Actor - why?
      * Use Open Source Intelligence (OSINT) tools to research (Yes Google can be used as OSINT)



#  Workshop 2 - Malware Analysis

**Topics:**

1. StaticAnalysis 
2. Manual Dynamic Analysis 
3. Automated Analysis / Sandboxing
4. Techniques
    * OLE Analysis 
    * PE Analysis 
    * PDF Analysis
    * JS Analysis - Maybe?
    * Java Analysis - Maybe?
    * Shellcode Analysis 
    * Debugging (Review tools and techniques )
    * Disassembly (Review tools and techniques )



# Workshop 3 - Red Team Operations (RTO)

**Topics**

* What is Red Teaming vs Pentesting?
* Talk about RTO techniques and methods
* RTO Scenario Planning
  - Establish Goals & objectives 
  - What does winning look like?
* How to perform this as part of your research 
  - Threat Emulation vs Threat Scenario Development 



# Workshop 4 - Forensics

**Topics**

* Velociraptor Use Cases
* Kape Use Case
- How to use Kape and the various Utilities (Theses utilities can be used with or without Kape so this process if very useful of - knowing the How and Why)
- Talk about the various artifacts that can be obtained and why you want them (Processes the artifacts like - MFT,AppCache,ShimCache, and User Browser , etc…)

* Memory Analysis
- Memory acquisition process
- Type of tools used (Rekall, Volatility, etc)
- When, how and why to use one vs the other
- File Carving techniques and tools 

* Automate the Acquisition Process
- How to automate the acquisition process for both physical and memory artifacts
- Why this is important part of the process and the various ways to do this. Traditional forensic is typically not agile but for Cyber Incident Response it needs to be agile to assist IR with the meantime to respond approach. Preparation is key for this step in the process.


# Workshop 5 - Cyber Threat Intelligence (CTI)

**Topics:**
1. Everyday/Commodity IOCs
    * Need to be curated and constantly maintained - why?
    * Can go stale - why?
    * Confidence levels - why?
    
2. Advance Threat Actor IOCs 
     * High valued / High Confidence 
     * Short lived, need to be implemented quickly - why?
     
3. Threat Actor TTPs
     * Focus on behaviors
     * Look for high confidence telemetry - why?
     * Group behaviors - why?
     
5. Threat Actor Attribution
     * Sometimes hard to prove - why?
     * Can be used to identify next steps based on profile - why?
     * Should be prepared in advance to handle - why?
     * Process needs to be quick - why?
     
6. State of the Threat Landscape 
    * Constantly research to identify new TTPs - why ?
    * Trending to see where things are headed - why ?
    * Same as it ever was, old TTP I'm a new skin - why?



# Workshop 6 - Threat Hunting and Detection Engineering

### Definition of Cyber Threat Hunting:
Hunt for activity and behaviors that are not currently detected or alerted by Security Tools. To look for gaps in detection and alerting by hunting in the "in between spaces" of logged events.

**Topics**

* Tying it all together
* Live Threat Hunting
* Research Based Threat Hunting
* Cyber Intel Based Threat Hunting
* Active/Passive
* Proactive/Reactive

**Sources:**
* Unknown Data/Telemetry in Known Sources
* Unknown Data/Telemetry in unknown Sources
* External Hunting (Exposed DBs, API Keys, Your Data in 3rd Party Sources)
* CTI Sources, Blogs, Twitter, Internet
