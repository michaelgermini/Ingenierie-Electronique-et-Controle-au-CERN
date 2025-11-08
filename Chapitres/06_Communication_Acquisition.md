# Chapitre 6: Communication et acquisition

## 🧭 Vue d'ensemble du chapitre

### 🎯 Mission du chapitre
Ce chapitre constitue l'**interface haute vitesse** de votre formation CERN, transformant les concepts de communication des chapitres précédents en **systèmes d'acquisition de données massives**. Vous apprendrez à concevoir des architectures capables de gérer les débits extrêmes des expériences LHC tout en maintenant synchronisation et fiabilité.

### 📚 Structure pédagogique

```
Chapitre 6: Communication et Acquisition
├── 6.1 DAQ : Data Acquisition Systems
│   ├── Principes fondamentaux CERN
│   └── Architecture DAQ complète
├── 6.2 Traitement du signal temps réel
│   ├── Algorithmes FPGA haute performance
│   └── Optimisations parallèles
├── 6.3 Horodatage et synchronisation
│   ├── White Rabbit protocol
│   └── PTP et autres standards
├── 6.4 Interfaces haut débit
│   ├── 10 Gb Ethernet, fibre optique
│   └── LVDS, PCIe, standards émergents
├── 6.5 Protocoles CERN spécialisés
    ├── TTC, GBT, FELIX
    └── Évolution et standards futurs
```

### 🎯 Objectifs d'apprentissage détaillés

#### **Connaissances Techniques**
- ✅ Maîtriser architectures DAQ pour applications haute énergie
- ✅ Comprendre protocoles synchronisation haute précision (White Rabbit)
- ✅ Différencier interfaces haut débit selon contraintes
- ✅ Implémenter algorithmes traitement signal temps réel
- ✅ Évaluer protocoles CERN (TTC, GBT, FELIX) vs standards industriels

#### **Compétences Pratiques**
- ✅ Concevoir chaînes DAQ scalables pour millions de canaux
- ✅ Implémenter synchronisation sub-nanoseconde
- ✅ Optimiser débits 10-100 Gb/s sur FPGA
- ✅ Développer algorithmes filtrage/trigger temps réel
- ✅ Intégrer protocoles spécialisés CERN

#### **Vision Systémique**
- ✅ Architecturer systèmes tolérants aux pannes
- ✅ Optimiser coût/performance/puissance pour applications massives
- ✅ Prévoir évolution protocoles et standards
- ✅ Évaluer impact technologique sur physique expérimentale

### 📊 Métriques clés du chapitre

| Aspect | Valeur LHC Actuel | Évolution HL-LHC |
|---|---|---|
| **Débit total** | 40 Tb/s | 200 Tb/s |
| **Canaux simultanés** | 100M+ | 500M+ |
| **Précision timing** | < 33 ps | < 10 ps |
| **Latence trigger** | < 1 μs | < 0.5 μs |
| **Disponibilité** | > 99.9% | > 99.99% |

### 🔗 Prérequis et suite logique

**📖 Prérequis :**
- **Chapitre 1** : Concepts systèmes haute performance
- **Chapitre 2** : Interfaces électroniques haute vitesse
- **Chapitre 3** : FPGA pour traitement parallèle
- **Chapitre 4** : Outils conception HDL
- **Chapitre 5** : EPICS pour supervision distribuée

**🚀 Chapitres suivants :**
- **Chapitre 7** : Logiciels et langages associés
- **Chapitre 8** : Outils open-source et communautés
- **Chapitre 9** : Projets pratiques complets

---

## 📋 Résumé exécutif du chapitre

### 🎯 Essence du chapitre
La communication et l'acquisition constituent le **flux sanguin** des expériences CERN, transportant des pétaoctets de données avec une précision temporelle extrême. Au-delà de simples protocoles, c'est une **symphonie orchestrée** de timing, débit et fiabilité pour capturer les secrets de l'univers.

### 🔑 Concepts fondamentaux
1. **DAQ massives** : Architectures scalables millions de canaux
2. **Synchronisation précise** : White Rabbit pour timing sub-nanoseconde
3. **Traitement temps réel** : Algorithmes FPGA haute performance
4. **Protocoles spécialisés** : TTC, GBT, FELIX adaptés CERN

### 💡 Points critiques CERN
- **Débit extrême** : 200 Tb/s pour HL-LHC nécessitant innovation
- **Timing critique** : Synchronisation < 10 ps pour physique précise
- **Évolutivité massive** : De prototypes à installations mondiales
- **Fiabilité absolue** : Disponibilité > 99.99% pour continuité scientifique

### 🏆 Résultats attendus
À la fin de ce chapitre, vous serez capable de :
- **Architecturer** systèmes DAQ pour expériences haute énergie
- **Implémenter** synchronisation haute précision White Rabbit
- **Optimiser** débits massifs sur FPGA et réseaux spécialisés
- **Développer** algorithmes temps réel pour trigger et filtrage
- **Intégrer** protocoles CERN dans architectures complètes

---

## 6.1 📊 DAQ : Data Acquisition Systems

