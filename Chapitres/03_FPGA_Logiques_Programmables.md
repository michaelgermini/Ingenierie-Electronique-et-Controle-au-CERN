# Chapitre 3: FPGA et logiques programmables

## 🧭 Vue d'ensemble du chapitre

### 🎯 Mission du chapitre
Ce chapitre constitue le **cœur technologique** de votre apprentissage des systèmes de contrôle CERN. Il transforme les concepts matériels du Chapitre 2 en **puissance de calcul programmable**, vous permettant de concevoir des circuits numériques complexes adaptés aux exigences extrêmes des accélérateurs de particules.

### 📚 Structure pédagogique

```
Chapitre 3: FPGA et Logiques Programmables
├── 3.1 Architecture FPGA interne
│   ├── LUT, registres, routing
│   └── Fonctionnement logique de base
├── 3.2 Types de FPGA
│   ├── Classiques vs SoC vs Radiation-tolerant
│   └── CPLD : comparaison technique
├── 3.3 Fabricants et familles
│   ├── Xilinx/AMD (Spartan, Artix, Kintex, Virtex)
│   ├── Intel/Altera (Cyclone, Arria, Stratix)
│   └── Lattice, Microsemi
├── 3.4 FPGA vs alternatives
│   ├── Comparaison ASIC, CPU, GPU
│   └── Critères de sélection CERN
└── 3.5 Applications CERN
    ├── Synchronisation, lecture capteurs
    └── Filtrage signal temps réel
```

### 🎯 Objectifs d'apprentissage détaillés

#### **Connaissances Techniques**
- ✅ Maîtriser l'architecture interne des FPGA (LUT, routing, DSP)
- ✅ Comprendre les différences entre familles FPGA et fabricants
- ✅ Évaluer les avantages FPGA vs autres technologies
- ✅ Analyser les applications CERN spécifiques

#### **Compétences Pratiques**
- ✅ Concevoir circuits logiques avec LUT et registres
- ✅ Optimiser utilisation ressources FPGA
- ✅ Implémenter algorithmes traitement signal
- ✅ Sélectionner FPGA selon contraintes application

#### **Vision Systémique**
- ✅ Évaluer impact choix technologique sur performance globale
- ✅ Comprendre évolution FPGA et tendances futures
- ✅ Optimiser coût/performance/puissance pour applications CERN
- ✅ Prévoir migration et maintenance systèmes FPGA

### 📊 Métriques clés du chapitre

| Aspect | Valeur FPGA Typique | Impact CERN |
|---|---|---|
| **Ressources logiques** | 100k-10M portes | Complexité algorithmes implémentables |
| **Fréquence maximale** | 500-1000 MHz | Performance traitement temps réel |
| **Consommation** | 5-50W | Gestion thermique accélérateurs |
| **Temps reconfiguration** | < 100ms | Flexibilité opérationnelle |
| **Radiation tolerance** | 10^12 n/cm² | Durée vie composants LHC |

### 🔗 Prérequis et suite logique

**📖 Prérequis :**
- **Chapitre 1** : Concepts systèmes de contrôle
- **Chapitre 2** : Matériel électronique de base
- **Logique numérique** : Portes, flip-flops, circuits séquentiels

**🚀 Chapitres suivants :**
- **Chapitre 4** : Outils conception FPGA (Vivado, Quartus)
- **Chapitre 5** : EPICS pour supervision systèmes FPGA
- **Chapitre 6** : Communication haute vitesse FPGA

---

## 📋 Résumé exécutif du chapitre

### 🎯 Essence du chapitre
Les FPGA constituent la **technologie de programmation matérielle** qui rend possible les performances extrêmes requises par les expériences CERN. Ils offrent un équilibre unique entre flexibilité logicielle et performance matérielle déterministe.

### 🔑 Concepts fondamentaux
1. **LUT et registres** : Briques de base de la logique programmable
2. **Architecture interne** : Routing, DSP, mémoire spécialisée
3. **Diversité technologique** : FPGA classiques, SoC, radiation-tolerant
4. **Optimisation applicative** : Choix selon contraintes CERN

### 💡 Points critiques CERN
- **Performance déterministe** : Latence garantie < 1μs
- **Parallélisme massif** : 1000+ canaux simultanés
- **Reconfigurabilité** : Adaptation sans interruption système
- **Robustesse environnementale** : Radiation et température extrêmes

### 🏆 Résultats attendus
À la fin de ce chapitre, vous serez capable de :
- **Comprendre** l'architecture interne des FPGA modernes
- **Comparer** les différentes familles selon applications
- **Évaluer** les avantages FPGA vs alternatives technologiques
- **Concevoir** des systèmes FPGA optimisés pour CERN

