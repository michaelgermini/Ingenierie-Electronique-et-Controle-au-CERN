# Chapitre 9: Projets pratiques

## 🧭 Vue d'ensemble du chapitre

### 🎯 Mission du chapitre
Ce chapitre constitue le **laboratoire pratique** de votre formation CERN, transformant tous les concepts théoriques des chapitres précédents en **projets concrets et opérationnels**. Vous allez appliquer l'ensemble des connaissances acquises pour développer des systèmes complets de contrôle et acquisition de données, de la simulation FPGA aux interfaces EPICS.

### 📚 Structure pédagogique

```
Chapitre 9: Projets Pratiques
├── 9.1 Clignotement LED et simulation FPGA
│   ├── Design FPGA simple, synthèse, programmation
│   └── Simulation et débogage
├── 9.2 Communication SPI FPGA ↔ microcontrôleur
│   ├── Interface SPI maître-esclave
│   └── Échange données temps réel
├── 9.3 Lecture capteur via ADC + FPGA
│   ├── Chaîne acquisition complète
│   └── Traitement signal numérique
├── 9.4 Intégration EPICS IOC + PV
│   ├── IOC simple avec variables processus
│   └── Interface réseau EPICS
├── 9.5 Interface graphique QtEpics
│   ├── Panneau contrôle temps réel
│   └── Visualisation données
├── 9.6 Système DAQ complet
│   ├── Acquisition multi-canaux
│   └── Stockage et analyse
├── 9.7 Contrôleur PID FPGA
│   ├── Algorithme régulation numérique
│   └── Optimisation temps réel
├── 9.8 Projet timing White Rabbit
│   ├── Synchronisation haute précision
│   └── Mesure latence réseau
└── 9.9 Projet intégré LHC-like
    ├── Système contrôle accélérateur miniature
    └── Supervision complète EPICS
```

### 🎯 Objectifs d'apprentissage détaillés

#### **Connaissances Techniques**
- ✅ Maîtriser workflow complet conception FPGA (simulation → synthèse → programmation)
- ✅ Implémenter protocoles communication (SPI, I²C, Ethernet)
- ✅ Développer chaînes acquisition données complètes (capteurs → ADC → FPGA)
- ✅ Créer systèmes EPICS fonctionnels (IOC, clients, archivage)
- ✅ Intégrer projets multi-langages (VHDL/Verilog + C/C++ + Python)

#### **Compétences Pratiques**
- ✅ Déboguer designs FPGA avec analyseurs logiques
- ✅ Optimiser performances temps réel (latence, débit, ressources)
- ✅ Valider systèmes complets (tests unitaires, intégration)
- ✅ Documenter projets selon standards industriels
- ✅ Maintenir code modulaire et évolutif

#### **Vision Systémique**
- ✅ Concevoir architectures scalables selon besoins applicatifs
- ✅ Évaluer trade-offs performance vs complexité vs coût
- ✅ Prévoir évolution et maintenance systèmes déployés
- ✅ Collaborer efficacement dans équipes développement

### 📊 Métriques clés du chapitre

| Aspect | Valeur Cible Projet | Critère Succès |
|---|---|---|
| **Temps développement** | 1-4 semaines/projet | Code fonctionnel déployé |
| **Couverture tests** | > 80% | Fiabilité validée |
| **Performance** | Latence < 100μs | Temps réel respecté |
| **Documentation** | 100% | Maintenance facilitée |
| **Réutilisabilité** | Composants modulaires | Évolution simplifiée |

### 🔗 Prérequis et suite logique

**📖 Prérequis :**
- **Chapitre 1** : Concepts fondamentaux systèmes de contrôle
- **Chapitre 2** : Matériel électronique et interfaces
- **Chapitre 3** : Architecture et fonctionnement FPGA
- **Chapitre 4** : Outils conception HDL
- **Chapitre 5** : EPICS pour supervision distribuée
- **Chapitre 6** : Communication et acquisition haute vitesse
- **Chapitre 7** : Logiciels et langages de programmation
- **Chapitre 8** : Outils open-source et communautés

**🚀 Suite logique :**
- **Formation complète** : Tous concepts mis en pratique
- **Projets avancés** : Développement systèmes complexes
- **Carrière CERN** : Compétences opérationnelles validées

---

## 📋 Résumé exécutif du chapitre

### 🎯 Essence du chapitre
Les projets pratiques constituent le **terrain d'application** où théorie et pratique se rencontrent. Au CERN, maîtriser l'art de transformer des spécifications en systèmes opérationnels fiables est essentiel pour contribuer aux expériences de physique des particules.

### 🔑 Concepts fondamentaux
1. **Workflow FPGA complet** : Simulation → synthèse → implementation → programmation
2. **Intégration matérielle/logicielle** : FPGA + microcontrôleurs + EPICS
3. **Communication temps réel** : Protocoles SPI/I²C/Ethernet optimisés
4. **Systèmes DAQ complets** : Capteurs → acquisition → traitement → supervision

### 💡 Points critiques CERN
- **Fiabilité absolue** : Tests exhaustifs, validation formelle
- **Performance déterministe** : Latences garanties, jitter minimal
- **Maintenabilité** : Code modulaire, documentation complète
- **Évolutivité** : Architectures préparées pour upgrades

### 🏆 Résultats attendus
À la fin de ce chapitre, vous serez capable de :
- **Concevoir** systèmes FPGA complets de simulation à déploiement
- **Implémenter** communications temps réel entre composants
- **Développer** chaînes acquisition données haute performance
- **Intégrer** systèmes EPICS multi-composants
- **Valider** projets selon standards industriels CERN

---

## 9.1 💡 Clignotement LED et simulation FPGA

### 📝 Résumé section 9.1
Ce premier projet introduit les bases de la conception FPGA avec un exemple simple mais complet : clignotement LED. Il couvre l'ensemble du workflow Vivado/Quartus, de la conception HDL à la programmation matérielle, en passant par simulation et synthèse.

**Points clés :**
- Workflow complet FPGA : HDL → simulation → synthèse → programmation
- Gestion horloge et compteur pour temporisation
- Interface GPIO FPGA vers monde extérieur
- Validation matérielle et débogage

---

### Projet 1: Clignotement LED simple

#### Objectif
Créer un design FPGA simple qui fait clignoter une LED à une fréquence déterminée, introduisant les concepts de base de la conception FPGA.

#### Matériel requis
- Carte FPGA (ex: Xilinx Zynq, Intel Cyclone)
- LED connectée à une sortie GPIO
- Oscillateur 100 MHz

#### Code VHDL
```vhdl
-- led_blinker.vhd
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity led_blinker is
    generic (
        CLK_FREQ : integer := 100000000;  -- 100 MHz
        BLINK_FREQ : integer := 1          -- 1 Hz
    );
    port (
        clk : in std_logic;
        reset : in std_logic;
        led : out std_logic
    );
end entity;

architecture rtl of led_blinker is
    -- Calcul période clignotement
    constant BLINK_PERIOD : integer := CLK_FREQ / BLINK_FREQ;
    constant HALF_PERIOD : integer := BLINK_PERIOD / 2;

    -- Compteur
    signal counter : unsigned(31 downto 0) := (others => '0');
    signal led_state : std_logic := '0';

begin
    process(clk, reset)
    begin
        if reset = '1' then
            counter <= (others => '0');
            led_state <= '0';
        elsif rising_edge(clk) then
            if counter = HALF_PERIOD - 1 then
                counter <= (others => '0');
                led_state <= not led_state;
            else
                counter <= counter + 1;
            end if;
        end if;
    end process;

    led <= led_state;

end rtl;
```