### 📝 Résumé section 6.1
Cette section présente les systèmes DAQ (Data Acquisition Systems) au CERN, en expliquant les défis uniques des expériences haute énergie. Elle détaille l'architecture complète depuis les front-end electronics jusqu'aux systèmes de stockage, avec les métriques extrêmes requises pour LHC et HL-LHC.

**Points clés :**
- Défis CERN : 200 Tb/s, millions de canaux, synchronisation < 10 ps
- Architecture hiérarchique : Front-end, trigger, readout, event building
- Composants critiques : ASIC, FPGA, réseaux spécialisés
- Évolutivité et fiabilité pour installations mondiales

---

### Principes fondamentaux

Les systèmes d'acquisition de données (DAQ) au CERN doivent gérer des débits massifs tout en maintenant une synchronisation précise et une fiabilité maximale.

#### Défis spécifiques CERN
- **Débit élevé** : Jusqu'à 40 Tb/s pour HL-LHC
- **Canaux multiples** : Millions de canaux simultanés
- **Synchronisation** : Précision sub-nanoseconde
- **Fiabilité** : Disponibilité >99.9%

### Architecture DAQ typique

```
┌─────────────────────────────────────────────────────┐
│                 Système DAQ                          │
├─────────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐    │
│  │  Front-end  │ │  Trigger    │ │  Readout   │    │
│  │  Électronics│ │  System     │ │  Network   │    │
│  └─────────────┘ └─────────────┘ └─────────────┘    │
├─────────────────────────────────────────────────────┤
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐    │
│  │   Event     │ │   Filter    │ │   Storage   │    │
│  │  Building   │ │  & Select  │ │   System    │    │
│  └─────────────┘ └─────────────┘ └─────────────┘    │
├─────────────────────────────────────────────────────┤
│                 Niveau supervision                   │
└─────────────────────────────────────────────────────┘
```

### Composants clés

#### Front-end Electronics
- **Capteurs** : Pixels, strips, fibres optiques
- **ASIC** : Lecture analogique → numérique
- **FPGA** : Traitement temps réel, formatage

#### Trigger System
- **Niveau 1** : Décision rapide (<1μs)
- **Niveau 2** : Confirmation avec données partielles
- **Niveau 3** : Décision finale logicielle

#### Readout Network
- **Protocoles** : TTC, GBT, FELIX
- **Topologie** : Arbre, tore, mesh
- **Débit** : 10-100 Gb/s par lien

---

## 6.2 ⚡ Traitement du signal en temps réel sur FPGA

### 📝 Résumé section 6.2
Cette section couvre les algorithmes de traitement du signal temps réel implémentés sur FPGA pour les applications CERN. Elle présente les techniques d'optimisation parallèles, les filtres numériques et les architectures de calcul haute performance utilisées dans les systèmes DAQ.

**Points clés :**
- Algorithmes parallèles : Exploitation architecture LUT/routing FPGA
- Filtres numériques : FIR/IIR optimisés pour ressources limitées
- Optimisations performance : Pipeline, parallélisation, DSP blocks
- Applications CERN : Filtrage bruit, trigger temps réel, compression

---

### Optimisations FPGA pour traitement haute vitesse

#### Techniques parallélisation
- **Pipeline profond** : Division en étages indépendants
- **Vecteurs SIMD** : Traitement parallèle données
- **Multi-cores** : Plusieurs processeurs dans FPGA

#### Gestion mémoire
- **BRAM intégrés** : Mémoire locale rapide
- **DDR externes** : Stockage intermédiaire
- **Cache intelligent** : Préchargement données

### Exemple : Filtre numérique temps réel

```vhdl
-- Filtre FIR haute vitesse avec pipeline
entity realtime_fir is
    generic (
        ORDER : integer := 64;
        DATA_WIDTH : integer := 16;
        COEFF_WIDTH : integer := 16
    );
    port (
        clk : in std_logic;
        clk_2x : in std_logic;  -- Horloge double vitesse
        reset : in std_logic;
        data_in : in std_logic_vector(DATA_WIDTH-1 downto 0);
        data_valid : in std_logic;
        data_out : out std_logic_vector(DATA_WIDTH-1 downto 0);
        data_ready : out std_logic
    );
end entity;

architecture pipeline_arch of realtime_fir is
    -- Coefficients filtre (passent-bas anti-aliasing)
    type coeff_array is array (0 to ORDER-1) of signed(COEFF_WIDTH-1 downto 0);
    constant coeffs : coeff_array := (
        -- Coefficients calculés pour fc = 0.1*fs
        x"0001", x"0003", x"0006", ...  -- Valeurs réelles
    );

    -- Registres pipeline
    type delay_array is array (0 to ORDER-1) of signed(DATA_WIDTH-1 downto 0);
    signal delay_line : delay_array;

    -- Accumulateurs pipelinés
    type acc_array is array (0 to ORDER/4-1) of signed(DATA_WIDTH+COEFF_WIDTH+1 downto 0);
    signal accumulators : acc_array;

begin
    process(clk, reset)
    begin
        if reset = '1' then
            delay_line <= (others => (others => '0'));
            accumulators <= (others => (others => '0'));
        elsif rising_edge(clk) then
            if data_valid = '1' then
                -- Décalage ligne à retard
                delay_line(0) <= signed(data_in);
                for i in 1 to ORDER-1 loop
                    delay_line(i) <= delay_line(i-1);
                end loop;

                -- Calcul parallélisé (4 multiplications par cycle)
                for i in 0 to ORDER/4-1 loop
                    accumulators(i) <= delay_line(i*4) * coeffs(i*4) +
                                     delay_line(i*4+1) * coeffs(i*4+1) +
                                     delay_line(i*4+2) * coeffs(i*4+2) +
                                     delay_line(i*4+3) * coeffs(i*4+3);
                end loop;
            end if;
        end if;
    end process;

    -- Accumulation finale (deuxième étage pipeline)
    process(clk_2x)
        variable final_acc : signed(DATA_WIDTH+COEFF_WIDTH+3 downto 0);
    begin
        if rising_edge(clk_2x) then
            final_acc := (others => '0');
            for i in 0 to ORDER/4-1 loop
                final_acc := final_acc + accumulators(i);
            end loop;

            -- Normalisation et saturation
            if final_acc > 2**(DATA_WIDTH-1)-1 then
                data_out <= (DATA_WIDTH-1 => '0', others => '1');
            elsif final_acc < -2**(DATA_WIDTH-1) then
                data_out <= (DATA_WIDTH-1 => '1', others => '0');
            else
                data_out <= std_logic_vector(final_acc(DATA_WIDTH-1 downto 0));
            end if;
        end if;
    end process;

    data_ready <= data_valid;  -- Latence constante
end pipeline_arch;
```