---

## 3.1 🔍 Introduction au FPGA : principe, LUT, registres, routing

### 📝 Résumé section 3.1
Cette section présente l'architecture interne des FPGA, en expliquant le fonctionnement des composants fondamentaux : LUT, registres, routing et ressources spécialisées. Elle établit les bases pour comprendre comment les FPGA transforment la logique programmable en circuits matériels.

**Points clés :**
- Architecture en blocs logiques interconnectés
- Fonctionnement LUT et registres synchrones
- Réseau de routing programmable
- Ressources spécialisées (DSP, mémoire, PLL)

---

### Architecture fondamentale d'un FPGA

Un FPGA (Field Programmable Gate Array) est un circuit intégré contenant un réseau programmable de blocs logiques et de connexions. Contrairement aux ASIC (circuits spécialisés), les FPGA peuvent être reconfigurés après fabrication.

#### Composants principaux

##### Logic Blocks / Slices
- **LUT (Look-Up Table)** : Tables de vérité programmables (4-6-8 entrées)
- **Registres D** : Mémorisation synchrone des états
- **Multiplexeurs** : Sélection de signaux
- **Carry chains** : Propagation des retenues pour arithmétique

##### Interconnexions
- **Routing matrix** : Matrice de connexions programmables
- **Switch boxes** : Boîtes de commutation
- **Buffers** : Amplification des signaux sur longues distances

##### Ressources spécialisées
- **Blocs DSP** : Multiplieurs, accumulateurs pour traitement du signal
- **Blocs mémoire** : RAM/FIFO intégrés (Block RAM)
- **Transceivers** : Sérialiseurs/désérialiseurs haute vitesse
- **PLL/DLL** : Génération et gestion d'horloges

### Fonctionnement d'une LUT

```verilog
// Exemple LUT 4 entrées implémentant AND
module lut4_and (
    input [3:0] addr,  // Adresse = entrées logiques
    output reg out
);

// Table de vérité programmée (16 valeurs pour 4 entrées)
// Ici : 0001 = AND(a,b,c,d)
always @(*) begin
    case(addr)
        4'b0000: out = 1'b0;  // a&b&c&d = 0&0&0&0 = 0
        4'b0001: out = 1'b0;  // 0&0&0&1 = 0
        4'b0010: out = 1'b0;  // 0&0&1&0 = 0
        // ... autres combinaisons
        4'b1111: out = 1'b1;  // 1&1&1&1 = 1
        default: out = 1'b0;
    endcase
end

endmodule
```

### Registres et timing

#### Bascules D synchrones
```vhdl
-- Registre simple avec enable et reset
process(clk, reset)
begin
    if reset = '1' then
        q <= '0';
    elsif rising_edge(clk) then
        if enable = '1' then
            q <= d;
        end if;
    end if;
end process;
```

#### Chaînes de registres pour pipeline
```verilog
module pipeline_adder (
    input clk,
    input [7:0] a, b,
    output reg [8:0] sum
);

reg [7:0] a_reg, b_reg;

always @(posedge clk) begin
    // Étage 1 : Registres d'entrée
    a_reg <= a;
    b_reg <= b;

    // Étage 2 : Addition pipelinée
    sum <= a_reg + b_reg;
end

endmodule
```

---

## 3.2 🏗️ Types de FPGA : classiques, SoC, radiation-tolerant, CPLD

### 📝 Résumé section 3.2
Cette section explore la diversité des architectures FPGA disponibles, depuis les FPGA classiques jusqu'aux SoC intégrés et composants radiation-tolerant. Elle compare également avec les CPLD pour aider au choix technologique selon l'application CERN.

**Points clés :**
- FPGA classiques : logique programmable pure
- FPGA SoC : processeur intégré + FPGA
- FPGA radiation-tolerant : environnements hostiles
- CPLD : logique simple, non-volatile

---

### FPGA classiques

#### FPGA généralistes
- **Logique programmable** : Tables de vérité, registres
- **Mémoire** : Block RAM, Distributed RAM
- **DSP** : Multiplieurs 18x25 bits, accumulateurs
- **I/O** : Standards multiples (LVCMOS, LVDS, etc.)

#### Exemples d'utilisation
- **Traitement du signal** : Filtres FIR, FFT
- **Contrôle** : State machines complexes
- **Interface** : Protocoles de communication

### FPGA SoC (System on Chip)

