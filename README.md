
readme = '''# 📝 To-Do App

Eine einfache, moderne und vollständig funktionsfähige To-Do App – gebaut mit HTML, CSS und JavaScript.

![To-Do App Preview](preview.png)

---

## 🚀 Live Demo

> Einfach die Datei `todo_app.html` herunterladen und im Browser öffnen – fertig!

---

## ✨ Features

| Feature | Status |
|---|---|
| ✅ Aufgabe hinzufügen | ✔ |
| 📋 Aufgaben anzeigen | ✔ |
| ☑ Aufgabe als erledigt markieren | ✔ |
| ❌ Aufgabe löschen | ✔ |
| 💾 Local Storage (bleibt gespeichert) | ✔ |
| 📅 Datum pro Aufgabe | ✔ |
| 🔍 Filter (Alle / Offen / Erledigt) | ✔ |
| 📊 Live-Statistik (Gesamt / Offen / Erledigt) | ✔ |
| 🗑 Alle Erledigten auf einmal löschen | ✔ |

---

## 🛠 Technologien

- **HTML5** – Struktur
- **CSS3** – Design, Animationen, Gradient
- **JavaScript (Vanilla)** – Logik & Local Storage

> Kein Framework, kein Backend, keine Installation nötig!

---

## 📂 Projektstruktur

```
todo-app/
│
├── todo_app.html      # Komplette App (HTML + CSS + JS in einer Datei)
└── README.md          # Diese Datei
```

---

## ▶️ Installation & Nutzung

1. Repository klonen:
   ```bash
   git clone https://github.com/DEIN-USERNAME/todo-app.git
   ```

2. In den Ordner wechseln:
   ```bash
   cd todo-app
   ```

3. Datei öffnen:
   ```bash
   open todo_app.html
   ```
   Oder einfach **Doppelklick** auf `todo_app.html`

---

## 🧠 Was ich dabei gelernt habe

- Daten strukturiert speichern (Arrays mit Objekten)
- Benutzerinteraktionen umsetzen (Events, DOM-Manipulation)
- State Management (Filter, Toggle, Delete)
- Datenpersistenz mit **Local Storage**
- Sauberes, responsives UI-Design

---

## 🔮 Geplante Erweiterungen

- [ ] Kategorien / Tags
- [ ] Priorität (Hoch / Mittel / Niedrig)
- [ ] Drag & Drop Sortierung
- [ ] Backend mit Datenbank (z.B. Firebase)
- [ ] Mobile App Version (Flutter)

---

## 👨‍💻 Autor

**DEIN NAME**
- GitHub: [@DEIN-USERNAME](https://github.com/DEIN-USERNAME)

---

## 📄 Lizenz

Dieses Projekt ist unter der [MIT License](LICENSE) lizenziert.
'''

with open('output/README.md', 'w', encoding='utf-8') as f:
    f.write(readme)

license_text = '''MIT License

Copyright (c) 2026 DEIN NAME

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
'''

with open('output/LICENSE', 'w', encoding='utf-8') as f:
    f.write(license_text)

gitignore = '''.DS_Store
Thumbs.db
*.log
'''

with open('output/.gitignore', 'w', encoding='utf-8') as f:
    f.write(gitignore)

print("Alle Dateien erstellt!")