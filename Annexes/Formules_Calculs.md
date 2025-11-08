# Annexe : Formules et Calculs Mathématiques

## A. Théorie du Signal et Traitement Numérique

### 1. Fréquences et Périodes

#### Fréquence d'échantillonnage (Shannon-Nyquist)
```
fs ≥ 2 × fmax
```

Où :
- fs : fréquence d'échantillonnage (Hz)
- fmax : fréquence maximale du signal (Hz)

**Exemple CERN :** Pour un signal RF LHC à 400 MHz :
```
fs ≥ 2 × 400 MHz = 800 MHz
```

#### Période d'échantillonnage
```
Ts = 1/fs
```

#### Fréquence de Nyquist
```
fn = fs/2
```

### 2. Transformée de Fourier Discrète (DFT)

#### Définition
```
X[k] = Σ(n=0 à N-1) x[n] × e^(-j2πkn/N)
```

#### Transformée de Fourier Rapide (FFT)
- Complexité : O(N log N) vs O(N²) pour DFT naïve
- Applications : analyse spectrale, filtrage fréquentiel

### 3. Filtres Numériques

#### Filtre FIR (Réponse Impulsionnelle Finie)

##### Équation de différence
```
y[n] = Σ(k=0 à M) b[k] × x[n-k]
```

##### Fonction de transfert
```
H(z) = Σ(k=0 à M) b[k] × z^(-k)
```

##### Réponse en fréquence
```
H(e^(jω)) = Σ(k=0 à M) b[k] × e^(-jωk)
```

#### Filtre IIR (Réponse Impulsionnelle Infinie)

##### Équation de différence
```
y[n] = Σ(k=0 à M) b[k] × x[n-k] - Σ(k=1 à N) a[k] × y[n-k]
```

##### Fonction de transfert
```
H(z) = (Σ b[k] z^(-k)) / (1 + Σ a[k] z^(-k))
```

### 4. Théorie du Contrôle

#### Contrôleur PID

##### Équation temps continu
```
u(t) = Kp × e(t) + Ki × ∫e(t)dt + Kd × de(t)/dt
```

##### Équation temps discret (forme positionnelle)
```
u[n] = u[n-1] + Kp×(e[n]-e[n-1]) + Ki×e[n]×Ts + Kd×(e[n]-2e[n-1]+e[n-2])/Ts
```

Où :
- Kp : gain proportionnel
- Ki : gain intégral
- Kd : gain dérivé
- Ts : période d'échantillonnage

#### Stabilité (Critère de Jury)

Pour un système discret d'ordre 2 :
```
|y(1)| < 1
|y(-1)| < 1  (pour systèmes causaux)
```

#### Analyse fréquentielle

##### Fonction de transfert en boucle ouverte
```
G(z) = C(z) × P(z)
```

##### Fonction de transfert en boucle fermée
```
T(z) = G(z) / (1 + G(z))
```

##### Marge de phase et de gain
- Marge de gain : distance au point critique (-1, j0)
- Marge de phase : angle à 0 dB

## B. Électronique et Puissance

### 1. Lois d'Ohm et de Kirchhoff

#### Loi d'Ohm
```
U = R × I
P = U × I = R × I² = U²/R
```

#### Pont diviseur de tension
```
U_sortie = U_entree × R2/(R1 + R2)
```

#### Pont de Wheatstone
Condition d'équilibre :
```
R1/R2 = R3/R4
```

### 2. Circuits RC et Temporisation

#### Constante de temps RC
```
τ = R × C
```

#### Charge/décharge condensateur
```
u(t) = U_final + (U_initial - U_final) × e^(-t/τ)
```

#### Fréquence de coupure filtre RC
```
fc = 1/(2πRC)
```

### 3. Alimentations et Régulation

#### Régulateur linéaire (efficacité)
```
η = U_sortie/U_entree
```

#### Convertisseur DC-DC (boost)
```
U_sortie = U_entree / (1 - D)
```

Où D est le rapport cyclique (0 < D < 1)

#### Calcul de dissipation thermique
```
P_diss = I² × R (résistances)
P_diss = U_ce × I_c (transistors)
```

### 4. Signaux et Bruit

#### Rapport signal/bruit (SNR)
```
SNR = 10 × log10(P_signal/P_bruit)
```

#### Résolution ADC
```
N_bits = log2(plage_dynamique / précision_requise)
```

#### Quantisation (erreur maximale)
```
ε_max = V_fs / (2^(N+1))
```

Où V_fs est la pleine échelle

## C. Synchronisation et Timing

### 1. Propagation et Latence

#### Temps de propagation
```
t_prop = distance / c
```

Où c = 3×10^8 m/s (vitesse lumière)

#### Latence réseau
```
t_latence = t_transmission + t_propagation + t_traitement
```

### 2. Oscillateurs et PLL

#### Fréquence oscillateur quartz
```
f = 1/(2π√(LC))  (LC)
f = f_quartz × N/M  (PLL)
```