#### Testbench
```vhdl
-- tb_led_blinker.vhd
library ieee;
use ieee.std_logic_1164.all;

entity tb_led_blinker is
end entity;

architecture sim of tb_led_blinker is
    component led_blinker
        port (
            clk : in std_logic;
            reset : in std_logic;
            led : out std_logic
        );
    end component;

    signal clk : std_logic := '0';
    signal reset : std_logic := '1';
    signal led : std_logic;

begin
    -- Instance DUT
    dut : led_blinker
    port map (
        clk => clk,
        reset => reset,
        led => led
    );

    -- Génération horloge (100 MHz)
    clk <= not clk after 5 ns;

    -- Stimuli
    process
    begin
        -- Reset initial
        reset <= '1';
        wait for 100 ns;
        reset <= '0';

        -- Simulation 2 secondes
        wait for 2 sec;

        -- Test terminé
        report "Simulation terminée";
        wait;
    end process;

end sim;
```

#### Script Vivado
```tcl
# create_led_blinker_project.tcl
create_project led_blinker ./led_blinker_project -part xc7z020clg400-1

# Ajout fichiers sources
add_files ./src/led_blinker.vhd
add_files -fileset sim_1 ./src/tb_led_blinker.vhd

# Configuration simulation
set_property top tb_led_blinker [get_filesets sim_1]

# Synthèse
launch_runs synth_1
wait_on_run synth_1

# Implementation
launch_runs impl_1
wait_on_run impl_1

# Génération bitstream
launch_runs impl_1 -to_step write_bitstream
wait_on_run impl_1

# Export vers SDK (pour Zynq)
file mkdir ./led_blinker_project/led_blinker_project.sdk
file copy -force ./led_blinker_project/led_blinker_project.runs/impl_1/design_1_wrapper.sysdef ./led_blinker_project/led_blinker_project.sdk/design_1_wrapper.hdf
```

### Extensions du projet

#### Version avec bouton poussoir
```vhdl
-- led_blinker_button.vhd
entity led_blinker_button is
    port (
        clk : in std_logic;
        reset : in std_logic;
        button : in std_logic;  -- Bouton poussoir
        led : out std_logic
    );
end entity;

architecture rtl of led_blinker_button is
    signal button_debounced : std_logic;
    signal button_prev : std_logic;
    signal blink_enable : std_logic := '1';

    -- Débounce counter
    signal debounce_counter : unsigned(19 downto 0) := (others => '0');
    constant DEBOUNCE_TIME : integer := 1000000;  -- 10ms à 100MHz

begin
    -- Process debounce bouton
    process(clk, reset)
    begin
        if reset = '1' then
            debounce_counter <= (others => '0');
            button_debounced <= '0';
            button_prev <= '0';
        elsif rising_edge(clk) then
            if button /= button_prev then
                debounce_counter <= (others => '0');
            elsif debounce_counter = DEBOUNCE_TIME - 1 then
                button_debounced <= button;
                if button = '1' and button_prev = '0' then
                    blink_enable <= not blink_enable;  -- Toggle
                end if;
            else
                debounce_counter <= debounce_counter + 1;
            end if;
            button_prev <= button;
        end if;
    end process;

    -- Instance clignotement (réutilisation)
    blinker : entity work.led_blinker
    port map (
        clk => clk,
        reset => reset,
        led => led
    );

    -- LED seulement si activé
    led <= led and blink_enable;

end rtl;
```

---

## 9.2 🔄 Communication SPI FPGA ↔ microcontrôleur

### 📝 Résumé section 9.2
Ce projet explore l'intégration FPGA-microcontrôleur via le protocole SPI. Il démontre comment établir une communication bidirectionnelle temps réel entre un FPGA (maître SPI) et un microcontrôleur (esclave), permettant l'échange de données et commandes.

**Points clés :**
- Implémentation contrôleur SPI maître en FPGA
- Interface SPI esclave sur microcontrôleur
- Synchronisation données temps réel
- Gestion erreurs et fiabilité communication

---

## 9.2 Communication SPI FPGA ↔ microcontrôleur

### Projet 2: Interface SPI maître-esclave

#### Objectif
Implémenter une communication SPI bidirectionnelle entre FPGA et microcontrôleur pour échange de données temps réel.

#### Protocole SPI
- **CPOL/CPHA** : Configuration clock
- **MSB/LSB first** : Ordre bits
- **Fréquence** : Adaptable
- **Mode** : Full-duplex

#### Module SPI maître (FPGA)
```vhdl
-- spi_master.vhd
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity spi_master is
    generic (
        DATA_WIDTH : integer := 8;
        CLK_DIV : integer := 100  -- Division horloge (100MHz -> 1MHz SPI)
    );
    port (
        clk : in std_logic;
        reset : in std_logic;

        -- Interface utilisateur
        data_in : in std_logic_vector(DATA_WIDTH-1 downto 0);
        data_out : out std_logic_vector(DATA_WIDTH-1 downto 0);
        start_tx : in std_logic;
        tx_ready : out std_logic;
        rx_valid : out std_logic;

        -- Interface SPI
        sck : out std_logic;
        mosi : out std_logic;
        miso : in std_logic;
        ss : out std_logic_vector(2 downto 0)  -- 3 slaves
    );
end entity;

architecture rtl of spi_master is
    type state_type is (IDLE, START, TRANSMIT, RECEIVE, STOP);
    signal state : state_type := IDLE;

    signal clk_counter : unsigned(7 downto 0) := (others => '0');
    signal bit_counter : unsigned(3 downto 0) := (others => '0');
    signal shift_reg_tx : std_logic_vector(DATA_WIDTH-1 downto 0);
    signal shift_reg_rx : std_logic_vector(DATA_WIDTH-1 downto 0);
    signal sck_internal : std_logic := '0';

    signal slave_select : unsigned(1 downto 0) := "00";

begin
    -- Génération SCK
    process(clk, reset)
    begin
        if reset = '1' then
            clk_counter <= (others => '0');
            sck_internal <= '0';
        elsif rising_edge(clk) then
            if state /= IDLE then
                if clk_counter = CLK_DIV/2 - 1 then
                    clk_counter <= (others => '0');
                    sck_internal <= not sck_internal;
                else
                    clk_counter <= clk_counter + 1;
                end if;
            else
                sck_internal <= '0';
                clk_counter <= (others => '0');
            end if;
        end if;
    end process;

    sck <= sck_internal;

    -- Machine d'état SPI
    process(clk, reset)
    begin
        if reset = '1' then
            state <= IDLE;
            tx_ready <= '1';
            rx_valid <= '0';
            ss <= "111";  -- Tous désélectionnés
        elsif rising_edge(clk) then
            case state is
                when IDLE =>
                    ss <= "111";
                    if start_tx = '1' then
                        state <= START;
                        tx_ready <= '0';
                        shift_reg_tx <= data_in;
                        shift_reg_rx <= (others => '0');
                        bit_counter <= (others => '0');
                    end if;

                when START =>
                    ss <= not std_logic_vector(slave_select) & "11";  -- Sélection slave
                    state <= TRANSMIT;

                when TRANSMIT =>
                    if clk_counter = CLK_DIV/2 - 1 and sck_internal = '0' then
                        -- Front montant SCK : échantillonnage MISO
                        shift_reg_rx <= shift_reg_rx(DATA_WIDTH-2 downto 0) & miso;
                        bit_counter <= bit_counter + 1;

                        if bit_counter = DATA_WIDTH - 1 then
                            state <= RECEIVE;
                        end if;
                    end if;

                when RECEIVE =>
                    -- Données reçues
                    data_out <= shift_reg_rx;
                    rx_valid <= '1';
                    state <= STOP;

                when STOP =>
                    ss <= "111";  -- Désélection
                    tx_ready <= '1';
                    rx_valid <= '0';
                    state <= IDLE;
            end case;
        end if;
    end process;

    -- Sortie MOSI (parallèle -> série)
    mosi <= shift_reg_tx(DATA_WIDTH-1) when state = TRANSMIT else '0';

    -- Décalage registre TX
    process(clk)
    begin
        if rising_edge(clk) then
            if state = TRANSMIT and clk_counter = CLK_DIV/2 - 1 and sck_internal = '1' then
                -- Front descendant SCK : changement MOSI
                shift_reg_tx <= shift_reg_tx(DATA_WIDTH-2 downto 0) & '0';
            end if;
        end if;
    end process;

end rtl;
```