#### Architecture hybride
- **Processeur intégré** : ARM Cortex-A53/A72, MicroBlaze
- **Logique programmable** : FPGA classique
- **Mémoire partagée** : DDR4, cache cohérent
- **Périphériques** : Ethernet, USB, PCIe intégrés

#### Avantages pour applications CERN
- **Contrôle complexe** : Linux + logique temps réel
- **Interface réseau** : TCP/IP matériel accéléré
- **Traitement mixte** : CPU pour contrôle, FPGA pour données

### FPGA radiation-tolerant

#### Défis du rayonnement
- **SEE (Single Event Effects)** : Upsets, latchup
- **TID (Total Ionizing Dose)** : Dégradation progressive
- **Environnements** : Accélérateurs, espace, réacteurs

#### Technologies spécifiques
- **SOI (Silicon on Insulator)** : Isolation électrique
- **Triple modular redundancy** : Redondance 3x
- **Error correction** : Hamming codes, scrubbing

#### Fabricants et modèles
- **Xilinx Kintex/Kintex UltraScale** : Rad-tolerant qualifiés
- **Microsemi (Microchip) RTG4** : Haute densité
- **Lattice Rad-tolerant FPGA** : Faible puissance

### CPLD (Complex Programmable Logic Devices)

#### Architecture différente
- **Macrocells** : Blocs logiques plus gros
- **Non-volatile** : Configuration retenue sans alimentation
- **Vitesse** : Plus rapide pour logique combinatoire simple

#### Comparaison FPGA vs CPLD

| Critère | FPGA | CPLD |
|---|---|---|
| **Densité** | Très haute (millions de portes) | Moyenne (milliers de portes) |
| **Vitesse** | Moyenne (clock 100-500 MHz) | Élevée (clock >1 GHz) |
| **Consommation** | Élevée | Faible |
| **Configuration** | Volatile (nécessite flash externe) | Non-volatile |
| **Coût** | Élevé | Faible |
| **Usage CERN** | Traitement complexe | Glue logic, reset circuits |

---

## 3.3 🏭 Fabricants : Xilinx/AMD, Intel/Altera, Lattice, Microchip

### 📝 Résumé section 3.3
Cette section présente les principaux fabricants FPGA et leurs familles de produits. Elle aide à comprendre les forces de chaque écosystème et leur pertinence pour les applications CERN.

**Points clés :**
- Xilinx/AMD : écosystème mature, radiation-tolerant
- Intel/Altera : transceivers haute vitesse
- Lattice : faible consommation, open-source friendly
- Microsemi : sécurité et fiabilité

---

### Xilinx/AMD (maintenant AMD)

#### Familles principales
- **Spartan** : Entrée de gamme, faible coût
- **Artix** : Performance équilibrée
- **Kintex** : Haute performance
- **Virtex** : Ultra haute performance
- **Versal** : Architecture adaptative (FPGA + AI)

#### Points forts
- **Écosystème mature** : Vivado, IP cores riches
- **SoC intégrés** : Zynq série (ARM + FPGA)
- **Radiation tolerant** : Kintex qualifié pour espace
- **Open hardware** : ZCU102, ZCU104 boards

### Intel/Altera (Intel FPGA)

#### Familles
- **Cyclone** : Gamme économique
- **Arria** : Performance moyenne
- **Stratix** : Haute performance
- **Agilex** : Architecture adaptative

#### Avantages spécifiques
- **Transceivers intégrés** : 100G Ethernet natif
- **HyperFlex** : Architecture flexible
- **OpenCL** : Programmation haute niveau
- **Quartus Prime** : IDE intégré

### Lattice Semiconductor

#### Positionnement
- **Spécialiste bas coût** : CrossLink, CertusPro
- **Ultra faible puissance** : iCE40, MachXO
- **Radiation tolerant** : RTG4 pour applications spatiales

#### Points forts
- **Consommation minimale** : Idéal pour instrumentation portable
- **Configuration flash** : Démarrage instantané
- **Prix compétitif** : Solutions économiques

### Microsemi (Microchip)

#### Focus radiation
- **RTAX/RTG4** : FPGA haute fiabilité
- **PolarFire** : Faible puissance + sécurité
- **SmartFusion** : SoC avec sécurité intégrée

#### Applications CERN
- **Environnements hostiles** : Rayonnement élevé
- **Sécurité critique** : Cryptographie matérielle
- **Temps réel** : Déterminisme garanti

---

## 3.4 ⚖️ FPGA vs CPLD vs ASIC : comparaison technique

