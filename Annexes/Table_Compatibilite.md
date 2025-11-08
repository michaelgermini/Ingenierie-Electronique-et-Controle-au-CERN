# Table de compatibilité FPGA / Outils / OS

## FPGA Families Overview

| Fabricant | Familles | Architecture | Points Forts | Usage CERN |
|---|---|---|---|---|
| **Xilinx/AMD** | Spartan | Logique simple | Coût faible, consommation réduite | Interfaces, glue logic |
| | Artix | Performance équilibrée | Bon rapport perf/prix | Traitement général |
| | Kintex | Haute performance | DSP blocs riches, transceivers | Applications temps réel |
| | Virtex | Ultra performance | Maximum ressources | Systèmes critiques |
| | Zynq | SoC ARM+FPGA | Processeur intégré | Contrôle embarqué |
| | Versal | Adaptative | AI/ML accéléré | Applications futures |
| **Intel/Altera** | Cyclone | Économique | Coût faible | Prototypage |
| | Arria | Performance moyenne | Transceivers intégrés | Communication |
| | Stratix | Haute performance | DSP blocs avancés | Traitement signal |
| | Agilex | Adaptative | Performance + flexibilité | Applications modernes |
| **Lattice** | iCE40 | Ultra-low power | Consommation minimale | Applications portables |
| | CrossLink | Video bridging | Interfaces vidéo | Instrumentation |
| | CertusPro | Rad-tolerant | Environnements hostiles | Space/avionique |
| **Microchip** | PolarFire | Low power + security | Sécurité intégrée | Applications sécurisées |
| | RTG4 | Rad-tolerant | Haute fiabilité | CERN (GBT, TTC) |

## Outils de Développement

### Vivado Design Suite (Xilinx)

| Version | OS Supportés | FPGA Families | Fonctionnalités Clés |
|---|---|---|---|
| **2023.2** | Windows 10/11, Linux (RHEL/CentOS/Ubuntu) | Toutes Xilinx | HLS, IP Integrator, Debug |
| **2022.2** | Windows 10/11, Linux | Spartan-7 à Versal | AI Engine, Versal support |
| **2021.2** | Windows 10/11, Linux | 7-series à Versal | Improved timing closure |
| **2020.2** | Windows 7-10, Linux | 7-series à UltraScale+ | System-level design |

**Configuration système minimale Vivado :**
- RAM : 16GB (recommandé 32GB+)
- Disque : 100GB SSD
- CPU : 4 cores minimum
- GPU : Support OpenGL 3.3+

### Quartus Prime (Intel)

| Version | OS Supportés | FPGA Families | Fonctionnalités Clés |
|---|---|---|---|
| **23.1** | Windows 10/11, Linux (RHEL/CentOS) | Toutes Intel | OpenCL, HLS |
| **22.4** | Windows 10/11, Linux | Arria 10 à Agilex | Improved DSP |
| **21.4** | Windows 10/11, Linux | Cyclone V à Stratix 10 | HyperFlex architecture |
| **20.4** | Windows 7-10, Linux | Anciennes familles | Stable release |

**Configuration système Quartus :**
- RAM : 16GB minimum
- Disque : 80GB
- CPU : Intel recommandé
- Licence : Node-locked ou floating

## Environnements Open-Source

### Yosys + nextpnr

| Outil | OS Supportés | FPGA Targets | Fonctionnalités |
|---|---|---|---|
| **Yosys** | Linux, macOS, Windows (WSL) | iCE40, ECP5, Xilinx 7-series | Synthèse HDL complète |
| **nextpnr** | Linux, macOS, Windows | iCE40, ECP5, Xilinx | Placement/routing |
| **GHDL** | Linux, macOS, Windows | Simulation VHDL | Simulation IEEE compliant |

**Installation :**
```bash
# Ubuntu/Debian
sudo apt install yosys nextpnr-ice40 ghdl

# Arch Linux
sudo pacman -S yosys nextpnr ghdl

# macOS (Homebrew)
brew install yosys nextpnr ghdl
```

## Systèmes d'Exploitation

### Linux pour Développement

| Distribution | Usage Recommandé | Avantages CERN |
|---|---|---|
| **Ubuntu 22.04 LTS** | Développement général | Support long terme, paquets récents |
| **CentOS 7/RHEL 8** | Production CERN | Compatible systèmes CERN existants |
| **Fedora** | Développement cutting-edge | Dernières versions outils |
| **Arch Linux** | Personnalisation | Rolling release, AUR |

### Linux Temps Réel

| Distribution | Type RT | Usage |
|---|---|---|
| **Ubuntu RT** | PREEMPT_RT patch | Développement, test |
| **CentOS RT** | MRG Realtime | Production industrielle |
| **Debian RT** | Xenomai | Applications critiques |

**Installation PREEMPT_RT Ubuntu :**
```bash
# Ajout dépôt RT
sudo apt install linux-lowlatency

# Vérification préemption
uname -a  # Doit contenir lowlatency
```

## Interfaces de Programmation

### Langages HDL

| Langage | Standards | Outils Supportés | Points Forts |
|---|---|---|---|
| **VHDL** | IEEE 1076 | Tous (Vivado, Quartus, Yosys) | Typé fort, simulation précise |
| **Verilog** | IEEE 1364 | Tous | Syntaxe C-like, synthèse rapide |
| **SystemVerilog** | IEEE 1800 | Vivado, Quartus, ModelSim | Vérification avancée, OOP |

### Simulation