#### Code Arduino (esclave SPI)
```cpp
// spi_slave_arduino.ino
#include <SPI.h>

#define SPI_BUFFER_SIZE 8
volatile byte spi_buffer[SPI_BUFFER_SIZE];
volatile int spi_index = 0;
volatile bool spi_transfer_complete = false;

// Données à envoyer
byte response_data[SPI_BUFFER_SIZE] = {0xAA, 0xBB, 0xCC, 0xDD, 0xEE, 0xFF, 0x11, 0x22};

void setup() {
    Serial.begin(115200);

    // Configuration SPI esclave
    pinMode(MISO, OUTPUT);
    SPCR |= _BV(SPE);  // Enable SPI
    SPI.attachInterrupt();  // Interrupt sur réception

    Serial.println("SPI Slave ready");
}

ISR(SPI_STC_vect) {
    // Interrupt SPI : octet reçu
    byte received = SPDR;

    // Stockage
    spi_buffer[spi_index] = received;
    spi_index = (spi_index + 1) % SPI_BUFFER_SIZE;

    // Préparation réponse
    SPDR = response_data[spi_index];

    if (spi_index == 0) {
        spi_transfer_complete = true;
    }
}

void loop() {
    if (spi_transfer_complete) {
        Serial.println("SPI transfer complete:");
        for (int i = 0; i < SPI_BUFFER_SIZE; i++) {
            Serial.print("0x");
            Serial.print(spi_buffer[i], HEX);
            Serial.print(" ");
        }
        Serial.println();

        spi_transfer_complete = false;
    }

    // Simulation données changeantes
    response_data[0] = millis() / 1000;  // Timestamp secondes
}
```

#### Testbench complet
```vhdl
-- tb_spi_communication.vhd
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity tb_spi_communication is
end entity;

architecture sim of tb_spi_communication is
    component spi_master
        port (
            clk, reset : in std_logic;
            data_in : in std_logic_vector(7 downto 0);
            data_out : out std_logic_vector(7 downto 0);
            start_tx : in std_logic;
            tx_ready : out std_logic;
            rx_valid : out std_logic;
            sck, mosi : out std_logic;
            miso : in std_logic;
            ss : out std_logic_vector(2 downto 0)
        );
    end component;

    -- Signaux
    signal clk : std_logic := '0';
    signal reset : std_logic := '1';
    signal data_in : std_logic_vector(7 downto 0) := x"55";
    signal data_out : std_logic_vector(7 downto 0);
    signal start_tx : std_logic := '0';
    signal tx_ready, rx_valid : std_logic;
    signal sck, mosi, miso : std_logic;
    signal ss : std_logic_vector(2 downto 0);

    -- Simulation esclave SPI
    signal slave_data : std_logic_vector(7 downto 0) := x"AA";

begin
    -- Instance maître SPI
    master : spi_master
    port map (
        clk => clk, reset => reset,
        data_in => data_in, data_out => data_out,
        start_tx => start_tx, tx_ready => tx_ready, rx_valid => rx_valid,
        sck => sck, mosi => mosi, miso => miso, ss => ss
    );

    -- Simulation esclave simple
    process(sck)
        variable bit_count : integer := 0;
        variable shift_reg : std_logic_vector(7 downto 0) := x"AA";
    begin
        if falling_edge(sck) then
            -- Front descendant : échantillonnage MOSI
            shift_reg := shift_reg(6 downto 0) & mosi;
            bit_count := bit_count + 1;

            if bit_count = 8 then
                bit_count := 0;
                -- Préparation réponse
                shift_reg := x"AA";  -- Réponse fixe simulée
            end if;
        end if;
    end process;

    -- MISO simulé (réponse esclave)
    miso <= slave_data(7) when sck = '1' else 'Z';

    -- Génération horloge
    clk <= not clk after 5 ns;  -- 100 MHz

    -- Stimuli
    process
    begin
        reset <= '1';
        wait for 100 ns;
        reset <= '0';
        wait for 100 ns;

        -- Envoi données
        start_tx <= '1';
        wait for 10 ns;
        start_tx <= '0';

        -- Attente fin transmission
        wait until rx_valid = '1';
        wait for 10 ns;

        -- Vérification
        assert data_out = x"AA" report "Données reçues incorrectes" severity error;

        report "Test SPI réussi";
        wait;
    end process;

end sim;
```

---

## 9.3 📊 Lecture capteur via ADC + FPGA

### 📝 Résumé section 9.3
Ce projet construit une chaîne complète d'acquisition de données : capteur → ADC → FPGA → traitement. Il intègre les concepts d'acquisition analogique, conversion A/N et traitement numérique temps réel sur FPGA.

**Points clés :**
- Chaîne acquisition complète capteur→FPGA
- Interface ADC haute résolution
- Traitement signal temps réel FPGA
- Calibration et compensation erreurs

---

## 9.3 Lecture capteur via ADC + FPGA

### Projet 3: Système d'acquisition température

#### Objectif
Développer un système complet d'acquisition de température utilisant ADC et FPGA, avec traitement temps réel et interface EPICS.

#### Architecture système
```
Capteur PT100 → Conditionnement → ADC → FPGA → Traitement → EPICS PV
     ▲              ▲            ▲      ▲         ▲        ▲
     └─ 4-20mA       └─ Gain       └─ 16b └─ Filtrage └─ IOC
        sortie         1-5V         1MSPS  Moyennage   Soft
```

#### Circuit conditionnement (LTspice)
```
Vcc (5V)
   │
   ┌───► PT100 (100Ω @ 0°C)
   │
   ├───► Pont Wheatstone
   │
   └───► Amplificateur instrumentation (AD620)
           Gain = 100
           Sortie: 0-5V pour -200°C à +800°C
```

