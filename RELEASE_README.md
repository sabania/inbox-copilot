# Inbox Copilot

KI-gestütztes Outlook-Add-in zur automatischen E-Mail-Analyse, Kategorisierung und Antwortgenerierung.

## Download

**[Neueste Version herunterladen](../../releases/latest)**

## Features

- **E-Mail-Analyse** - Zusammenfassung, wichtige Punkte, Priorität, Stimmung
- **Automatische Kategorisierung** - KI schlägt passende Outlook-Kategorien vor
- **Antwort-Vorschläge** - Generiert professionelle Antworten
- **Action Items** - Erkennt Aufgaben und Meetings in E-Mails
- **Mehrere KI-Anbieter** - Ollama (lokal), OpenAI, Anthropic, Google

## Installation

### 1. Inbox Copilot installieren

1. Lade den **Installer** von der [Releases-Seite](../../releases/latest) herunter
2. Führe `Inbox Copilot Setup x.x.x.exe` aus
3. Nach der Installation startet die App im System Tray (neben der Uhr)

### 2. Zertifikat akzeptieren

1. Öffne im Browser: https://localhost:3000
2. Klicke auf **Erweitert** → **Weiter zu localhost**

### 3. Outlook Add-in einrichten

1. Öffne **Outlook** (Desktop-App)
2. Gehe zu **Datei** → **Informationen** → **Add-Ins verwalten**
3. Klicke auf **Meine Add-Ins** → **Benutzerdefinierte Add-Ins hinzufügen** → **Aus Datei hinzufügen**
4. Wähle die `manifest.xml` aus:
   ```
   C:\Program Files\Inbox Copilot\resources\addin-dist\manifest.xml
   ```
5. Bestätige die Installation

### 4. KI-Anbieter einrichten

Klicke auf das **Tray-Icon** → **Einstellungen** und wähle deinen KI-Anbieter.

## KI-Anbieter

| Anbieter | Beschreibung | API-Key |
|----------|--------------|---------|
| **Ollama** | Lokal auf deinem PC oder Firmen-Server | Keiner nötig |
| **OpenAI** | ChatGPT API | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| **Anthropic** | Claude API | [console.anthropic.com](https://console.anthropic.com) |
| **Google** | Gemini API | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |

### Ollama (Lokal)

> **Hinweis:** Ollama auf einem PC ohne GPU ist sehr langsam (30-60+ Sek. pro Analyse).
> Falls dein Unternehmen einen Ollama-Server hat, frage die IT nach der URL.

1. Lade [Ollama](https://ollama.ai) herunter
2. Installiere ein Modell: `ollama pull llama3.2`
3. URL: `http://localhost:11434`

## Updates

Die App prüft automatisch auf Updates. Du kannst auch manuell prüfen:
**Tray-Icon** → **Nach Updates suchen**

## Dokumentation

Für detaillierte Anleitungen siehe die [vollständige Dokumentation](../../wiki) (falls vorhanden).

## Support

Bei Problemen erstelle ein [Issue](../../issues).

---

**Datenschutz:** Bei Ollama bleiben alle Daten lokal. Bei Cloud-Anbietern werden E-Mail-Inhalte zur Analyse gesendet.
