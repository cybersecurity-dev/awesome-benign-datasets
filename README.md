```

                      ██████╗ ███████╗███╗   ██╗██╗ ██████╗ ███╗   ██╗                  
                      ██╔══██╗██╔════╝████╗  ██║██║██╔════╝ ████╗  ██║                  
                      ██████╔╝█████╗  ██╔██╗ ██║██║██║  ███╗██╔██╗ ██║                  
                      ██╔══██╗██╔══╝  ██║╚██╗██║██║██║   ██║██║╚██╗██║                  
                      ██████╔╝███████╗██║ ╚████║██║╚██████╔╝██║ ╚████║                  
                      ╚═════╝ ╚══════╝╚═╝  ╚═══╝╚═╝ ╚═════╝ ╚═╝  ╚═══╝                  
                                                                                        
              ██████╗  █████╗ ████████╗ █████╗ ███████╗███████╗████████╗███████╗
              ██╔══██╗██╔══██╗╚══██╔══╝██╔══██╗██╔════╝██╔════╝╚══██╔══╝██╔════╝
              ██║  ██║███████║   ██║   ███████║███████╗█████╗     ██║   ███████╗
              ██║  ██║██╔══██║   ██║   ██╔══██║╚════██║██╔══╝     ██║   ╚════██║
              ██████╔╝██║  ██║   ██║   ██║  ██║███████║███████╗   ██║   ███████║
              ╚═════╝ ╚═╝  ╚═╝   ╚═╝   ╚═╝  ╚═╝╚══════╝╚══════╝   ╚═╝   ╚══════╝
                                                                  
```
<div align="center">

# **`Awesome`** Benign Datasets [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