### Optimisations performance

#### Utilisation DSP blocks
```vhdl
-- Attribut pour forcer utilisation DSP
attribute use_dsp : string;
attribute use_dsp of mult_instance : label is "yes";

-- Multiplieur optimisé
mult_instance : dsp48_multiplier
port map (
    clk => clk,
    a => data_a,
    b => coeff_b,
    p => result
);
```

#### Réduction latence
- **Préchargement coefficients** : Cache local
- **Calcul prédictif** : Anticipation besoins
- **Buffering intelligent** : Gestion bursts

---

## 6.3 ⏰ Horodatage et synchronisation de données (PTP, White Rabbit)

### 📝 Résumé section 6.3
Cette section détaille les protocoles de synchronisation temporelle essentiels pour les expériences CERN. Elle présente White Rabbit, le protocole maison du CERN offrant une précision sub-nanoseconde, ainsi que les standards PTP et autres méthodes de synchronisation pour applications haute énergie.

**Points clés :**
- White Rabbit : Protocole CERN < 1ns sur fibre optique
- PTP (Precision Time Protocol) : Standard IEEE 1588
- Architectures synchronisation : Maître-esclave, anneaux redondants
- Applications CERN : Timing LHC, trigger coordonné, acquisition synchrone

---

### Protocoles de synchronisation

#### PTP (Precision Time Protocol - IEEE 1588)
- **Précision** : Sub-microseconde sur Ethernet standard
- **Coût** : Implémentation logicielle/matérielle
- **Usage** : Synchronisation générale

#### White Rabbit
- **Précision** : <1ns sur fibre optique
- **Distance** : Kilomètres avec calibration
- **CERN spécifique** : Développé pour LHC

### Architecture White Rabbit

#### Composants
- **Switch WR** : Commutateur réseau synchronisé
- **Node WR** : Équipement synchronisé
- **Fibre optique** : Transport timing + données
- **Grandmaster** : Référence temps centrale

#### Fonctionnement
1. **Calibration fibre** : Mesure délai propagation
2. **Synchronisation PTP** : Ajustement horloge locale
3. **Distribution timing** : Broadcast temps précis
4. **Monitoring** : Vérification qualité synchronisation

### Implémentation FPGA

```vhdl
-- Module horodatage White Rabbit
entity wr_timestamp is
    port (
        -- Interface fibre WR
        tx_p, tx_n : out std_logic;
        rx_p, rx_n : in std_logic;

        -- Horloge locale (125 MHz)
        clk_local : in std_logic;

        -- Signal référence temps
        pps_in : in std_logic;  -- Pulse per second

        -- Timestamp distribué
        timestamp : out std_logic_vector(63 downto 0);  -- TAI seconds + nanoseconds
        timestamp_valid : out std_logic;

        -- Synchronisation acquise
        sync_locked : out std_logic
    );
end entity;

architecture rtl of wr_timestamp is
    -- Composant WR Core (IP open-source)
    component wr_core
        port (
            clk_sys_i : in std_logic;
            clk_ref_i : in std_logic;
            rst_n_i : in std_logic;
            -- ... autres ports WR
        );
    end component;

    -- Registres timestamp
    signal tai_seconds : unsigned(31 downto 0);
    signal nanoseconds : unsigned(31 downto 0);
    signal phase_offset : signed(31 downto 0);

begin
    -- Instance WR Core
    wr_inst : wr_core
    port map (
        clk_sys_i => clk_local,
        clk_ref_i => pps_in,
        rst_n_i => not reset,
        -- Connexions autres signaux...
    );

    -- Construction timestamp 64 bits
    timestamp <= std_logic_vector(tai_seconds) & std_logic_vector(nanoseconds(30 downto 0));

    -- Validation synchronisation
    sync_locked <= '1' when abs(phase_offset) < 100 else '0';  -- <100ps offset

    -- Mise à jour nanosecondes
    process(clk_local)
    begin
        if rising_edge(clk_local) then
            if nanoseconds < 1000000000 then
                nanoseconds <= nanoseconds + 8;  -- +8ns à 125MHz
            else
                nanoseconds <= (others => '0');
                tai_seconds <= tai_seconds + 1;
            end if;
        end if;
    end process;
end rtl;
```

