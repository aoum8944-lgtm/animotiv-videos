# 05 — QR Code Generator : créez des QR codes pour liens, Wi-Fi et contacts

**Catégorie :** Utilitaire · **Langage :** Python · **Dépendances :** `qrcode[pil]` · **Licence :** MIT

## ملخص بالعربية
أنشئ رمز QR لأي رابط أو شبكة واي فاي أو جهة اتصال في ثانية، من سطر الأوامر. مجاني، بلا حدود، وبلا موقع يتبّعك.

## Ce que fait l'outil
- QR code pour un **lien** : site, vidéo, formulaire.
- QR code **Wi-Fi** : vos invités scannent et se connectent, sans taper le mot de passe.
- QR code **contact** (vCard) : votre carte de visite en un scan.
- QR code **texte** libre.
- Image PNG propre, taille réglable, couleurs personnalisables.

## Qui l'utilise
Commerçants (menu, page Instagram, avis Google), enseignants (lien vers un cours), organisateurs d'événements, freelances (carte de visite), associations (formulaire d'inscription). Les QR codes sont partout — et les générateurs en ligne sont souvent limités ou payants.

## Pourquoi le mettre en favori (star)
- Gratuit, illimité, sans compte, sans filigrane.
- Le Wi-Fi en QR code est le genre de fonction qu'on cherche une fois… et qu'on n'oublie plus.
- Parfait pour un premier projet open source à essayer.

## Démarrage en 2 minutes
```bash
git clone https://github.com/aoum8944-lgtm/animotiv-videos.git
cd animotiv-videos/qr-generator
pip install "qrcode[pil]"
python qr.py "https://example.com" -o lien.png
```

## Exemples d'utilisation
```bash
# QR code d'un lien
python qr.py "https://monsite.com" -o site.png

# QR code Wi-Fi (vos invités se connectent en scannant)
python qr.py wifi --ssid "MaMaison" --password "motdepasse" -o wifi.png

# QR code contact
python qr.py contact --name "Mohamed Benali" --phone "+213555123456" -o contact.png

# Grand format, couleur personnalisée
python qr.py "https://example.com" -o grand.png --size 20 --color "#1a5276"
```

## Code de démarrage (fonctionnel)
```python
#!/usr/bin/env python3
"""QR Code Generator — liens, Wi-Fi, contacts. Requires: pip install "qrcode[pil]" """
import argparse
import qrcode

def save(data, output, size=10, color="black"):
    qr = qrcode.QRCode(box_size=size, border=2)
    qr.add_data(data)
    img = qr.make_image(fill_color=color, back_color="white")
    img.save(output)
    print(f"✅ QR code créé → {output}")

def wifi(ssid, password, security="WPA"):
    return f"WIFI:T:{security};S:{ssid};P:{password};;"

def contact(name, phone, email=""):
    return f"BEGIN:VCARD\nVERSION:3.0\nFN:{name}\nTEL:{phone}\nEMAIL:{email}\nEND:VCARD"

if __name__ == "__main__":
    ap = argparse.ArgumentParser(description="QR Code Generator — gratuit, illimité, hors-ligne.")
    ap.add_argument("data", nargs="?", help="texte ou lien")
    ap.add_argument("-o", "--output", default="qr.png")
    ap.add_argument("--size", type=int, default=10)
    ap.add_argument("--color", default="black")
    sub = ap.add_subparsers(dest="cmd")
    w = sub.add_parser("wifi"); w.add_argument("--ssid", required=True); w.add_argument("--password", required=True)
    c = sub.add_parser("contact"); c.add_argument("--name", required=True); c.add_argument("--phone", required=True); c.add_argument("--email", default="")
    a = ap.parse_args()
    if a.cmd == "wifi":
        save(wifi(a.ssid, a.password), a.output, a.size, a.color)
    elif a.cmd == "contact":
        save(contact(a.name, a.phone, a.email), a.output, a.size, a.color)
    elif a.data:
        save(a.data, a.output, a.size, a.color)
    else:
        ap.print_help()
```

## Feuille de route
- [ ] QR code avec logo au centre
- [ ] Génération en série depuis un fichier CSV
- [ ] Page web locale pour générer sans terminal

## Contribuer
Proposez un nouveau type de QR code via une *issue*.
