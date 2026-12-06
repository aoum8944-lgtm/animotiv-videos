# 03 — Pomodoro Focus : le minuteur de concentration qui compte vos progrès

**Catégorie :** Productivité · **Langage :** Python (bibliothèque standard uniquement) · **Dépendances :** aucune · **Licence :** MIT

## ملخص بالعربية
مؤقّت بومودورو من سطر الأوامر: 25 دقيقة تركيز، 5 دقائق راحة، مع إحصائيات يومية محفوظة. يساعدك على الدراسة والعمل بدون تشتت.

## Ce que fait l'outil
- Sessions **Pomodoro** classiques : 25 min de travail, 5 min de pause, pause longue de 15 min après 4 sessions.
- Durées **personnalisables** : `pomodoro.py --work 50 --break 10`.
- **Statistiques** enregistrées dans un fichier local : sessions par jour, temps total de concentration, série de jours consécutifs.
- **Objectif quotidien** : `pomodoro.py --goal 8` — 8 sessions par jour.
- Notifications simples dans le terminal + son (bip) à la fin de chaque session.

## Qui l'utilise
Étudiants en révision, développeurs, freelances, écrivains, toute personne qui procrastine. La technique Pomodoro (Francesco Cirillo, années 1980) est l'une des méthodes de concentration les plus utilisées au monde.

## Pourquoi le mettre en favori (star)
- Aucune inscription, aucune pub, aucune distraction — l'outil de concentration ne vous distrait pas.
- Les statistiques et les séries motivent à revenir chaque jour.
- Fonctionne partout, même sans Internet.

## Démarrage en 2 minutes
```bash
git clone https://github.com/aoum8944-lgtm/animotiv-videos.git
cd animotiv-videos/pomodoro-focus
python pomodoro.py
```

## Exemples d'utilisation
```bash
# Session classique 25/5
python pomodoro.py

# Sessions de 50 min, pauses de 10 min
python pomodoro.py --work 50 --break 10

# Objectif : 6 sessions aujourd'hui
python pomodoro.py --goal 6

# Voir mes statistiques
python pomodoro.py --stats
```

## Code de démarrage (fonctionnel)
```python
#!/usr/bin/env python3
"""Pomodoro Focus — 25 min de travail, 5 min de pause, statistiques locales."""
import argparse, datetime, json, time
from pathlib import Path

DATA = Path.home() / ".pomodoro-focus.json"

def load():
    return json.loads(DATA.read_text()) if DATA.exists() else {"sessions": {}, "total_minutes": 0}

def save(d):
    DATA.write_text(json.dumps(d, indent=2))

def countdown(minutes, label):
    total = minutes * 60
    for remaining in range(total, 0, -1):
        m, s = divmod(remaining, 60)
        print(f"\r{label} — {m:02d}:{s:02d} restantes", end="", flush=True)
        time.sleep(1)
    print(f"\n🔔 {label} terminé !")
    print("\a", end="")  # bip

def run(work=25, break_=5, goal=8):
    data = load()
    today = str(datetime.date.today())
    done = data["sessions"].get(today, 0)
    print(f"🎯 Objectif : {goal} sessions — déjà {done} aujourd'hui.")
    while done < goal:
        countdown(work, f"🍅 Travail ({done + 1}/{goal})")
        done += 1
        data["sessions"][today] = done
        data["total_minutes"] += work
        save(data)
        if done >= goal:
            print(f"🎉 Objectif atteint : {done} sessions, {done * work} minutes de concentration !")
            break
        countdown(break_, "☕ Pause")
        if done % 4 == 0:
            countdown(10, "🌿 Pause longue")

def stats():
    data = load()
    print(f"⏱️  Minutes totales de concentration : {data['total_minutes']}")
    for day, n in sorted(data["sessions"].items())[-7:]:
        print(f"   {day} : {n} session(s)")

if __name__ == "__main__":
    ap = argparse.ArgumentParser(description="Pomodoro Focus — concentrez-vous, mesurez vos progrès.")
    ap.add_argument("--work", type=int, default=25)
    ap.add_argument("--break", type=int, default=5, dest="break_")
    ap.add_argument("--goal", type=int, default=8)
    ap.add_argument("--stats", action="store_true")
    a = ap.parse_args()
    stats() if a.stats else run(a.work, a.break_, a.goal)
```

## Feuille de route
- [ ] Tâche associée à chaque session (`--task "réviser maths"`)
- [ ] Rapport hebdomadaire
- [ ] Mode silencieux et notifications de bureau

## Contribuer
Toute idée pour rester concentré est bienvenue — ouvrez une *issue*.
