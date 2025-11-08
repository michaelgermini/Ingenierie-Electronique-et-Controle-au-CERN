# Annexe : Synthèses Visuelles par Chapitre

## Chapitre 1 : Introduction générale

### Architecture hiérarchique des systèmes de contrôle CERN

```mermaid
graph TD
    subgraph "Niveau 4 : Supervision globale"
        OP[Opérateur Interface<br/>CSS, caQtDM]
        DB[(Base de données<br/>Archiver)]
    end

    subgraph "Niveau 3 : Contrôle accélérateur"
        SC[Serveurs contrôle<br/>Linux temps réel]
        EPICS[EPICS IOC<br/>Process Variables]
    end

    subgraph "Niveau 2 : Supervision équipement"
        PLC[Automates PLC<br/>Logique séquentielle]
        SBC[Single Board Computers<br/>Raspberry Pi, BeagleBone]
    end

    subgraph "Niveau 1 : Contrôle local"
        MC[Microcontrôleurs<br/>STM32, AVR]
        FPGA[FPGA<br/>Xilinx, Intel]
    end

    subgraph "Niveau 0 : Actionneurs/Capteurs"
        ADC[Convertisseurs<br/>ADC/DAC]
        SENS[Capteurs<br/>PT100, strain gauges]
    end

    OP --> EPICS
    EPICS --> SC
    SC --> PLC
    PLC --> SBC
    SBC --> MC
    MC --> FPGA
    FPGA --> ADC
    ADC --> SENS

    DB -.-> EPICS
    DB -.-> OP

    style FPGA fill:#e1f5fe
    style EPICS fill:#f3e5f5
```

### Comparaison temporelle : Évolution technologique CERN

```mermaid
timeline
    title Évolution technologique CERN (1950-2030)
    section 1950s : Relais électromécaniques
                 Logique câblée
                 Opérateurs dédiés
    section 1960s : Premiers ordinateurs
                 Automatisation basique
                 Contrôle analogique
    section 1970s : Mini-ordinateurs DEC
                 Processeurs 16 bits
                 Réseaux locaux
    section 1980s : Automates programmables
                 Systèmes temps réel
                 Interfaces graphiques
    section 1990s : Architectures distribuées
                 Protocoles industriels
                 Supervision centralisée
    section 2000s : FPGA massifs pour LHC
                 EPICS standardisé
                 Linux temps réel
    section 2010s : SoC FPGA + CPU
                 Ethernet 10Gb/s
                 Timing haute précision
    section 2020s : Edge computing
                 IA embarquée
                 Cloud hybride
                 100Gb/s réseaux
    section 2030s : Quantum computing
                 Photonique intégrée
                 6G communications
                 Systèmes autonomes
```

### Carte mentale : Rôle des FPGA au CERN

```mermaid
mindmap
  root((FPGA au CERN))
    Applications critiques
        Trigger systems
            Décision temps réel
            Réduction débit
        Data readout
            Acquisition ultra-rapide
            Formatage données
        Beam instrumentation
            Mesure paramètres faisceau
            Feedback contrôle
        Timing distribution
            Synchronisation précise
            White Rabbit protocol
    Avantages technologiques
        Parallélisme massif
            1000+ canaux simultanés
            Traitement vectoriel
        Latence déterministe
            < 1μs garanti
            Prédictibilité
        Réconfigurabilité
            Mise à jour sans arrêt
            Adaptation dynamique
        Intégration SoC
            CPU + FPGA
            Contrôle complexe
    Défis environnementaux
        Rayonnement élevé
            Qualification radiation-tolerant
            Redondance triple
        Température extrême
            -40°C à +60°C
            Qualification industrielle
        EMI/RFI
            Blindage électromagnétique
            Filtres actifs
        Maintenance limitée
            Auto-diagnostic
            Télémaintenance
    Comparaison technologies
        vs CPU/GPU
            Parallélisme vs séquentiel
            Déterminisme vs flexibilité
        vs ASIC
            Flexibilité vs performance
            Coût développement
        vs Microcontrôleurs
            Puissance vs coût
            Complexité vs intégration
```

---

## Chapitre 2 : Matériel électronique de base

### Architecture système embarqué CERN

```mermaid
graph LR
    subgraph "Interface Utilisateur"
        ETH[Ethernet<br/>1GbE/10GbE]
        USB[USB<br/>2.0/3.0]
        RS232[RS232<br/>Console]
    end

    subgraph "Processeur Principal"
        CPU[CPU/GPU<br/>ARM64/x86]
        FPGA[FPGA<br/>Xilinx Zynq]
    end

    subgraph "Mémoire Système"
        DDR[DDR4<br/>32GB]
        FLASH[Flash NAND<br/>256GB]
        SD[SD Card<br/>Backup]
    end

    subgraph "Interfaces E/S"
        PCIe[PCIe<br/>Gen3/4]
        SATA[SATA<br/>SSD/HDD]
        HDMI[HDMI<br/>Display]
    end

    subgraph "Bus Internes"
        I2C[I²C<br/>Capteurs]
        SPI[SPI<br/>ADC/DAC]
        CAN[CAN<br/>Industriel]
        UART[UART<br/>Debug]
    end

    subgraph "Alimentation"
        DC_IN[DC Input<br/>12-48V]
        DC_DC[DC-DC<br/>Converters]
        REG[Voltage<br/>Regulators]
        BATT[Battery<br/>Backup]
    end

    ETH --> CPU
    USB --> CPU
    RS232 --> CPU

    CPU --> DDR
    CPU --> FLASH
    CPU --> SD

    CPU --> PCIe
    CPU --> SATA
    CPU --> HDMI

    CPU --> I2C
    CPU --> SPI
    CPU --> CAN
    CPU --> UART

    DC_IN --> DC_DC
    DC_DC --> REG
    REG --> CPU
    REG --> FPGA
    BATT -.-> REG
```

