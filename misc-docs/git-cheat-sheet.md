# Git Commands Cheat Sheet

Meine Git-Notizen aus Episode 1, geordnet nach dem Ablauf beim Arbeiten.

## Überblick

| Befehl | Wofür? |
| --- | --- |
| `git --version` | zeigt die installierte Git-Version |
| `git config` | legt Name und E-Mail für Commits fest |
| `git init` | erstellt ein Repository im aktuellen Ordner |
| `git clone` | kopiert ein Repository von GitHub auf den Computer |
| `git status` | zeigt, was geändert oder vorgemerkt ist |
| `git add` | merkt Änderungen für den nächsten Commit vor |
| `git commit` | speichert die vorgemerkten Änderungen als Version |
| `git log` | zeigt den Commit-Verlauf |
| `git push` | lädt Commits auf GitHub hoch |

## Git einrichten

`git --version` prüft, ob Git installiert ist. Mit `git config` stelle ich einmal ein, wer als Autor in den Commits steht.

```bash
git --version
git config --global user.name "Vorname Nachname"
git config --global user.email "name@example.com"
```

## Ein Repository beginnen

### Neu erstellen

`git init` macht aus einem normalen Ordner ein Git-Repository. Git legt dafür den versteckten Ordner `.git` an, den `ls -a` anzeigt.

```bash
mkdir sample-repo
cd sample-repo
git init
echo "# Hello World" > README.md
ls -a
```

### Von GitHub holen

`git clone` lädt ein bestehendes Repository herunter und verbindet es gleich mit GitHub.

```bash
git clone https://github.com/SamiStan/a-to-b.git
cd a-to-b
```

## Änderungen speichern

Der Ablauf ist immer gleich: **prüfen, vormerken, committen**.

1. `git status` zeigt, welche Dateien neu oder geändert sind.
2. `git add` merkt eine Datei vor. `git add .` merkt alle Änderungen im aktuellen Ordner vor.
3. `git commit -m` speichert die vorgemerkten Änderungen mit einer Nachricht.

```bash
git status
git add README.md
git commit -m "README hinzufügen"
```

## Verlauf ansehen

`git log` zeigt alle Commits mit Autor, Datum und Nachricht. Mit `q` beende ich die Ansicht.

```bash
git log
git log --oneline
```

## Auf GitHub hochladen

`git push` lädt meine Commits hoch. Beim ersten Mal verbindet `-u` den lokalen Branch mit dem auf GitHub.

```bash
git push -u origin main
git push
```

## Typische Fehler

- **Tippfehler:** Bei `git comit` oder `git stauts` schlägt Git den richtigen Befehl vor.
- **„nothing to commit, working tree clean“:** Es gibt keine neuen Änderungen. Das ist kein Fehler.
- **„Untracked files“:** Git kennt die Datei noch nicht. Ich muss sie zuerst mit `git add` vormerken.
- **Zu viel vorgemerkt:** `git restore --staged` nimmt eine Datei wieder aus der Vormerkung, die Änderungen bleiben erhalten.

```bash
git restore --staged README.md
```

## Hilfe

`man git` öffnet das Handbuch, `git help` erklärt einen einzelnen Befehl.

```bash
man git
git help commit
```
