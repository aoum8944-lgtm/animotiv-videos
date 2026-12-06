# 05 — Metasploit Framework : valider une vulnérabilité dans votre labo

**Catégorie :** Cadre d'exploitation (pentest) · **Paquet Kali :** `metasploit-framework` (préinstallé) · **Version vérifiée :** 6.5.7 sur Kali 2026.3 · **Licence :** BSD (open source)

## ملخص بالعربية
Metasploit إطار عمل لاختبار الثغرات المعروفة في مختبرك الخاص. به تتحقق إن كانت ثغرة ما قابلة للاستغلال فعلاً على جهازك التجريبي (Metasploitable)، وتتعلم كيف تُغلق.

## ⚠️ Avertissement légal — à lire avant toute commande
Metasploit ne s'utilise **que sur des machines que vous possédez ou que vous êtes autorisé par écrit à tester** : une machine virtuelle Metasploitable sur un réseau isolé (host-only), jamais sur une machine réelle, un serveur ou un réseau qui ne vous appartient pas. Exploiter une faille sur un système tiers sans autorisation est un délit grave. Ce guide ne montre que la recherche d'un module et sa configuration en labo.

## Ce que fait l'outil
Metasploit Framework est la plateforme d'exploitation la plus utilisée au monde : des milliers de modules (exploits, payloads, scanners, post-exploitation) dans une console unique, `msfconsole`. En audit autorisé, il sert à **valider** qu'une vulnérabilité déjà détectée est réellement exploitable, pour que le correctif soit priorisé.

## Pour qui ?
- Étudiants en pentest / OSCP : c'est l'outil central de la formation.
- Auditeurs : prouver l'impact d'une faille, pas seulement son existence.
- Curieux : comprendre comment fonctionne une exploitation, en labo fermé.

## Pourquoi le mettre en favori (star) ?
Metasploit est dans le `kali-tools-top10` officiel, maintenu par Rapid7, et c'est l'outil le plus demandé dans les parcours de pentest. Un guide francophone qui insiste sur le labo et la défense est utile et responsable.

## Installation sur Kali
```bash
sudo apt update && sudo apt install -y metasploit-framework
sudo msfdb init
msfconsole --version
```

## Démarrage rapide en 2 minutes (labo Metasploitable, réseau host-only)
```bash
# 1. Lancer la console
msfconsole -q

# 2. Chercher un module correspondant à une vulnérabilité de votre labo
#    (exemple : un service détecté par Nmap sur votre Metasploitable)
msf6 > search vsftpd

# 3. Voir les options d'un module
msf6 > use exploit/unix/ftp/vsftpd_234_backdoor
msf6 > show options

# 4. Configurer UNIQUEMENT l'adresse de votre machine de labo
msf6 > set RHOSTS 192.168.56.101
msf6 > check
# "check" vérifie si la cible de labo est vulnérable, sans exploiter.
```

## Exemple de sortie
```
[*] 192.168.56.101:21 - The target appears to be vulnerable.
[*] 192.168.56.101:21 - Checking for the backdoor...
[+] 192.168.56.101:21 - The target is vulnerable.
```

## Astuces
- Commencez toujours par `check` : il confirme la vulnérabilité sans l'exploiter.
- `search type:auxiliary` liste les modules de scan, sans exploitation.
- Tenez un journal : module utilisé, cible de labo, résultat, correctif appliqué.
- Après un test réussi en labo, la vraie leçon est le correctif : mettre à jour ou désactiver le service vulnérable.
- Ne téléchargez jamais de module depuis une source inconnue.

## Limites
- Metasploit ne crée pas de vulnérabilité : il exploite celles qui existent déjà.
- Un module qui échoue ne prouve pas que le système est sûr.
- L'outil est lourd : il faut une machine avec au moins 4 Go de RAM pour être à l'aise.

## Feuille de route
- Ajouter un exercice complet : Nmap → search → check → correctif, sur Metasploitable.
- Ajouter une fiche : les 5 services les plus souvent vulnérables en labo et leur correctif.
- Ajouter une comparaison Metasploit / test manuel avec un script Python.

## Contribuer
Proposez un exercice de labo ou une fiche de correctif par pull request. Aucun module ciblant un système réel ne sera accepté.

## Sources
- Catalogue officiel des outils Kali : https://www.kali.org/tools/
- Documentation Metasploit : https://docs.metasploit.com/
