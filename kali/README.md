# Kali Linux — 10 outils essentiels, en français

10 guides pratiques pour apprendre les outils les plus connus de Kali Linux, **en labo uniquement, sur vos propres systèmes**. Chaque guide est en français, avec un résumé en arabe, une installation, un démarrage en 2 minutes et un avertissement légal.

> ⚠️ **Règle d'or :** ces outils ne s'utilisent que sur des systèmes et des réseaux que vous possédez ou que vous êtes autorisé **par écrit** à tester. Tester un système tiers sans autorisation est illégal. Les exemples de ce dépôt ciblent `localhost`, votre réseau domestique ou un labo (Metasploitable, DVWA en local).

## Les 10 outils

| N° | Outil | Catégorie | À quoi ça sert |
|----|-------|-----------|----------------|
| 01 | [Nmap](kali-01-nmap.md) | Scan réseau | Découvrir les hôtes, ports et services de votre réseau |
| 02 | [Wireshark](kali-02-wireshark.md) | Analyse de trafic | Voir ce qui traverse vraiment votre réseau |
| 03 | [Burp Suite](kali-03-burp-suite.md) | Sécurité web | Tester vos propres applications web |
| 04 | [SQLMap](kali-04-sqlmap.md) | Sécurité web / BDD | Tester l'injection SQL sur votre labo DVWA |
| 05 | [Metasploit](kali-05-metasploit.md) | Pentest | Valider une vulnérabilité dans votre labo |
| 06 | [Hydra](kali-06-hydra.md) | Mots de passe | Auditer la robustesse des mots de passe de vos services |
| 07 | [John the Ripper](kali-07-john-the-ripper.md) | Mots de passe | Auditer vos propres hash, hors ligne |
| 08 | [Aircrack-ng](kali-08-aircrack-ng.md) | Wi-Fi | Auditer la sécurité de votre propre Wi-Fi |
| 09 | [theHarvester](kali-09-theharvester.md) | OSINT | Ce que le monde public sait de votre domaine |
| 10 | [Autopsy](kali-10-autopsy.md) | Forensique | Enquêter sur vos propres supports numériques |

## Par où commencer ?

1. **Débutant complet :** Nmap → Wireshark → theHarvester (aucun risque, que de l'observation).
2. **Sécurité web :** Burp Suite → SQLMap (labo DVWA en local).
3. **Mots de passe :** Hydra → John the Ripper (vos propres comptes de labo).
4. **Avancé :** Metasploit → Aircrack-ng → Autopsy.

## Installer Kali

- Téléchargez l'image officielle sur https://www.kali.org/get-kali/ et installez-la en machine virtuelle (VirtualBox / VMware).
- Les outils 01 à 08 font partie du métapaquet officiel `kali-tools-top10` :
  ```bash
  sudo apt update && sudo apt install -y kali-tools-top10
  ```
- Versions vérifiées sur Kali 2026.3 : Nmap 7.991, Wireshark 4.6.9, Burp Suite 2026.10.1, SQLMap 1.10.10, Metasploit 6.5.7, Hydra 9.7, John 1.9.0-Jumbo-1, Aircrack-ng 1.7.

## Le labo recommandé

- **Metasploitable 2** : machine virtuelle volontairement vulnérable, en réseau host-only.
- **DVWA** (Damn Vulnerable Web Application) : application web de labo, en local.
- **Votre propre réseau domestique** : pour Nmap, Wireshark et Aircrack-ng.
- Ne testez jamais un système qui ne vous appartient pas.

## Contribuer

Ouvrez une issue ou une pull request pour proposer un exercice de labo, une astuce ou une correction. Tout exemple doit cibler `localhost` ou un labo ; aucun test sur un système réel ne sera accepté.

## Licence

Guides sous licence MIT. Les outils décrits conservent leurs propres licences.

⭐ Si ces guides vous aident, mettez une étoile au dépôt — c'est ce qui le fait découvrir à d'autres francophones.
