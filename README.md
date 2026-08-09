# 📝 Notizblock

<div align="center">

<img src="./assets/logo/noteCover.png" alt="Notizblock Cover" width="100%">

<br>

### Eine einfache und übersichtliche Notiz-App mit JavaScript

Notizen erstellen, speichern und löschen – direkt im Browser und ohne Backend.

</div>

---

## 📖 Über das Projekt

**Notizblock** ist eine kleine webbasierte Notiz-Anwendung, die mit **HTML, CSS und JavaScript** entwickelt wurde.

Mit der Anwendung können Benutzer eigene Notizen erstellen. Jede Notiz besteht aus einem **Titel** und einem **Text**. Die erstellten Notizen werden im Browser gespeichert und bleiben dadurch auch nach einem Neuladen der Seite erhalten.

Das Projekt wurde entwickelt, um grundlegende Konzepte der Webentwicklung und insbesondere die Arbeit mit **JavaScript, DOM-Manipulation und LocalStorage** zu üben.

---

## ✨ Features

- 📝 Neue Notizen erstellen
- 📌 Notizen mit Titel und Text
- 💾 Speicherung im `localStorage`
- 🔄 Notizen nach einem Reload wiederherstellen
- 🗑️ Notizen löschen
- ⚠️ Bestätigung vor dem Löschen
- ❌ Validierung von leeren Eingabefeldern
- 💬 Benutzerfreundliche Fehlermeldungen
- 🎨 Modernes und übersichtliches Design
- 📱 Responsive Grundstruktur
- ⚡ Dynamisches Rendern der Notizen mit JavaScript

---

## 🖥️ Vorschau

Die Anwendung besitzt eine einfache Benutzeroberfläche.

### Startseite

Auf der Startseite befindet sich das Eingabeformular für eine neue Notiz:

- Titel der Notiz
- Inhalt der Notiz
- Button zum Hinzufügen

### Erstellte Notizen

Nach dem Erstellen wird die Notiz dynamisch auf der Seite angezeigt.

Jede Notiz enthält:

- den Titel
- den Notiztext
- einen Button zum Löschen

### Löschen

Beim Klick auf **„Datensatz löschen“** erscheint zunächst eine Sicherheitsabfrage.

Der Benutzer kann anschließend zwischen:

- **Ja** → Notiz wird gelöscht
- **Nein** → Löschvorgang wird abgebrochen

wählen.

---

## 🛠️ Technologien

Das Projekt verwendet folgende Technologien:

| Technologie | Verwendung |
|---|---|
| HTML5 | Struktur der Anwendung |
| CSS3 | Styling und Layout |
| JavaScript | Logik und Interaktionen |
| LocalStorage | Persistente Speicherung der Notizen |
| DOM | Dynamisches Erstellen und Aktualisieren der Inhalte |

---

## 📂 Projektstruktur

```text
Notizblock/
│
├── assets/
│   └── logo/
│       └── thinkly2.svg
│
├── styles/
│   ├── root.css
│   ├── standard.css
│   └── style.css
│
├── scripts/
│   ├── templates.js
│   └── script.js
│
├── index.html
├── README.md
└── ...