#### Module ADC interface
```vhdl
-- adc_interface.vhd
library ieee;
use ieee.std_logic_1164.all;
use ieee.numeric_std.all;

entity adc_interface is
    generic (
        ADC_RESOLUTION : integer := 16;
        SAMPLE_RATE : integer := 1000000;  -- 1 MSPS
        AVERAGE_SAMPLES : integer := 100   -- Moyennage 100 échantillons
    );
    port (
        clk : in std_logic;        -- 100 MHz
        reset : in std_logic;

        -- Interface ADC (parallèle)
        adc_data : in std_logic_vector(ADC_RESOLUTION-1 downto 0);
        adc_valid : in std_logic;

        -- Données traitées
        temperature : out std_logic_vector(15 downto 0);  -- °C * 100
        temp_valid : out std_logic;

        -- Statistiques
        adc_min : out std_logic_vector(ADC_RESOLUTION-1 downto 0);
        adc_max : out std_logic_vector(ADC_RESOLUTION-1 downto 0);
        adc_mean : out std_logic_vector(ADC_RESOLUTION-1 downto 0)
    );
end entity;

architecture rtl of adc_interface is
    -- Accumulateur moyennage
    signal accumulator : unsigned(ADC_RESOLUTION + 7 downto 0) := (others => '0');  -- +7 pour 128 samples max
    signal sample_count : unsigned(6 downto 0) := (others => '0');  -- 0-127

    -- Valeurs min/max
    signal min_value : unsigned(ADC_RESOLUTION-1 downto 0) := (others => '1');
    signal max_value : unsigned(ADC_RESOLUTION-1 downto 0) := (others => '0');

    -- Conversion température
    function adc_to_temperature(adc_value : unsigned) return signed is
        -- Formule: T(°C) = (ADC - OFFSET) * SCALE
        constant ADC_OFFSET : unsigned := to_unsigned(32768, ADC_RESOLUTION);  -- ADC milieu
        constant TEMP_SCALE : real := 1000.0 / 65536.0;  -- Échelle °C
        variable temp_raw : signed(ADC_RESOLUTION downto 0);
    begin
        temp_raw := signed(resize(adc_value, ADC_RESOLUTION+1)) - signed(resize(ADC_OFFSET, ADC_RESOLUTION+1));
        return signed(temp_raw) * to_signed(integer(TEMP_SCALE * 2**8), 16);  -- *256 pour précision
    end function;

begin
    process(clk, reset)
        variable temp_calc : signed(15 downto 0);
    begin
        if reset = '1' then
            accumulator <= (others => '0');
            sample_count <= (others => '0');
            min_value <= (others => '1');
            max_value <= (others => '0');
            temp_valid <= '0';
        elsif rising_edge(clk) then
            if adc_valid = '1' then
                -- Accumulation
                accumulator <= accumulator + unsigned(adc_data);
                sample_count <= sample_count + 1;

                -- Min/Max
                if unsigned(adc_data) < min_value then
                    min_value <= unsigned(adc_data);
                end if;
                if unsigned(adc_data) > max_value then
                    max_value <= unsigned(adc_data);
                end if;

                -- Moyennage complet
                if sample_count = AVERAGE_SAMPLES - 1 then
                    -- Calcul moyenne
                    adc_mean <= std_logic_vector(accumulator(ADC_RESOLUTION+7 downto 8));  -- Division par 256

                    -- Conversion température
                    temp_calc := adc_to_temperature(unsigned(adc_mean));
                    temperature <= std_logic_vector(temp_calc);
                    temp_valid <= '1';

                    -- Reset accumulateur
                    accumulator <= (others => '0');
                    sample_count <= (others => '0');
                    min_value <= (others => '1');
                    max_value <= (others => '0');
                else
                    temp_valid <= '0';
                end if;
            end if;
        end if;
    end process;

    adc_min <= std_logic_vector(min_value);
    adc_max <= std_logic_vector(max_value);

end rtl;
```

#### Module filtrage numérique
```vhdl
-- temperature_filter.vhd
entity temperature_filter is
    port (
        clk : in std_logic;
        reset : in std_logic;
        temp_in : in std_logic_vector(15 downto 0);
        temp_valid_in : in std_logic;
        temp_out : out std_logic_vector(15 downto 0);
        temp_valid_out : out std_logic
    );
end entity;

architecture rtl of temperature_filter is
    -- Filtre IIR simple: y[n] = 0.9*y[n-1] + 0.1*x[n]
    signal prev_temp : signed(15 downto 0) := (others => '0');
    signal filtered_temp : signed(15 downto 0) := (others => '0');

begin
    process(clk, reset)
    begin
        if reset = '1' then
            prev_temp <= (others => '0');
            filtered_temp <= (others => '0');
            temp_valid_out <= '0';
        elsif rising_edge(clk) then
            if temp_valid_in = '1' then
                -- Filtrage IIR
                filtered_temp <= resize(prev_temp * 9 / 10, 16) +
                               resize(signed(temp_in) / 10, 16);
                prev_temp <= filtered_temp;

                temp_out <= std_logic_vector(filtered_temp);
                temp_valid_out <= '1';
            else
                temp_valid_out <= '0';
            end if;
        end if;
    end process;

end rtl;
```

#### Interface EPICS
```c
// epics_temp_monitor.c
#include <epicsStdio.h>
#include <epicsExport.h>
#include <iocsh.h>
#include <registryFunction.h>
#include <dbAccess.h>
#include <aiRecord.h>

// Variables globales
volatile double current_temperature = 0.0;
volatile double adc_raw = 0.0;
volatile double adc_min = 65535.0;
volatile double adc_max = 0.0;

// Fonction mise à jour température (appelée depuis FPGA)
void updateTemperature(double temp_celsius, unsigned int adc_value,
                      unsigned int adc_min_val, unsigned int adc_max_val) {
    current_temperature = temp_celsius;
    adc_raw = adc_value;
    adc_min = adc_min_val;
    adc_max = adc_max_val;

    // Mise à jour records EPICS
    dbPutField("TEMP:MONITOR", DBR_DOUBLE, &current_temperature);
    dbPutField("TEMP:ADC:RAW", DBR_DOUBLE, &adc_raw);
    dbPutField("TEMP:ADC:MIN", DBR_DOUBLE, &adc_min);
    dbPutField("TEMP:ADC:MAX", DBR_DOUBLE, &adc_max);
}

// Fonction alarme température
static void checkTemperatureAlarm(void) {
    if (current_temperature > 80.0) {
        // Alarme surchauffe
        dbPutField("TEMP:ALARM", DBR_INT, 1);
    } else if (current_temperature < -50.0) {
        // Alarme sous-température
        dbPutField("TEMP:ALARM", DBR_INT, 2);
    } else {
        // Normal
        dbPutField("TEMP:ALARM", DBR_INT, 0);
    }
}

// Timer périodique
static void temperatureMonitorTask(void) {
    while (1) {
        checkTemperatureAlarm();
        epicsThreadSleep(1.0);  // Vérification chaque seconde
    }
}

// Initialisation
static const iocshArg initArg0 = {"name", iocshArgString};
static const iocshFuncDef initFuncDef = {"tempMonitorInit", 1, &initArg0};

static void initFunc(const iocshArgBuf *args) {
    // Démarrage tâche monitoring
    epicsThreadCreate("tempMonitor", 50,
                     epicsThreadGetStackSize(epicsThreadStackMedium),
                     (EPICSTHREADFUNC)temperatureMonitorTask, NULL);
}
```

---

## 9.4 🎛️ Intégration EPICS IOC + PV

### 📝 Résumé section 9.4
Ce projet introduit l'intégration EPICS dans les systèmes embarqués. Il montre comment créer un IOC simple exposant des variables processus (PV) sur le réseau, permettant la supervision et le contrôle à distance via Channel Access.

**Points clés :**
- Création IOC avec variables processus EPICS
- Exposition données sur réseau Channel Access
- Interface EPICS depuis clients (caget/caget)
- Base pour systèmes supervision distribués

---

## 9.4 Intégration EPICS IOC + PV

### Projet 4: IOC contrôle aimant complet

#### Objectif
Créer un IOC EPICS complet pour le contrôle d'un aimant LHC, intégrant FPGA, puissance, et supervision.