### 📝 Résumé section 3.4
Cette section établit une comparaison rigoureuse entre FPGA, CPLD et ASIC selon des critères quantitatifs. Elle aide à choisir la technologie appropriée selon les contraintes de volume, performance et coût pour les applications CERN.

**Points clés :**
- Métriques de comparaison : complexité, performance, coût
- Délais de développement et time-to-market
- Cas d'usage FPGA vs ASIC vs CPLD
- Évolution technologique prédite

---

### Métriques de comparaison

#### Complexité et performances

| Métrique | FPGA | CPLD | ASIC |
|---|---|---|---|
| **Taille circuit** | 10k-100M portes | 1k-10k portes | Illimitée |
| **Fréquence max** | 500-1000 MHz | 1000+ MHz | 1000+ MHz |
| **Consommation** | Moyenne-élevée | Faible | Optimisée |
| **Coût développement** | Faible | Faible | Très élevé (M€) |
| **Time-to-market** | Semaines | Jours | 1-2 ans |
| **Flexibilité** | Reprogrammable | Reprogrammable | Fixe |

#### Délais de développement
- **FPGA** : 1-3 mois (design + test)
- **CPLD** : 1-4 semaines
- **ASIC** : 12-24 mois (design + fabrication + packaging)

### Cas d'usage au CERN

#### Quand choisir FPGA
- **Prototypage rapide** : Test d'algorithmes complexes
- **Évolution fréquente** : Mise à jour logicielle
- **Petits volumes** : Économie d'échelle non nécessaire
- **Traitement parallèle** : Algorithmes vectoriels

#### Quand choisir ASIC
- **Volumes élevés** : >100k unités
- **Performance maximale** : Optimisation ultime
- **Consommation critique** : Applications mobiles
- **Sécurité IP** : Protection propriété intellectuelle

#### Quand choisir CPLD
- **Logique glue** : Interfaces simples
- **Reset circuits** : Supervision alimentation
- **Décodage adresse** : Bus locaux

---

## 3.5 🎯 Applications CERN : synchronisation, lecture capteurs, filtrage signal

### 📝 Résumé section 3.5
Cette section finale applique les concepts FPGA aux cas concrets du CERN : synchronisation White Rabbit, lecture de capteurs haute vitesse, et filtrage numérique temps réel. Elle démontre comment les FPGA répondent aux défis opérationnels des accélérateurs.

**Points clés :**
- Synchronisation White Rabbit pour timing précis
- Lecture ADC haute vitesse pour capteurs
- Filtres FIR temps réel pour traitement signal
- Optimisations FPGA pour performance déterministe

---

### Synchronisation temporelle

#### White Rabbit protocol
- **Précision** : <1ns sur fibre optique
- **Distance** : Kilomètres avec fibre
- **Redondance** : Anneaux de synchronisation

```vhdl
-- Module White Rabbit pour synchronisation
entity wr_timing is
    port (
        -- Interface fibre
        tx_p, tx_n : out std_logic;
        rx_p, rx_n : in std_logic;

        -- Horloge locale
        clk_local : in std_logic;

        -- Time stamp distribué
        timestamp : out std_logic_vector(63 downto 0);

        -- Synchronisation acquittée
        sync_done : out std_logic
    );
end entity;
```

### Lecture de capteurs

#### Architecture typique
```
Capteurs → Multiplexeur → ADC → Buffer → Traitement FPGA → Ethernet
    ▲          ▲          ▲       ▲         ▲           ▲
    │          │          │       │         │           │
    └─ PT100    └─ Analog  └─ 16b   └─ FIFO  └─ Filtrage └─ UDP
       Strain   Switch     1MSPS   64k      Moyennage   Broadcast
       gauges
```

#### Exemple : Lecture thermocouple
```verilog
module thermocouple_reader (
    input clk,
    input [15:0] adc_data,
    input adc_valid,
    output reg [15:0] temperature_celsius,
    output reg data_ready
);

    // Compensation cold junction (CJC)
    reg [15:0] cjc_temp = 16'h00FF; // 25°C en code ADC

    always @(posedge clk) begin
        if (adc_valid) begin
            // Conversion mV → °C avec CJC
            // Formule simplifiée pour thermocouple K
            temperature_celsius <= (adc_data * 250) / 65536 + cjc_temp - 273;
            data_ready <= 1'b1;
        end else begin
            data_ready <= 1'b0;
        end
    end

endmodule
```

### Filtrage numérique du signal

#### Filtres FIR (Finite Impulse Response)
- **Avantages** : Phase linéaire, stabilité garantie
- **Usage CERN** : Filtrage bruit détecteurs
- **Implémentation** : Multiplieurs DSP intégrés