### Chaîne complète d'acquisition de données

```mermaid
flowchart TD
    subgraph "Signal Physique"
        CAP[Capteur<br/>PT100, Strain, etc.]
        AMP[Amplificateur<br/>Gain programmable]
        FILT[Filtre<br/>Anti-aliasing]
    end

    subgraph "Conditionnement"
        ISO[Isolation<br/>Galvanique]
        PGA[PGA<br/>Programmable Gain Amp]
        LPF[Filtre passe-bas<br/>RC actif]
        CLAMP[Clamp<br/>Protection surtension]
    end

    subgraph "Numérisation"
        ADC[ADC<br/>16-24 bits, 1-100MSPS]
        REF[Référence<br/>Voltage/Current]
        CLK[Horloge<br/>Stable, basse jitter]
    end

    subgraph "Traitement"
        DSP[DSP Block<br/>FPGA]
        FIFO[Buffer FIFO<br/>64k-1M échantillons]
        PROC[Préprocessing<br/>Filtrage, moyenne]
    end

    subgraph "Transmission"
        ETH[Ethernet<br/>1GbE/10GbE]
        PCIe[PCIe<br/>Interface PC]
        FIBRE[Fibre optique<br/>SFP+ modules]
    end

    subgraph "Stockage/Analyse"
        RAM[RAM système<br/>Temporaire]
        SSD[SSD<br/>Permanent]
        CPU[CPU/GPU<br/>Analyse temps réel]
    end

    CAP --> AMP
    AMP --> FILT

    FILT --> ISO
    ISO --> PGA
    PGA --> LPF
    LPF --> CLAMP

    CLAMP --> ADC
    REF -.-> ADC
    CLK -.-> ADC

    ADC --> DSP
    DSP --> FIFO
    FIFO --> PROC

    PROC --> ETH
    PROC --> PCIe
    PROC --> FIBRE

    ETH --> RAM
    PCIe --> RAM
    FIBRE --> RAM

    RAM --> SSD
    RAM --> CPU

    style ADC fill:#e8f5e8
    style DSP fill:#e3f2fd
    style PROC fill:#fff3e0
```

### Comparaison architectures SBC

```mermaid
graph TD
    subgraph "Raspberry Pi 4"
        RP_CPU[CPU<br/>Quad-core ARM Cortex-A72<br/>1.5GHz]
        RP_GPU[GPU<br/>VideoCore VI<br/>500MHz]
        RP_RAM[RAM<br/>1-8GB LPDDR4]
        RP_ETH[Ethernet<br/>Gigabit]
        RP_USB[USB<br/>4× USB 3.0]
        RP_IO[GPIO<br/>40 pins]
    end

    subgraph "BeagleBone Black"
        BBB_CPU[CPU<br/>ARM Cortex-A8<br/>1GHz]
        BBB_PRU[PRU<br/>Temps réel<br/>200MHz]
        BBB_RAM[RAM<br/>512MB DDR3]
        BBB_ETH[Ethernet<br/>100Mbps]
        BBB_USB[USB<br/>USB 2.0 host]
        BBB_IO[GPIO<br/>92 pins + ADC]
    end

    subgraph "NVIDIA Jetson Nano"
        JET_CPU[CPU<br/>Quad-core ARM A57<br/>1.43GHz]
        JET_GPU[GPU<br/>128-core Maxwell<br/>921MHz]
        JET_RAM[RAM<br/>4GB LPDDR4]
        JET_ETH[Ethernet<br/>Gigabit]
        JET_USB[USB<br/>4× USB 3.0]
        JET_IO[GPIO<br/>40 pins]
    end

    style RP_CPU fill:#e8f5e8
    style BBB_PRU fill:#fff3e0
    style JET_GPU fill:#fce4ec
```

---

## Chapitre 3 : FPGA et logiques programmables

### Architecture interne FPGA Xilinx