| Simulateur | Licence | Interfaces | Performance |
|---|---|---|---|
| **ModelSim/Questa** | Commercial | GUI + CLI | Excellente |
| **Vivado Simulator** | Inclus Vivado | Intégré | Bonne |
| **GHDL** | Open-source | GTKWave | Fonctionnel |
| **Verilator** | Open-source | C++ | Très rapide |

## Protocoles et Interfaces

### Bus Série

| Protocole | Vitesse Typique | Usage CERN | Support FPGA |
|---|---|---|---|
| **UART** | 115200-921600 bps | Configuration, debug | Tous FPGA |
| **SPI** | 1-50 MHz | ADC/DAC, mémoires | Maître/esclave intégré |
| **I²C** | 100-400 kHz | Capteurs, EEPROM | Maître/esclave soft |
| **CAN** | 1 Mbps | Contrôle industriel | IP cores disponibles |

### Bus Haute Vitesse

| Interface | Bande Passante | Usage CERN | FPGA Support |
|---|---|---|---|
| **PCIe Gen3** | 8 GT/s | Interface PC | Hard IP blocks |
| **10GbE** | 10 Gbps | DAQ réseau | Transceivers intégrés |
| **FMC** | Selon module | Acquisition | Standards VITA 57 |
| **LVDS** | 1 Gbps/paire | Signaux haute vitesse | Sérialiseurs dédiés |

## Environnements de Développement Intégrés

### IDE Commerciaux

| IDE | Fabricant | OS | Fonctionnalités Clés |
|---|---|---|---|
| **Vivado** | Xilinx | Win/Linux | Complet, IP integrator |
| **Quartus** | Intel | Win/Linux | Platform Designer |
| **LabVIEW FPGA** | NI | Win | Programmation graphique |

### IDE Open-Source

| IDE | Langages | OS | Avantages |
|---|---|---|---|
| **VS Code** | HDL, Python, C++ | Tous | Extensible, léger |
| **Eclipse** | C/C++, Java | Tous | Plugins riches |
| **Vim/Emacs** | Tous | Linux/macOS | Personnalisation extrême |

**Extensions VS Code recommandées :**
- VHDL/Verilog syntax highlighting
- Python EPICS integration
- Git integration
- Remote development

## Frameworks et Bibliothèques

### EPICS

| Composant | Version Recommandée | OS Supportés | Dépendances |
|---|---|---|---|
| **EPICS Base** | 7.0.6.1 | Linux, Windows, macOS | Readline, Perl |
| **StreamDevice** | Dernière stable | Linux, Windows | EPICS Base |
| **Motor** | Dernière stable | Linux, Windows | EPICS Base, ASYN |

### Python Scientific

| Bibliothèque | Version | Usage | Installation |
|---|---|---|---|
| **PyEpics** | 3.5+ | Interface EPICS | pip install pyepics |
| **NumPy** | 1.21+ | Calculs numériques | pip install numpy |
| **SciPy** | 1.7+ | Traitement signal | pip install scipy |
| **Matplotlib** | 3.5+ | Graphiques | pip install matplotlib |

### Qt pour Interfaces

| Framework | Version | Bindings Python | Usage |
|---|---|---|---|
| **Qt5/Qt6** | 5.15/6.2+ | PyQt6, PySide6 | Interfaces graphiques |
| **Qwt** | 6.2+ | qwt | Graphiques techniques |
| **QtEpics** | Dernière | Inclus | EPICS integration |

## Outils de Test et Debug

### Logic Analyzers

| Outil | Interface | Vitesse Max | Prix Approximatif |
|---|---|---|---|
| **Vivado Logic Analyzer** | JTAG | FPGA speed | Inclus Vivado |
| **SignalTap (Quartus)** | JTAG | FPGA speed | Inclus Quartus |
| **Saleae Logic** | USB | 100 MHz | 400-800€ |
| **Digilent Analog Discovery** | USB | 100 MHz + analog | 300€ |

### JTAG Debuggers

| Debugger | Protocoles | OS Support | Prix |
|---|---|---|---|
| **Xilinx Platform Cable USB** | JTAG | Win/Linux | 200€ |
| **Intel USB Blaster** | JTAG | Win/Linux | 150€ |
| **Segger J-Link** | JTAG/SWD | Tous | 20-500€ |
| **Olimex ARM-USB-TINY** | JTAG | Tous | 50€ |

## Configurations Recommandées

### Station Développement Débutant
- **OS** : Ubuntu 22.04 LTS
- **FPGA Board** : Xilinx Zynq ZC7020 (~800€)
- **RAM** : 32GB
- **SSD** : 500GB
- **Logiciel** : Vivado gratuite pour étudiants

### Station Développement Avancé
- **OS** : CentOS 7 (CERN-like)
- **FPGA Board** : Kintex-7 FMC carrier (~1500€)
- **RAM** : 64GB
- **SSD NVMe** : 1TB
- **Logiciel** : Vivado + Quartus licences

### Configuration Open-Source
- **OS** : Ubuntu 22.04
- **FPGA Board** : Lattice iCE40 HX8K Breakout (~50€)
- **RAM** : 16GB
- **SSD** : 250GB
- **Logiciel** : Yosys + nextpnr + GHDL (gratuit)

### Serveur EPICS
- **OS** : CentOS 8 Stream
- **CPU** : Xeon 8 cores
- **RAM** : 32GB
- **Stockage** : RAID 1 2x1TB
- **Réseau** : 1GbE minimum
