# Bonnes pratiques et sécurité en électronique scientifique

## Sécurité Électrique

### Prévention Risques Électriques

#### Classes de Tension
- **Extra Basse Tension (EBT)** : < 50V AC / 120V DC - Sécurité relative
- **Basse Tension (BT)** : 50-1000V AC / 120-1500V DC - Risques sérieux
- **Haute Tension (HT)** : >1000V - Risques mortels

#### Mesures Préventives
- **Double isolation** : Transformateurs avec séparation galvanique
- **Disjoncteurs différentiels** : Détection courants fuite <30mA
- **Étiquetage clair** : Tension, courant, dangers spécifiques
- **Arrêt d'urgence** : Boutons accessibles, coupure générale

### Équipements de Protection

#### Protection Personnel
- **Gants isolants** : Classe appropriée tension
- **Chaussures diélectriques** : Résistance >10^6 Ω
- **Vêtements** : Manches longues, pas bijoux conducteurs
- **Lunettes** : Protection yeux contre arcs électriques

#### Outils et Équipement
- **Multimètres** : CAT III minimum pour BT
- **Pinces ampèremétriques** : Capteurs Hall sans contact
- **Outils isolés** : Manches VDE, lames rondes
- **Postes travail** : ESD (décharges électrostatiques)

## Sécurité Informatique

### Développement Sécurisé

#### Gestion Code Source
```bash
# Utiliser Git avec signatures
git config --global user.signingkey YOUR_KEY_ID
git config --global commit.gpgsign true

# Branches protection
# Protéger main/master contre push direct
# Require reviews pour merge
```

#### Authentification
- **SSH keys** : Pas de mots de passe
- **2FA** : Authentification double facteur
- **Gestion mots de passe** : KeepassXC, Bitwarden
- **VPN** : Accès réseaux sécurisés

### Sécurité Réseau EPICS

#### Configuration Firewall
```bash
# Exemple iptables pour EPICS
iptables -A INPUT -p tcp --dport 5064:5065 -s 192.168.1.0/24 -j ACCEPT
iptables -A INPUT -p tcp --dport 5064:5065 -j DROP

# Port 5064: Channel Access
# Port 5065: Gateway (si utilisé)
```

#### Séparation Réseaux
- **Réseau contrôle** : Systèmes SCADA/EPICS
- **Réseau office** : Bureautique normale
- **Air gap** : Isolation complète systèmes critiques
- **VLANs** : Séparation logique sous-réseaux

## Conception FPGA Sécurisée

### Bonnes Pratiques HDL

#### Coding Standards
```vhdl
-- Exemple style VHDL propre
entity my_module is
    generic (
        DATA_WIDTH : integer := 16;
        CLK_FREQ   : integer := 100000000
    );
    port (
        clk     : in  std_logic;
        reset_n : in  std_logic;  -- Reset actif bas
        data_in : in  std_logic_vector(DATA_WIDTH-1 downto 0);
        data_out: out std_logic_vector(DATA_WIDTH-1 downto 0);
        valid   : out std_logic
    );
end entity my_module;

architecture rtl of my_module is
    -- Constantes en majuscules
    constant PIPELINE_DEPTH : integer := 3;

    -- Signaux avec suffixes descriptifs
    signal data_reg    : std_logic_vector(DATA_WIDTH-1 downto 0);
    signal valid_reg   : std_logic;
    signal counter_int : unsigned(7 downto 0);

begin
    -- Process avec nom descriptif
    data_processing : process(clk, reset_n)
    begin
        if reset_n = '0' then
            data_reg  <= (others => '0');
            valid_reg <= '0';
        elsif rising_edge(clk) then
            -- Logique principale
            data_reg  <= data_in;
            valid_reg <= '1';
        end if;
    end process data_processing;

    data_out <= data_reg;
    valid    <= valid_reg;

end architecture rtl;
```

#### Évitement Pièges Courants
- **Latchs involontaires** : Couvrir tous les cas if/case
- **Métastabilité** : Synchroniseurs double-flop
- **Timing violations** : Marges conservatrices
- **Reset asynchrone** : Synchronisation reset

### Gestion Ressources

#### Optimisation Consommation
```vhdl
-- Attributs optimisation Vivado
attribute power_opt : string;
attribute power_opt of my_module : entity is "yes";

-- Utilisation BRAM efficace
attribute ram_style : string;
attribute ram_style of my_fifo : signal is "block";

-- Désactivation ressources inutiles
attribute dont_touch : string;
attribute dont_touch of debug_signal : signal is "true";
```

#### Analyse Consommation
- **Power analysis Vivado** : Estimation pré-implementation
- **Mesures réelles** : Ampèremètre sur alimentation
- **Optimisation** : Clock gating, power domains
- **Budget thermique** : Dissipation maximale acceptable

## Fiabilité Systèmes

### Redondance et Haute Disponibilité

#### Architectures Redondantes
- **Hot standby** : Système secondaire prêt
- **Load sharing** : Répartition charge entre unités
- **Failover automatique** : Basculement transparent
- **Graceful degradation** : Fonctionnement dégradé

#### Exemple Redondance EPICS
```python
class RedundantPV:
    def __init__(self, pv_name, backup_pv_name):
        self.primary = epics.PV(pv_name)
        self.backup = epics.PV(backup_pv_name)
        self.use_backup = False

    def get(self):
        try:
            if not self.use_backup:
                return self.primary.get(timeout=1.0)
            else:
                return self.backup.get(timeout=1.0)
        except:
            # Basculement automatique
            self.use_backup = not self.use_backup
            return self.get()

    def put(self, value):
        # Écriture sur les deux si possible
        try:
            self.primary.put(value, timeout=0.5)
        except:
            pass

        try:
            self.backup.put(value, timeout=0.5)
        except:
            pass
```