```mermaid
graph TD
    subgraph "Logic Fabric"
        CLB[CLB<br/>Configurable Logic Block]
        LUT[LUT<br/>Look-Up Table<br/>4-8 inputs]
        FF[Flip-Flop<br/>D-type register]
        MUX[Mux<br/>Multiplexer]
        CARRY[Carry Chain<br/>Arithmetic]
    end

    subgraph "Interconnexion"
        SB[Switch Box<br/>Connexions programmables]
        HM[Horizontal Multiplexer]
        VM[Vertical Multiplexer]
        BUF[Buffer<br/>Amplification signal]
    end

    subgraph "Ressources Spécialisées"
        DSP[DSP Slice<br/>Multiplieur 18×25 bits<br/>Accumulateur]
        BRAM[Block RAM<br/>36Kb blocs<br/>FIFO, mémoire]
        IOB[IOB<br/>Input/Output Block<br/>LVCMOS, LVDS, etc.]
        PLL[PLL<br/>Phase Locked Loop<br/>Génération horloge]
    end

    CLB --> LUT
    CLB --> FF
    CLB --> MUX
    CLB --> CARRY

    LUT --> SB
    FF --> SB
    MUX --> SB
    CARRY --> SB

    SB --> HM
    SB --> VM
    HM --> BUF
    VM --> BUF

    DSP -.-> CLB
    BRAM -.-> CLB
    IOB -.-> BUF
    PLL -.-> CLB

    style CLB fill:#e3f2fd
    style DSP fill:#fff3e0
    style BRAM fill:#f3e5f5
```

### Classification FPGA par application CERN

```mermaid
flowchart TD
    A[Application CERN] --> B{Type traitement}
    B --> C[Temps réel strict<br/>< 1μs latence]
    B --> D[Calcul intensif<br/>IA, analyse]
    B --> E[Interface E/S<br/>Protocoles haute vitesse]

    C --> F[FPGA haute performance]
    D --> G[SoC FPGA + CPU]
    E --> H[FPGA I/O riche]

    F --> I[Xilinx Virtex/Kintex<br/>UltraScale+]
    G --> J[Xilinx Zynq<br/>Ultrascale+ MPSoC]
    H --> K[Xilinx Artix<br/>7-series]

    I --> L[Applications:<br/>Trigger LHC<br/>Readout détecteurs<br/>Filtrage signal]
    J --> M[Applications:<br/>Contrôle accélérateur<br/>Supervision EPICS<br/>Edge computing]
    K --> N[Applications:<br/>Interfaces FMC<br/>Contrôle périphériques<br/>Instrumentation]

    style F fill:#e8f5e8
    style G fill:#fff3e0
    style H fill:#fce4ec
```

### Évolution architectures FPGA

```mermaid
timeline
    title Évolution Architectures FPGA
    section 1980s : PAL/GAL
                 Programmable Array Logic
                 Logique combinatoire simple
                 Configuration par fusibles
    section 1990s : CPLD
                 Complex PLD
                 Plus de macrocellules
                 Mémoire flash intégrée
    section 2000s : FPGA mainstream
                 Millions de portes
                 DSP intégrés
                 Transceivers 10Gb/s
    section 2010s : SoC FPGA
                 CPU + FPGA intégré
                 Mémoire partagée
                 Linux embarqué
    section 2020s : FPGA adaptatifs
                 Reconfiguration partielle
                 Intelligence artificielle
                 100G transceivers
                 3D stacking
    section 2030+ : Hétérogènes
                 Photonique intégrée
                 Mémoire non-volatile
                 Quantum interfaces
                 Energie harvesting
```

---

## Chapitre 4 : Outils de conception FPGA

### Workflow conception FPGA complet

```mermaid
flowchart TD
    START([Début projet]) --> A[Spécifications<br/>fonctionnelles]

    A --> B{Choix outil}
    B --> C[Vivado<br/>Xilinx]
    B --> D[Quartus<br/>Intel]
    B --> E[Yosys<br/>Open-source]

    C --> F[Création projet<br/>IP catalog]
    D --> F
    E --> F

    F --> G[Code HDL<br/>VHDL/Verilog]
    G --> H[Simulation<br/>fonctionnelle]
    H --> I{Erreurs ?}
    I --> J[Correction code]
    J --> H
    I --> K[Synthèse]

    K --> L[Implementation<br/>Place & Route]
    L --> M[Simulation timing]
    M --> N{Contraintes respectées ?}
    N --> O[Optimisation<br/>code/timing]
    O --> L
    N --> P[Génération bitstream]

    P --> Q[Test matériel<br/>JTAG]
    Q --> R{Fonctionnel ?}
    R --> S[Debug<br/>Logic Analyzer]
    S --> Q
    R --> END([Projet terminé])

    style H fill:#e8f5e8
    style M fill:#fff3e0
    style Q fill:#fce4ec
```

### Écosystème outils conception

```mermaid
graph TD
    subgraph "Outils Commerciaux"
        VIVADO[Vivado<br/>Xilinx]
        QUARTUS[Quartus<br/>Intel]
        MODELSIM[ModelSim<br/>Siemens]
    end

    subgraph "Outils Open-Source"
        YOSYS[Yosys<br/>Synthèse]
        NEXTPNR[nextpnr<br/>Place & Route]
        GHDL[GHDL<br/>Simulation]
        VERILATOR[Verilator<br/>Simulation C++]
    end

    subgraph "Langages HDL"
        VHDL[VHDL<br/>IEEE 1076]
        VERILOG[Verilog<br/>IEEE 1364]
        SV[SystemVerilog<br/>IEEE 1800]
    end

    subgraph "Langages Haut Niveau"
        HLS[Vivado HLS<br/>C/C++]
        CHISEL[Chisel<br/>Scala]
        MYHDL[MyHDL<br/>Python]
    end

    subgraph "Vérification"
        UVVM[UVVM<br/>VHDL]
        UVM[UVM<br/>SystemVerilog]
        COCOTB[CoCoTB<br/>Python]
    end

    subgraph "Debug & Test"
        ILA[Integrated Logic<br/>Analyzer]
        SIGTAP[SignalTap<br/>Intel]
        OPENOCD[OpenOCD<br/>Open-source]
    end

    VIVADO --> VHDL
    VIVADO --> VERILOG
    VIVADO --> HLS

    QUARTUS --> VHDL
    QUARTUS --> VERILOG

    YOSYS --> VHDL
    YOSYS --> VERILOG

    VHDL --> UVVM
    SV --> UVM
    VERILOG --> COCOTB

    VIVADO --> ILA
    QUARTUS --> SIGTAP
    GHDL --> OPENOCD

    style VIVADO fill:#e3f2fd
    style YOSYS fill:#e8f5e8
    style HLS fill:#fff3e0
```

