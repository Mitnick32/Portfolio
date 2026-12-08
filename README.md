# Portfolio — TOTO Yao Wonder Japhet

Étudiant en licence professionnelle **Réseaux & Cybersécurité** (ESIG Global Success, Lomé).
Réseau et pare-feu, SOC et détection, tests d'intrusion en laboratoire.

🌐 **Site en ligne : [mitnick32.github.io/Portfolio](https://mitnick32.github.io/Portfolio/)**

## Pages

| Page | Contenu |
|---|---|
| [Accueil](https://mitnick32.github.io/Portfolio/) | Présentation et domaines : construire, surveiller, éprouver |
| [À propos](https://mitnick32.github.io/Portfolio/apropos.html) | Parcours, formation, homelab Proxmox |
| [Compétences](https://mitnick32.github.io/Portfolio/competences.html) | Outils par domaine, niveaux, certifications |
| [Projets](https://mitnick32.github.io/Portfolio/projets.html) | 13 projets filtrables : réseau, SOC, offensif, forensique, systèmes |
| [Expérience](https://mitnick32.github.io/Portfolio/experience.html) | Chronologie et CV |
| [Contact](https://mitnick32.github.io/Portfolio/contact.html) | LinkedIn, GitHub, Credly, formulaire |

## Projets mis en avant

- **BANKSEC** : sécurisation d'une infrastructure bancaire (pfSense + Snort IPS, WAF ModSecurity / OWASP CRS, CSP, analyse de risques), challenge Code & Shield 2026.
- **Stack SOC sur homelab Proxmox** : Wazuh, Suricata, Graylog, TheHive / Cortex, honeypot T-Pot.
- **VPN IPSec site-à-site** : Cisco 7200 et ASA.
- **Purple Team Lab** : attaque depuis Kali, détection avec Wazuh, ajustement des règles.

## Structure du dépôt

```
.
├── index.html          Accueil
├── apropos.html        À propos
├── competences.html    Compétences et certifications
├── projets.html        Projets
├── experience.html     Expérience et CV
├── contact.html        Contact
├── 404.html            Page d'erreur
└── assets/
    ├── css/style.css   Styles
    ├── js/main.js      Interactions (menu, filtres, animations)
    ├── img/photo.webp  Portrait
    └── cv.pdf          CV
```

Site statique, sans framework : HTML, CSS et JavaScript séparés. Il est hébergé sur GitHub Pages, branche `main`, à la racine.

## Lancer en local

```bash
python -m http.server 8000
# puis http://localhost:8000
```
