# Glossaire

## A

**ADC (Analog-to-Digital Converter)** : Convertisseur analogique-numérique. Transforme un signal analogique continu en valeur numérique discrète.

**ASIC (Application-Specific Integrated Circuit)** : Circuit intégré spécifique à une application. Contrairement au FPGA, il est optimisé pour une fonction précise et ne peut être reconfiguré.

**Archiver Appliance** : Système de stockage historique des données EPICS. Permet la conservation et la consultation des tendances temporelles.

## B

**Bitstream** : Fichier binaire généré par les outils de synthèse FPGA. Contient la configuration complète du circuit programmable.

**Block RAM (BRAM)** : Mémoire intégrée dans les FPGA Xilinx. Utilisée pour stocker des données temporaires ou des tables de lookup.

**Bus** : Système de communication partagé entre plusieurs composants électroniques. Exemples : SPI, I²C, CAN, PCIe.

## C

**Channel Access** : Protocole de communication client-serveur d'EPICS. Permet l'accès aux Process Variables sur le réseau.

**CPLD (Complex Programmable Logic Device)** : Dispositif logique programmable complexe. Similaire au FPGA mais avec moins de ressources et non-volatile.

**CSS (Control System Studio)** : Suite d'outils pour développer des interfaces opérateur EPICS. Inclut éditeur graphique et runtime.

## D

**DAQ (Data Acquisition)** : Acquisition de données. Système pour collecter, numériser et traiter des signaux physiques.

**DSP (Digital Signal Processing)** : Traitement du signal numérique. Inclut les opérations mathématiques sur les signaux échantillonnés.

**DTMF (Direct Memory Access)** : Accès direct à la mémoire. Permet le transfert de données sans intervention du processeur.

## E

**EPICS (Experimental Physics and Industrial Control System)** : Framework open-source pour systèmes de contrôle scientifique distribués.

**Ethernet** : Protocole de réseau local. Utilisé pour les communications haute vitesse dans les systèmes de contrôle.

## F

**FELIX (Front-End LInk eXchange)** : Système d'interface pour HL-LHC. Connecte les détecteurs front-end aux fermes de traitement.

**FMC (FPGA Mezzanine Card)** : Standard de carte d'extension pour FPGA. Définit les connecteurs et signaux électriques.

**FPGA (Field Programmable Gate Array)** : Matrice de portes logiques programmables. Permet l'implémentation de circuits numériques complexes.

**FIR (Finite Impulse Response)** : Filtre à réponse impulsionnelle finie. Filtre numérique avec réponse finie au temps.

## G

**GBT (Gigabit Transceiver)** : Transceiver haute vitesse développé au CERN. Utilisé pour la transmission de données à 4.8 Gb/s.

**Git** : Système de contrôle de version distribué. Essentiel pour le développement collaboratif de logiciels.

## H

**HDL (Hardware Description Language)** : Langage de description matérielle. VHDL et Verilog sont les principaux HDL.

**HL-LHC (High Luminosity LHC)** : Version améliorée du LHC avec luminosité 10 fois supérieure.

**HLS (High-Level Synthesis)** : Synthèse de haut niveau. Génération automatique de HDL à partir de code C/C++.

## I

**IIR (Infinite Impulse Response)** : Filtre à réponse impulsionnelle infinie. Filtre récursif avec réponse persistante.

**IOC (Input/Output Controller)** : Contrôleur d'entrée-sortie dans EPICS. Processus qui gère l'accès au matériel.

**IP Core** : Bloc fonctionnel réutilisable pour FPGA. Peut être soft (HDL) ou hard (circuit spécialisé).

## L

**Latency** : Latence. Délai entre l'entrée et la sortie d'un système. Critique dans les applications temps réel.

**LUT (Look-Up Table)** : Table de correspondance. Élément fondamental des FPGA, implémente des fonctions logiques.

**LVDS (Low Voltage Differential Signaling)** : Signalisation différentielle basse tension. Utilisée pour transmissions haute vitesse.

## M

**MEDM (Motif Editor and Display Manager)** : Ancien outil d'interface EPICS basé sur Motif. Remplacé progressivement par CSS.

**MIMO (Multiple Input Multiple Output)** : Système avec multiples entrées et sorties. Commun en traitement du signal.

## O

**OHWR (Open Hardware Repository)** : Dépôt de composants matériels open-source du CERN. Contient IP cores et designs FPGA.

## P

**PCIe (Peripheral Component Interconnect Express)** : Bus d'extension haute performance. Utilisé pour connecter FPGA à ordinateurs.

**PID (Proportional-Integral-Derivative)** : Contrôleur proportionnel-intégral-dérivé. Algorithme de régulation classique.

**PLL (Phase-Locked Loop)** : Boucle à verrouillage de phase. Utilisée pour synchronisation et génération d'horloges.

**Process Variable (PV)** : Variable de processus dans EPICS. Représente une valeur physique ou un état système.

**PTP (Precision Time Protocol)** : Protocole de synchronisation temporelle précise (IEEE 1588).

## Q

**QtEpics** : Bibliothèque Qt pour développer des interfaces EPICS personnalisées en C++.

## R

**Radiation-tolerant** : Tolérant aux radiations. Qualification pour environnements avec rayonnements ionisants.

**Redundancy** : Redondance. Duplication de composants critiques pour améliorer la fiabilité.

## S

**SBC (Single Board Computer)** : Ordinateur monocarte. Exemples : Raspberry Pi, BeagleBone.

**SoC (System on Chip)** : Système sur puce. Intègre processeur, FPGA et périphériques sur un même circuit.

**SPI (Serial Peripheral Interface)** : Interface série périphérique. Bus synchrone maître-esclave.

**StreamDevice** : Module EPICS pour communiquer avec équipements série ou protocoles spécialisés.

## T

**TDC (Time-to-Digital Converter)** : Convertisseur temps-numérique. Mesure des intervalles temporels avec haute précision.

**TTC (Timing, Trigger and Control)** : Système de distribution timing pour expériences LHC.

## U

**UART (Universal Asynchronous Receiver Transmitter)** : Émetteur-récepteur asynchrone universel. Interface série standard.

**UVM (Universal Verification Methodology)** : Méthodologie de vérification universelle pour designs HDL.

## V

**VHDL (VHSIC Hardware Description Language)** : Langage de description VHDL. Standard IEEE pour conception matérielle.

**VIO (Virtual Input Output)** : Outil de debug Vivado. Permet l'injection/forçage de signaux en temps réel.

**Vivado** : Suite de conception FPGA d'AMD/Xilinx. Inclut synthèse, simulation, implementation.

## W

**Waveform** : Forme d'onde. Représentation temporelle d'un signal variant.

**White Rabbit** : Protocole de synchronisation temporelle développé au CERN. Précision <1ns sur fibre optique.

## Z

**Zynq** : Famille de SoC Xilinx intégrant ARM + FPGA. Utilisé pour applications embarquées complexes.