### Comparaison simulateurs HDL

```mermaid
radar
    title Comparaison Simulateurs HDL
    axes
    Performance : 5 : ModelSim : 3 : GHDL : 4 : Vivado Simulator
    Précision : 5 : ModelSim : 4 : GHDL : 3 : Vivado Simulator
    Interface : 3 : ModelSim : 2 : GHDL : 5 : Vivado Simulator
    Coût : 1 : ModelSim : 5 : GHDL : 4 : Vivado Simulator
    Support : 5 : ModelSim : 3 : GHDL : 5 : Vivado Simulator
```

---

## Chapitre 5 : Systèmes de contrôle et supervision

### Architecture EPICS complète

```mermaid
graph TD
    subgraph "Client Layer"
        OPI[OPI Clients<br/>CSS, caQtDM, Phoebus]
        MATLAB[MATLAB<br/>Analysis]
        PYTHON[Python<br/>Scripts, PyEpics]
        WEB[Web Interface<br/>HTML5]
    end

    subgraph "Network Layer"
        CA[Channel Access<br/>Protocol TCP/UDP]
        PVA[pvAccess<br/>Protocol]
        GW[Gateway<br/>Isolation réseaux]
    end

    subgraph "Server Layer"
        IOC[IOC<br/>Input Output Controller]
        ARCHIVER[Archiver Appliance<br/>Historique données]
        ALARM[Alarm System<br/>Gestion alarmes]
    end

    subgraph "Device Layer"
        DRIVER[Device Drivers<br/>StreamDevice, ASYN]
        HARDWARE[Hardware<br/>FPGA, PLC, Instruments]
    end

    subgraph "Database Layer"
        PVDB[PV Database<br/>.db files]
        CONFIG[Configuration<br/>autosave, settings]
        LOGGING[Logging<br/>System logs]
    end

    OPI --> CA
    MATLAB --> CA
    PYTHON --> CA
    WEB --> CA

    CA --> IOC
    PVA --> IOC

    CA --> GW
    GW --> IOC

    IOC --> DRIVER
    IOC --> ARCHIVER
    IOC --> ALARM

    DRIVER --> HARDWARE

    IOC --> PVDB
    PVDB --> CONFIG
    PVDB --> LOGGING

    style IOC fill:#e3f2fd
    style CA fill:#fff3e0
    style DRIVER fill:#fce4ec
```

### Workflow développement EPICS

```mermaid
flowchart TD
    START([Début développement]) --> A[Analyse exigences<br/>PV, interfaces]

    A --> B[Design database<br/>.db files]
    B --> C[Choix drivers<br/>StreamDevice, ASYN]

    C --> D[Configuration IOC<br/>startup scripts]
    D --> E[Développement code<br/>C/C++ drivers]

    E --> F[Test unitaire<br/>Simulation]
    F --> G{Erreurs ?}
    G --> H[Correction code]
    H --> F
    G --> I[Intégration hardware]

    I --> J[Test système<br/>Channel Access]
    J --> K{Fonctionnel ?}
    K --> L[Optimisation<br/>Performance]
    L --> J
    K --> M[Documentation]

    M --> N[Déploiement<br/>Production]
    N --> O[Monitoring<br/>Archiver, alarmes]

    O --> END([Maintenance])

    style F fill:#e8f5e8
    style J fill:#fff3e0
    style O fill:#fce4ec
```

### Écosystème interfaces EPICS

```mermaid
graph TD
    subgraph "Interfaces Opérateur"
        CSS[CSS<br/>Eclipse-based<br/>Multi-platform]
        CAQTDM[caQtDM<br/>Qt-based<br/>Modern UI]
        MEDM[MEDM<br/>Motif-based<br/>Legacy]
        PHOEBUS[Phoebus<br/>Web-based<br/>Future standard]
    end

    subgraph "Langages Programmation"
        C[C/C++<br/>IOC development<br/>Device drivers]
        JAVA[Java<br/>CSS plugins<br/>Advanced features]
        PYTHON[Python<br/>PyEpics<br/>Scripts, analysis]
        MATLAB[MATLAB<br/>EPICS toolbox<br/>Data analysis]
    end

    subgraph "Outils Développement"
        VDCT[VDCT<br/>Database editor<br/>GUI design]
        EPICSUTILS[EPICS Utils<br/>Command line tools<br/>Debugging]
        BURT[BURT<br/>Backup/Restore<br/>Configuration]
        AUTO[AUTOSAVE<br/>Persistent settings<br/>Recovery]
    end

    subgraph "Extensions Communautaires"
        STREAM[StreamDevice<br/>Serial protocols<br/>Instrument control]
        ASYN[ASYN<br/>Asynchronous I/O<br/>Device abstraction]
        MOTOR[Motor<br/>Motion control<br/>Positioners]
        SEQ[Sequencer<br/>State machines<br/>Automation]
    end

    CSS -.-> JAVA
    CAQTDM -.-> C
    PHOEBUS -.-> JAVA

    C -.-> STREAM
    C -.-> ASYN
    PYTHON -.-> STREAM
    MATLAB -.-> ASYN

    VDCT -.-> CSS
    EPICSUTILS -.-> C
    BURT -.-> AUTO

    style CSS fill:#e3f2fd
    style CAQTDM fill:#fff3e0
    style STREAM fill:#fce4ec
```