## 📖 Contents
  - [Operating System Based](#operating-system-based)
    - [Linux](#linux-)
        - [x86 and x86-64](#linux-x86-and-x86-64)
        - [IoT](#linux-iot)
        - [Online Sharing Platforms](#linux-online-sharing-platforms)  
    - [Windows](#windows-)
        - [Online Sharing Platforms](#windows-online-sharing-platforms)
    - [Android](#android-)
        - [APK Datasets](#android-apk-datasets)
        - [Online Sharing Platforms](#android-online-sharing-platforms) 
  - [Specific Dataset](#specific-dataset)
    - [Network](#network-)
  - [My Other Awesome Lists](#my-other-awesome-lists)
  - [Contributing](#contributing)
  - [Contributors](#contributors)


## Operating System Based

### Linux <img src="https://img.shields.io/badge/Datasets-7%20available-blue"/>

#### Linux x86 and x86-64
- You can use the binaries under the `/bin` folder.
- [Dataset of Packed ELF files](https://github.com/packing-box/dataset-packed-elf) - This dataset was made from a set of 482 not packed cleanware including executable and object files coming from `/usr/bin` from a fresh installation of Ubuntu 20.04.
- [Labeled-Elfs](https://github.com/nimrodpar/Labeled-Elfs) - 37,971 unique benign ELF files (39,788 in total, almost all x86-64) in `benignware`, used in a [2026 malware study](https://arxiv.org/pdf/2604.22639). _Also contains live malware, so handle it in an isolated environment. Mostly different builds of coreutils and util-linux: split training and test data by program. MIT licence._
- [Assemblage (Linux ELF)](https://huggingface.co/datasets/changliu8541/Assemblage_LinuxELF) - ELF files built from open-source GitHub projects (64 GB archive), published with [Liu et al., _NeurIPS_ 2024](https://arxiv.org/abs/2405.03991). _Benign by origin. Each file keeps the licence of its source repository._
- [Binary-30K](https://huggingface.co/datasets/mjbommar/binary-30k) - Includes 8,452 Linux files, mostly from official distributions, described in a [2025 preprint](https://arxiv.org/abs/2511.22095). _Also covers malware and other platforms and architectures, so filter by label, platform and architecture. Appears to provide tokenised data, not the original files. Collection under CC-BY-4.0._

#### Linux IoT
- [BinKit](https://github.com/SoftSec-KAIST/BinKit) - 371,928 ELF files for x86, ARM and MIPS (32-bit and 64-bit), published with [Kim et al., _IEEE TSE_](https://doi.org/10.1109/TSE.2022.3187689). _Made for binary code similarity: ordinary software compiled for these architectures, not device firmware. Exclude the obfuscated sets. No licence file found._
- [OpenWrt packages](https://downloads.openwrt.org/releases/) - Official router packages, about 4,400 for each ARM or MIPS target checked in release 23.05.5. _Not a ready-made dataset: you extract the ELF files yourself. Benign by origin, not individually checked. Licences vary by package._
- [Linux Firmware Corpus (LFwC)](https://github.com/fkie-cad/linux-firmware-corpus) - 10,913 firmware images from 10 manufacturers, published with [Helmke et al., _NDSS_ 2025](https://doi.org/10.14722/ndss.2025.230669). _Access by request for research; you receive metadata to rebuild the corpus, not the images. Benign by origin; firmware may contain vulnerable software._

#### Linux Online Sharing Platforms

### Windows <img src="https://img.shields.io/badge/Datasets-5%20available-blue"/>
- [DikeDataset](https://github.com/iosifache/DikeDataset) - 982 benign PE files in `files/benign`, taken from a [Figshare dataset](https://doi.org/10.6084/m9.figshare.6635642.v1) whose authors report checking every file with VirusTotal. _Also contains malicious files, so handle it in an isolated environment. Do not combine it with the Figshare dataset: they overlap._
- [Benign-NET](https://github.com/bormaa/Benign-NET) - 7,816 unique .NET executables and installers (14,397 files), used in [Hassan et al., _Canadian AI_ 2023](https://doi.org/10.21428/594757db.88040587). _Remove duplicates first: nearly half the files are exact copies. .NET only; no per-file malware check described._
- [Assemblage (Windows PE)](https://huggingface.co/datasets/changliu8541/Assemblage_PE) - About 91,000 PE files built from open-source GitHub projects (43 GB), published with [Liu et al., _NeurIPS_ 2024](https://arxiv.org/abs/2405.03991). _Benign by origin; includes many student projects and small utilities. Each file keeps the licence of its source repository._
- [Dataset of Packed PE files](https://github.com/packing-box/dataset-packed-pe) - 432 executables in the `not-packed` folder. _Made for packing detection: "not packed" does not mean verified benign. No licence file in the repository._

#### Windows Online Sharing Platforms
- [Winbindex](https://winbindex.m417z.com/) - Index of Windows system files, with download links to the Microsoft public symbol server. _Not a ready-made dataset. Do not use Windows files alone as the benign class: [one study](https://arxiv.org/pdf/2108.12473) reports that this makes models overfit._

### Android <img src="https://img.shields.io/badge/Datasets-9%20available-blue"/>

#### Android APK Datasets
- [CICMalDroid 2020](https://www.unb.ca/cic/datasets/maldroid-2020.html) - 1,795 benign apps in the final analysed set, scanned with VirusTotal, published with [Mahdavifar et al., _DASC_ 2020](https://doi.org/10.1109/DASC-PICom-CBDCom-CyberSciTech49142.2020.00094). _Also contains malware, so handle it in an isolated environment. Samples date from 2017-2018. Download requires a form._
- [CIC-AndMal2017](https://www.unb.ca/cic/datasets/andmal2017.html) - Over 6,000 benign apps collected from Google Play (2015-2017), published with [Lashkari et al., _ICCST_ 2018](https://doi.org/10.1109/CCST.2018.8585560). _Also contains malware. The page describes network captures but does not confirm that the benign APKs are included. Download requires a form._
- [F-Droid applications 2019](https://doi.org/10.5281/zenodo.3698376) - Snapshot of open-source APKs from the F-Droid website (8.7 GB, direct download). _Benign by origin, not individually checked. No related paper found. CC-BY-4.0 for the collection; each app keeps its own licence._
- [VioDroid-Finder](https://doi.org/10.5281/zenodo.10690737) - 600 APKs from Huawei AppGallery (direct download), published with [Chen et al., _Empirical Software Engineering_ 2024](https://doi.org/10.1007/s10664-024-10470-8). _Made to study privacy compliance: from an official store, but not verified as benign. CC-BY-4.0 for the collection._

#### Android Online Sharing Platforms
- [F-Droid](https://f-droid.org/en/) - **F-Droid** is an installable catalogue of FOSS (Free and Open Source Software) applications for the Android platform.
- [F-Droid Archive](https://f-droid.org/archive/) - Older versions of F-Droid apps, useful for studying change over time. _Benign by origin; old versions may contain known vulnerabilities._
- [IzzyOnDroid F-Droid Repository](https://apt.izzysoft.de/fdroid/)
- [Guardian Project](https://guardianproject.info/fdroid/) - Official F-Droid repository of the Guardian Project, with privacy and security apps. _Very small: 15 apps when checked in December 2026._
- [AndroZoo](https://androzoo.uni.lu/) - Research repository of more than 27 million APKs from several sources, including Google Play, published with [Allix et al., _MSR_ 2016](https://doi.org/10.1145/2901739.2903508). _Includes malware: select benign apps by their antivirus results. Access by request from a university or research institution email address; no redistribution or commercial use._

---

## Specific Dataset

### Network <img src="https://img.shields.io/badge/Datasets-10%20available-blue"/>

- [The Stratosphere IPS Project](https://www.stratosphereips.org/datasets-normal) - The Stratosphere IPS Project has three different network dataset. Malware, [Normal](https://mcfp.felk.cvut.cz/publicDatasets/), and Mixed traffic.
- [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) -  CICIDS2017 dataset contains benign (_Monday, Normal Activity, 11.0G_) and the most up-to-date common attacks, which resembles the true real-world data (PCAPs). 
- [TII-SSRC-23](https://www.kaggle.com/datasets/daniaherzalla/tii-ssrc-23) - This dataset offers a comprehensive collection of network traffic patterns, meticulously compiled to support the development and research of Intrusion Detection Systems (IDS). 
- [Benign Network Traffic PCAP Dataset for Reproducibility](https://zenodo.org/records/19206234)
- [MedBIoT Dataset](https://cs.taltech.ee/research/data/medbiot/)
- [UNSW IoT Traces](https://iotanalytics.unsw.edu.au/iottraces.html) - 20 daily PCAPs of consumer IoT devices in a lab testbed, published with [Sivanathan et al., _IEEE TMC_ 2018](https://doi.org/10.1109/TMC.2018.2866249). _Normal lab use, not separately verified as benign. MIT-0 licence._
- [YourThings](https://yourthings.info/data/) - 13 daily PCAPs of smart-home devices from 2018, published with [Alrawi et al., _IEEE S&P_ 2019](https://doi.org/10.1109/SP.2019.00013). _Normal lab use, not separately verified as benign. Large files (about 7-13 GB per day); no stated licence found._
- [ISCXVPN2016](https://www.unb.ca/cic/datasets/vpn.html) - 28 GB of browsing, email, chat, streaming, file transfer, VoIP and P2P traffic, with and without VPN, published with [Draper-Gil et al., _ICISSP_ 2016](https://doi.org/10.5220/0005740704070414). _Normal application use, not separately verified as benign. Download requires a form._
- [CIC IoT Dataset 2022](https://www.unb.ca/cic/datasets/iotdataset-2022.html) - PCAPs of IoT devices powering on, idle, in use and in smart-home scenarios, published with [Dadkhah et al., _PST_ 2022](https://doi.org/10.1109/PST55820.2022.9851966). _Exclude the "Attacks" captures (flood and RTSP brute force). Download requires a form._
- [USTC-TFC2016 (`Benign`)](https://github.com/davidyslu/USTC-TFC2016/tree/master/Benign) - Small PCAPs of 10 applications, including Gmail, Skype, FTP, MySQL and BitTorrent, published with [Wang et al., _ICOIN_ 2017](https://doi.org/10.1109/ICOIN.2017.7899588). _Use only the `Benign` folder; `Malware` contains malicious traffic. MPL-2.0 licence._

---

### Fileless

#### Linux Shell Script based <img src="https://img.shields.io/badge/Datasets-3%20available-blue"/>

> No public dataset of full shell scripts with verified benign labels was found. Check the note on each entry before using it as ground truth.

- Shell scripts from official [Ubuntu](https://packages.ubuntu.com/) and [Debian](https://www.debian.org/distrib/packages) packages - Full scripts from a trusted publisher; the [SCORE paper](https://arxiv.org/pdf/2411.08182) collected part of its benign Bash set from fresh Ubuntu and Amazon Linux 2 instances. _Not a ready-made dataset: you extract the scripts yourself. Benign by origin, not individually checked. Licences vary by package, and package install/remove scripts are repetitive._
- [Bash in the Wild](https://doi.org/10.5281/zenodo.5732299) - Dataset of the [ACM TOSEM paper](https://doi.org/10.1145/3517193), which studies about 1.35 million Bash scripts from public GitHub repositories (13.9 GB archive). _Not labelled or verified as benign, so filter it first. CC BY-NC-SA 4.0: non-commercial use only._
- [NL2Bash](https://github.com/TellinaTool/nl2bash/tree/master/data/bash) - About 12,600 Bash commands with English descriptions, used as legitimate commands in [detection research](https://arxiv.org/pdf/2107.02438). _Single commands, not full scripts. Data is under the MIT licence._

#### Windows PowerShell Script based <img src="https://img.shields.io/badge/Datasets-3%20available-blue"/>

> These datasets also contain malicious scripts. Handle them in an isolated environment.

- [Malicious PowerShell Dataset (`MPSD`)](https://github.com/das-lab/mpsd/tree/main/powershell_benign_dataset) - 4,316 benign `.ps1` scripts, published with [Fang et al., _Neurocomputing_ 2021](https://doi.org/10.1016/j.neucom.2021.03.117). _No licence file in the repository._
- [PowerShell Malware Dataset (Meher)](https://github.com/mkmeher/powershell-malware-dataset) - 2,307 benign `.ps1` scripts in `data/raw/benign.zip`; the author reports validating samples with VirusTotal. [DOI](https://doi.org/10.5281/zenodo.19634644). _Licence is MIT on GitHub but CC-BY-4.0 on Zenodo; the Zenodo archive does not include the scripts._
- [Benign and Malicious PowerShell Scripts (wwe123)](https://huggingface.co/datasets/wwe123/Benign_and_malicious_PowerShell_scripts) - 15,173 benign scripts according to the dataset card (about 5 GB with the malicious ones). _No licence, script origin or related paper found._

---


##

You can access **`Malware Dataset`** via [this link](https://github.com/cybersecurity-dev/awesome-malware-datasets/).

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-benign-datasets/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-benign-datasets-)
