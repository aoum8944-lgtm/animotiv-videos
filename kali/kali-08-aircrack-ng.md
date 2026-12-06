# 08 — Aircrack-ng : auditer la sécurité de votre propre Wi-Fi

**Catégorie :** Audit Wi-Fi · **Paquet Kali :** `aircrack-ng` (préinstallé) · **Version vérifiée :** 1.7 sur Kali 2026.3 · **Licence :** GPLv2 (open source)

## ملخص بالعربية
Aircrack-ng مجموعة أدوات لفحص أمان شبكة الواي فاي الخاصة بك: هل كلمة مرورها ضعيفة؟ هل تستخدم تشفيراً قديماً؟ اختبر شبكتك أنت فقط، ثم قوِّها.

## ⚠️ Avertissement légal — à lire avant toute commande
Aircrack-ng ne s'utilise **que sur votre propre réseau Wi-Fi ou un réseau pour lequel vous avez une autorisation écrite**. Capturer le trafic Wi-Fi des voisins, déconnecter leurs appareils ou tester leur mot de passe est illégal. Ce guide n'utilise que votre propre point d'accès et votre propre carte Wi-Fi, en mode moniteur, sur votre réseau.

## Ce que fait l'outil
Aircrack-ng est une suite d'outils Wi-Fi : `airmon-ng` met la carte en mode moniteur, `airodump-ng` liste les réseaux et les clients, `aireplay-ng` génère du trafic de test, `aircrack-ng` teste la robustesse d'une clé WPA. En audit, elle répond à la question : « ma clé Wi-Fi résisterait-elle à un test de robustesse ? »

## Pour qui ?
- Débutants en sécurité sans fil : comprendre comment fonctionne le Wi-Fi.
- Administrateurs : vérifier que le Wi-Fi de la maison ou du bureau n'utilise pas WEP ou une clé faible.
- Étudiants : le volet « wireless » de tout parcours pentest.

## Pourquoi le mettre en favori (star) ?
Aircrack-ng est dans le `kali-tools-top10` officiel, c'est la suite Wi-Fi de référence depuis 2006, et la sécurité Wi-Fi concerne tout le monde. Un guide francophone, orienté « sécurisez votre propre réseau », est très utile.

## Installation sur Kali
```bash
sudo apt update && sudo apt install -y aircrack-ng
aircrack-ng --help | head -10
# Vérifiez que votre carte Wi-Fi supporte le mode moniteur :
iw list | grep -A 5 "Supported interface modes"
```

## Démarrage rapide en 2 minutes (votre propre Wi-Fi uniquement)
```bash
# 1. Mettre votre carte Wi-Fi en mode moniteur (remplacez wlan0 si besoin)
sudo airmon-ng start wlan0
# Votre interface devient wlan0mon.

# 2. Lister les réseaux autour de vous (observation passive, sans rien attaquer)
sudo airodump-ng wlan0mon

# 3. Observer UNIQUEMENT votre propre réseau (remplacez le BSSID et le canal)
sudo airodump-ng --bssid AA:BB:CC:DD:EE:FF --channel 6 -w capture-wifi-labo wlan0mon

# 4. Arrêter le mode moniteur quand vous avez fini
sudo airmon-ng stop wlan0mon
```

## Exemple de sortie
```
BSSID              PWR  Beacons  CH  MB  ENC  CIPHER  AUTH  ESSID
AA:BB:CC:DD:EE:FF  -45  120      6   54  WPA2  CCMP    PSK   MonWifi-Labo
```

## Astuces
- `ENC` vous dit tout : WEP = à changer immédiatement ; WPA2 avec une clé courte = fragile ; WPA3 = le meilleur choix actuel.
- Une clé Wi-Fi forte fait 20 caractères ou plus, unique, jamais réutilisée ailleurs.
- Activez le WPS ? Non : désactivez-le, c'est une porte d'entrée connue.
- Créez un réseau invité séparé pour les visiteurs et les objets connectés.
- Après l'audit, remettez votre carte en mode normal (`airmon-ng stop`).

## Limites
- Sans carte Wi-Fi compatible mode moniteur, la suite ne peut pas capturer.
- Aircrack-ng teste la clé, il ne la « devine » pas : une clé longue et unique résiste.
- Les attaques de déconnexion (deauth) perturbent un réseau : ne les lancez jamais, même sur le vôtre, sans raison.

## Feuille de route
- Ajouter un exercice : tester la robustesse de votre propre clé WPA2 en labo, avec une liste de test.
- Ajouter une fiche : passer son routeur en WPA3, étape par étape.
- Ajouter une comparaison Aircrack-ng / Wifite (automatisation de l'audit).

## Contribuer
Proposez un exercice de labo ou une fiche de durcissement par pull request. Aucun test sur un réseau tiers ne sera accepté comme exemple.

## Sources
- Catalogue officiel des outils Kali : https://www.kali.org/tools/
- Documentation Aircrack-ng : https://www.aircrack-ng.org/
