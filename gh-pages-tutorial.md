# Anleitung: Deployment auf GitHub Pages

## Voraussetzungen

- Ein GitHub-Account

- Git ist installiert und konfiguriert

---

## Schritt 1: Neues Repository erstellen und vorbereiten

1. **Neues Repository erstellen:**
   - Gehe zu [https://github.com/new](https://github.com/new).
   - Gib einen Namen für dein Repository ein (z. B. `ghTutorial`).
   - Wähle die Sichtbarkeit (öffentlich oder privat).
   - Klicke auf **Create repository**.

2. **Repository klonen:**
   - Öffne ein Terminal und führe folgenden Befehl aus, um das Repository zu klonen die url steht oben in der url leiste oder unter dem grünen buttton mit <> Code. hier ein beispiel mit meiner URL, ändere die bitte zu der URL deines Repositorys:

     ```bash
     git clone https://github.com/33SLueck/ghTutorial.git
     ```

   - Navigiere in das geklonte Verzeichnis (heisst bei dir anders, bitte nutze deinen pfad):

     ```bash
     cd ghTutorial
     ```

3. **Vite React-Projekt erstellen:**
    - Stelle sicher, dass du im richtigen Ordner bist 
   - Führe den folgenden Befehl aus, um ein neues Vite React-Projekt zu erstellen:

     ```bash
     npm create vite@latest . 
     ```
     wähle dort react aus und ob du Javascript oder Typescript verwenden möchtest

   - Installiere die Abhängigkeiten:

     ```bash
     npm install
     ```

4. **Initialen Commit durchführen:**
   - Füge alle Dateien zum Git-Index hinzu:

     ```bash
     git add .
     ```

   - Erstelle den ersten Commit:

     ```bash
     git commit -m "Initial commit: Vite React project setup"
     ```

   - Push die Änderungen ins Remote-Repository:

     ```bash
     git push -u origin main
     ```

---

## Schritt 2: Projekt für GitHub Pages vorbereiten

1. Öffne die Datei `vite.config.ts` im Projekt.

2. Füge folgende Konfiguration hinzu, um den `base`-Pfad für GitHub Pages zu setzen:

   ```ts
   import { defineConfig } from 'vite';

   export default defineConfig({
     base: '/ghTutorial/', // Ersetze 'ghTutorial' durch den Namen deines Repositories
     plugins: []
   });
   ```

3. Speichere die Änderungen.

---

## Schritt 3: Deployment-Skript hinzufügen

1. Stelle sicher, dass das Paket `gh-pages` installiert ist. Falls nicht, führe folgenden Befehl aus:

   ```bash
   npm install gh-pages --save-dev
   ```

2. Öffne die Datei `package.json`.

3. Stelle sicher, dass die folgenden `scripts` vorhanden sind:

   ```json
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d dist"
   }
   ```

4. Speichere die Änderungen.

---

## Schritt 4: Deployment durchführen

1. Führe im Terminal folgenden Befehl aus, um das Projekt zu veröffentlichen:

   ```bash
   npm run deploy
   ```

2. Warte, bis der Prozess abgeschlossen ist.

---

## Schritt 5: GitHub Pages aktivieren

1. Gehe zu deinem Repository auf GitHub

2. Klicke auf den Reiter **Settings** (Einstellungen).

3. Scrolle nach unten zum Abschnitt **Pages**.

4. Wähle unter **Source** den Branch `gh-pages` aus.

5. Klicke auf **Save**.

6. GitHub Pages generiert nun eine URL für deine Website (z. B. `https://33SLueck.github.io/ghTutorial`).

---

## Hinweis

Falls du Änderungen am Projekt vornimmst, wiederhole einfach Schritt 4, um die Änderungen zu veröffentlichen.
Es kann einen moment dauern bis das Projekt sichtbar ist (max 2-5min.)
Sollte es probelme geben oder es nicht funktionieren, melde dich bei mir. Ich scxhaue mir das dann baldmöglichst mit dir zusammen an.
---

Viel Erfolg beim Deployment auf GitHub Pages! 🚀