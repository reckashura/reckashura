<p align="center">
  <img src="assets/banner.svg" alt="Ariel Toussaint Bekobo Nguedi : étudiant finissant en génie informatique" width="100%"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ariel-toussaint-bekobo-nguedi-cpi-5736032a8"><img src="https://img.shields.io/badge/LinkedIn-Me%20contacter-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Statut-Ouvert%20aux%20opportunit%C3%A9s-2a9d8f?style=for-the-badge" alt="Ouvert aux opportunités"/>
  <img src="https://komarev.com/ghpvc/?username=reckashura&style=for-the-badge&color=00b4d8&label=Visites" alt="Visites du profil"/>
</p>

---

## 👋 À propos de moi

Je suis **étudiant finissant en génie informatique**, passionné par la frontière entre le logiciel et le matériel : là où le code prend le contrôle de moteurs, de capteurs et de circuits.

- 🔌 **Systèmes embarqués** : Arduino, acquisition de capteurs, commande de moteurs, communication UART, SPI et I²C
- 🧠 **Conception numérique** : VHDL, FPGA (DE1-SoC), simulation ModelSim, synthèse Quartus
- 🏭 **Microélectronique** : flot ASIC complet RTL-to-GDS en CMOS 65 nm (Cadence Genus et Innovus)
- 📈 **Automatique** : modélisation, représentation d'état, retour d'état et swing-up avec MATLAB/Simulink
- 🎯 **Je recherche** un stage ou un premier emploi en systèmes embarqués, FPGA ou conception matérielle. N'hésite pas à me contacter !

---

## 🛠️ Technologies et outils