#### Database EPICS (.db)
```epics
# magnet_control.db
record(ao, "MAG:PS:CURRENT") {
    field(DESC, "Magnet power supply current setpoint")
    field(DTYP, "FPGA Interface")
    field(OUT, "@fpga")
    field(EGU, "A")
    field(HOPR, "15000")
    field(LOPR, "-15000")
    field(PREC, "3")
    field(HHSV, "MAJOR")
    field(HSV, "MINOR")
    field(LSV, "MINOR")
    field(LLSV, "MAJOR")
}

record(ai, "MAG:PS:VOLTAGE") {
    field(DESC, "Power supply output voltage")
    field(DTYP, "FPGA Interface")
    field(INP, "@fpga")
    field(EGU, "V")
    field(HOPR, "1000")
    field(LOPR, "-1000")
    field(PREC, "2")
}

record(ai, "MAG:TEMPERATURE") {
    field(DESC, "Magnet coil temperature")
    field(DTYP, "FPGA Interface")
    field(INP, "@fpga")
    field(EGU, "Celsius")
    field(HOPR, "80")
    field(LOPR, "-196")
    field(PREC, "1")
    field(HHSV, "MAJOR")
    field(HSV, "MINOR")
}

record(calc, "MAG:STATUS") {
    field(DESC, "Magnet system status")
    field(INPA, "MAG:PS:CURRENT CP")
    field(INPB, "MAG:TEMPERATURE")
    field(CALC, "(A<15000&&A>-15000&&B<80&&B>-50)?1:0")
    field(EGU, "Status")
}

record(mbbi, "MAG:ALARM") {
    field(DESC, "Magnet alarm status")
    field(NOBT, "4")
    field(ZRVL, "0")
    field(ONVL, "1")
    field(TWVL, "2")
    field(THVL, "3")
    field(ZRST, "OK")
    field(ONST, "OVERCURRENT")
    field(TWST, "OVERTEMP")
    field(THST, "QUENCH")
    field(INP, "MAG:STATUS CP")
}

record(bo, "MAG:QUENCH") {
    field(DESC, "Quench detection")
    field(DTYP, "FPGA Interface")
    field(OUT, "@fpga")
    field(ZNAM, "NO")
    field(ONAM, "YES")
}

record(waveform, "MAG:WAVEFORM") {
    field(DESC, "Current waveform")
    field(DTYP, "FPGA Interface")
    field(INP, "@fpga")
    field(FTVL, "DOUBLE")
    field(NELM, "1000")
    field(EGU, "A")
}
```

#### Code device support
```c
// devMagnetFpga.c
#include <epicsStdio.h>
#include <devSup.h>
#include <aiRecord.h>
#include <aoRecord.h>
#include <waveformRecord.h>

// Structure device support
typedef struct {
    long number;
    DEVSUPFUN report;
    DEVSUPFUN init;
    DEVSUPFUN init_record;
    DEVSUPFUN get_ioint_info;
    DEVSUPFUN read_ai;
    DEVSUPFUN write_ao;
} devMagnetFpga;

// Fonctions device support
static long init_record_ai(aiRecord *prec) {
    // Initialisation record analog input
    return 0;
}

static long read_ai(aiRecord *prec) {
    // Lecture depuis FPGA
    switch (prec->inp.type) {
        case INST_IO:
            if (strcmp(prec->inp.value.instio.string, "VOLTAGE") == 0) {
                prec->val = fpga_read_voltage();
            } else if (strcmp(prec->inp.value.instio.string, "TEMPERATURE") == 0) {
                prec->val = fpga_read_temperature();
            }
            break;
    }
    prec->udf = FALSE;
    return 0;
}

static long write_ao(aoRecord *prec) {
    // Écriture vers FPGA
    if (strcmp(prec->out.value.instio.string, "CURRENT") == 0) {
        fpga_write_current_setpoint(prec->val);
    }
    prec->udf = FALSE;
    return 0;
}

// Table device support
devMagnetFpga devAiMagnetFpga = {
    6,
    NULL,
    NULL,
    init_record_ai,
    NULL,
    read_ai,
    NULL
};

devMagnetFpga devAoMagnetFpga = {
    6,
    NULL,
    NULL,
    NULL,
    NULL,
    write_ao,
    NULL
};

// Fonctions FPGA (interface matérielle)
double fpga_read_voltage(void) {
    // Lecture registre FPGA via PCIe/memory mapped
    return *(volatile double*)FPGA_VOLTAGE_ADDR;
}

double fpga_read_temperature(void) {
    return *(volatile double*)FPGA_TEMPERATURE_ADDR;
}

void fpga_write_current_setpoint(double current) {
    *(volatile double*)FPGA_CURRENT_SETPOINT_ADDR = current;
}
```

---

## 9.5 🖥️ Interface graphique de supervision QtEpics

### 📝 Résumé section 9.5
Ce projet développe une interface graphique complète pour la supervision temps réel des systèmes EPICS. Il utilise QtEpics pour créer des panneaux de contrôle ergonomiques permettant visualisation et contrôle des variables processus.

**Points clés :**
- Interface QtEpics temps réel
- Visualisation données EPICS (mètres, graphiques)
- Contrôles interactifs (boutons, sliders)
- Ergonomie opérateurs CERN

---

## 9.5 Interface graphique de supervision QtEpics

### Projet 5: Dashboard contrôle aimant

#### Objectif
Développer une interface graphique moderne pour la supervision et le contrôle des aimants LHC.

#### Application QtEpics
```cpp
// magnet_dashboard.h
#ifndef MAGNET_DASHBOARD_H
#define MAGNET_DASHBOARD_H

#include <QMainWindow>
#include <QTimer>
#include <QtEpics>
#include <QChart>
#include <QLineSeries>

QT_CHART_USE_NAMESPACE

class MagnetDashboard : public QMainWindow {
    Q_OBJECT

public:
    MagnetDashboard(QWidget *parent = nullptr);
    ~MagnetDashboard();

private slots:
    void updateDisplay();
    void onSetpointChanged(double value);
    void onEmergencyStop();

private:
    void setupUI();
    void setupEPICS();
    void updateChart();

    // PV EPICS
    QtEpics::PV *currentPV;
    QtEpics::PV *voltagePV;
    QtEpics::PV *temperaturePV;
    QtEpics::PV *statusPV;
    QtEpics::PV *alarmPV;

    // Interface
    QLabel *currentLabel;
    QLabel *voltageLabel;
    QLabel *temperatureLabel;
    QSlider *setpointSlider;
    QPushButton *emergencyButton;
    QChartView *chartView;

    // Données graphique
    QLineSeries *currentSeries;
    QLineSeries *voltageSeries;
    QVector<QPointF> currentData;
    QVector<QPointF> voltageData;

    QTimer *updateTimer;
};

#endif
```