---

## Chapitre 6 : Communication et acquisition

### Architecture DAQ LHC

```mermaid
graph TD
    subgraph "Front-End Electronics"
        DET[Détecteurs<br/>Pixels, Strips, Fibers]
        ASIC[ASIC<br/>Lecture analogique]
        ADC[ADC<br/>12-16 bits, 40MSPS]
        FPGA_FE[FPGA Front-End<br/>Trigger, Readout]
    end

    subgraph "Readout Network"
        GBT[GBT Links<br/>4.8 Gb/s downstream]
        FELIX[FELIX System<br/>5-25 Gb/s]
        TTC[TTC System<br/>Timing, Trigger, Control]
    end

    subgraph "Event Building"
        SWITCH[Event Builder<br/>Agrégation données]
        FILTER[Filter Farm<br/>Sélection événements]
        STORAGE[Mass Storage<br/>Pétaoctets]
    end

    subgraph "Timing & Trigger"
        LHC_CLK[LHC Clock<br/>40 MHz base]
        WR[White Rabbit<br/>< 1ns précision]
        L1_TRIG[Level 1 Trigger<br/>< 2.5 μs]
        HLT[High Level Trigger<br/>Logicielle]
    end

    DET --> ASIC
    ASIC --> ADC
    ADC --> FPGA_FE

    FPGA_FE --> GBT
    GBT --> FELIX
    FELIX --> SWITCH

    FPGA_FE -.-> TTC
    TTC -.-> LHC_CLK
    TTC -.-> WR

    SWITCH --> FILTER
    FILTER --> HLT
    HLT --> STORAGE

    L1_TRIG -.-> FPGA_FE
    HLT -.-> FILTER

    style FPGA_FE fill:#e3f2fd
    style FELIX fill:#fff3e0
    style WR fill:#fce4ec
```

### Protocoles synchronisation haute précision

```mermaid
flowchart TD
    A[Source temps<br/>référence] --> B{Choix protocole}

    B --> C[NTP<br/>Network Time Protocol]
    B --> D[PTP<br/>IEEE 1588]
    B --> E[White Rabbit]

    C --> F[Précision<br/>~1-10 ms<br/>Ethernet standard]
    D --> G[Précision<br/>~1-100 ns<br/>Ethernet + hardware]
    E --> H[Précision<br/>< 1 ns<br/>Fibre optique]

    F --> I[Applications<br/>Systèmes SCADA<br/>Monitoring général]
    G --> J[Applications<br/>Audio/vidéo<br/>Contrôle industriel<br/>Instrumentation]
    H --> K[Applications<br/>Physique particules<br/>Télémétrie spatiale<br/>Finance haute fréquence]

    I --> L[Avantages<br/>Simple, gratuit<br/>Réseaux existants]
    J --> M[Avantages<br/>Précision élevée<br/>Déterministe]
    K --> N[Avantages<br/>Précision extrême<br/>Redondance fibre]

    L --> O[Limites<br/>Latence variable<br/>Pas déterministe]
    M --> P[Limites<br/>Coût matériel<br/>Configuration complexe]
    N --> Q[Limites<br/>Infrastructure fibre<br/>Coût élevé]

    style E fill:#e8f5e8
    style H fill:#e8f5e8
    style K fill:#e8f5e8
```

### Chaîne traitement signal temps réel

```mermaid
flowchart LR
    subgraph "Acquisition"
        ADC[ADC<br/>16 bits<br/>1GSPS] --> FILTER1[Filtre anti-aliasing<br/>Fc = 100MHz]
    end

    subgraph "Traitement FPGA"
        FILTER1 --> FFT[FFT<br/>1024 points<br/>Temps réel]
        FILTER1 --> FIR[FIR Filter<br/>Ordre 64<br/>Passe-bande]
        FILTER1 --> DECIM[Décimation<br/>Facteur 8]
    end

    subgraph "Analyse"
        FFT --> PEAK[Détection pics<br/>Seuil adaptatif]
        FIR --> CORR[Correllation<br/>Référence]
        DECIM --> AVG[Moyennage<br/>64 échantillons]
    end

    subgraph "Décision"
        PEAK --> THRESH[Comparaison<br/>Seuils]
        CORR --> MATCH[Matching<br/>Pattern]
        AVG --> STATS[Statistiques<br/>Min/Max/Mean]
    end

    subgraph "Sortie"
        THRESH --> TRIGGER[Trigger<br/>Signal]
        MATCH --> FLAG[Flag<br/>Événement]
        STATS --> DATA[Data<br/>Stream]
    end

    TRIGGER --> OUTPUT
    FLAG --> OUTPUT
    DATA --> OUTPUT

    OUTPUT([Sortie<br/>Ethernet/PCIe])

    style FFT fill:#e3f2fd
    style FIR fill:#fff3e0
    style THRESH fill:#fce4ec
```