### Gestion timestamps dans DAQ

#### Association données-temps
```vhdl
-- Structure event avec timestamp
type event_data is record
    timestamp : std_logic_vector(63 downto 0);
    channel_id : std_logic_vector(15 downto 0);
    adc_value : std_logic_vector(15 downto 0);
    quality_flags : std_logic_vector(7 downto 0);
end record;

-- Buffer events synchronisés
entity synchronized_buffer is
    port (
        clk : in std_logic;
        wr_timestamp : in std_logic_vector(63 downto 0);
        event_data : in event_data;
        event_valid : in std_logic;
        buffer_full : out std_logic
    );
end entity;
```

---

## 6.4 🌐 Interfaces haut débit : 10 Gb Ethernet, fibre optique, LVDS

### 📝 Résumé section 6.4
Cette section couvre les interfaces de communication haut débit utilisées au CERN pour transporter les masses de données des expériences. Elle compare Ethernet 10/100 Gb, fibre optique, LVDS et autres standards émergents selon leurs performances, coûts et applications spécifiques.

**Points clés :**
- Ethernet haute vitesse : 10/100 Gb pour infrastructures réseau
- Fibre optique : Transmission longue distance, immunité EMI
- LVDS : Haute vitesse courte distance sur PCB
- Choix interface selon débit, distance, coût, complexité

---

### Ethernet 10 Gb/s

#### Standards
- **10GBASE-R** : 64b/66b encoding, backplane
- **10GBASE-KR** : Forward error correction
- **USXGMII** : 10M à 10G auto-negotiation

#### Implémentation FPGA
```vhdl
-- Interface 10GbE simplifiée
entity xgbe_interface is
    port (
        clk : in std_logic;  -- 156.25 MHz
        reset : in std_logic;

        -- Interface physique
        tx_p, tx_n : out std_logic;
        rx_p, rx_n : in std_logic;

        -- Interface utilisateur
        tx_data : in std_logic_vector(63 downto 0);
        tx_valid : in std_logic;
        tx_ready : out std_logic;

        rx_data : out std_logic_vector(63 downto 0);
        rx_valid : out std_logic
    );
end entity;

architecture rtl of xgbe_interface is
    -- Composant PCS/PMA 10GbE
    component xgbe_pcs_pma
        port (
            dclk : in std_logic;
            rxn, rxp : in std_logic;
            txn, txp : out std_logic;
            -- ... autres ports
        );
    end component;
begin
    -- Instance core 10GbE
    xgbe_core : xgbe_pcs_pma
    port map (
        dclk => clk,
        rxn => rx_n, rxp => rx_p,
        txn => tx_n, txp => tx_p,
        -- Configuration et données...
    );
end rtl;
```

### Fibre optique

#### Types de fibres
- **Multimode (MMF)** : Distances courtes, coût faible
- **Singlemode (SMF)** : Longues distances, haute bande passante
- **OM3/OM4/OM5** : Multimode optimisé

#### Transceivers
- **SFP+** : Hot-pluggable, 10Gb/s
- **QSFP+** : 4 canaux, 40Gb/s
- **QSFP28** : 4 canaux, 100Gb/s

### LVDS (Low Voltage Differential Signaling)

#### Caractéristiques
- **Tension** : 350mV différentielles
- **Débit** : Jusqu'à 1 Gb/s par paire
- **Distance** : Quelques mètres
- **Immunité EMI** : Bonne

#### Application DAQ
```vhdl
-- Interface LVDS pour ADC haute vitesse
entity lvds_adc_interface is
    port (
        -- Signaux ADC LVDS
        adc_dco_p, adc_dco_n : in std_logic;        -- Horloge
        adc_data_p, adc_data_n : in std_logic_vector(7 downto 0);  -- Données

        -- Interface parallèle
        adc_clk : out std_logic;
        adc_data : out std_logic_vector(63 downto 0);
        adc_valid : out std_logic
    );
end entity;

architecture rtl of lvds_adc_interface is
    -- Buffers LVDS
    signal adc_dco_buf : std_logic;
    signal adc_data_buf : std_logic_vector(7 downto 0);

    -- ISERDES pour désérialisation
    component iserdes
        port (
            d => std_logic;
            clk => std_logic;
            q => std_logic_vector(7 downto 0)
        );
    end component;
begin
    -- Buffer horloge LVDS
    ibufds_dco : ibufds
    port map (
        i => adc_dco_p,
        ib => adc_dco_n,
        o => adc_dco_buf
    );

    -- Buffers données LVDS
    gen_data_buf: for i in 0 to 7 generate
        ibufds_data : ibufds
        port map (
            i => adc_data_p(i),
            ib => adc_data_n(i),
            o => adc_data_buf(i)
        );
    end generate;

    -- Désérialisation 1:8 (DDR)
    gen_deser: for i in 0 to 7 generate
        deser_inst : iserdes
        port map (
            d => adc_data_buf(i),
            clk => adc_dco_buf,
            q => adc_data(i*8+7 downto i*8)
        );
    end generate;
end rtl;
```