#### Implémentation
```cpp
// magnet_dashboard.cpp
#include "magnet_dashboard.h"
#include <QVBoxLayout>
#include <QHBoxLayout>
#include <QGroupBox>
#include <QLabel>
#include <QSlider>
#include <QPushButton>
#include <QtCharts>

MagnetDashboard::MagnetDashboard(QWidget *parent)
    : QMainWindow(parent) {

    setupUI();
    setupEPICS();

    updateTimer = new QTimer(this);
    connect(updateTimer, &QTimer::timeout, this, &MagnetDashboard::updateDisplay);
    updateTimer->start(1000);  // Mise à jour 1Hz

    setWindowTitle("Aimant LHC - Dashboard de Contrôle");
    resize(1200, 800);
}

void MagnetDashboard::setupUI() {
    // Layout principal
    QWidget *centralWidget = new QWidget;
    setCentralWidget(centralWidget);

    QVBoxLayout *mainLayout = new QVBoxLayout(centralWidget);

    // Section valeurs actuelles
    QGroupBox *valuesGroup = new QGroupBox("Valeurs Actuelles");
    QHBoxLayout *valuesLayout = new QHBoxLayout(valuesGroup);

    currentLabel = new QLabel("Courant: -- A");
    voltageLabel = new QLabel("Tension: -- V");
    temperatureLabel = new QLabel("Température: -- °C");

    valuesLayout->addWidget(currentLabel);
    valuesLayout->addWidget(voltageLabel);
    valuesLayout->addWidget(temperatureLabel);

    mainLayout->addWidget(valuesGroup);

    // Section contrôle
    QGroupBox *controlGroup = new QGroupBox("Contrôle");
    QHBoxLayout *controlLayout = new QHBoxLayout(controlGroup);

    setpointSlider = new QSlider(Qt::Horizontal);
    setpointSlider->setRange(-15000, 15000);
    setpointSlider->setValue(0);

    QLabel *setpointLabel = new QLabel("Setpoint: 0 A");

    emergencyButton = new QPushButton("ARRÊT D'URGENCE");
    emergencyButton->setStyleSheet("QPushButton { background-color: red; color: white; "
                                  "font-weight: bold; padding: 10px; }");

    controlLayout->addWidget(setpointLabel);
    controlLayout->addWidget(setpointSlider);
    controlLayout->addWidget(emergencyButton);

    mainLayout->addWidget(controlGroup);

    // Graphique
    QGroupBox *chartGroup = new QGroupBox("Évolution Temporelle");
    QVBoxLayout *chartLayout = new QVBoxLayout(chartGroup);

    QChart *chart = new QChart();
    currentSeries = new QLineSeries();
    voltageSeries = new QLineSeries();

    currentSeries->setName("Courant (A)");
    voltageSeries->setName("Tension (V)");

    chart->addSeries(currentSeries);
    chart->addSeries(voltageSeries);

    QValueAxis *axisX = new QValueAxis();
    axisX->setRange(0, 60);  // 60 secondes
    axisX->setTitleText("Temps (s)");

    QValueAxis *axisY = new QValueAxis();
    axisY->setRange(-16000, 16000);
    axisY->setTitleText("Valeur");

    chart->setAxisX(axisX, currentSeries);
    chart->setAxisY(axisY, currentSeries);
    chart->setAxisX(axisX, voltageSeries);
    chart->setAxisY(axisY, voltageSeries);

    chartView = new QChartView(chart);
    chartLayout->addWidget(chartView);

    mainLayout->addWidget(chartGroup);

    // Connexions signaux
    connect(setpointSlider, &QSlider::valueChanged, this, &MagnetDashboard::onSetpointChanged);
    connect(emergencyButton, &QPushButton::clicked, this, &MagnetDashboard::onEmergencyStop);
}

void MagnetDashboard::setupEPICS() {
    // Connexion PV
    currentPV = new QtEpics::PV("MAG:PS:CURRENT");
    voltagePV = new QtEpics::PV("MAG:PS:VOLTAGE");
    temperaturePV = new QtEpics::PV("MAG:TEMPERATURE");
    statusPV = new QtEpics::PV("MAG:STATUS");
    alarmPV = new QtEpics::PV("MAG:ALARM");

    // Callbacks pour mises à jour automatiques
    connect(currentPV, SIGNAL(valueChanged(double)), this, SLOT(updateDisplay()));
    connect(voltagePV, SIGNAL(valueChanged(double)), this, SLOT(updateDisplay()));
    connect(temperaturePV, SIGNAL(valueChanged(double)), this, SLOT(updateDisplay()));
}

void MagnetDashboard::updateDisplay() {
    // Mise à jour labels
    double current = currentPV->get();
    double voltage = voltagePV->get();
    double temperature = temperaturePV->get();

    currentLabel->setText(QString("Courant: %1 A").arg(current, 0, 'f', 2));
    voltageLabel->setText(QString("Tension: %1 V").arg(voltage, 0, 'f', 2));
    temperatureLabel->setText(QString("Température: %1 °C").arg(temperature, 0, 'f', 1));

    // Mise à jour graphique
    static double time = 0;
    time += 1.0;

    currentData.append(QPointF(time, current));
    voltageData.append(QPointF(time, voltage));

    // Limitation historique (5 minutes)
    if (currentData.size() > 300) {
        currentData.remove(0, currentData.size() - 300);
        voltageData.remove(0, voltageData.size() - 300);
    }

    currentSeries->replace(currentData);
    voltageSeries->replace(voltageData);
}

void MagnetDashboard::onSetpointChanged(double value) {
    // Application setpoint
    currentPV->put(value);
}

void MagnetDashboard::onEmergencyStop() {
    // Arrêt d'urgence
    currentPV->put(0.0);

    // Signal alarme
    QMessageBox::critical(this, "Arrêt d'urgence",
                         "Arrêt d'urgence activé ! Courant ramené à zéro.");
}
```

---

## 9.6 🚀 Projet complet type CERN : acquisition + filtrage + supervision

### 📝 Résumé section 9.6
Ce projet final synthétise tous les concepts appris en créant un système complet d'acquisition, traitement et supervision inspiré des expériences CERN. Il intègre FPGA, EPICS, traitement signal et interfaces utilisateur dans un système cohérent.

**Points clés :**
- Intégration complète FPGA + EPICS + interfaces
- Chaîne traitement signal temps réel
- Supervision distribuée EPICS
- Validation système complet fonctionnel

---

## 9.6 Projet complet type CERN : acquisition + filtrage + supervision

### Projet 6: Système complet contrôle cavité RF

#### Architecture système
```
Cavité RF → Capteurs → ADC → FPGA → Traitement → EPICS → Interface
     ▲          ▲       ▲      ▲         ▲        ▲        ▲
     └─ Champ    └─ Phase └─ FMC └─ Filtrage   └─ IOC    └─ CSS
        Électrique Phase  ADC   FIR/PLL   SoftIOC   QtEpics
```

#### Modules FPGA spécialisés
- **PLL numérique** pour synchronisation phase
- **Filtre adaptatif** pour suppression bruit
- **FFT temps réel** pour analyse spectre
- **Interface FMC** pour cartes acquisition

#### Interface EPICS avancée
- **Autosave** pour restauration configuration
- **Alarm system** intégré
- **Archive** pour tendances longues
- **Access security** par utilisateur

#### Interface opérateur
- **Panneaux synoptiques** état système
- **Graphiques temps réel** paramètres RF
- **Contrôles manuels** avec interlocks
- **Logging complet** opérations

Ce projet démontre l'intégration complète des technologies présentées dans ce cours, depuis l'acquisition matérielle jusqu'à l'interface opérateur, en passant par le traitement temps réel et la supervision distribuée.

---

## Exercices supplémentaires

1. **Extension LED** : Ajouter contrôle PWM pour intensité variable
2. **SPI avancé** : Implémenter mode daisy-chain pour multiples esclaves
3. **ADC multi-canaux** : Système acquisition 8 capteurs température
4. **EPICS complexe** : Ajouter contrôle PID dans IOC
5. **QtEpics étendu** : Interface multi-panneaux avec navigation

Ces projets progressifs permettent d'acquérir les compétences nécessaires pour développer des systèmes de contrôle scientifique modernes, similaires à ceux utilisés au CERN. Chaque projet peut être adapté selon les ressources disponibles et les intérêts spécifiques.

---

## 📋 Synthèse et évaluation du chapitre 9

### 🎯 Points clés à maîtriser

#### 1. **Workflow FPGA complet**
- **Simulation HDL** : ModelSim/QuestaSim pour vérification fonctionnelle/timing
- **Synthèse et implementation** : Vivado/Quartus pour placement/routing
- **Programmation matérielle** : Bitstream et configuration FPGA
- **Débogage intégré** : Analyseurs logiques et signaux temps réel

