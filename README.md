# homelab
Mein Lern- und Praxis Tagebuch für den IT-Quereinstieg
## Macbook Air M5 Einrichtung

- Homebrew installiert, damit PowerShell 7, Azure CLI, VS Code, Python, git
- SSH-Schlüssel erzeugt (`ssh-keygen -t ed25519`) und bei GitHub hinterlegt, damit ich mich ohne Passwort, aber sicher mit dem Mac verbinden kann.
- Ubuntu Server 26.04 LTS in UTM installiert, per `sudo apt update && sudo apt upgrade -y` aktuell gehalten und sauber mit `sudo shutdown now` heruntergefahren statt das Fenster einfach zu schließen.
- Mit command s gespeichert.
## GitHub
- Account "jonashomelab" angelegt, Zwei-Faktor-Anmeldung (Google Authenticator) aktiviert, E-Mail-Adresse auf privat gestellt.
- Öffentlichen SSH-Schlüssel hinterlegt, damit ich mich ohne Passwort, aber sicher mit GitHub verbinde.
- Repository "homelab" erstellt und per `git clone` auf den Mac geholt.
- Mit `git add`, `git commit` und `git push` die erste Änderung hochgeladen.
git add README.md
git commit -m "GitHub-Einrichtung dokumentiert"
git push
## 30.11.2026: Einheit 1.8 Dienste und Autostart
- Get-Service zeigt 106 laufende Dienste
- Autostart (Task-Manager): jusched.exe (Java-Update), ChatGPT Desktop, Lively Wallpaper