---

## Chapitre 7 : Logiciels et langages associés

### Écosystème Python scientifique CERN

```mermaid
graph TD
    subgraph "Core Python"
        PYTHON[Python 3.8+<br/>Interpréteur]
        PIP[pip<br/>Gestion paquets]
        VENV[Virtualenv<br/>Environnements isolés]
    end

    subgraph "EPICS Integration"
        PYEPICS[PyEpics<br/>Channel Access]
        PCAS[pca<br/>pvAccess]
        CAQT[caQt<br/>Qt bindings]
    end

    subgraph "Scientific Computing"
        NUMPY[NumPy<br/>Arrays, maths]
        SCIPY[SciPy<br/>Algorithmes avancés]
        MATPLOTLIB[Matplotlib<br/>Graphiques 2D/3D]
        PANDAS[Pandas<br/>Data analysis]
    end

    subgraph "Contrôle & Automation"
        PYVISA[PyVISA<br/>Instruments]
        PYSERIAL[PySerial<br/>Port série]
        PYMODBUS[PyModbus<br/>Bus Modbus]
        PYOPCUA[PyOPCUA<br/>OPC UA]
    end

    subgraph "Interface Utilisateur"
        PYQT[PyQt/PySide<br/>Qt GUI]
        TKINTER[Tkinter<br/>GUI standard]
        JUPYTER[Jupyter<br/>Notebooks]
        STREAMLIT[Streamlit<br/>Web apps]
    end

    subgraph "Machine Learning"
        TENSORFLOW[TensorFlow<br/>Deep learning]
        PYTORCH[PyTorch<br/>Neural networks]
        SCIKIT[Scikit-learn<br/>ML classique]
        KERAS[Keras<br/>API haut niveau]
    end

    PYTHON --> PYEPICS
    PYTHON --> NUMPY
    PYTHON --> PYQT

    PYEPICS --> CAQT
    NUMPY --> SCIPY
    SCIPY --> MATPLOTLIB
    MATPLOTLIB --> PANDAS

    PYEPICS --> PYVISA
    PYVISA --> PYSERIAL

    PYQT --> JUPYTER
    JUPYTER --> STREAMLIT

    NUMPY --> TENSORFLOW
    NUMPY --> PYTORCH
    TENSORFLOW --> KERAS

    style PYEPICS fill:#e3f2fd
    style NUMPY fill:#fff3e0
    style PYQT fill:#fce4ec
```

### Comparaison langages contrôle temps réel

```mermaid
radar
    title Comparaison Langages Temps Réel
    axes
    Performance : 5 : C : 4 : C++ : 2 : Python : 1 : MATLAB
    Déterminisme : 5 : C : 4 : C++ : 3 : Python : 2 : MATLAB
    Productivité : 2 : C : 3 : C++ : 5 : Python : 4 : MATLAB
    Sécurité : 3 : C : 4 : C++ : 4 : Python : 5 : MATLAB
    Écosystème : 3 : C : 4 : C++ : 5 : Python : 4 : MATLAB
```

### Architecture système embarqué Linux temps réel

```mermaid
graph TD
    subgraph "Hardware Layer"
        CPU[CPU<br/>Multi-core]
        FPGA[FPGA<br/>SoC]
        RAM[RAM<br/>DDR4]
        FLASH[Flash<br/>NAND]
    end

    subgraph "Kernel Layer"
        LINUX[Linux Kernel<br/>4.x/5.x]
        PREEMPT[PREEMPT_RT<br/>Patch]
        RT[Real-Time<br/>Extensions]
    end

    subgraph "System Layer"
        YOCTO[Yocto Project<br/>Build system]
        SYSTEMD[SystemD<br/>Service manager]
        NETWORK[Network Stack<br/>TCP/IP]
    end

    subgraph "Application Layer"
        EPICS[EPICS IOC<br/>Contrôle]
        PYTHON[Python Scripts<br/>Automation]
        NODE[Node.js<br/>Web services]
    end

    subgraph "Development Tools"
        GCC[GCC<br/>Compiler]
        GDB[GDB<br/>Debugger]
        PERF[Perf<br/>Profiler]
        VALGRIND[Valgrind<br/>Memory checker]
    end

    CPU --> LINUX
    FPGA --> LINUX
    RAM --> LINUX
    FLASH --> LINUX

    LINUX --> PREEMPT
    PREEMPT --> RT

    YOCTO --> LINUX
    SYSTEMD --> LINUX
    NETWORK --> LINUX

    EPICS --> RT
    PYTHON --> SYSTEMD
    NODE --> NETWORK

    GCC --> EPICS
    GDB --> EPICS
    PERF --> LINUX
    VALGRIND --> PYTHON

    style RT fill:#e8f5e8
    style EPICS fill:#e3f2fd
    style YOCTO fill:#fff3e0
```