#### 2. **Communication et interfaces**
- **Protocoles série** : SPI maître-esclave, I²C bus partagé
- **Interfaces ADC/DAC** : Chaînes acquisition complètes haute résolution
- **Ethernet temps réel** : Communication déterministe faible latence
- **Synchronisation** : White Rabbit et PTP pour timing précis

#### 3. **Systèmes EPICS intégrés**
- **IOC embarqués** : Variables processus et Channel Access
- **Interfaces graphiques** : QtEpics pour supervision temps réel
- **Archivage données** : Appliance pour tendances historiques
- **Gestion alarmes** : Systèmes notification et procédures

#### 4. **Projets système complets**
- **Contrôleurs PID FPGA** : Régulation numérique temps réel
- **Systèmes DAQ multi-canaux** : Acquisition distribuée haute vitesse
- **Supervision intégrée** : Interfaces opérateurs complètes
- **Validation système** : Tests intégration et performance

### 🧠 Compétences développées

Après ce chapitre, vous serez capable de :

#### ✅ **Connaissances théoriques**
- Comprendre workflow complet développement systèmes embarqués CERN
- Maîtriser intégration matérielle/logicielle FPGA + EPICS
- Analyser exigences systèmes temps réel haute fiabilité
- Évaluer architectures selon contraintes applicatives

#### ✅ **Compétences analytiques**
- Diagnostiquer problèmes complexes multi-composants
- Optimiser performances selon métriques CERN (latence, débit)
- Prévoir évolution systèmes déployés
- Évaluer risques et plans contingence

#### ✅ **Vision applicative**
- Développer systèmes complets de simulation à déploiement
- Intégrer technologies hétérogènes (FPGA + μC + EPICS)
- Créer interfaces utilisateurs professionnelles
- Maintenir systèmes critiques en opération

### 📊 Évaluation par niveaux de compétence

#### 🟢 **Niveau débutant** (Projets de base)
- Réussissez-vous projet clignotement LED complet ?
- Comprenez-vous workflow simulation → synthèse → programmation ?
- Savez-vous déboguer design FPGA simple ?

#### 🟡 **Niveau intermédiaire** (Intégration)
- Implémentez-vous communications SPI/I²C fonctionnelles ?
- Créez-vous chaînes acquisition ADC complètes ?
- Développez-vous IOC EPICS basiques ?

#### 🟠 **Niveau avancé** (Systèmes complexes)
- Concevez-vous architectures DAQ multi-canaux ?
- Implémentez-vous contrôleurs PID temps réel FPGA ?
- Créez-vous interfaces supervision professionnelles ?

#### 🟣 **Niveau expert** (Innovation système)
- Architectez-vous systèmes LHC-like complets ?
- Innovez-vous avec intégrations technologiques avancées ?
- Menez-vous projets développement complexe CERN ?

### 🔗 Références croisées enrichies

#### **Vers les annexes spécialisées**
- **Annexe Bonnes Pratiques** : Standards développement projets CERN
- **Annexe Ressources Pédagogiques** : Kits développement recommandés
- **Annexe Table Compatibilité** : Choix plateformes selon projets

---

## 🚀 Exercices supplémentaires enrichis

#### **Projets avancés FPGA**
- **PWM avancé** : Contrôleur PWM 16 canaux avec DMA FPGA
- **FFT temps réel** : Spectre-analyser audio temps réel 44kHz
- **Machine états complexe** : Automate LHC-like avec 50+ états

#### **Projets communication**
- **Ethernet 10Gb** : Interface UDP haute vitesse avec FEC
- **CAN bus** : Réseau véhicules industriels simulé
- **Modbus TCP** : Protocole industriel sur Ethernet

#### **Projets EPICS avancés**
- **StreamDevice complexe** : Interface instruments série protocolaire
- **Archiver personnalisé** : Système archivage optimisé domaine
- **Alarm system distribué** : Gestion alarmes multi-IOC

#### **Projets système intégrés**
- **DAQ portable** : Système acquisition autonome batterie
- **Contrôle moteur** : Servo-moteur avec encodeur et régulation PID
- **Monitoring environnement** : Capteurs température/humidité réseau

---

## 📚 Références organisées du chapitre 9

### 🎛️ Plates-formes de Développement FPGA

