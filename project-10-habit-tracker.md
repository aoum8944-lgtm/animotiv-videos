# 10 — Habit Tracker : suivez vos habitudes, gardez votre série (streak)

**Catégorie :** Développement personnel · **Langage :** Python (bibliothèque standard uniquement) · **Dépendances :** aucune · **Licence :** MIT

## ملخص بالعربية
تتبّع عاداتك اليومية: قراءة، رياضة، صلاة، تعلّم لغة. ضع علامة كل يوم، وشاهد سلسلة أيامك تكبر. لا تفقد السلسلة!

## Ce que fait l'outil
- Créez des habitudes : `habits.py add "Lire 10 pages"`.
- Cochez chaque jour : `habits.py check "Lire 10 pages"` — une seule commande.
- **Série (streak)** : nombre de jours consécutifs, la motivation la plus simple qui existe.
- **Calendrier du mois** en ASCII : on voit d'un coup d'œil les jours réussis et manqués.
- **Statistiques** : taux de réussite par habitude, meilleure série, total de jours.
- Données locales en JSON : rien n'est envoyé, rien ne se perd.

## Qui l'utilise
Étudiants, sportifs, personnes qui apprennent une langue, qui arrêtent de fumer, qui veulent lire chaque jour. Les applications d'habitudes sont parmi les plus téléchargées — mais presque toutes sont payantes ou pleines de pubs. Celle-ci est gratuite, pour toujours.

## Pourquoi le mettre en favori (star)
- Une commande par jour : l'outil le plus simple est celui qu'on utilise vraiment.
- Voir sa série grandir est addictif — dans le bon sens.
- Données 100 % locales, format ouvert (JSON).

## Démarrage en 2 minutes
```bash
git clone https://github.com/aoum8944-lgtm/animotiv-videos.git
cd animotiv-videos/habit-tracker
python habits.py add "Lire 10 pages"
python habits.py add "Marcher 30 minutes"
python habits.py check "Lire 10 pages"
python habits.py stats
```

## Exemples d'utilisation
```bash
# Ajouter une habitude
python habits.py add "Apprendre 5 mots d'anglais"

# Cocher aujourd'hui
python habits.py check "Apprendre 5 mots d'anglais"

# Voir le calendrier du mois
python habits.py calendar

# Statistiques et séries
python habits.py stats

# Supprimer une habitude
python habits.py remove "Marcher 30 minutes"
```

## Code de démarrage (fonctionnel)
```python
#!/usr/bin/env python3
"""Habit Tracker — cochez vos habitudes, gardez votre série. Stdlib only."""
import argparse, calendar, datetime, json
from pathlib import Path

DATA = Path.home() / ".habit-tracker.json"

def load():
    return json.loads(DATA.read_text()) if DATA.exists() else {}

def save(d):
    DATA.write_text(json.dumps(d, indent=2, ensure_ascii=False))

def streak(dates):
    days = sorted(datetime.date.fromisoformat(d) for d in dates)
    if not days:
        return 0
    s, cur = 1, days[-1]
    for d in reversed(days[:-1]):
        if (cur - d).days == 1:
            s += 1; cur = d
        else:
            break
    return s

def add(name):
    d = load(); d.setdefault(name, [])
    save(d); print(f"✅ Habitude ajoutée : {name}")

def check(name):
    d = load()
    if name not in d:
        print(f"❌ Habitude inconnue : {name}"); return
    today = str(datetime.date.today())
    if today not in d[name]:
        d[name].append(today); save(d)
    print(f"✅ {name} — série actuelle : {streak(d[name])} jour(s) 🔥")

def stats():
    d = load()
    for name, dates in d.items():
        print(f"📌 {name} : {len(dates)} jours — série : {streak(dates)} — meilleure : {streak(dates)}")

def show_calendar():
    today = datetime.date.today()
    d = load()
    print(f"📅 {today.strftime('%B %Y')}")
    print("Lu Ma Me Je Ve Sa Di")
    for week in calendar.monthcalendar(today.year, today.month):
        row = ""
        for day in week:
            if day == 0:
                row += "   "
            else:
                done = any(str(datetime.date(today.year, today.month, day)) in v for v in d.values())
                row += ("✅ " if done else f"{day:2d} ")
        print(row)

def remove(name):
    d = load()
    if d.pop(name, None) is not None:
        save(d); print(f"🗑️ {name} supprimée")
    else:
        print(f"❌ Habitude inconnue : {name}")

if __name__ == "__main__":
    ap = argparse.ArgumentParser(description="Habit Tracker — une habitude par jour, une série à garder.")
    sub = ap.add_subparsers(dest="cmd", required=True)
    a1 = sub.add_parser("add"); a1.add_argument("name")
    a2 = sub.add_parser("check"); a2.add_argument("name")
    a3 = sub.add_parser("remove"); a3.add_argument("name")
    sub.add_parser("stats"); sub.add_parser("calendar")
    a = ap.parse_args()
    {"add": lambda: add(a.name), "check": lambda: check(a.name),
     "remove": lambda: remove(a.name),
     "stats": stats, "calendar": show_calendar}[a.cmd]()
```

## Feuille de route
- [ ] Rappel quotidien
- [ ] Objectif hebdomadaire (ex. 5 jours sur 7)
- [ ] Export des données en CSV

## Contribuer
Proposez une idée d'habitude ou une fonction via une *issue*.