---

## Chapitre 8 : Outils open source et communautés

### Architecture OHWR (Open Hardware Repository)

```mermaid
graph TD
    subgraph "Repository Structure"
        ROOT[ohwr.org<br/>Root repository]
        HDL[HDL Designs<br/>VHDL/Verilog]
        DOC[Documentation<br/>Manuals, guides]
        TOOLS[Tools<br/>Scripts, utilities]
    end

    subgraph "Major Projects"
        WR[White Rabbit<br/>Timing system]
        GBT[GBT<br/>Transceiver]
        FELIX[FELIX<br/>Readout]
        CONVTTL[ConvTTL<br/>Level converters]
    end

    subgraph "Development Workflow"
        GIT[Git<br/>Version control]
        CI[Continuous Integration<br/>GitLab CI]
        SIM[Simulation<br/>GHDL, ModelSim]
        SYNTH[Synthesis<br/>Vivado, Quartus]
    end

    subgraph "Community"
        CERN[CERN Developers<br/>Core team]
        EXTERNAL[External Contributors<br/>Universities, labs]
        USERS[Users Community<br/>Bug reports, features]
    end

    ROOT --> HDL
    ROOT --> DOC
    ROOT --> TOOLS

    HDL --> WR
    HDL --> GBT
    HDL --> FELIX
    HDL --> CONVTTL

    GIT --> CI
    CI --> SIM
    SIM --> SYNTH

    CERN --> GIT
    EXTERNAL --> GIT
    USERS --> COMMUNITY[Community<br/>Forum, issues]

    style WR fill:#e3f2fd
    style CERN fill:#fff3e0
```

### Workflow développement open-source FPGA

```mermaid
flowchart TD
    START([Idée projet]) --> A[Recherche existant<br/>OHWR, GitHub]

    A --> B{Déjà existant ?}
    B --> C[Contribution upstream<br/>Fork, PR]
    B --> D[Nouveau projet<br/>Design initial]

    D --> E[Choix outils<br/>Yosys, GHDL, nextpnr]

    E --> F[Développement HDL<br/>VHDL/Verilog]
    F --> G[Simulation<br/>GHDL, Verilator]

    G --> H{Tests passent ?}
    H --> I[Correction bugs]
    I --> G
    H --> J[Documentation<br/>README, manuel]

    J --> K[Test matériel<br/>Carte développement]
    K --> L{Fonctionnel ?}
    L --> M[Optimisation<br/>Performance, ressources]
    M --> K
    L --> N[Publication<br/>GitHub, OHWR]

    N --> O[Licence open-source<br/>CERN OHL, GPL]
    O --> P[Community building<br/>Issues, wiki, forum]

    P --> END([Maintenance])

    style E fill:#e8f5e8
    style G fill:#fff3e0
    style K fill:#fce4ec
```

### Écosystème open-source FPGA

```mermaid
graph TD
    subgraph "Synthesis"
        YOSYS[Yosys<br/>HDL synthesis]
        ABC[ABC<br/>Logic optimization]
        SYNTHELIB[synth_ice40<br/>Target specific]
    end

    subgraph "Place & Route"
        NEXTPNR[nextpnr<br/>Generic P&R]
        ARACHNE[Arachne-pnr<br/>iCE40 legacy]
        VPR[VPR<br/>Academic]
    end

    subgraph "Simulation"
        GHDL[GHDL<br/>VHDL simulator]
        VERILATOR[Verilator<br/>Verilog to C++]
        ICARUS[Icarus Verilog<br/>Verilog simulator]
    end

    subgraph "Verification"
        COCOTB[CoCoTB<br/>Python test framework]
        UVVM[UVVM<br/>VHDL verification]
        OSVVM[OSVVM<br/>VHDL verification]
    end

    subgraph "Tools"
        OPENFPGA[openFPGAloader<br/>Programming]
        FPGAUTILS[fpgautils<br/>Utilities]
        ICESTORM[Project IceStorm<br/>iCE40 toolchain]
    end

    subgraph "Targets Supportés"
        ICE40[Lattice iCE40<br/>LP/HP series]
        ECP5[Lattice ECP5<br/>High performance]
        XILINX[Xilinx 7-series<br/>Partial support]
        GOWIN[Gowin<br/>Emerging]
    end

    YOSYS --> ABC
    YOSYS --> SYNTHELIB

    SYNTHELIB --> NEXTPNR
    NEXTPNR --> ARACHNE

    GHDL --> COCOTB
    VERILATOR --> COCOTB
    ICARUS --> COCOTB

    COCOTB --> UVVM
    COCOTB --> OSVVM

    OPENFPGA --> ICE40
    FPGAUTILS --> ECP5
    ICESTORM --> ICE40

    style YOSYS fill:#e3f2fd
    style COCOTB fill:#fff3e0
    style ICE40 fill:#fce4ec
```

---

## Chapitre 9 : Projets pratiques

### Architecture projet complet contrôle aimant