#### **Xilinx Development Boards**
- [ZedBoard](https://www.xilinx.com/products/boards-and-kits/zedboard.html) - Zynq-7000 SoC
- [ZCU102](https://www.xilinx.com/products/boards-and-kits/zcu102.html) - Zynq UltraScale+
- [KCU116](https://www.xilinx.com/products/boards-and-kits/kcu116.html) - Kintex UltraScale+

#### **Intel Development Boards**
- [DE10-Nano](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=167&No=1046) - Cyclone V SoC
- [DE1-SoC](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=167&No=836) - Cyclone V
- [Arria 10 SoC Dev Kit](https://www.intel.com/content/www/us/en/programmable/products/boards_and_kits/dev-kits/altera/kit-a10-soC-dev.html)

### 🔌 Interfaces et Communication

#### **ADC/DAC High-Speed**
- [Analog Devices AD9648](https://www.analog.com/en/products/ad9648.html) - 14-bit 125MSPS ADC
- [Texas Instruments ADS54J60](https://www.ti.com/product/ADS54J60) - 16-bit 1GSPS ADC
- [Analog Devices AD9144](https://www.analog.com/en/products/ad9144.html) - 16-bit 2.8GSPS DAC

#### **Communication Modules**
- [WIZnet W5500](https://www.wiznet.io/product-item/w5500/) - Ethernet Controller SPI
- [FTDI USB-UART](https://www.ftdichip.com/Products/ICs/FT232R.htm) - USB to Serial Bridge
- [Microchip ENC28J60](https://www.microchip.com/wwwproducts/en/ENC28J60) - Ethernet Controller

### 📊 Capteurs et Actionneurs

#### **Capteurs Industriels**
- [PT100 Temperature Sensors](https://www.omega.com/en-us/temperature-measurement/temperature-sensors/pt100-sensors/p/PT100) - Platinum RTD
- [Honeywell Pressure Sensors](https://sps.honeywell.com/us/en/products/sensors) - Industrial Pressure
- [Beckhoff Encoders](https://www.beckhoff.com/english.asp?embedded_pc/embedded_pcs.htm) - Rotary Encoders

#### **Actionneurs et Alimentations**
- [TDK Lambda Power Supplies](https://www.us.tdk-lambda.com/hp/products/genesis-series.htm) - Laboratory Power
- [Faulhaber Motors](https://www.faulhaber.com/en/) - Precision DC Motors
- [Piezosystem Jena Actuators](https://www.piezosystem.com/) - Nanopositioning

### 🎛️ EPICS Development Tools

#### **EPICS Base et Modules**
- [EPICS Base Documentation](https://epics-controls.org/software/core/epics-base/) - Official Guide
- [EPICS Modules Repository](https://github.com/epics-modules) - Community Modules
- [StreamDevice Manual](https://epics-labs.org/software/streamdevice/doc/) - Device Communication

#### **QtEpics et Interfaces**
- [QtEpics Homepage](https://epics-controls.org/software/qt/) - Qt Framework for EPICS
- [caQtDM Manual](http://epics.web.psi.ch/software/caqtdm/manuals/) - Qt Display Manager
- [CSS Documentation](https://css.desy.de/content/index.php?option=com_content&view=article&id=95&Itemid=97) - Control System Studio

### 🔬 Ressources Pédagogiques

#### **Kits de Développement**
- [Digilent FPGA Boards](https://digilent.com/) - Educational FPGA Platforms
- [Terasic DE-Series](https://www.terasic.com.tw/cgi-bin/page/category.pl?CatId=53) - Intel FPGA Boards
- [Xilinx University Program](https://www.xilinx.com/support/university.html) - Academic Resources

#### **Logiciels et Simulateurs**
- [ModelSim PE Student Edition](https://www.mentor.com/products/fv/modelsim/) - HDL Simulator
- [Vivado WebPACK](https://www.xilinx.com/products/design-tools/vivado/vivado-webpack.html) - Free FPGA Tools
- [Quartus Prime Lite](https://www.intel.com/content/www/us/en/software/programmable/quartus-prime/download.html) - Intel FPGA Tools

#### **Cours et Tutoriels**
- [FPGA Prototyping with VHDL](https://www.youtube.com/playlist?list=PL4cOcVjNFrJ8t0s3Yz1Xy2f6c8zP5Z5) - YouTube Course
- [EPICS Application Development](https://epics-controls.org/resources/online-tutorials/) - EPICS Tutorials
- [Real-Time Embedded Systems](https://www.coursera.org/learn/real-time-embedded-systems) - Coursera

### 🔬 Recherche et Avancées

#### **Publications Académiques**
- [IEEE Transactions on Nuclear Science](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=23)
- [Journal of Instrumentation](https://www.iop.org/journal/JINST)
- [Nuclear Instruments and Methods A](https://www.sciencedirect.com/journal/nuclear-instruments-and-methods-in-physics-research-section-a-accelerators-spectrometers-detectors-and-associated-equipment)

#### **Conférences**
- [ICALEPCS](https://icalepcs.org/) - Accelerator Controls Conference
- [RT](https://2023.rt-forum.org/) - Real-Time Conference
- [FPL](https://fpl2023.org/) - Field Programmable Logic

### 🌐 Communautés et Forums

#### **FPGA Development**
- [FPGA Subreddit](https://www.reddit.com/r/FPGA/)
- [Xilinx Forums](https://support.xilinx.com/s/)
- [Intel FPGA Community](https://community.intel.com/t5/FPGA/bd-p/fpga)

#### **EPICS Community**
- [EPICS Tech-Talk](https://epics-controls.org/tech-talk/) - Technical Forum
- [EPICS Mailing Lists](https://epics-controls.org/resources/mailing-lists/) - Discussion Lists
- [EPICS Collaboration](https://epics-controls.org/collaboration/) - Working Groups

#### **CERN Resources**
- [CERN EDMS](https://edms.cern.ch/) - Engineering Documents
- [CERN Indico Training](https://indico.cern.ch/category/54/) - Training Sessions
- [GitLab CERN](https://gitlab.cern.ch/) - Project Repositories

---

## 📋 Glossaire des termes projets pratiques

### Termes Clés Chapitre 9
- **Bitstream** : Fichier configuration FPGA après synthèse
- **Channel Access** : Protocole réseau EPICS pour variables processus
- **Daisy-chain** : Configuration série périphériques SPI
- **EPICS IOC** : Input/Output Controller exposant variables réseau
- **Firmware** : Logiciel embarqué dans FPGA/microcontrôleur
- **GPIO** : General Purpose Input/Output, pins configurables
- **HDL** : Hardware Description Language (VHDL/Verilog)
- **Interrupt Service Routine (ISR)** : Gestionnaire interruption temps réel
- **JTAG** : Interface débogage programmation FPGA
- **Process Variable (PV)** : Variable exposée EPICS sur réseau
- **PWM** : Pulse Width Modulation, contrôle puissance moyenne
- **RTOS** : Real-Time Operating System pour déterminisme
- **SPI** : Serial Peripheral Interface, bus série synchrone
- **Testbench** : Code simulation vérifiant design HDL
- **Timing Closure** : Respect contraintes temporelles synthèse
- **Waveform** : Représentation graphique signaux temporels

### Concepts Avancés
- **Clock Domain Crossing** : Synchronisation entre horloges différentes
- **Metastability** : État instable signaux asynchrones
- **Pipeline Stall** : Arrêt traitement pipeline (hazards)
- **Resource Sharing** : Partage ressources FPGA pour optimisation
- **State Machine** : Automate états pour contrôle séquentiel
- **Timing Constraints** : Spécifications temporisation synthèse
- **Vendor Primitives** : Composants spécifiques constructeur FPGA
- **Wishbone Bus** : Bus ouvert IP cores open-source

---

## 🔍 Index des sujets couverts

### Par Technologie
- **FPGA** : Workflow complet, synthèse, simulation, programmation
- **Microcontrôleurs** : Communication SPI/I²C, intégration systèmes
- **ADC/DAC** : Chaînes acquisition, calibration, traitement signal
- **EPICS** : IOC, PV, Channel Access, interfaces graphiques
- **Qt/C++** : Interfaces utilisateurs, traitement données

### Par Niveau Complexité
- **Débutant** : Clignotement LED, workflow FPGA basique
- **Intermédiaire** : Communication SPI, acquisition ADC simple
- **Avancé** : IOC EPICS complet, interfaces graphiques Qt
- **Expert** : Systèmes DAQ multi-canaux, contrôleurs PID complexes

### Par Domaine Application
- **Acquisition données** : Capteurs, ADC, traitement temps réel
- **Contrôle automatique** : Régulation PID, asservissements
- **Supervision** : Interfaces opérateurs, alarmes, archivage
- **Communication** : Protocoles série, Ethernet temps réel
- **Intégration système** : Architecture complète LHC-like

### Par Compétence Développée
- **Conception matérielle** : FPGA, circuits, optimisation ressources
- **Programmation embarquée** : C/C++, temps réel, drivers
- **Développement logiciel** : Python, Qt, EPICS, bases données
- **Systèmes intégrés** : Architecture, interfaces, validation
- **Méthodologie projet** : Spécifications, tests, documentation

---

## 🎯 Checklist de validation chapitre 9

### Connaissances Acquises
- [ ] Workflow FPGA complet : simulation → synthèse → programmation
- [ ] Protocoles communication : SPI, I²C, Ethernet temps réel
- [ ] Chaînes acquisition : capteurs → ADC → traitement FPGA
- [ ] Architecture EPICS : IOC, PV, Channel Access, clients
- [ ] Interfaces graphiques : QtEpics, CSS, caQtDM
- [ ] Contrôleurs temps réel : PID numérique, régulation FPGA

### Compétences Pratiques
- [ ] Implémenter designs FPGA fonctionnels déployés matériel
- [ ] Développer communications bidirectionnelles fiables
- [ ] Créer chaînes acquisition complètes calibrées
- [ ] Configurer IOC EPICS avec variables processus réseau
- [ ] Construire interfaces supervision temps réel ergonomiques
- [ ] Intégrer systèmes multi-composants opérationnels

### Applications CERN
- [ ] Reproduire workflow développement systèmes LHC
- [ ] Implémenter communications haute fiabilité accélérateurs
- [ ] Développer supervision temps réel expériences physique
- [ ] Créer interfaces opérateurs professionnelles
- [ ] Valider systèmes selon standards CERN (fiabilité, sécurité)
- [ ] Préparer déploiement production environnements critiques

---

**✅ Synthèse chapitre 9 :** Ces projets pratiques constituent le laboratoire où théorie devient réalité. En appliquant tous les concepts des chapitres précédents, vous maîtrisez l'art de transformer des spécifications en systèmes opérationnels fiables, reproduisant l'excellence technique du CERN dans vos propres développements.