```vhdl
-- Filtre FIR 8 coefficients
entity fir_filter is
    generic (
        COEFF_WIDTH : integer := 16;
        DATA_WIDTH : integer := 16
    );
    port (
        clk : in std_logic;
        reset : in std_logic;
        data_in : in std_logic_vector(DATA_WIDTH-1 downto 0);
        data_out : out std_logic_vector(DATA_WIDTH-1 downto 0)
    );
end entity;

architecture rtl of fir_filter is
    -- Coefficients du filtre (ex: passe-bas)
    constant coeffs : array(0 to 7) of signed(COEFF_WIDTH-1 downto 0) :=
        (x"0100", x"0200", x"0300", x"0400", x"0400", x"0300", x"0200", x"0100");

    -- Registres de délai
    signal delay_line : array(0 to 7) of signed(DATA_WIDTH-1 downto 0);
    signal accum : signed(DATA_WIDTH+COEFF_WIDTH+2 downto 0);

begin
    process(clk, reset)
    begin
        if reset = '1' then
            delay_line <= (others => (others => '0'));
            accum <= (others => '0');
        elsif rising_edge(clk) then
            -- Décalage ligne à retard
            delay_line(0) <= signed(data_in);
            for i in 1 to 7 loop
                delay_line(i) <= delay_line(i-1);
            end loop;

            -- Accumulation produits
            accum <= (others => '0');
            for i in 0 to 7 loop
                accum <= accum + delay_line(i) * coeffs(i);
            end loop;

            -- Saturation et sortie
            if accum > 2**(DATA_WIDTH-1)-1 then
                data_out <= (DATA_WIDTH-1 => '0', others => '1');
            elsif accum < -2**(DATA_WIDTH-1) then
                data_out <= (DATA_WIDTH-1 => '1', others => '0');
            else
                data_out <= std_logic_vector(accum(DATA_WIDTH-1 downto 0));
            end if;
        end if;
    end process;
end rtl;
```

---

## 📋 Synthèse et évaluation du chapitre 3

### 🎯 Points clés à maîtriser

#### 1. **Architecture FPGA interne**
- **LUT (Look-Up Table)** : Tables de vérité programmables 4-8 entrées
- **Registres synchrones** : Mémorisation d'état avec clock
- **Routing programmable** : Interconnexions configurables
- **Ressources spécialisées** : DSP, Block RAM, PLL, transceivers

#### 2. **Diversité technologique**
- **FPGA classiques** : Logique pure, maximum ressources
- **FPGA SoC** : CPU + FPGA intégré (Zynq)
- **Radiation-tolerant** : Qualifiés pour environnements CERN
- **CPLD** : Logique simple, non-volatile

#### 3. **Fabricants et écosystèmes**
- **Xilinx/AMD** : Vivado, familles Spartan→Virtex
- **Intel/Altera** : Quartus, Cyclone→Stratix
- **Lattice/Microsemi** : Faible puissance, radiation-tolerant

#### 4. **Comparaisons technologiques**
- **FPGA vs ASIC** : Flexibilité vs performance/coût
- **FPGA vs CPU** : Parallélisme vs programmation facile
- **Sélection CERN** : Déterminisme, reconfigurabilité, robustesse

#### 5. **Applications CERN**
- **White Rabbit** : Synchronisation < 1ns sur fibre
- **Lecture capteurs** : ADC haute vitesse, traitement temps réel
- **Filtrage signal** : FIR/IIR pipelinés pour bruit détecteurs

### 🧠 Compétences développées

Après ce chapitre, vous serez capable de :

#### ✅ **Connaissances théoriques**
- Expliquer le fonctionnement interne des LUT et registres FPGA
- Comparer les architectures FPGA classiques vs SoC
- Évaluer les avantages des différents fabricants
- Analyser les applications CERN spécifiques

#### ✅ **Compétences analytiques**
- Sélectionner le type FPGA approprié selon contraintes
- Évaluer les trade-offs performance vs ressources
- Comprendre les implications radiation/temperature
- Prévoir l'évolutivité des designs FPGA

#### ✅ **Vision applicative**
- Concevoir architectures FPGA pour traitement parallèle
- Optimiser pour environnements CERN hostiles
- Intégrer synchronisation haute précision
- Implémenter algorithmes traitement signal temps réel

### 📊 Évaluation par niveaux de compétence

#### 🟢 **Niveau débutant** (Concepts de base)
- Connaissez-vous les composants internes d'un FPGA ?
- Comprenez-vous la différence entre LUT et registres ?
- Savez-vous expliquer le routing programmable ?

