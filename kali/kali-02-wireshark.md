# 02 — Wireshark : voir ce qui traverse vraiment votre réseau

**Catégorie :** Analyse de trafic réseau · **Paquet Kali :** `wireshark` (préinstallé) · **Version vérifiée :** 4.6.9 sur Kali 2026.3 · **Licence :** GPLv2 (open source)

## ملخص بالعربية
Wireshark يلتقط حركة الشبكة ويعرض كل حزمة بالتفصيل. به تفهم ما يرسله جهازك فعلاً، وتكتشف كلمات المرور غير المشفّرة أو الأجهزة الغريبة في شبكتك.

## ⚠️ Avertissement légal — à lire avant toute capture
Capturez **uniquement le trafic de votre propre réseau et de vos propres machines**, ou d'un réseau pour lequel vous avez une autorisation écrite. Intercepter le trafic d'autres personnes (voisins, collègues, réseau public) sans leur consentement est illégal et constitue une atteinte à la vie privée. En labo, capturez sur l'interface de votre machine virtuelle ou sur votre réseau domestique.

## Ce que fait l'outil
Wireshark capture les paquets qui traversent une interface réseau et les décortique protocole par protocole : Ethernet, IP, TCP, UDP, DNS, HTTP, TLS… Il montre qui parle à qui, avec quoi, et ce qui est envoyé en clair. C'est l'outil de référence des analystes réseau et des équipes SOC.

## Pour qui ?
- Débutants : comprendre concrètement comment fonctionne un réseau.
- Administrateurs : diagnostiquer une lenteur ou un service qui ne répond pas.
- Analystes SOC / forensique : retrouver ce qui s'est passé lors d'un incident.

## Pourquoi le mettre en favori (star) ?
Wireshark est dans le `kali-tools-top10` officiel, utilisé dans le monde entier, et c'est l'outil qui transforme la théorie réseau en quelque chose de visible. Un guide francophone, orienté labo, est rare.

## Installation sur Kali
```bash
sudo apt update && sudo apt install -y wireshark
# Pendant l'installation, autorisez les non-root à capturer si on vous le demande,
# ou ajoutez votre utilisateur au groupe wireshark :
sudo usermod -aG wireshark kali
wireshark --version
```

## Démarrage rapide en 2 minutes (labo uniquement)
```bash
# 1. Lister les interfaces disponibles
tshark -D

# 2. Capturer 20 paquets sur votre interface (remplacez eth0 si besoin)
sudo tshark -i eth0 -c 20

# 3. Capturer uniquement le DNS de votre propre machine
sudo tshark -i eth0 -f "port 53" -c 10

# 4. Capturer dans un fichier pour l'ouvrir ensuite dans Wireshark
sudo tshark -i eth0 -c 100 -w capture-labo.pcapng
# Puis : ouvrez capture-labo.pcapng dans Wireshark (interface graphique)
```

## Exemple de sortie
```
1 0.000000 192.168.1.10 → 192.168.1.1 DNS Standard query A example.local
2 0.001204 192.168.1.1 → 192.168.1.10 DNS Standard query response A 192.168.1.20
3 0.002311 192.168.1.10 → 192.168.1.20 TCP 443 → 51234 [SYN]
```

## Astuces
- Filtre d'affichage `http` : ne montre que le trafic HTTP ; `dns` : que le DNS.
- `http.request.method == "POST"` : repère les formulaires envoyés en clair sur votre labo.
- `ip.addr == 192.168.1.10` : suit une seule machine de votre réseau.
- Un mot de passe visible en clair dans une capture = un service à passer en HTTPS.
- Exportez en `.pcapng` : c'est le format standard, lisible partout.

## Limites
- Le trafic chiffré (HTTPS, TLS) n'est pas lisible sans la clé de session de votre propre navigateur.
- Wireshark ne bloque rien : il observe, il ne protège pas.
- Une capture sur un réseau partagé contient des données personnelles : ne la partagez jamais.

## Feuille de route
- Ajouter un exercice : retrouver un mot de passe HTTP en clair sur un labo DVWA.
- Ajouter une fiche des 10 filtres d'affichage les plus utiles.
- Ajouter un exemple d'analyse d'une capture suspecte (DNS étrange, beacon).

## Contribuer
Proposez un filtre utile ou un exercice de labo par pull request. Aucun fichier `.pcap` contenant du trafic réel ne sera accepté.

## Sources
- Catalogue officiel des outils Kali : https://www.kali.org/tools/
- Documentation Wireshark : https://www.wireshark.org/docs/