---

## 6.5 🔬 Protocoles CERN (TTC, GBT, FELIX)

### 📝 Résumé section 6.5
Cette section présente les protocoles de communication spécialisés développés au CERN pour répondre aux besoins uniques des expériences haute énergie. TTC, GBT et FELIX sont des standards maison optimisés pour timing critique, débit massif et fiabilité dans environnements hostiles.

**Points clés :**
- TTC : Système timing et contrôle pour synchronisation globale
- GBT : Transmission bidirectionnelle haute vitesse sur fibre
- FELIX : Interface FEL pour lecture détecteurs LHC
- Évolution protocoles : Migration vers standards ouverts

---

### TTC (Timing, Trigger and Control)

#### Fonction
Système de distribution timing et commandes pour expériences LHC.

##### Architecture
- **TTCmi** : Interface mini, cuivre
- **TTCex** : Extension, fibre optique
- **TTCrx** : Récepteur, décodage

##### Signaux
- **L1A** : Trigger niveau 1
- **Bunch crossing** : Numéro orbit/bunch
- **Commands** : Contrôles divers

### GBT (Gigabit Transceiver)

#### Description
Transceiver haute vitesse pour readout détecteurs.

##### Caractéristiques
- **Débit** : 4.8 Gb/s downstream, 320 Mb/s upstream
- **Codage** : 8b/10b, FEC
- **Distance** : 100m sur cuivre, km sur fibre
- **Radiation tolerant** : Qualifié CERN

##### Usage
- **Readout ATLAS/CMS** : Données détecteurs
- **Timing distribution** : Synchronisation
- **Contrôle lent** : Configuration

### FELIX (Front-End LInk eXchange)

#### Rôle
Interface entre front-end et processing farm pour HL-LHC.

##### Fonctionnalités
- **Débit** : 5-25 Gb/s par lien
- **Protocoles** : Ethernet, PCIe
- **Évolutivité** : 1000+ liens par système
- **Latence** : <1μs

##### Architecture
```vhdl
-- Interface FELIX simplifiée
entity felix_interface is
    port (
        -- Interface fibre
        rx_p, rx_n : in std_logic_vector(3 downto 0);  -- 4 canaux 10Gb/s

        -- Interface processing
        data_out : out std_logic_vector(255 downto 0);  -- 256 bits @ 200MHz
        data_valid : out std_logic;

        -- Contrôle
        reset : in std_logic;
        clk_200mhz : in std_logic
    );
end entity;

architecture rtl of felix_interface is
    -- Buffer circulaire pour alignement
    signal rx_buffer : array(0 to 1023) of std_logic_vector(255 downto 0);
    signal wr_ptr, rd_ptr : unsigned(9 downto 0);
begin
    -- Réception et bufferisation
    process(rx_p, rx_n, clk_200mhz)
    begin
        if rising_edge(clk_200mhz) then
            -- Décodage 64b/66b, FEC, etc.
            -- Bufferisation données...
        end if;
    end process;

    -- Lecture synchronisée
    data_out <= rx_buffer(to_integer(rd_ptr));
    data_valid <= '1' when wr_ptr /= rd_ptr else '0';
end rtl;
```

---

## 📋 Synthèse et évaluation du chapitre 6

### 🎯 Points clés à maîtriser

#### 1. **Systèmes DAQ haute performance**
- **Architecture hiérarchique** : Front-end → Trigger → Readout → Stockage
- **Défis CERN** : 200 Tb/s, 500M+ canaux, timing < 10 ps
- **Front-end electronics** : ASIC + FPGA pour lecture rapide
- **Trigger system** : Décisions multi-niveaux < 1μs

#### 2. **Traitement signal temps réel**
- **Algorithmes parallèles** : Pipeline, SIMD, multi-cores FPGA
- **Filtres numériques** : FIR/IIR optimisés ressources limitées
- **Optimisations DSP** : Blocs spécialisés, parallélisation
- **Applications CERN** : Filtrage bruit, trigger, compression

#### 3. **Synchronisation haute précision**
- **White Rabbit** : < 1ns sur fibre optique, protocole CERN
- **PTP IEEE 1588** : Standard industriel sub-microseconde
- **Architectures distribuées** : Maître-esclave, anneaux redondants
- **Calibration timing** : Compensation délais, stabilité

#### 4. **Interfaces haut débit**
- **Ethernet 10/100 Gb** : Infrastructures réseau haute vitesse
- **Fibre optique** : Transmission longue distance, immunité EMI
- **LVDS/PCIe** : Interfaces PCB haute fréquence
- **Choix technologique** : Débit vs distance vs coût

#### 5. **Protocoles spécialisés CERN**
- **TTC** : Timing, trigger, contrôle pour expériences LHC
- **GBT** : Transmission bidirectionnelle 4.8 Gb/s sur fibre
- **FELIX** : Interface FEL pour lecture détecteurs LHC
- **Évolution** : Migration vers standards ouverts

### 🧠 Compétences développées

