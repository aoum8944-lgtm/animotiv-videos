# 01 — Nmap : cartographier un réseau que l'on possède

**Catégorie :** Scan réseau · **Paquet Kali :** `nmap` (préinstallé) · **Version vérifiée :** 7.991 sur Kali 2026.3 · **Licence :** NPSL (open source) · **Site officiel :** https://nmap.org

## ملخص بالعربية
Nmap هو أشهر أداة لاكتشاف الأجهزة والمنافذ المفتوحة في شبكة تملكها. تعلّم بها ما هو مكشوف في شبكتك المنزلية أو مختبرك، قبل أن يجده غيرك.

## ⚠️ Avertissement légal — à lire avant toute commande
Nmap ne s'utilise **que sur un réseau que vous possédez ou que vous êtes autorisé par écrit à tester** : votre réseau domestique, votre machine virtuelle, votre laboratoire (Metasploitable, DVWA en réseau hôte-only). Scanner le réseau d'un voisin, d'une entreprise ou d'un site public sans autorisation est illégal dans la plupart des pays, y compris en Algérie, et peut être poursuivi. Ce guide n'utilise que `localhost` et votre propre réseau local.

## Ce que fait l'outil
Nmap (Network Mapper) découvre les hôtes actifs, les ports ouverts, les services qui écoutent derrière chaque port, leur version, et le système d'exploitation probable. C'est la première étape de presque tout audit de sécurité : on ne peut pas protéger ce qu'on ne connaît pas.

## Pour qui ?
- Débutants en cybersécurité : c'est l'outil n° 1 à apprendre.
- Administrateurs réseau : inventaire des machines et des services exposés.
- Étudiants OSCP / pentest : la reconnaissance est la phase qui rapporte le plus.

## Pourquoi le mettre en favori (star) ?
Nmap existe depuis 1997, il est maintenu, documenté, gratuit, et présent dans le métapaquet officiel `kali-tools-top10`. Un guide clair en français sur Nmap est l'une des pages les plus consultées par les francophones qui débutent sur Kali.

## Installation sur Kali
```bash
sudo apt update && sudo apt install -y nmap
nmap --version
```

## Démarrage rapide en 2 minutes (labo uniquement)
```bash
# 1. Scanner votre propre machine
nmap localhost

# 2. Découvrir les hôtes de votre réseau domestique (exemple : 192.168.1.0/24)
nmap -sn 192.168.1.0/24

# 3. Ports + versions des services sur une machine de labo
nmap -sV 192.168.1.10

# 4. Détection du système d'exploitation (nécessite les droits root)
sudo nmap -O 192.168.1.10
```

## Exemple de sortie
```
Nmap scan report for 192.168.1.10
Host is up (0.00042s latency).
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 8.9p1
80/tcp   open  http    Apache httpd 2.4.52
3306/tcp open  mysql   MySQL 8.0.31
```

## Astuces
- `-sV` donne la version du service : c'est elle qui permet de savoir si un service est obsolète.
- `--top-ports 100` scanne les 100 ports les plus courants, beaucoup plus vite qu'un scan complet.
- `-oN resultat.txt` enregistre le résultat dans un fichier, utile pour un rapport.
- Les scripts NSE (`nmap --script vuln <cible>`) cherchent des vulnérabilités connues — uniquement sur votre labo.
- Ne scannez jamais une adresse IP publique qui ne vous appartient pas.

## Limites
- Nmap voit les ports, pas les failles : il faut un autre outil (Nikto, Metasploit en labo) pour confirmer une vulnérabilité.
- Un pare-feu peut masquer des ports ; un port « filtered » ne veut pas dire « fermé ».
- Le scan agressif (`-T5`) peut saturer un petit réseau domestique.

## Feuille de route
- Ajouter un exemple de scan NSE complet sur Metasploitable.
- Ajouter un script qui compare deux scans et signale les nouveaux ports.
- Traduire les sorties les plus courantes en français.

## Contribuer
Ouvrez une issue pour proposer un exemple de commande, ou une pull request pour corriger une traduction. Tout exemple doit cibler `localhost` ou un labo, jamais une cible réelle.

## Sources
- Catalogue officiel des outils Kali : https://www.kali.org/tools/
- Documentation Nmap : https://nmap.org