#### 🟡 **Niveau intermédiaire** (Architecture et choix)
- Pouvez-vous comparer FPGA classiques vs SoC ?
- Maîtrisez-vous les critères de sélection fabricant ?
- Comprenez-vous les avantages FPGA vs ASIC ?

#### 🟠 **Niveau avancé** (Applications CERN)
- Analysez-vous les contraintes radiation/temperature ?
- Concevez-vous des systèmes FPGA pour LHC ?
- Implémentez-vous des filtres temps réel optimisés ?

#### 🟣 **Niveau expert** (Innovation architecturale)
- Innovez-vous avec architectures hybrides FPGA+CPU ?
- Optimisez-vous pour performances déterministes massives ?
- Contribuez-vous à l'évolution technologique FPGA ?

### 🔗 Références croisées enrichies

#### **Vers les chapitres suivants**
- **Chapitre 4** : Outils conception FPGA (Vivado, Quartus, simulation)
- **Chapitre 5** : EPICS pour supervision systèmes FPGA
- **Chapitre 6** : Communication haute vitesse depuis FPGA
- **Chapitre 7** : Programmation embarquée FPGA
- **Chapitre 9** : Projets pratiques implémentant concepts FPGA

#### **Vers les annexes spécialisées**
- **Annexe Formules** : Calculs traitement signal, parallélisation
- **Annexe Synthèses Visuelles** : Diagrammes architectures FPGA
- **Annexe Table Compatibilité** : Choix FPGA selon application
- **Annexe Ressources Pédagogiques** : Tutoriels FPGA avancés

---

## 🚀 Exercices pratiques enrichis chapitre 3

#### **1. Exploration LUT** (Débutant)
**Objectif** : Comprendre le fonctionnement des LUT FPGA
**Tâche** : Implémenter une fonction logique complexe (multiplicateur 4 bits)
**Outil** : Vivado/VHDL
**Validation** : Simulation waveforms correctes

#### **2. Pipeline arithmétique** (Intermédiaire)
**Objectif** : Maîtriser les techniques de pipelining
**Tâche** : Créer un additionneur 64 bits pipeliné (latence vs débit)
**Outil** : Quartus/Verilog
**Validation** : Timing analysis < spécifications

#### **3. Filtre FIR optimisé** (Avancé)
**Objectif** : Implémenter traitement signal temps réel
**Tâche** : Filtre FIR 128 coefficients avec DSP blocks
**Outil** : Vivado HLS
**Validation** : Performance > 1 GSPS, latence < 10 cycles

#### **4. Interface capteur complète** (Expert)
**Objectif** : Intégration système capteurs haute vitesse
**Tâche** : ADC + filtrage + mise en forme données Ethernet
**Outil** : FPGA SoC (Zynq)
**Validation** : Débit continu 10 Gb/s, jitter < 100 ps

---

## 📚 Références organisées du chapitre 3

### 🏗️ Architecture et Théorie FPGA