Après ce chapitre, vous serez capable de :

#### ✅ **Connaissances théoriques**
- Comprendre architectures DAQ pour expériences haute énergie
- Maîtriser protocoles synchronisation haute précision
- Différencier interfaces haut débit selon applications
- Analyser protocoles CERN vs standards industriels

#### ✅ **Compétences analytiques**
- Architecturer systèmes tolérants aux pannes massives
- Optimiser trade-offs débit/latence/coût/fiabilité
- Évaluer contraintes timing pour physique expérimentale
- Prévoir évolution technologique DAQ

#### ✅ **Vision applicative**
- Concevoir chaînes DAQ scalables millions de canaux
- Implémenter synchronisation sub-nanoseconde
- Optimiser débits 10-100 Gb/s sur FPGA
- Développer algorithmes temps réel trigger/filtrage

### 📊 Évaluation par niveaux de compétence

#### 🟢 **Niveau débutant** (Concepts DAQ)
- Connaissez-vous les composants d'un système DAQ CERN ?
- Comprenez-vous les défis timing et débit LHC ?
- Savez-vous expliquer l'architecture trigger ?

#### 🟡 **Niveau intermédiaire** (Technologies et protocoles)
- Pouvez-vous implémenter un filtre FIR temps réel ?
- Maîtrisez-vous les principes White Rabbit ?
- Comprenez-vous les avantages fibre optique vs cuivre ?

#### 🟠 **Niveau avancé** (Systèmes complexes)
- Concevez-vous des architectures DAQ tolérantes pannes ?
- Optimisez-vous débits massifs sur FPGA ?
- Implémentez-vous protocoles TTC/GBT/FELIX ?

#### 🟣 **Niveau expert** (Innovation architecturale)
- Innovez-vous avec architectures DAQ futures ?
- Contribuez-vous à évolution protocoles CERN ?
- Architectez-vous pour HL-LHC 200 Tb/s ?

### 🔗 Références croisées enrichies

#### **Vers les chapitres suivants**
- **Chapitre 7** : Logiciels Python/C++ pour analyse données DAQ
- **Chapitre 8** : Outils open-source pour prototypage DAQ
- **Chapitre 9** : Projets pratiques implémentant systèmes DAQ complets

#### **Vers les annexes spécialisées**
- **Annexe Formules** : Calculs timing, débits, parallélisation
- **Annexe Ressources Pédagogiques** : Tutoriels DAQ avancés
- **Annexe Table Compatibilité** : Choix interfaces selon application

---

## 🚀 Exercices pratiques enrichis chapitre 6

#### **1. Architecture DAQ simplifiée** (Débutant)
**Objectif** : Comprendre architecture DAQ de base
**Tâche** : Concevoir système DAQ 4 canaux avec trigger simple
**Outil** : FPGA + ADC simulation
**Validation** : Acquisition synchrone, trigger fonctionnel

#### **2. Filtre temps réel optimisé** (Intermédiaire)
**Objectif** : Maîtriser traitement signal haute performance
**Tâche** : Filtre FIR 64 coefficients pipeliné 1 GSPS
**Outil** : Vivado + DSP blocks optimisation
**Validation** : Performance > 500 MSPS, latence < 100 cycles

#### **3. Synchronisation White Rabbit** (Avancé)
**Objectif** : Implémenter timing haute précision
**Tâque** : Module horodatage WR avec calibration
**Outil** : FPGA + fibre optique simulation
**Validation** : Précision < 100 ps, stabilité temporelle

#### **4. Interface 100 Gb Ethernet** (Expert)
**Objectif** : Maîtriser communication haute vitesse
**Tâche** : Interface 100 GbE avec FEC et gestion erreurs
**Outil** : FPGA SoC + transceivers 100G
**Validation** : Débit continu 80 Gb/s, BER < 10^-12

---

## 📚 Références organisées du chapitre 6

### 🏗️ Architectures DAQ et Systèmes

