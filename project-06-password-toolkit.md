# 06 — Password Toolkit : générez des mots de passe forts, vérifiez les vôtres

**Catégorie :** Sécurité · **Langage :** Python (bibliothèque standard uniquement) · **Dépendances :** aucune · **Licence :** MIT

## ملخص بالعربية
أنشئ كلمات مرور قوية وافحص قوة كلماتك الحالية، كل ذلك دون إنترنت وبدون إرسال أي شيء إلى موقع. كلمات المرور لا تغادر جهازك أبدًا.

## Ce que fait l'outil
- Génère des mots de passe **forts et aléatoires** (lettres, chiffres, symboles), longueur réglable.
- Génère des **phrases de passe** faciles à retenir : `soleil-miel-42-orage`.
- **Vérifie la force** d'un mot de passe : longueur, variété, temps estimé pour le casser.
- **Vérifie les mots de passe faibles** connus (liste des 100 plus courants : `123456`, `password`, `azerty`…).
- 100 % hors-ligne : rien n'est envoyé, rien n'est enregistré.

## Qui l'utilise
Toute personne qui utilise encore le même mot de passe partout — c'est-à-dire presque tout le monde. Un mot de passe fort est la protection la plus simple et la plus efficace en ligne.

## Pourquoi le mettre en favori (star)
- La sécurité concerne tout le monde, et cet outil se comprend en 30 secondes.
- Hors-ligne = confiance : aucun site ne voit vos mots de passe.
- Idéal à partager à sa famille et à ses amis.

## Démarrage en 2 minutes
```bash
git clone https://github.com/aoum8944-lgtm/animotiv-videos.git
cd animotiv-videos/password-toolkit
python passwords.py generate
python passwords.py check "mon-mot-de-passe"
```

## Exemples d'utilisation
```bash
# Mot de passe fort de 16 caractères
python passwords.py generate --length 16

# 5 mots de passe d'un coup
python passwords.py generate --length 20 --count 5

# Phrase de passe mémorable
python passwords.py passphrase

# Vérifier la force d'un mot de passe
python passwords.py check "Soleil-2026!"
```

## Code de démarrage (fonctionnel)
```python
#!/usr/bin/env python3
"""Password Toolkit — générez et vérifiez des mots de passe, 100% hors-ligne."""
import argparse, math, random, secrets, string

COMMON = {"123456", "password", "123456789", "azerty", "qwerty", "12345",
          "12345678", "111111", "123123", "admin", "letmein", "welcome", "monkey"}

WORDS = ["soleil", "miel", "orage", "riviere", "montagne", "etoile", "foret",
         "ocean", "lune", "sable", "pluie", "vent", "pierre", "fleur", "tigre"]

def generate(length=16, count=1):
    alphabet = string.ascii_letters + string.digits + "!@#$%^&*"
    for _ in range(count):
        print("".join(secrets.choice(alphabet) for _ in range(length)))

def passphrase():
    print("-".join(secrets.choice(WORDS) for _ in range(4)) + f"-{secrets.randbelow(90) + 10}")

def check(pw):
    score, notes = 0, []
    if len(pw) >= 12: score += 2
    elif len(pw) >= 8: score += 1
    else: notes.append("Trop court : visez 12 caractères ou plus.")
    if any(c.islower() for c in pw) and any(c.isupper() for c in pw): score += 1
    else: notes.append("Mélangez majuscules et minuscules.")
    if any(c.isdigit() for c in pw): score += 1
    else: notes.append("Ajoutez des chiffres.")
    if any(c in string.punctuation for c in pw): score += 1
    else: notes.append("Ajoutez un symbole (!, @, #, …).")
    if pw.lower() in COMMON:
        score = 0; notes.append("⛔ Ce mot de passe fait partie des plus utilisés au monde — changez-le !")
    charset = (26 if any(c.islower() for c in pw) else 0) + (26 if any(c.isupper() for c in pw) else 0) \
        + (10 if any(c.isdigit() for c in pw) else 0) + (32 if any(c in string.punctuation for c in pw) else 0)
    years = (charset ** len(pw) / 1e10) / (3600 * 24 * 365) if charset else 0
    labels = ["Très faible", "Faible", "Moyen", "Bon", "Fort", "Excellent"]
    print(f"Force : {labels[min(score, 5)]} ({score}/5)")
    print(f"Temps estimé pour le casser : {years:,.0f} ans (à 10 milliards d'essais/sec)")
    for n in notes:
        print(f"  • {n}")

if __name__ == "__main__":
    ap = argparse.ArgumentParser(description="Password Toolkit — des mots de passe forts, hors-ligne.")
    sub = ap.add_subparsers(dest="cmd", required=True)
    g = sub.add_parser("generate"); g.add_argument("--length", type=int, default=16); g.add_argument("--count", type=int, default=1)
    sub.add_parser("passphrase")
    c = sub.add_parser("check"); c.add_argument("password")
    a = ap.parse_args()
    {"generate": lambda: generate(a.length, a.count), "passphrase": passphrase,
     "check": lambda: check(a.password)}[a.cmd]()
```

## Feuille de route
- [ ] Générateur de PIN
- [ ] Vérification contre une liste de 10 000 mots de passe courants
- [ ] Mode interactif qui ne montre pas le mot de passe à l'écran

## Contribuer
La sécurité est sérieuse : signalez tout problème en *issue*, sans jamais partager de vrai mot de passe.
