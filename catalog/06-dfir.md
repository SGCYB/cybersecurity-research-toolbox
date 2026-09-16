# 06 Digital Forensics and Incident Response

[Back to the main catalog](../README.md)

**293 resources**

## DFIR Acquisition Filesystems

- [Acquire](<https://github.com/fox-it/acquire>) - Live-system image and hypervisor artifact acquisition for forensic analysis
- [APFS-FUSE](<https://github.com/sgan81/apfs-fuse>) - Read-only APFS access through FUSE
- [Arsenal Image Mounter](<https://github.com/ArsenalRecon/Arsenal-Image-Mounter>) - Mount forensic disk images on Windows; upstream offers AGPL terms for open-source use and separate commercial licensing
- [Artifact Collector](<https://github.com/forensicanalysis/artifactcollector>) - Single-binary forensic artifact collection across major operating systems
- [ArtiFast Lite](<https://www.forensafe.com/free.html>) - Free artifact viewer and parser; bookmark the vendor page and review current license and evidence-handling terms
- [Autopsy](<https://github.com/sleuthkit/autopsy>) - Extensible GUI forensic workstation built on The Sleuth Kit
- [bulk_extractor](<https://github.com/simsong/bulk_extractor>) - Parallel feature extraction from images without filesystem parsing
- [bulk_extractor-rec](<https://www.kazamiya.net/en/bulk_extractor-rec>) - Legacy record-carving extension and research for bulk_extractor
- [Crush Forensics](<https://github.com/kalink0/crush-forensics>) - Workbench for inspecting forensic archives and structured artifact formats
- [DFIR ORC](<https://github.com/DFIR-ORC/dfir-orc>) - Configurable high-volume Windows evidence collection and triage
- [Dissect](<https://github.com/fox-it/dissect>) - Unified parsers for disk images filesystems hypervisors and operating-system artifacts
- [FEX Imager](<https://getdataforensics.com/product/fex-imager/>) - Vendor-provided forensic image acquisition and verification utility
- [Foremost](<https://sourceforge.net/projects/foremost/>) - Legacy signature-based file carving utility distributed from its upstream project page
- [Forensic7z](<https://www.tc4shell.com/en/7zip/forensic7z/>) - 7-Zip plugin for browsing supported forensic image formats
- [hashdeep](<https://github.com/jessek/hashdeep>) - Recursive hashing audit and known-file comparison
- [IPED](<https://github.com/sepinf-inc/IPED>) - Large-scale indexing search carving and processing of digital evidence
- [LEAF](<https://github.com/alex-cart/LEAF>) - Bookmark only: Linux evidence-acquisition framework with no detected open-source license at review; verify terms and acquisition authority
- [libbde](<https://github.com/libyal/libbde>) - Access and mount BitLocker-encrypted volumes
- [libewf](<https://github.com/libyal/libewf>) - Read write verify recover and mount EWF forensic evidence formats
- [libpff](<https://github.com/libyal/libpff>) - Read and recover Outlook PST OST and PAB stores
- [libvshadow](<https://github.com/libyal/libvshadow>) - Read and export Windows Volume Shadow Snapshot stores
- [Magnet Acquire](<https://www.magnetforensics.com/download/acquire>) - Vendor acquisition utility for supported computers and mobile devices
- [Magnet Encrypted Disk Detector](<https://magnet.tools/MagnetEncryptedDiskDetector>) - Detect supported encrypted physical and logical drives before acquisition
- [MultiDrive](<https://multidrive.io/>) - Vendor disk backup cloning and erase utility; validate write-blocking and forensic suitability before evidence use
- [OSFClone](<https://www.osforensics.com/tools/create-disk-images.html>) - Create and verify forensic disk images from a bootable environment
- [OSFMount](<https://www.osforensics.com/tools/mount-disk-images.html>) - Mount supported forensic image formats for read-oriented analysis
- [pytsk3](<https://github.com/py4n6/pytsk>) - Python bindings for The Sleuth Kit image and filesystem analysis
- [Scalpel](<https://github.com/sleuthkit/scalpel>) - High-performance file carving using configurable signatures
- [sidr](<https://github.com/strozfriedberg/sidr>) - Bookmark only: forensic search-index reporting utility whose license metadata was not machine-detectable at review
- [TestDisk and PhotoRec](<https://github.com/cgsecurity/testdisk>) - Partition recovery filesystem repair and signature-based file carving
- [The Sleuth Kit](<https://github.com/sleuthkit/sleuthkit>) - Low-level disk-image and filesystem forensic analysis
- [TRACE Forensic Toolkit](<https://github.com/Gadzhovski/TRACE-Forensic-Toolkit>) - Graphical analysis of disk images and common forensic artifacts
- [triagectl](<https://github.com/plonxyz/triagectl>) - Bookmark only: macOS endpoint triage collector with no detected open-source license at review
- [USB Detective Community Edition](<https://usbdetective.com/community-download/>) - Analyze USB device artifacts using the vendor community edition
- [VSC Toolset](<https://df-stream.com/vsc-toolset/>) - Inspect and extract evidence from Windows Volume Shadow Copies
- [xmount](<https://github.com/mika/xmount>) - Read-only or copy-on-write conversion and mounting of disk image formats

## DFIR Android

- [ALEAPP](<https://github.com/abrignoni/ALEAPP>) - Modular parsing and reporting of Android artifacts
- [ALEX](<https://github.com/prosch88/ALEX>) - Acquire selected files from authorized Android devices through ADB
- [Andriller](<https://github.com/den4uk/andriller>) - Extract and decode Android backup and device artifacts
- [Androguard](<https://github.com/androguard/androguard>) - Analyze reverse engineer and inspect Android applications
- [android_triage](<https://github.com/RealityNet/android_triage>) - Bookmark only: Android triage scripts with no detected open-source license at review; acquire only with authority
- [android-bits](<https://github.com/cclgroupltd/android-bits>) - Parse Android binary XML and related forensic structures
- [AndroidQF](<https://github.com/mvt-project/androidqf>) - Consensual Android evidence acquisition under the custom MVT license
- [APKiD](<https://github.com/rednaga/APKiD>) - Identify Android packers protectors obfuscators and compilers
- [Apktool](<https://github.com/iBotPeaches/Apktool>) - Decode and rebuild Android APK resources and smali
- [dex2jar](<https://github.com/pxb1988/dex2jar>) - Translate Android DEX bytecode into Java class formats for analysis
- [JADX](<https://github.com/skylot/jadx>) - Dex and APK decompiler with graphical and command-line interfaces
- [Quark Engine](<https://github.com/ev-flow/quark-engine>) - Android malware scoring and behavior analysis framework

## DFIR Apple iOS

- [APOLLO](<https://github.com/mac4n6/APOLLO>) - Pattern-of-life SQL queries for Apple system and app databases
- [Arsenic](<https://northloopconsulting.com/blog/f/introducing-arsenic>) - Vendor page for iOS triage backup and analysis tooling
- [ASP Search](<https://github.com/stark4n6/ASP-Search>) - Search Apple App Store package metadata for bundle identification
- [Bundle ID Finder](<https://offcornerdev.com/bundleid.html>) - Look up Apple bundle identifiers while interpreting mobile artifacts
- [ccl-segb](<https://github.com/cclgroupltd/ccl-segb>) - Read Apple SEGB and Biome data for artifact analysis
- [Fuji](<https://github.com/Lazza/Fuji>) - Graphical workflow for logical forensic acquisition from macOS systems
- [Hexordia Sysdiagnose Monitoring Tool](<https://www.hexordia.com/hexordia-sysdiagnose-log-toolkit>) - Analyze lawfully acquired Apple sysdiagnose logging artifacts
- [Hexordia Syslog Monitor](<https://www.hexordia.com/hexordia-syslog-monitoring-tool>) - Monitor and preserve supported mobile-device syslog output
- [HunterM](<https://github.com/cocopollo/HunterM>) - Bookmark only: macOS forensic collection and analysis project with no detected open-source license at review
- [iCatch](<https://github.com/AXYS-Cyber/iCatch>) - Bookmark only: Apple cache database parser whose license metadata was not machine-detectable at review
- [iCopyBot Plist Editor](<https://www.icopybot.com/plist-editor.htm>) - View and edit Apple property lists; work only on forensic copies
- [iLEAPP](<https://github.com/abrignoni/iLEAPP>) - Modular parsing and reporting of iOS artifacts
- [iOS Sysdiagnose Forensic Scripts](<https://github.com/cheeky4n6monkey/iOS_sysdiagnose_forensic_scripts>) - Bookmark only: parse lawfully acquired iOS sysdiagnose artifacts; verify licensing before use
- [ios_triage](<https://github.com/RealityNet/ios_triage>) - Bookmark only: iOS triage acquisition scripts with no detected open-source license at review; use only on authorized devices
- [iTunes Backup Explorer](<https://github.com/MaxiHuHe04/iTunes-Backup-Explorer>) - Inspect and extract files from encrypted and unencrypted iOS backups
- [iTunes Backup Reader](<https://github.com/jfarley248/iTunes_Backup_Reader>) - Parse iTunes backup manifests and recover selected files
- [libimobiledevice](<https://github.com/libimobiledevice/libimobiledevice>) - Open protocol library and utilities for iOS device access and backups
- [Lost Apples](<https://github.com/joshuahickman1/Lost_Apples>) - Parse Apple Find My and Bluetooth tracker artifacts
- [mac_apt](<https://github.com/ydkhatri/mac_apt>) - Extensive APFS HFS macOS and iOS artifact analysis
- [MacForensics](<https://github.com/ydkhatri/MacForensics>) - Bookmark only: macOS forensic scripts with no detected open-source license at review
- [macOS UnifiedLogs](<https://github.com/mandiant/macos-UnifiedLogs>) - Parse Apple Unified Log archives across platforms
- [macosac](<https://github.com/mnrkbys/macosac>) - Collect a configurable set of macOS forensic artifacts
- [Mac-Triage](<https://github.com/a1l4m/Mac-Triage>) - Collect macOS triage artifacts for authorized forensic analysis
- [Magnet Apple Warrant Return Assistant](<https://www.magnetforensics.com/resources/magnet-apple-warrant-return-assistant>) - Process lawfully obtained Apple warrant-return packages into reviewable evidence
- [Mushy Plist Viewer](<https://www.doubleblak.com/app.php?id=Mushy>) - View supported XML and binary Apple property-list evidence
- [parse_sms.db](<https://github.com/h4x0r/parse_sms.db>) - Parse messages and attachments from an acquired iOS sms.db database
- [pymobiledevice3](<https://github.com/doronz88/pymobiledevice3>) - Acquire backups logs crash reports PCAP and service data from iOS devices
- [UFADE](<https://github.com/prosch88/UFADE>) - Acquire selected files from authorized iOS devices through pymobiledevice3

## DFIR Chromeos

- [cLeapp](<https://github.com/markmckinnon/cLeapp>) - Bookmark only: ChromeOS logs events and protobuf parser with no detected open-source license at review; verify terms before use
- [Magnet Chromebook Acquisition Assistant](<https://www.magnetforensics.com/resources/magnet-chromebook-acquisition-assistant/>) - Guide and utility for consented or legally authorized Chromebook acquisition

## DFIR Cloud SaaS

- [ALFA](<https://github.com/invictus-ir/ALFA>) - Acquire and analyze Google Workspace audit data
- [AWS Automated IR and Forensics](<https://github.com/awslabs/aws-automated-incident-response-and-forensics>) - Automate EC2 isolation snapshots and forensic acquisition
- [Cloud Forensics Utils](<https://github.com/google/cloud-forensics-utils>) - Acquire and process GCP AWS and Azure forensic evidence
- [Cloud Investigate](<https://github.com/op7ic/Cloud-Investigate>) - Bookmark only: cloud investigation scripts whose license metadata was not machine-detectable at review; use only in authorized tenants
- [CloudGrappler](<https://github.com/Permiso-io-tools/CloudGrappler>) - Hunt suspicious activity in CloudTrail and Azure logs
- [DFIR-O365RC](<https://github.com/ANSSI-FR/DFIR-O365RC>) - Collect Microsoft 365 and Entra logs for incident response
- [DriveFS Sleuth](<https://github.com/AmgdGocha/DriveFS-Sleuth>) - Automate analysis of Google Drive for desktop disk artifacts
- [Invictus-AWS](<https://github.com/invictus-ir/Invictus-AWS>) - Enumerate acquire and analyze AWS incident-response evidence
- [MDE DFIR Resources](<https://github.com/cyb3rmik3/MDE-DFIR-Resources>) - Investigation queries and collection resources for Microsoft Defender for Endpoint
- [Microsoft Analyzer Suite](<https://github.com/LETHAL-FORENSICS/Microsoft-Analyzer-Suite>) - Analyze acquired Microsoft 365 and Entra ID evidence for incident response
- [Microsoft Extractor Suite](<https://github.com/invictus-ir/Microsoft-Extractor-Suite>) - Acquire Microsoft 365 Azure and Entra incident-response evidence
- [SANS FOR509 Resources](<https://github.com/dlcowen/sansfor509>) - Public scripts supporting enterprise and cloud incident-response analysis
- [Senrigan](<https://github.com/Yamato-Security/senrigan>) - Offline AWS CloudTrail threat hunting with curated detections
- [Untitled Goose Tool](<https://github.com/cisagov/untitledgoosetool>) - Collect and analyze Entra Azure Microsoft 365 Defender and D4IoT artifacts

## DFIR Database Artifacts

- [FQLite](<https://github.com/pawlaszczyk/fqlite>) - Recover and inspect live and deleted records from SQLite databases
- [SQLite Deleted Records Parser](<https://github.com/mdegrazia/SQLite-Deleted-Records-Parser>) - Bookmark only: legacy SQLite deleted-record parser with no detected open-source license at review
- [SQLite Examiner](<https://www.foxtonforensics.com/sqlite-database-examiner/>) - Inspect SQLite database structures and records using a vendor viewer
- [SQLiteWalker](<https://github.com/stark4n6/SQLiteWalker>) - Locate SQLite databases in folders or archives and summarize their contents

## DFIR Linux Unix

- [Fennec](<https://github.com/AbdulRhmanAlfaifi/Fennec>) - Collect selected forensic artifacts from Linux and other Unix-like hosts
- [LAP](<https://github.com/linuxartifactparser/LAP>) - Bookmark only: Linux artifact parser with no detected open-source license at review; verify terms before use

## DFIR Memory Live Response

- [AVML](<https://github.com/microsoft/avml>) - Portable static Linux memory acquisition tool
- [Belkasoft RAM Capturer](<https://belkasoft.com/ram-capturer>) - Vendor-provided physical-memory acquisition utility
- [Belkasoft T](<https://belkasoft.com/t>) - Vendor-provided endpoint triage and live-response utility
- [BSOD BitLocker Recover](<https://github.com/fishermavis/BSOD_bitlocker_recover>) - Bookmark only: carve BitLocker VMK material from authorized crash evidence; verify licensing and safeguard recovered secrets
- [Collect-MemoryDump](<https://github.com/LETHAL-FORENSICS/Collect-MemoryDump>) - Automate creation and documentation of Windows memory snapshots
- [Cyber Triage Lite](<https://www.cybertriage.com/blog/digital-forensics-tool-kit/free-dfir-with-cyber-triage-lite-intro-and-usb-based-collection/>) - Vendor guide and landing page for free endpoint triage and USB collection workflows
- [CyberPipe](<https://github.com/dwmetz/CyberPipe>) - Collect memory and disk artifacts for incident-response investigations
- [CyLR](<https://github.com/orlikoski/CyLR>) - Collect forensic artifacts from live endpoints into a portable archive
- [DumpIt for Linux](<https://github.com/MagnetForensics/dumpit-linux>) - Acquire physical memory from supported Linux systems
- [FastIR Collector](<https://github.com/SekoiaLab/Fastir_Collector>) - Collect and analyze common Windows incident-response artifacts
- [Fleet](<https://github.com/fleetdm/fleet>) - Manage osquery fleets for inventory policy and incident queries
- [GRR Rapid Response](<https://github.com/google/grr>) - Centralized remote live forensics and fleet investigation
- [IR Rescue](<https://github.com/diogo-fernan/ir-rescue>) - Live response scripts for host evidence collection
- [LiME](<https://github.com/jtsylve/LiME>) - Loadable kernel module for Linux and Android memory capture
- [Linpmem](<https://github.com/Velocidex/Linpmem>) - Linux physical-memory acquisition utility
- [Magnet DumpIt for Windows](<https://www.magnetforensics.com/resources/magnet-dumpit-for-windows/>) - Vendor-provided Windows physical-memory acquisition utility
- [Magnet Process Capture](<https://www.magnetforensics.com/resources/magnet-process-capture/>) - Capture process memory and related metadata during authorized live response
- [Magnet RAM Capture](<https://www.magnetforensics.com/resources/magnet-ram-capture/>) - Acquire Windows physical memory for offline analysis
- [Magnet Response](<https://magnet.tools/MagnetResponse>) - Collect selected endpoint artifacts for incident-response triage
- [MemNixFS](<https://github.com/MemNixFS/MemNixFS>) - Expose Linux memory structures through a navigable forensic filesystem
- [MemProcFS](<https://github.com/ufrisk/MemProcFS>) - Mount memory as a virtual filesystem and expose forensic APIs
- [MemProcFS Analyzer](<https://github.com/LETHAL-FORENSICS/MemProcFS-Analyzer>) - Automate forensic analysis of Windows memory images with MemProcFS
- [MemProcFSHunter](<https://github.com/memprocfshunt/MemProcFSHunter>) - Legacy hunting workflow over MemProcFS-exposed memory artifacts
- [mquire](<https://github.com/trailofbits/mquire>) - Type-aware Linux memory analysis using kernel BTF and kallsyms metadata
- [osquery](<https://github.com/osquery/osquery>) - Query operating-system state and artifacts as relational tables
- [Rekall](<https://github.com/google/rekall>) - Discontinued memory analysis framework retained for historic cases
- [SuperMem](<https://github.com/CrowdStrike/SuperMem>) - Orchestrate triage-oriented processing of Windows memory images
- [Sysinternals Utilities](<https://learn.microsoft.com/sysinternals/downloads/>) - Microsoft endpoint inspection troubleshooting and live-response utilities
- [UAC](<https://github.com/tclahr/uac>) - Comprehensive Unix-like live-response artifact collector
- [Velociraptor](<https://github.com/Velocidex/velociraptor>) - Endpoint collection live response VQL hunting and DFIR at scale
- [Volatility 2](<https://github.com/volatilityfoundation/volatility>) - Legacy framework retained only for historic profiles and plugins
- [Volatility 3](<https://github.com/volatilityfoundation/volatility3>) - Current memory-forensics framework under a custom non-OSI Volatility license
- [Volatility Workbench](<https://www.osforensics.com/tools/volatility-workbench.html>) - Graphical front end for supported Volatility memory-analysis workflows
- [VolWeb](<https://github.com/k1nd0ne/VolWeb>) - Centralized web interface for controlled Volatility memory-analysis workflows
- [WinPmem](<https://github.com/Velocidex/WinPmem>) - Windows physical-memory acquisition driver and client

## DFIR Methodology Reference

- [13Cubed Downloads](<https://www.13cubed.com/#downloads>) - DFIR reference posters tools and educational downloads
- [AboutDFIR](<https://aboutdfir.com/>) - Curated DFIR tools training events and community resources
- [AboutDFIR KAPE Guide](<https://aboutdfir.com/toolsandartifacts/windows/kape/>) - Practical guide to KAPE collection and processing
- [AboutDFIR MFTECmd Guide](<https://aboutdfir.com/toolsandartifacts/windows/mft-explorer-mftecmd/>) - Workflow for parsing and interpreting NTFS MFT evidence
- [AboutDFIR RECmd Guide](<https://aboutdfir.com/toolsandartifacts/windows/registry-explorer-recmd/>) - Workflow for Windows Registry Explorer and RECmd analysis
- [AboutDFIR Timeline Explorer Guide](<https://aboutdfir.com/toolsandartifacts/windows/timeline-explorer/>) - Workflow for reviewing and filtering forensic CSV timelines
- [Adding SIFT and REMnux to Windows Forensics](<https://bakerstreetforensics.com/2021/05/26/adding-sift-and-remnux-to-your-windows-forensics-environment/>) - Lab guide for integrating analysis virtual machines with a Windows workstation
- [Android and iOS Acquisition Recommendations](<https://smarterforensics.com/2021/12/android-and-ios-acquisition-recommendations/>) - Practical considerations for repeatable mobile-device acquisitions
- [Android Forensics References](<https://github.com/RealityNet/Android-Forensics-References>) - Bookmark-only index of Android forensic artifacts research and methodology; verify linked-source terms
- [Applied Incident Response Resources](<https://appliedincidentresponse.com/resources>) - Incident response references cheat sheets and investigation guidance
- [Build Your DFIR Lab](<https://bluecapesecurity.com/build-your-lab/>) - Guidance for constructing an isolated digital forensics laboratory
- [BYOM Mobile Forensics Methodology](<https://blog.digital-forensics.it/2020/04/byom-build-your-own-methodology-in.html>) - Build-your-own methodology for repeatable mobile-device investigations
- [Detecting Android Factory Resets](<https://thebinaryhick.blog/2021/08/19/wipeout-detecting-android-factory-resets/>) - Artifact-focused methodology for identifying Android factory-reset activity
- [DFIQ](<https://dfiq.org/>) - Structured Digital Forensics Investigative Questions for planning evidence collection and analysis
- [DFIR Reporting Primer](<https://joshbrunty.github.io/2021/01/27/reporting.html>) - Guidance for clear reproducible and defensible forensic reports
- [DFIR Review](<https://dfrws.org/dfir-review/>) - Peer review and discussion of digital forensic tools and research
- [Digital Forensics Guide](<https://github.com/mikeroyal/Digital-Forensics-Guide>) - Bookmark-only broad digital-forensics learning and tooling guide; verify linked-source licenses
- [Encrypted Disk Discovery on Live Systems](<https://blog.elcomsoft.com/2020/07/live-system-analysis-discovering-encrypted-disk-volumes/>) - Methodology for identifying mounted and encrypted volumes during authorized live response
- [Evids](<https://evids.dfir.tips/>) - Searchable reference for forensic evidence sources and artifacts
- [EZ Tools Manuals](<https://leanpub.com/eztoolsmanuals>) - Detailed third-party manuals for Eric Zimmerman forensic utilities
- [Forensic Imaging a Surface Pro](<https://bakerstreetforensics.com/2021/01/27/forensic-imaging-a-microsoft-surface-pro/>) - Procedure and caveats for imaging supported Microsoft Surface devices
- [Incident Response Methodologies](<https://github.com/certsocietegenerale/IRM>) - Bookmark-only incident response playbooks whose repository has no detected open-source license at review
- [iOS Forensics References](<https://github.com/RealityNet/iOS-Forensics-References>) - Bookmark-only index of iOS forensic artifacts research and methodology; verify linked-source terms
- [Jai Minton DFIR Cheat Sheets](<https://www.jaiminton.com/cheatsheet/DFIR/>) - Concise digital forensics and incident response command references
- [KAPE Documentation](<https://ericzimmerman.github.io/KapeDocs/#!index.md>) - Official documentation for KAPE targets modules and collection workflows
- [LEAPPs Project](<https://leapps.org/>) - Project hub for Android iOS desktop returns and vehicle LEAPP parsers
- [Lenny Zeltser Cheat Sheets](<https://zeltser.com/cheat-sheets/>) - Malware analysis and incident response cheat-sheet collection
- [macOS Forensic Artifact Workbook](<https://docs.google.com/spreadsheets/d/1X2Hu0NE2ptdRj023OVWIGp5dqZOw-CfxHLOW_GNGpX8/edit#gid=1317205466>) - Community workbook mapping macOS artifacts and analysis references
- [Malware Archaeology Cheat Sheets](<https://www.malwarearchaeology.com/cheat-sheets>) - Windows logging and forensic analysis cheat sheets
- [Microsoft Incident Response Ninja Hub](<https://techcommunity.microsoft.com/blog/microsoftsecurityexperts/welcome-to-the-microsoft-incident-response-ninja-hub/4243594>) - Microsoft incident-response guidance training and investigation resources
- [NIST Artifact Catalog](<https://artcat.nist.gov/all-artifacts>) - Searchable catalog of forensic artifacts and their evidentiary meaning
- [Peer Review Checklist for Mobile Forensics](<https://www.hexordia.com/blog/gc0vnvj80ogwx724ovu7avzwvjl742>) - Checklist for independent review of mobile forensic methods and conclusions
- [RegSeek](<https://regseek.github.io/>) - Searchable Windows Registry forensic artifact reference
- [RULER](<https://ruler-project.github.io/>) - Structured approach for reasoning about and documenting digital forensic conclusions
- [SANS Blue Team Wiki](<https://wiki.sans.blue/#!index.md>) - Defensive investigation commands references and workflow notes
- [Six Steps to Successful Mobile Validation](<https://www.sans.org/white-papers/six-steps-to-successful-mobile-validation/>) - Methodology for validating mobile forensic processes and results
- [SWGDE Forensics Publications](<https://www.swgde.org/documents/published-by-committee/forensics/>) - Published best-practice documents for digital and multimedia evidence handling
- [Validating a Timestamp](<https://sqliteforensictoolkit.com/validating-a-timestamp/>) - Method for corroborating timestamp interpretation against artifact context
- [Windows Event ID Workbook](<https://docs.google.com/spreadsheets/d/1BhR3cymZ53ZJfJdKAGKszuB-jgsr8GBJBOCJl50WGKE/>) - Community workbook of Windows event identifiers for forensic interpretation
- [Windows Forensic Handbook](<https://psmths.gitbook.io/windows-forensics/>) - Practical reference for Windows forensic artifacts and analysis workflows
- [Windows To Go for Offline Collections](<https://www.magnetforensics.com/blog/how-to-build-a-windows-10-windows-to-go-drive-to-support-offline-collections-with-magnet-outrider-and-magnet-acquire>) - Build guidance for an authorized offline-collection environment
- [Winprocs](<https://winprocs.dfir.tips/>) - Reference for legitimate Windows processes and investigation context

## DFIR Mobile Cross Platform

- [ArtEx](<https://doubleblak.com/app.php?id=ArtEx2>) - Parse and view supported Apple and mobile forensic artifacts
- [batch-leapp](<https://github.com/abrignoni/batch-leapp>) - Bookmark only: batch orchestration for LEAPP parsers with no detected open-source license at review
- [DLEAPP](<https://github.com/abrignoni/DLEAPP>) - Parse Electron and Chromium desktop-application artifacts using LEAPP conventions
- [Evanole Community Edition](<https://learn.hexordia.com/products/Evanole-CE-696a627845b1bd54648d75d0>) - Community edition for mobile-device acquisition and analysis workflows
- [LAVA Releases](<https://github.com/leapps-org/LAVA-releases>) - Bookmark only: release-only LEAPP visualizer distribution; independently verify provenance signatures source availability and terms
- [MEAT](<https://github.com/jfarley248/MEAT>) - Legacy mobile evidence acquisition toolkit for test and authorized devices
- [MobSF](<https://github.com/MobSF/Mobile-Security-Framework-MobSF>) - Automated static and dynamic Android and iOS application analysis
- [MVT](<https://github.com/mvt-project/mvt>) - Mobile spyware trace detection under a custom consensual-use license
- [RLEAPP](<https://github.com/abrignoni/RLEAPP>) - Parse return and device-service artifact sets using the LEAPP framework
- [Trueseeing](<https://github.com/alterakey/trueseeing>) - Static and dynamic security analysis of Android and iOS applications
- [UFDR2DIR](<https://github.com/DFIRScience/UFDR2DIR>) - Reconstruct an original directory tree from an acquired Cellebrite UFDR
- [VLEAPP](<https://github.com/abrignoni/VLEAPP>) - Parse supported vehicle logs events and properties using LEAPP conventions

## DFIR Support Utilities

- [balenaEtcher](<https://github.com/balena-io/etcher>) - Write verified forensic-lab operating-system images to removable media
- [BitLocker Key Finder](<https://github.com/northloopforensics/Bitlocker_Key_Finder>) - Bookmark only: locate BitLocker recovery material in authorized evidence; verify licensing and protect any recovered keys
- [Copy PhotoRec Files by Extension](<https://github.com/lconte-legacy/Copy-PhotoRecFilesbyExtension.ps1>) - Sort recovered PhotoRec output by file extension for review
- [Cyberduck](<https://github.com/iterate-ch/cyberduck>) - Access authorized cloud and file-transfer stores for evidence collection
- [DB Browser for SQLite](<https://github.com/sqlitebrowser/sqlitebrowser>) - Inspect and query SQLite databases through a desktop interface
- [DBeaver Community](<https://github.com/dbeaver/dbeaver>) - Inspect databases through a general-purpose open-source SQL client
- [DbSchema Community](<https://dbschema.com/download.html>) - Visualize and inspect supported database schemas
- [DCode Timestamp Converter](<https://www.digital-detective.net/dcode/>) - Decode and convert common date and timestamp representations locally
- [DFIRRegex](<https://github.com/AndrewRathbun/DFIRRegex>) - Reusable regular expressions for locating and validating common forensic artifacts
- [Diffchecker](<https://www.diffchecker.com/>) - Compare text and structured data; do not submit confidential evidence to a public service
- [DirLister](<https://github.com/SanderSade/DirLister>) - Legacy directory inventory and export utility for evidence review
- [Everything Search](<https://www.voidtools.com/>) - Rapidly index and search filenames on examination workstations
- [EverythingToolbar](<https://github.com/srwi/EverythingToolbar>) - Bookmark only: Windows search-toolbar integration whose license metadata was not machine-detectable at review
- [ExifToolGUI](<https://exiftool.org/forum/index.php?topic=2750.0>) - Legacy graphical front end for ExifTool metadata inspection
- [Forensic Image Tools](<https://github.com/fit-project/fit>) - Acquire and process forensic images; verify authority and local evidence-handling requirements before use
- [GPXSee](<https://github.com/tumic0/GPXSee>) - Visualize GPX KML and other geospatial track evidence locally
- [grex](<https://github.com/pemistahl/grex>) - Generate readable regular expressions from investigator-supplied examples
- [HexEd.it](<https://hexed.it/>) - Browser-based hex editor; do not open confidential evidence until local-processing behavior is independently verified
- [HxD](<https://mh-nexus.de/en/hxd/>) - Local hex disk and memory editor for forensic copies and lab data
- [Imm2Virtual](<https://github.com/nannib/Imm2Virtual>) - Bookmark only: convert forensic images for virtual-machine review; verify licensing and work from copies
- [Lumyx Path Builder](<https://lumyx-inc.github.io/path-builder/>) - Build and normalize forensic artifact paths from known path elements
- [Magika](<https://google.github.io/magika/>) - Identify file content types using a maintained local inference tool
- [Rufus](<https://github.com/pbatard/rufus>) - Create bootable USB media for controlled acquisition and analysis environments
- [TeraCopy](<https://www.codesector.com/downloads>) - Copy and verify large evidence working sets while retaining operation logs
- [Ventoy](<https://github.com/ventoy/Ventoy>) - Prepare multi-image boot media for controlled forensic and recovery labs
- [WizTree](<https://wiztreefree.com/download>) - Visualize filesystem space use and locate large files on examination systems

## DFIR Timeline Logs

- [Chainsaw](<https://github.com/WithSecureLabs/chainsaw>) - Hunt EVTX MFT SRUM Shimcache and Amcache with Sigma support
- [chroniq](<https://github.com/thisislola/chroniq>) - Normalize and explore timestamps during timeline analysis
- [dfTimewolf](<https://github.com/log2timeline/dftimewolf>) - Orchestrate forensic collection processing and export recipes
- [Fluent Bit](<https://github.com/fluent/fluent-bit>) - Collect process and route logs and telemetry
- [forensic-timeliner](<https://github.com/acquiredsecurity/forensic-timeliner>) - Bookmark only: forensic timeline workflow whose license metadata was not machine-detectable at review
- [Grafana Loki](<https://github.com/grafana/loki>) - Scalable indexed log aggregation and query platform
- [Hayabusa](<https://github.com/Yamato-Security/hayabusa>) - Fast EVTX timeline and threat hunting with curated rules
- [IRFlow Timeline](<https://github.com/r3nzsec/irflow-timeline>) - Explore incident-response timelines in an interactive local interface
- [lnav](<https://github.com/tstack/lnav>) - Interactive log navigator with format recognition and SQL queries
- [OpenSearch](<https://github.com/opensearch-project/OpenSearch>) - Open search and analytics backend with security analytics
- [Plaso](<https://github.com/log2timeline/plaso>) - Create super-timelines from disk images filesystems and logs
- [syslog-ng](<https://github.com/syslog-ng/syslog-ng>) - Flexible system log collection parsing and routing
- [time_decode](<https://github.com/digitalsleuth/time_decode>) - Decode and encode numerous timestamp formats encountered in forensic artifacts
- [Timesketch](<https://github.com/google/timesketch>) - Collaborative forensic timeline analysis annotation and search
- [Timestamped](<https://thebinaryhick.blog/2026/08/16/timestamped/>) - Decode forensic timestamp formats on macOS
- [Vector](<https://github.com/vectordotdev/vector>) - High-performance observability data collection and transformation
- [Zircolite](<https://github.com/wagga40/Zircolite>) - Run Sigma detections over EVTX Auditd and structured logs

## DFIR Tooling Indexes

- [ArtifactParsers](<https://github.com/Digital-Forensics-Discord-Server/ArtifactParsers>) - Community index of parsers and tools mapped to known digital-forensic artifacts
- [Awesome KAPE](<https://github.com/AndrewRathbun/Awesome-KAPE>) - Curated KAPE targets modules guides and community resources
- [Awesome LEAPPs](<https://github.com/stark4n6/Awesome-LEAPPs>) - Curated index of LEAPP parsers plugins and supporting resources
- [DFIR Mind Maps](<https://github.com/AndrewRathbun/DFIRMindMaps>) - Visual maps of digital-forensic concepts artifacts and investigation workflows
- [Eric Zimmerman Tools](<https://ericzimmerman.github.io/#!index.md>) - Official index of Windows forensic parsers viewers and timeline utilities
- [Malware Tools List](<https://github.com/ashemery/malware-tools>) - Bookmark-only index may lead to sample-handling and malware-analysis services; isolate research and never upload confidential evidence

## DFIR Windows

- [bmc-tools](<https://github.com/ANSSI-FR/bmc-tools>) - Parse and reconstruct Windows Remote Desktop bitmap-cache artifacts
- [Browser History Viewer](<https://www.foxtonforensics.com/browser-history-viewer/>) - View and report browsing history from supported desktop browsers
- [Browser Reviewer](<https://github.com/gustavoparedes/Browser-Reviewer>) - Portable review of Firefox and Chromium browsing artifacts
- [CimSweep](<https://github.com/mattifestation/CimSweep>) - Legacy CIM and WMI incident-response hunting toolkit
- [DeepBlueCLI](<https://github.com/sans-blue-team/DeepBlueCLI>) - Hunt for suspicious activity in Windows event logs
- [dfir_ntfs](<https://github.com/msuhanov/dfir_ntfs>) - Low-level NTFS FAT and exFAT forensic parsers
- [ESE Analyst](<https://github.com/MarkBaggett/ese-analyst>) - Bookmark only: Windows ESE database analysis project with no detected open-source license at review; verify terms before use
- [EventTranscriptParser](<https://github.com/stuxnet999/EventTranscriptParser>) - Extract forensic records from Windows EventTranscript diagnostic databases
- [EVTX](<https://github.com/omerbenamram/EVTX>) - Fast safe Windows EVTX parser and web viewer
- [EVTXtract](<https://github.com/williballenthin/EVTXtract>) - Recover EVTX fragments from raw binary data
- [ForensicArtifacts](<https://github.com/ForensicArtifacts/artifacts>) - Machine-readable forensic artifact definitions across operating systems
- [GoAuditParser](<https://github.com/mandiant/GoAuditParser>) - Parse and search endpoint audit collections
- [Hindsight](<https://github.com/RyanDFIR/hindsight>) - Parse and report Chrome and Chromium browser artifacts
- [INDXParse](<https://github.com/williballenthin/INDXParse>) - Legacy suite for inspecting NTFS INDX and related artifacts
- [Install EZTools](<https://github.com/sethenoka/Install_EZTools>) - Bookmark only: installer for Eric Zimmerman tools with no detected open-source license at review; inspect before execution
- [KAPE EZTools Ancillary Updater](<https://github.com/AndrewRathbun/KAPE-EZToolsAncillaryUpdater>) - Update ancillary KAPE and Eric Zimmerman resources in a controlled toolkit tree
- [KAPE Files](<https://github.com/EricZimmerman/KapeFiles>) - Community forensic target and module definitions without closed KAPE binaries
- [LnkParse3](<https://github.com/Matmaus/LnkParse3>) - Parse Windows shortcut LNK files to structured output
- [Logon Session Auditor](<https://github.com/0xHasanM/LogonSessionAuditor>) - Derive Windows logon and logoff sessions from Security EVTX logs
- [LogonTracer](<https://github.com/JPCERTCC/LogonTracer>) - Visualize Windows logon relationships and authentication activity
- [MFT](<https://github.com/omerbenamram/mft>) - High-performance NTFS Master File Table parser
- [MFT Browser](<https://github.com/kacos2000/MFT_Browser>) - Graphically inspect and search parsed NTFS MFT records
- [Mft2Csv](<https://github.com/jschicht/Mft2Csv>) - Export NTFS Master File Table record information to CSV
- [Noriben](<https://github.com/Rurik/Noriben>) - Summarize Process Monitor traces for dynamic analysis
- [NTFS Log Tracker](<https://sites.google.com/site/forensicnote/ntfs-log-tracker>) - Legacy graphical viewer for NTFS transaction-log analysis
- [PowerShell Hunter](<https://github.com/MHaggis/PowerShell-Hunter>) - Defender-oriented PowerShell hunting and artifact-analysis helpers
- [python-evtx](<https://github.com/williballenthin/python-evtx>) - Programmatic parsing of Windows event log files
- [python-registry](<https://github.com/williballenthin/python-registry>) - Read Windows Registry hive files programmatically
- [RdpCacheStitcher](<https://github.com/BSI-Bund/RdpCacheStitcher>) - Bookmark only: reconstruct RDP bitmap-cache tiles; license metadata was not machine-detectable at review
- [RDPuzzle](<https://github.com/BZDaniel/RDPuzzle>) - Bookmark only: reconstruct RDP cache evidence; verify licensing and source before use
- [Regipy](<https://github.com/mkorman90/regipy>) - Registry parser with plugins transaction logs and timeline generation
- [RegRipper 3.0](<https://github.com/keydet89/RegRipper3.0>) - Bookmark only: Windows Registry forensic parser whose license metadata was not machine-detectable at review
- [RegRipper 4](<https://github.com/keydet89/RegRipper4.0>) - Registry plugin framework with personal and academic custom license restrictions
- [Regshot](<https://sourceforge.net/projects/regshot/>) - Compare before-and-after Registry and filesystem snapshots from the upstream project page
- [Regshot Advanced](<https://github.com/skydive241/Regshot-Advanced>) - Bookmark only: compare Windows Registry and filesystem state; verify licensing and use on lab systems or forensic copies
- [ShadowExplorer](<https://www.shadowexplorer.com/downloads.html>) - Browse and export files from Windows Volume Shadow Copies
- [SRUM Dump](<https://github.com/MarkBaggett/srum-dump>) - Parse Windows System Resource Usage Monitor databases
- [System Informer](<https://github.com/winsiderss/systeminformer>) - Deep process handle service module network and system inspection
- [TeraLogger](<https://github.com/stark4n6/TeraLogger>) - Parse TeraCopy history logs into forensic records
- [Thumbcache Viewer](<https://thumbcacheviewer.github.io/>) - Inspect Windows thumbnail-cache databases
- [Thumbs Viewer](<https://thumbsviewer.github.io/>) - Inspect legacy Windows Thumbs.db databases
- [UsnJrnl Rewind](<https://github.com/CyberCX-DFIR/usnjrnl_rewind>) - Reconstruct full paths from NTFS USN Journal evidence
- [Volume Shadow Copy Explorer](<https://github.com/sujayadkesar/vscexplorer>) - Browse and export evidence from Volume Shadow Copies
- [WELA](<https://github.com/Yamato-Security/WELA>) - Analyze Windows event logs with reusable detection and reporting workflows
- [Win10LiveInfo](<https://github.com/kacos2000/Win10LiveInfo>) - Bookmark only: Windows live-information viewer with no detected open-source license at review
- [YARP](<https://github.com/msuhanov/yarp>) - Registry parsing deleted-key recovery carving and transaction logs

## Incident Response Case Management

- [Cortex](<https://github.com/TheHive-Project/Cortex>) - Observable analysis and response engine for TheHive
- [DFIR-IRIS](<https://github.com/dfir-iris/iris-web>) - Collaborative incident response case management platform
- [DFIRTrack](<https://github.com/dfirtrack/dfirtrack>) - Manage systems tasks artifacts and timelines during incidents
- [FIR](<https://github.com/certsocietegenerale/FIR>) - Incident response tracking and coordination application
- [OpenRelik Deploy](<https://github.com/openrelik/openrelik-deploy>) - Deploy a collaborative modular forensic workflow platform
- [RTIR](<https://github.com/bestpractical/rtir>) - Incident response workflow extension for Request Tracker
- [Shuffle](<https://github.com/Shuffle/Shuffle>) - Open security orchestration automation and response workflows
- [StackStorm](<https://github.com/StackStorm/st2>) - Event-driven automation platform for response workflows
- [TheHive Open-Source Edition](<https://github.com/TheHive-Project/TheHive>) - Archived open-source edition of the security incident case-management platform

## Integrity Hashing

- [DirListHash](<https://github.com/stark4n6/DirListHash>) - List files and record hashes for evidence inventories
- [WinMD5 Free](<https://www.winmd5.com/>) - Calculate and compare MD5 checksums for non-adversarial compatibility workflows; prefer SHA-256 for evidence integrity