#### **Fondamentaux FPGA**
- [Xilinx 7 Series FPGAs Overview](https://www.xilinx.com/support/documentation/data_sheets/ds180_7Series_Overview.pdf)
- [Intel FPGA Architecture Basics](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/overview.html)
- [FPGA Design Fundamentals](https://www.xilinx.com/support/documentation/university/XUP-FPGADesign.pdf)

#### **LUT et Logique Programmable**
- [Understanding LUTs in FPGAs](https://www.xilinx.com/support/documentation/white_papers/wp272.pdf)
- [FPGA Configurable Logic Blocks](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/logic-array-blocks.html)

#### **Routing et Interconnexions**
- [Xilinx FPGA Routing Architecture](https://www.xilinx.com/support/documentation/user_guides/ug474_7Series_CLB.pdf)
- [Intel FPGA Routing Resources](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/routing.html)

### 🔧 Ressources Spécialisées FPGA

#### **Blocs DSP**
- [Xilinx DSP48E2 Slice](https://www.xilinx.com/support/documentation/user_guides/ug579-ultrascale-dsp.pdf)
- [Intel DSP Blocks](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/dsp-blocks.html)

#### **Mémoire (Block RAM)**
- [Xilinx Block RAM Resources](https://www.xilinx.com/support/documentation/user_guides/ug573-ultrascale-memory-resources.pdf)
- [Intel Memory Blocks](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/memory-blocks.html)

#### **Transceivers et PLL**
- [Xilinx Transceiver Architecture](https://www.xilinx.com/support/documentation/user_guides/ug578-ultrascale-gty-transceivers.pdf)
- [Intel High-Speed Serial Interfaces](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/transceiver-blocks.html)

### 🏭 Fabricants et Familles

#### **Xilinx/AMD**
- [Spartan-7 Family Overview](https://www.xilinx.com/products/som/zynq-7000.html)
- [Kintex UltraScale+](https://www.xilinx.com/products/som/zynq-ultrascale-plus.html)
- [Versal Architecture](https://www.xilinx.com/products/som/versal.html)

#### **Intel/Altera**
- [Cyclone V Device Handbook](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/cyclone-v-device-handbook.html)
- [Stratix 10 Device Architecture](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/stratix-10-device-architecture.html)

#### **Lattice/Microsemi**
- [Lattice ECP5 FPGA Family](https://www.latticesemi.com/Products/FPGAandCPLD/ECP5)
- [Microsemi RTG4 Radiation-Tolerant FPGA](https://www.microsemi.com/product-directory/fpga/3268-rtg4)

### ⚖️ Comparaisons Technologiques

#### **FPGA vs ASIC**
- [FPGA vs ASIC Design Trade-offs](https://www.xilinx.com/support/documentation/white_papers/wp391-fpga-vs-asic.pdf)
- [ASIC Migration Strategies](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/fpga-vs-asic.html)

#### **Radiation Effects**
- [Radiation Effects on FPGAs](https://radhome.gsfc.nasa.gov/radhome/papers/FPGA_Rad.pdf)
- [TID and SEE in SRAM FPGAs](https://ieeexplore.ieee.org/document/8962157)

### 🎯 Applications CERN Spécifiques

#### **White Rabbit Protocol**
- [CERN White Rabbit Homepage](https://white-rabbit.web.cern.ch/)
- [WR PTP Core](https://www.ohwr.org/project/wr-cores/w/592)
- [WR Switch](https://www.ohwr.org/project/wr-switch-sw/w/194)

#### **Trigger Systems**
- [ATLAS Trigger Architecture](https://atlas.cern/discover/detector/trigger-data-acquisition)
- [CMS Level-1 Trigger](https://cms.cern/detector/trigger-data-acquisition)

#### **Data Acquisition**
- [FELIX System](https://atlas-project-felix.web.cern.ch/)
- [GBT Project](https://GBT.web.cern.ch/)

### 🔧 Outils et Logiciels

#### **Environnements de Développement**
- [Vivado Design Suite User Guide](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2020_2/ug892-vivado-design-flows-overview.pdf)
- [Quartus Prime Handbook](https://www.intel.com/content/www/us/en/programmable/documentation/jwh1473996624384.html)

#### **Simulation et Vérification**
- [ModelSim User Manual](https://www.mentor.com/products/fv/modelsim/)
- [QuestaSim Advanced Verification](https://www.mentor.com/products/fv/questa/)

#### **Synthèse Haut Niveau**
- [Vivado HLS User Guide](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_2/ug902-vivado-high-level-synthesis.pdf)
- [Intel HLS Compiler](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/intel-hls-compiler.html)

### 📖 Ressources Pédagogiques

#### **Tutoriels FPGA**
- [FPGA4Fun Tutorials](https://www.fpga4fun.com/)
- [Xilinx University Program](https://www.xilinx.com/support/university.html)
- [Intel FPGA Training](https://www.intel.com/content/www/us/en/programmable/support/training/overview.html)

#### **Livres Recommandés**
- *"FPGA Prototyping by VHDL Examples"* - Pong P. Chu
- *"Digital Design: A Systems Approach"* - William J. Dally
- *"Application-Specific Integrated Circuits"* - Michael J. Sebastian Smith

#### **Cours Universitaires**
- [MIT 6.004 Computation Structures](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/)
- [Stanford EE108 Digital System Design](https://web.stanford.edu/class/ee108/)
- [CERN Accelerator School](https://cas.web.cern.ch/)

### 🔬 Recherche et Avancées

#### **Publications Académiques**
- [IEEE Transactions on Nuclear Science](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=23)
- [Journal of Instrumentation](https://www.iop.org/journal/JINST)
- [Nuclear Instruments and Methods](https://www.sciencedirect.com/journal/nuclear-instruments-and-methods-in-physics-research-section-a-accelerators-spectrometers-detectors-and-associated-equipment)

#### **Conférences**
- [FPL (Field Programmable Logic)](https://fpl2023.org/)
- [FPGA World Conference](https://www.fpgaworldconference.com/)
- [ICCAD (Computer-Aided Design)](https://iccad.com/)

### 🌐 Communautés et Forums

#### **Communautés FPGA**
- [FPGA Subreddit](https://www.reddit.com/r/FPGA/)
- [Xilinx Forums](https://support.xilinx.com/s/)
- [Intel FPGA Community](https://community.intel.com/t5/FPGA/bd-p/fpga)

#### **CERN Communities**
- [CERN Indico](https://indico.cern.ch/) - Événements et présentations
- [CERN GitLab](https://gitlab.cern.ch/) - Projets FPGA
- [OHWR Community](https://www.ohwr.org/) - Open Hardware Repository

---

## 📋 Glossaire des termes FPGA

### Termes Clés Chapitre 3
- **LUT (Look-Up Table)** : Table de vérité programmable implémentant fonctions logiques
- **Slice/Configurable Logic Block** : Unité de base logique FPGA contenant LUT + registres
- **Routing Matrix** : Réseau d'interconnexions programmables entre slices
- **Block RAM** : Mémoire intégrée FPGA pour buffers et tables
- **DSP Slice** : Bloc de traitement signal avec multiplicateurs et accumulateurs
- **PLL (Phase-Locked Loop)** : Circuit de génération et synchronisation d'horloges
- **Transceiver** : Sérialiseur/désérialiseur haute vitesse (10Gb/s+)
- **Radiation-Tolerant** : Qualifié pour environnements à rayonnement élevé
- **SoC FPGA** : System on Chip intégrant CPU + FPGA (ex: Zynq)
- **CPLD** : Complex Programmable Logic Device, logique simple non-volatile

### Concepts Avancés
- **Pipelining** : Division traitement en étages pour augmenter fréquence
- **Timing Closure** : Respect contraintes temporisation lors synthèse
- **Place & Route** : Algorithmes placement/routing dans FPGA
- **Incremental Compilation** : Recompilation partielle pour optimisation
- **Power Optimization** : Techniques réduction consommation FPGA

---

## 🔍 Index des sujets couverts

### Par Architecture FPGA
- **LUT et registres** : Fonctionnement logique programmable
- **Routing** : Interconnexions et timing
- **Ressources spécialisées** : DSP, RAM, PLL, transceivers
- **FPGA classiques vs SoC** : Comparaison architectures

### Par Fabricant
- **Xilinx/AMD** : Spartan, Artix, Kintex, Virtex, Zynq
- **Intel/Altera** : Cyclone, Arria, Stratix, Agilex
- **Lattice** : iCE40, ECP5, CertusPro
- **Microsemi** : PolarFire, RTG4

### Par Application CERN
- **Trigger systems** : Décision temps réel, sélections événements
- **Data readout** : Acquisition détecteurs ATLAS/CMS
- **Beam instrumentation** : Mesure paramètres faisceau
- **Timing distribution** : Synchronisation LHC 27km
- **Signal processing** : Filtres FIR/IIR temps réel

### Par Contrainte Technique
- **Performance** : Débit, latence, parallélisme
- **Puissance** : Consommation, dissipation thermique
- **Fiabilité** : Radiation, température, redondance
- **Coût** : Développement, production, maintenance

---

## 🎯 Checklist de validation chapitre 3

### Connaissances Acquises
- [ ] Architecture interne FPGA (LUT, registres, routing)
- [ ] Différences FPGA classiques vs SoC vs radiation-tolerant
- [ ] Comparaison fabricants (Xilinx, Intel, Lattice, Microsemi)
- [ ] Avantages FPGA vs ASIC vs CPLD selon critères
- [ ] Applications CERN : White Rabbit, trigger, filtrage

### Compétences Pratiques
- [ ] Implémenter fonctions logiques avec LUT
- [ ] Concevoir circuits séquentiels avec registres
- [ ] Optimiser utilisation ressources FPGA
- [ ] Sélectionner FPGA selon contraintes CERN
- [ ] Implémenter filtres FIR temps réel

### Applications CERN
- [ ] Synchronisation White Rabbit < 1ns
- [ ] Lecture capteurs ADC haute vitesse
- [ ] Filtrage signal détecteurs LHC
- [ ] Interfaces FMC pour modules DAQ
- [ ] Traitement parallèle 1000+ canaux

---

**✅ Synthèse chapitre 3 :** Les FPGA constituent l'innovation technologique centrale permettant les performances extrêmes du LHC. Leur architecture programmable offre un équilibre unique entre flexibilité et performance déterministe, essentiel pour les environnements CERN hostiles et les exigences temps réel critiques.