**Langages**

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![VHDL](https://img.shields.io/badge/VHDL-1b263b?style=flat-square&logo=v&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat-square&logo=mathworks&logoColor=white)
![Tcl](https://img.shields.io/badge/Tcl-555555?style=flat-square&logo=tcl&logoColor=white)

**Matériel**

![Arduino](https://img.shields.io/badge/Arduino%20Mega-00878F?style=flat-square&logo=arduino&logoColor=white)
![FPGA](https://img.shields.io/badge/FPGA%20DE1--SoC-0071C5?style=flat-square&logo=intel&logoColor=white)
![Quanser](https://img.shields.io/badge/Quanser%20SRV02-333333?style=flat-square)

**Outils**

![Quartus](https://img.shields.io/badge/Intel%20Quartus-0071C5?style=flat-square&logo=intel&logoColor=white)
![ModelSim](https://img.shields.io/badge/ModelSim-1b263b?style=flat-square)
![Cadence](https://img.shields.io/badge/Cadence%20Genus%20%2F%20Innovus-D71920?style=flat-square)
![Simulink](https://img.shields.io/badge/Simulink-E16737?style=flat-square&logo=mathworks&logoColor=white)
![Fritzing](https://img.shields.io/badge/Fritzing-8A0000?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### 🗺️ Mes domaines de compétence

```mermaid
mindmap
  root((Génie<br/>informatique))
    Systèmes embarqués
      Arduino Mega 2560
      Capteurs : RFID, ultrason, Hall, encodeur
      UART, SPI, I²C
      Commande PWM
    Conception numérique
      VHDL
      FPGA DE1-SoC
      Machines à états
      Bancs de test ModelSim
    Microélectronique
      Flot RTL-to-GDS
      CMOS 65 nm
      Synthèse Genus
      Placement-routage Innovus
    Automatique
      Représentation d'état
      Placement de pôles
      Swing-up énergétique
      MATLAB / Simulink
```

---

## 🚀 Projets phares

### ⚙️ Surveillance temps réel d'un moteur à courant continu : stage en systèmes embarqués
[![Repo](https://img.shields.io/badge/Voir%20le%20d%C3%A9p%C3%B4t-181717?style=flat-square&logo=github)](https://github.com/reckashura/Stage-en-syst-mes-embarqu-s)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![VHDL](https://img.shields.io/badge/VHDL-1b263b?style=flat-square)
![Équipe](https://img.shields.io/badge/%C3%89quipe-3%20personnes-5c677d?style=flat-square)

Système embarqué hybride **Arduino Mega 2560 + FPGA DE1-SoC** qui surveille un moteur CC en temps réel. L'Arduino mesure la vitesse (encodeur en quadrature) et le courant (capteur à effet Hall ACS712), puis les envoie au FPGA par **UART**. Le FPGA classe le moteur dans l'un de trois états : **normal**, **dégradé** ou **défaut**. L'Arduino réagit en ajustant la commande PWM ou en coupant le moteur.

<p align="center">
  <img src="assets/stage-architecture.svg" alt="Architecture du système de surveillance moteur" width="85%"/>
</p>

---

### 🚦 Contrôleur de passage à niveau automatisé
[![Repo](https://img.shields.io/badge/Voir%20le%20d%C3%A9p%C3%B4t-181717?style=flat-square&logo=github)](https://github.com/reckashura/Projet-Conception-des-syts-mes-digitaux)
![VHDL](https://img.shields.io/badge/VHDL-1b263b?style=flat-square)
![Quartus](https://img.shields.io/badge/Quartus-0071C5?style=flat-square&logo=intel&logoColor=white)
![ModelSim](https://img.shields.io/badge/ModelSim-1b263b?style=flat-square)

Système de contrôle d'un passage à niveau entièrement décrit en **VHDL** et implanté sur FPGA. Il gère les barrières, les feux clignotants, le buzzer et la détection par ultrason pour assurer la sécurité des trains, des véhicules et des piétons. Le comportement est validé par des bancs de test couvrant plusieurs scénarios.

<p align="center">
  <img src="assets/passage-niveau-maquette.jpg" alt="Maquette du passage à niveau reliée à la carte FPGA" width="70%"/>
</p>

---

### 🔬 Registre multifonction 4 bits : flot ASIC CMOS 65 nm
[![Repo](https://img.shields.io/badge/Voir%20le%20d%C3%A9p%C3%B4t-181717?style=flat-square&logo=github)](https://github.com/reckashura/Conception-d-un-registre-multifonction-en-flot-ASIC-CMOS-65-nm-)
![VHDL](https://img.shields.io/badge/VHDL-1b263b?style=flat-square)
![Cadence](https://img.shields.io/badge/Cadence%20Genus%20%2F%20Innovus-D71920?style=flat-square)
![TSMC](https://img.shields.io/badge/CMOS-65%20nm-5c677d?style=flat-square)

Réalisation du **flot de conception numérique complet RTL-to-GDS** d'un registre synchrone de 4 bits : VHDL synthétisable, synthèse logique, simulations post-synthèse et post-placement avec annotation des délais (SDF), placement-routage et vérifications sous **Cadence Innovus**. Les rapports de surface, de puissance et de timing ont été analysés : **aucune violation de setup ni de hold**.

<p align="center">
  <img src="assets/asic-placement.jpg" alt="Placement des cellules du registre" width="45%"/>
  &nbsp;
  <img src="assets/asic-layout.jpg" alt="Layout final routé sous Innovus" width="45%"/>
</p>

---

### 🎯 Pendule inversé rotatif : modélisation et commande
[![Repo](https://img.shields.io/badge/Voir%20le%20d%C3%A9p%C3%B4t-181717?style=flat-square&logo=github)](https://github.com/reckashura/Projet-pendule-invers-rotatif-)
![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat-square&logo=mathworks&logoColor=white)
![Simulink](https://img.shields.io/badge/Simulink-E16737?style=flat-square)
![Quanser](https://img.shields.io/badge/Quanser%20QUARC-333333?style=flat-square)

Modélisation, analyse et commande d'un **pendule inversé rotatif** (Quanser SRV02). Le projet couvre la linéarisation du système, la vérification de la commandabilité, la conception d'un **contrôleur par retour d'état** (placement de pôles) et une stratégie de **swing-up basée sur l'énergie**. Le tout est validé en simulation puis sur le banc réel.

<p align="center">
  <img src="assets/pendule-simulink.jpg" alt="Modèle Simulink de la commande d'équilibre" width="48%"/>
  &nbsp;
  <img src="assets/pendule-reponse.jpg" alt="Réponse mesurée du pendule" width="40%"/>
</p>

---

### 🏠 Portail domotique sécurisé
[![Repo](https://img.shields.io/badge/Voir%20le%20d%C3%A9p%C3%B4t-181717?style=flat-square&logo=github)](https://github.com/reckashura/Projet-architecture-2-)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino%20Mega-00878F?style=flat-square&logo=arduino&logoColor=white)
![Fritzing](https://img.shields.io/badge/Fritzing-8A0000?style=flat-square)

Portail motorisé piloté par un **Arduino Mega**, qui s'ouvre par plusieurs moyens d'authentification : badge **RFID** (MFRC522), **code sur pavé numérique** ou **télécommande infrarouge**. Il comprend un écran LCD I²C, un capteur à ultrason et un servomoteur. Le circuit a été conçu sous Fritzing, puis le prototype a été monté et testé.

<p align="center">
  <img src="assets/portail-schema.jpg" alt="Schéma du circuit sous Fritzing" width="48%"/>
  &nbsp;
  <img src="assets/portail-prototype.jpg" alt="Prototype du portail domotique" width="48%"/>
</p>

---

## 📊 Statistiques GitHub

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=reckashura&show_icons=true&theme=tokyonight&hide_border=true&locale=fr&include_all_commits=true&count_private=true" alt="Statistiques GitHub" height="170"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=reckashura&layout=compact&theme=tokyonight&hide_border=true&locale=fr&langs_count=6" alt="Langages les plus utilisés" height="170"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=reckashura&theme=tokyonight&hide_border=true&locale=fr" alt="Série de contributions"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=reckashura&theme=tokyo-night&hide_border=true&area=true" alt="Graphe d'activité" width="100%"/>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/reckashura/reckashura/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/reckashura/reckashura/output/github-snake.svg"/>
    <img alt="Animation snake des contributions" src="https://raw.githubusercontent.com/reckashura/reckashura/output/github-snake.svg"/>
  </picture>
</p>

---

<p align="center">
  <b>Merci de ta visite !</b> Si un projet t'intéresse, laisse une ⭐ ou écris-moi sur <a href="https://www.linkedin.com/in/ariel-toussaint-bekobo-nguedi-cpi-5736032a8">LinkedIn</a>.
</p>