### Gestion Erreurs

#### Stratégies Robustesse
- **Timeouts** : Délais maximums opérations
- **Retry logic** : Tentatives automatiques échec
- **Circuit breakers** : Arrêt temporaire après erreurs répétées
- **Logging** : Traçabilité complète événements

#### Monitoring Santé Système
```c
// Fonction surveillance santé IOC
static void healthCheck(void) {
    static int error_count = 0;

    // Test connectivité base de données
    if (dbIsConnected() == 0) {
        error_count++;
        if (error_count > 5) {
            // Alarme système
            errlogPrintf("CRITICAL: Database disconnected\n");
            // Action corrective possible
        }
    } else {
        error_count = 0;
    }

    // Test utilisation CPU/mémoire
    if (getCpuUsage() > 90.0) {
        errlogPrintf("WARNING: High CPU usage\n");
    }

    // Vérification périodique toutes les 30 secondes
}
```

## Environnements Contraints

### Conditions Extrêmes

#### Rayonnement (CERN/ESA)
- **TID (Total Ionizing Dose)** : Effets cumulés
- **SEE (Single Event Effects)** : Perturbations instantanées
- **Composants qualifiés** : QML, ESCC, CERN qualified

#### Température
- **Étendu industriel** : -40°C à +85°C
- **Automotive** : -40°C à +125°C
- **Military** : -55°C à +125°C

#### Vibrations/Chocs
- **Standards** : MIL-STD-810, IEC 60068
- **Fixations mécaniques** : Vis anti-vibrations
- **Amortisseurs** : Supports élastiques

### Certification et Qualification

#### Standards Applicables
- **IEC 61513** : Commande et instrumentation centrales nucléaires
- **IEC 61511** : Systèmes instrumentés de sécurité
- **DO-254** : Matériel avionique
- **ISO 26262** : Sécurité automobile

#### Processus Qualification
1. **Analyse risques** : HAZOP, FMEA
2. **Tests environnementaux** : Température, vibrations, EMI
3. **Tests fonctionnels** : Couverture 100% code
4. **Documentation** : Traçabilité exigences

## Développement Collaboratif

### Gestion Configuration
```bash
# Structure dépôt propre
project/
├── src/           # Code source
├── test/          # Tests
├── docs/          # Documentation
├── scripts/       # Outils build
├── fpga/          # Projets FPGA
└── epics/         # Configuration EPICS
```

### Intégration Continue
```yaml
# Exemple GitLab CI pour projet FPGA
stages:
  - build
  - test
  - deploy

build_fpga:
  stage: build
  script:
    - source /opt/Xilinx/Vivado/2023.1/settings64.sh
    - vivado -mode batch -source build.tcl
  artifacts:
    paths:
      - fpga/output/*.bit
    expire_in: 1 week

test_epics:
  stage: test
  script:
    - make -C epics/ioc
    - ./epics/ioc/bin/linux-x86_64/myApp st.cmd &
    - sleep 5
    - python test/test_ioc.py

deploy_production:
  stage: deploy
  script:
    - scp fpga/output/top.bit prod-server:/opt/firmware/
    - ssh prod-server "reboot"  # Mise à jour firmware
  only:
    - main
```

### Revue Code
- **Pull requests** : Revue obligatoire
- **Checklists** : Points contrôle systématiques
- **Tests automatisés** : CI/CD obligatoire
- **Documentation** : Mise à jour automatique

## Maintenance et Évolution

### Gestion Versions
- **Semantic versioning** : MAJOR.MINOR.PATCH
- **Release notes** : Changements détaillés
- **Backward compatibility** : Évolution sans rupture
- **Deprecation warnings** : Migration progressive

### Support Long Terme
- ** LTS versions** : Support étendu 5-10 ans
- **Security updates** : Correctifs sécurité prioritaires
- **Migration guides** : Aide évolution
- **Community support** : Forums, mailing lists

### Audit et Conformité
- **Code reviews** : Régulières et systématiques
- **Security audits** : Annuels externes
- **Compliance checks** : Automatisés CI/CD
- **Documentation audits** : Mise à jour régulière

## Formation et Conscience Sécurité

### Programmes Formation
- **Sécurité électrique** : Formation annuelle obligatoire
- **ESD awareness** : Sensibilisation décharges électrostatiques
- **Emergency procedures** : Exercices évacuation
- **Chemical safety** : Gestion substances dangereuses

### Culture Sécurité
- **Reporting incidents** : Sans peur représailles
- **Lessons learned** : Retours d'expérience
- **Safety committees** : Comités sécurité locaux
- **Continuous improvement** : Amélioration constante processus

---

## Checklist Sécurité Projet

### Avant Développement
- [ ] Analyse risques préliminaire
- [ ] Définition exigences sécurité
- [ ] Choix composants qualifiés
- [ ] Architecture redondance définie

### Pendant Développement
- [ ] Code reviews sécurité
- [ ] Tests unitaires couverture 100%
- [ ] Analyse statique code
- [ ] Tests intégration continue

### Tests et Validation
- [ ] Tests environnementaux (température, vibrations)
- [ ] Tests EMI/EMC
- [ ] Tests fonctionnels charge
- [ ] Tests sécurité (fail-safe)

### Production et Maintenance
- [ ] Procédures installation sécurisées
- [ ] Monitoring santé système
- [ ] Mises à jour sécurité régulières
- [ ] Formation utilisateurs

### Urgence
- [ ] Procédures arrêt d'urgence
- [ ] Contacts secours 24/7
- [ ] Kits premiers secours
- [ ] Plans évacuation à jour