#### Temps d'établissement PLL
```
t_lock ≈ (1/f_poles) × ln(ε_final/ε_initial)
```

### 3. Précision temporelle

#### Jitter RMS
```
σ_jitter = √(∫ jitter²(t) dt / T)
```

#### Allan variance (stabilité à long terme)
```
σ²(τ) = (1/(2τ²)) × <[x(t+τ) - x(t)]²>
```

## D. Statistiques et Analyse de Données

### 1. Distributions et Probabilités

#### Distribution gaussienne
```
f(x) = (1/√(2πσ²)) × e^(-(x-μ)²/(2σ²))
```

#### Erreur standard de la moyenne
```
σ_μ = σ / √N
```

### 2. Traitement de Signal Avancé

#### Corrélation croisée
```
R_xy[k] = Σ x[n] × y[n+k]
```

#### Transformée en ondelettes
```
W(s, τ) = (1/√s) × ∫ x(t) × ψ*((t-τ)/s) dt
```

#### Analyse spectrale
```
PSD(f) = |FFT(signal)|² / (N × fs)
```

## E. Applications CERN Spécifiques

### 1. Physique des Accélérateurs

#### Énergie faisceau LHC
```
E = γ × m0 × c²
```

Où γ = facteur de Lorentz

#### Luminosité
```
L = (N1 × N2 × f × γ) / (4π × σ_x × σ_y)
```

### 2. Détection de Particules

#### Résolution temporelle détecteur
```
σ_t = √(σ_electronique² + σ_jitter² + σ_propagation²)
```

#### Efficacité de déclenchement
```
ε = vrais_positifs / (vrais_positifs + faux_négatifs)
```

### 3. Calculs de Rayonnement

#### Dose absorbée
```
D = ∫ Φ(t) × LET(t) dt
```

Où LET = perte d'énergie linéique

#### Taux de défaillance (FIT)
```
FIT = λ × 10^9  (défaillances par milliard d'heures)
```

## F. Exemples de Calcul Pratique

### Exemple 1 : Dimensionnement filtre anti-aliasing

**Contexte :** ADC 16 bits, fs = 1 MHz, signal max 100 kHz

**Calcul fc :**
```
fc ≤ fmax = 100 kHz
fc ≥ fs/2.2 = 1 MHz / 2.2 ≈ 455 kHz  (pour atténuation suffisante)
Choix : fc = 200 kHz
```

**Calcul composants RC :**
```
fc = 1/(2πRC) ⇒ RC = 1/(2π×200×10^3) ≈ 795 ns
Choix : R=8kΩ, C=100nF ⇒ RC=800ns, fc=198 kHz
```

### Exemple 2 : Contrôle PID aimant

**Paramètres :**
- Système : τ = 10 ms, K = 1
- Exigences : temps montée < 100 ms, dépassement < 10%

**Calcul Kp (méthode de Ziegler-Nichols) :**
```
Kp = 0.6 × Ku  (Ku = gain critique)
Ti = 0.5 × Tu  (Tu = période oscillation)
Td = 0.125 × Tu
```

### Exemple 3 : Budget de jitter LHC

**Exigence stabilité orbitale :** σ < 10 μm

**Calcul précision temporelle requise :**
```
c = 3×10^8 m/s
σ_x = 10×10^-6 m
σ_t = σ_x / c = 33 ps
```

**Budget jitter :**
- Source : < 10 ps
- Distribution : < 15 ps
- Total : < 33 ps (racine carrée somme carrés)

---

## Tables de Valeurs Références

### Constantes Physiques
| Constante | Valeur | Unité |
|---|---|---|
| Vitesse lumière (c) | 2.99792458×10^8 | m/s |
| Charge élémentaire (e) | 1.60217662×10^-19 | C |
| Masse électron (m_e) | 9.1093837×10^-31 | kg |
| Permittivité vide (ε0) | 8.85418782×10^-12 | F/m |

### Unités et Conversions
| Grandeur | Unité SI | Conversions fréquentes |
|---|---|---|
| Temps | Seconde (s) | 1 ns = 10^-9 s, 1 ps = 10^-12 s |
| Fréquence | Hertz (Hz) | 1 MHz = 10^6 Hz, 1 GHz = 10^9 Hz |
| Puissance | Watt (W) | 1 kW = 10^3 W, 1 MW = 10^6 W |
| Énergie | Joule (J) | 1 eV = 1.602×10^-19 J |

### Coefficients de Conversion ADC/DAC
| Résolution | Plage dynamique | Précision relative |
|---|---|---|
| 8 bits | 256:1 | 0.39% |
| 12 bits | 4096:1 | 0.024% |
| 16 bits | 65536:1 | 0.0015% |
| 24 bits | 16M:1 | 0.000006% |

---

## Références pour Calculs Avancés

- **"Digital Signal Processing"** - Oppenheim & Schafer
- **"Feedback Control of Dynamic Systems"** - Gene Franklin
- **"The Art of Electronics"** - Horowitz & Hill
- **CERN Accelerator School** - Proceedings