```mermaid
graph TD
    subgraph "Couche Physique"
        MAG[Aimant<br/>supraconducteur]
        PS[Alimentation<br/>puissance]
        SENS[Capteurs<br/>température/champ]
    end

    subgraph "Conditionnement"
        ADC[ADC<br/>16 bits, 1MSPS]
        DAC[DAC<br/>16 bits, 1MSPS]
        ISO[Isolation<br/>galvanique]
    end

    subgraph "Traitement FPGA"
        CTRL_PID[Contrôleur PID<br/>FPGA]
        FILTER[Filtrage signal<br/>FIR/IIR]
        SAFETY[Circuits sécurité<br/>Watchdog, interlocks]
    end

    subgraph "Interface EPICS"
        IOC[IOC EPICS<br/>Base de données PV]
        CA[Channel Access<br/>Communication]
        ALARM[Système alarmes<br/>Seuils, notifications]
    end

    subgraph "Supervision"
        CSS[CSS Interface<br/>Panneau opérateur]
        ARCHIVE[Archiver<br/>Historique données]
        LOG[Logging<br/>Événements système]
    end

    subgraph "Test & Validation"
        SIM[Simulation<br/>Modèles Matlab/Simulink]
        TEST[Banc test<br/>Injection défauts]
        CALIB[Calibration<br/>Procédures automatiques]
    end

    MAG --> SENS
    PS --> DAC

    SENS --> ADC
    ADC --> CTRL_PID
    CTRL_PID --> DAC
    DAC --> PS

    CTRL_PID --> FILTER
    FILTER --> SAFETY

    CTRL_PID --> IOC
    SAFETY --> IOC

    IOC --> CA
    CA --> CSS
    CA --> ARCHIVE
    CA --> ALARM

    IOC --> LOG

    SIM -.-> CTRL_PID
    TEST -.-> ADC
    CALIB -.-> SENS

    style CTRL_PID fill:#e3f2fd
    style IOC fill:#fff3e0
    style CSS fill:#fce4ec
```

### Workflow projet FPGA complet

```mermaid
flowchart TD
    START([Spécifications]) --> A[Analyse exigences<br/>Performances, interfaces]

    A --> B[Design architecture<br/>Blocs fonctionnels]
    B --> C[Choix FPGA<br/>Ressources, coût]

    C --> D[Développement HDL<br/>VHDL/Verilog]
    D --> E[Simulation fonctionnelle<br/>Testbenches]

    E --> F{Erreurs ?}
    F --> G[Debug<br/>Waveforms, assertions]
    G --> D
    F --> H[Synthèse<br/>Logique → Netlist]

    H --> I[Contraintes timing<br/>.xdc files]
    I --> J[Implementation<br/>Place & Route]

    J --> K{Constraints OK ?}
    K --> L[Optimisation<br/>Pipeline, ressources]
    L --> I
    K --> M[Génération bitstream<br/>.bit file]

    M --> N[Test matériel<br/>JTAG programming]
    N --> O{Fonctionnel ?}
    O --> P[Debug hardware<br/>Logic analyzer, oscilloscope]
    P --> N
    O --> Q[Validation<br/>Tests complets]

    Q --> R[Documentation<br/>Manuel utilisateur]
    R --> S[Release<br/>Version control]

    S --> END([Production])

    style E fill:#e8f5e8
    style J fill:#fff3e0
    style N fill:#fce4ec
```

### Matrice compétences projets pratiques

| Projet | Niveau | Durée | Compétences acquises |
|---|---|---|---|
| **LED clignotante** | Débutant | 2h | HDL basique, synthèse, programmation FPGA |
| **SPI maître-esclave** | Intermédiaire | 4h | Interfaces séries, protocoles, testbenches |
| **ADC + capteur** | Intermédiaire | 6h | Acquisition données, filtrage, EPICS |
| **IOC EPICS** | Avancé | 8h | Base de données, device support, CSS |
| **Qt dashboard** | Avancé | 10h | Interfaces graphiques, temps réel, alarmes |
| **Système complet** | Expert | 20h+ | Architecture complète, intégration, validation |

---

## Schémas ASCII génériques

### Architecture système embarqué simple
```
┌─────────────────────────────────────────────────┐
│                Système Embarqué                 │
├─────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│  │   Capteurs  │ │  Traitement │ │ Actionneurs │ │
│  │   ADC, I/O  │ │   FPGA/CPU  │ │   DAC, PWM  │ │
│  └─────────────┘ └─────────────┘ └─────────────┘ │
├─────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┘ │
│  │ Communication│ │ Alimentation│ │             │ │
│  │ Ethernet, USB│ │ 12V→3.3V   │ │             │ │
│  └─────────────┘ └─────────────┘                │
└─────────────────────────────────────────────────┘
```

### Chaîne traitement signal
```
Signal → ADC → Filtrage → Analyse → Décision → Action
   │      │      │        │        │        │
   ▼      ▼      ▼        ▼        ▼        ▼
Analog→Numérique→Nettoyage→FFT/Corr→Seuils→Contrôle
```

### Architecture réseau EPICS
```
Clients (OPI) ─── Channel Access ─── IOC ─── Hardware
   │                    │                │        │
   ├─ CSS              TCP/UDP         PV DB   Device
   ├─ caQtDM           Gateway         Alarms  Drivers
   └─ Python           pvAccess        Archive Hardware
```

Ces visualisations synthétiques permettent une compréhension rapide des concepts complexes présentés dans chaque chapitre.
