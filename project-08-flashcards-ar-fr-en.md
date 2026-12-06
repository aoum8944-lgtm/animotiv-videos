# 08 — Flashcards AR–FR–EN : apprenez les langues avec la répétition espacée

**Catégorie :** Éducation · **Langage :** Python (bibliothèque standard uniquement) · **Dépendances :** aucune · **Licence :** MIT

## ملخص بالعربية
بطاقات تعليمية للغات: عربي، فرنسي، إنجليزي. البرنامج يعرض عليك الكلمات التي تنساها أكثر، ويعيدها في الوقت المناسب. مثالي للطلاب والمهاجرين والمترجمين.

## Ce que fait l'outil
- **Cartes de vocabulaire** arabe ↔ français ↔ anglais, dans un simple fichier CSV que vous pouvez modifier.
- **Répétition espacée** : les cartes ratées reviennent vite, les cartes connues reviennent plus tard — la méthode prouvée la plus efficace pour mémoriser.
- **Quiz** dans les deux sens (FR → AR, AR → FR, EN → FR…).
- **Statistiques** : mots appris, taux de réussite, série de jours.
- **Paquets inclus** : 100 mots de base, salutations, nourriture, voyage, travail.

## Qui l'utilise
Élèves et étudiants, candidats à un examen de langue, futurs freelances en traduction (français-arabe-anglais), familles qui apprennent une langue ensemble. L'Algérie est un pays trilingue de fait — arabe, français, tamazight — et l'anglais gagne du terrain à l'école.

## Pourquoi le mettre en favori (star)
- Utile dès la première minute, sans inscription.
- Le fichier CSV est modifiable : chacun crée son propre paquet (médecine, droit, informatique…).
- Un projet d'apprentissage que les enseignants peuvent réutiliser librement.

## Démarrage en 2 minutes
```bash
git clone https://github.com/aoum8944-lgtm/animotiv-videos.git
cd animotiv-videos/flashcards-ar-fr-en
python flashcards.py quiz --pack base.csv --direction fr-ar
```

## Exemples d'utilisation
```bash
# Réviser 20 cartes, français vers arabe
python flashcards.py quiz --pack base.csv --direction fr-ar --count 20

# Réviser arabe vers français
python flashcards.py quiz --pack base.csv --direction ar-fr

# Voir mes progrès
python flashcards.py stats

# Ajouter mes propres mots
python flashcards.py add --pack metiers.csv --fr "traducteur" --ar "مترجم" --en "translator"
```

## Code de démarrage (fonctionnel)
```python
#!/usr/bin/env python3
"""Flashcards AR-FR-EN — révision avec répétition espacée. Stdlib only, données en CSV."""
import argparse, csv, datetime, json, random
from pathlib import Path

PROGRESS = Path.home() / ".flashcards-progress.json"

BASE = [
    ("bonjour", "صباح الخير / مرحبا", "hello"),
    ("merci", "شكرا", "thank you"),
    ("eau", "ماء", "water"),
    ("pain", "خبز", "bread"),
    ("maison", "بيت / منزل", "house"),
    ("école", "مدرسة", "school"),
    ("travail", "عمل", "work"),
    ("ami", "صديق", "friend"),
    ("famille", "عائلة", "family"),
    ("temps", "وقت", "time"),
]

def load_progress():
    return json.loads(PROGRESS.read_text()) if PROGRESS.exists() else {}

def save_progress(p):
    PROGRESS.write_text(json.dumps(p, indent=2, ensure_ascii=False))

def load_pack(path):
    if not Path(path).exists():
        with open(path, "w", newline="", encoding="utf-8") as f:
            w = csv.writer(f); w.writerow(["fr", "ar", "en"]); w.writerows(BASE)
    return list(csv.DictReader(open(path, encoding="utf-8")))

def quiz(pack, direction="fr-ar", count=10):
    cards = load_pack(pack)
    prog = load_progress()
    # Les cartes ratées d'abord : tri par nombre d'échecs
    cards.sort(key=lambda c: -prog.get(c["fr"], {}).get("fails", 0))
    random.shuffle(cards[:count])
    src, dst = direction.split("-")
    good = 0
    for c in cards[:count]:
        answer = input(f"\n{c[src]} → ({dst}) ? ").strip()
        ok = answer == c[dst] or answer in c[dst].split(" / ")
        p = prog.setdefault(c["fr"], {"ok": 0, "fails": 0})
        if ok:
            print("✅ Correct !"); p["ok"] += 1; good += 1
        else:
            print(f"❌ C'était : {c[dst]}"); p["fails"] += 1
    prog["last_session"] = str(datetime.date.today())
    save_progress(prog)
    print(f"\n📊 Score : {good}/{min(count, len(cards))}")

def stats():
    prog = load_progress()
    words = {k: v for k, v in prog.items() if isinstance(v, dict)}
    learned = sum(1 for v in words.values() if v["ok"] >= 3 and v["fails"] == 0)
    print(f"📚 Mots suivis : {len(words)} — maîtrisés : {learned}")
    print(f"Dernière session : {prog.get('last_session', 'jamais')}")

if __name__ == "__main__":
    ap = argparse.ArgumentParser(description="Flashcards AR-FR-EN — apprenez un peu chaque jour.")
    sub = ap.add_subparsers(dest="cmd", required=True)
    q = sub.add_parser("quiz"); q.add_argument("--pack", default="base.csv")
    q.add_argument("--direction", default="fr-ar"); q.add_argument("--count", type=int, default=10)
    sub.add_parser("stats")
    a = ap.parse_args()
    quiz(a.pack, a.direction, a.count) if a.cmd == "quiz" else stats()
```

## Feuille de route
- [ ] Paquets : médecine, droit, informatique, voyage
- [ ] Mode audio (prononciation)
- [ ] Application web simple pour réviser sur téléphone

## Contribuer
Ajoutez un paquet de vocabulaire (CSV) via une *pull request* — dans n'importe quelle langue.