#### **CERN DAQ Systems**
- [ATLAS DAQ](https://atlas-daq.web.cern.ch/) - Système acquisition ATLAS
- [CMS DAQ](https://cms.cern/detector/detector-performance/data-acquisition) - Architecture CMS
- [ALICE DAQ](https://alice.cern/detector/readout) - Système ALICE
- [LHCb DAQ](https://lhcb.cern/detector/readout) - Acquisition LHCb

#### **Standards DAQ Internationaux**
- [IEEE Nuclear and Plasma Sciences](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=23)
- [Journal of Instrumentation - DAQ](https://www.iop.org/journal/JINST)
- [Nuclear Instruments and Methods A](https://www.sciencedirect.com/journal/nuclear-instruments-and-methods-in-physics-research-section-a-accelerators-spectrometers-detectors-and-associated-equipment)

### ⚡ Traitement Signal Temps Réel

#### **Algorithmes DSP FPGA**
- [Xilinx DSP Applications](https://www.xilinx.com/support/documentation/application_notes/xapp1164.pdf)
- [Intel FPGA DSP Design Guide](https://www.intel.com/content/www/us/en/docs/programmable/683432/current/dsp-design-guide.html)
- [FPGA-Based Digital Signal Processing](https://www.xilinx.com/support/documentation/white_papers/wp405.pdf)

#### **Filtres Numériques**
- [Digital Signal Processing Handbook](https://www.dspguide.com/)
- [FPGA Implementation of Digital Filters](https://www.xilinx.com/support/documentation/application_notes/xapp1236.pdf)
- [Efficient FIR Filter Architectures](https://ieeexplore.ieee.org/document/8962157)

### ⏰ Synchronisation et Timing

#### **White Rabbit Protocol**
- [White Rabbit Homepage](https://white-rabbit.web.cern.ch/) - Site officiel
- [WR PTP Core](https://www.ohwr.org/project/wr-cores/w/592) - Cœur PTP
- [WR Switch](https://www.ohwr.org/project/wr-switch-sw/w/194) - Commutateur
- [WR Documentation](https://white-rabbit.web.cern.ch/documents/) - Guides complets

#### **Standards Timing**
- [IEEE 1588 PTP Standard](https://ieeexplore.ieee.org/document/4579190)
- [IEEE 802.1AS Timing](https://ieeexplore.ieee.org/document/8452394)
- [GNSS Timing Solutions](https://www.gnss.gov/)
- [Atomic Clock Standards](https://www.bipm.org/en/time-ftp/)

### 🌐 Interfaces Haut Débit

#### **Ethernet Haute Vitesse**
- [IEEE 802.3 Ethernet Standards](https://standards.ieee.org/standard/802_3-2018.html)
- [10/100 Gb Ethernet](https://www.ethernetalliance.org/)
- [FEC and Error Correction](https://ieeexplore.ieee.org/document/8962157)
- [Xilinx Ethernet Solutions](https://www.xilinx.com/products/intellectual-property/1g-10g-25g-ethernet.html)

#### **Fibre Optique et LVDS**
- [Fiber Optic Communications](https://www.fiberoptics4sale.com/)
- [LVDS Standard](https://www.ti.com/lit/an/slla389/slla389.pdf)
- [High-Speed Serial Interfaces](https://www.xilinx.com/support/documentation/user_guides/ug578-ultrascale-gty-transceivers.pdf)
- [PCIe Standards](https://pcisig.com/specifications)

### 🔬 Protocoles CERN Spécialisés

#### **TTC System**
- [TTC Homepage](https://ttc.web.cern.ch/) - Système TTC
- [TTC Manual](https://ttc.web.cern.ch/ttc/manual/) - Documentation
- [TTC Applications](https://ttc.web.cern.ch/ttc/applications/) - Cas d'usage

#### **GBT Project**
- [GBT Homepage](https://GBT.web.cern.ch/) - Gigabit Transceiver
- [GBT-SCA](https://www.ohwr.org/project/GBT-SCA/w/40) - Slow Control Adapter
- [GBT Documentation](https://GBT.web.cern.ch/GBT/GBT_documentation.html)

#### **FELIX System**
- [FELIX Homepage](https://atlas-project-felix.web.cern.ch/) - Frontend Link Exchange
- [FELIX Documentation](https://atlas-project-felix.web.cern.ch/felix-documentation/)
- [FELIX Performance](https://atlas-project-felix.web.cern.ch/felix-performance/)

### 📖 Ressources Pédagogiques

#### **Tutoriels et Cours**
- [FPGA High-Speed Design](https://www.xilinx.com/support/documentation/university/XUP-FPGA-High-Speed-Design.pdf)
- [Digital Communications](https://www.coursera.org/learn/digital-communications)
- [CERN Accelerator School](https://cas.web.cern.ch/)

#### **Livres Recommandés**
- *"Data Acquisition Techniques Using PCs"* - Howard Austerlitz
- *"Digital Design for High-Speed Communications"* - James Marttila
- *"High-Speed Digital Design"* - Howard Johnson & Martin Graham

#### **Cours Universitaires**
- [MIT 6.02 Introduction to EECS](https://ocw.mit.edu/courses/6-0002-introduction-to-computational-thinking-and-data-science-fall-2016/)
- [Stanford EE108 Digital System Design](https://web.stanford.edu/class/ee108/)
- [EPFL Digital Communications](https://www.epfl.ch/education/studies/en/)

### 🔬 Recherche et Avancées

#### **Publications Académiques**
- [IEEE Transactions on Nuclear Science](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=23)
- [Journal of Instrumentation](https://www.iop.org/journal/JINST)
- [Nuclear Instruments and Methods](https://www.sciencedirect.com/journal/nuclear-instruments-and-methods-in-physics-research-section-a-accelerators-spectrometers-detectors-and-associated-equipment)

#### **Conférences**
- [ICALEPCS](https://icalepcs.org/) - International Conference on Accelerator Controls
- [RT](https://2023.rt-forum.org/) - Real Time Conference
- [TWEPP](https://twepp.web.cern.ch/) - Topical Workshop on Electronics for Particle Physics

### 🌐 Communautés et Forums

#### **CERN Communities**
- [CERN Indico](https://indico.cern.ch/) - Événements DAQ
- [CERN GitLab](https://gitlab.cern.ch/) - Projets DAQ
- [Mattermost DAQ](https://mattermost.web.cern.ch/) - Communication

#### **Communautés Techniques**
- [FPGA Subreddit](https://www.reddit.com/r/FPGA/)
- [High-Speed Design Forum](https://www.edaboard.com/)
- [Timing and Sync Community](https://www.ptp.org/)

---

## 📋 Glossaire des termes DAQ et communication

### Termes Clés Chapitre 6
- **DAQ (Data Acquisition System)** : Système acquisition données expériences haute énergie
- **Trigger System** : Décisions temps réel sélection événements intéressants
- **Front-end Electronics** : Électronique première lecture signaux détecteurs
- **Event Building** : Assemblage données fragments en événements complets
- **White Rabbit** : Protocole synchronisation CERN < 1ns sur fibre
- **PTP (Precision Time Protocol)** : Standard IEEE 1588 synchronisation temporelle
- **LVDS (Low Voltage Differential Signaling)** : Signalisation différentielle basse tension
- **TTC (Timing Trigger Control)** : Système timing CERN pour expériences LHC
- **GBT (Gigabit Transceiver)** : Transmission bidirectionnelle 4.8 Gb/s sur fibre
- **FELIX (Frontend Link Exchange)** : Interface FEL pour lecture détecteurs LHC
- **Pipeline Processing** : Traitement divisé en étages indépendants parallèles
- **Event Rate** : Nombre événements par seconde dans expérience
- **Dead Time** : Temps système indisponible pour nouveaux événements
- **Throughput** : Débit données traité par système DAQ

### Concepts Avancés
- **Zero Suppression** : Suppression données nulles pour réduire débit
- **Data Merging** : Fusion données multiples canaux synchrones
- **Error Correction** : Correction erreurs transmission FEC/Viterbi
- **Load Balancing** : Répartition charge entre processeurs multiples
- **Hot Standby** : Système secours prêt instantanément
- **Graceful Degradation** : Fonctionnement dégradé en cas panne partielle

---

## 🔍 Index des sujets couverts

### Par Architecture DAQ
- **Front-end** : ASIC, FPGA, lecture rapide détecteurs
- **Trigger** : Niveaux 1/2/3, décisions temps réel
- **Readout** : Réseaux TTC/GBT/FELIX, topologies arbre/tore
- **Event building** : Assemblage fragments, filtrage, stockage

### Par Technologie Traitement
- **FPGA parallélisation** : Pipeline, SIMD, multi-cores
- **DSP blocks** : Multiplieurs, accumulateurs spécialisés
- **Mémoire optimisation** : Cache, buffering, prefetching
- **Algorithmes temps réel** : Filtres FIR/IIR, FFT, compression

### Par Protocole Synchronisation
- **White Rabbit** : Fibre optique, précision < 1ns, redondance
- **PTP IEEE 1588** : Ethernet standard, sub-microseconde
- **GPS disciplining** : Synchronisation satellites, stabilité
- **Local oscillators** : Quartz, rubidium, stabilité fréquence

### Par Interface Haut Débit
- **Ethernet** : 10/100 Gb, standards IEEE, FEC
- **Fibre optique** : Monomode/multimode, longueurs d'onde
- **LVDS** : Signaux différentielles, immunité bruit
- **PCIe** : Bus série haute vitesse, versions 4/5/6

### Par Protocole CERN
- **TTC** : Distribution timing global, commandes trigger
- **GBT** : Transmission bidirectionnelle, contrôle lent
- **FELIX** : Interface FEL, protocoles multiples
- **Évolution** : Vers standards ouverts, compatibilité

### Par Application CERN
- **ATLAS/CMS** : Détecteurs généraux, trigger complexe
- **ALICE/LHCb** : Conditions spéciales, triggers spécifiques
- **Timing LHC** : Synchronisation 27km circonférence
- **HL-LHC** : Évolution vers 200 Tb/s, nouveaux défis

---

## 🎯 Checklist de validation chapitre 6

### Connaissances Acquises
- [ ] Architecture DAQ : Front-end → Trigger → Readout → Stockage
- [ ] Défis CERN : 200 Tb/s, 500M+ canaux, timing < 10 ps
- [ ] Traitement signal : Filtres FIR/IIR, pipeline, parallélisation
- [ ] Synchronisation : White Rabbit vs PTP, précision temporelle
- [ ] Interfaces : Ethernet 100Gb, fibre optique, LVDS
- [ ] Protocoles CERN : TTC, GBT, FELIX

### Compétences Pratiques
- [ ] Concevoir architectures DAQ scalables
- [ ] Implémenter filtres temps réel optimisés
- [ ] Configurer synchronisation haute précision
- [ ] Optimiser interfaces haut débit FPGA
- [ ] Intégrer protocoles spécialisés CERN

### Applications CERN
- [ ] Architectures tolérantes pannes massives
- [ ] Performance temps réel latence < 1μs
- [ ] Haute disponibilité disponibilité > 99.9%
- [ ] Évolutivité installations mondiales
- [ ] Innovation pour HL-LHC 200 Tb/s

---

**✅ Synthèse chapitre 6 :** La communication et l'acquisition constituent le système circulatoire des expériences CERN, transportant des pétaoctets de données avec une précision temporelle extrême. Au-delà de simples protocoles, c'est une symphonie orchestrée de timing, débit et fiabilité pour capturer les secrets de l'univers.
